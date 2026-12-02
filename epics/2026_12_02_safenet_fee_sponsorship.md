# Plan: Safenet fee sponsorship (PAYG and subscriptions)

Component: a new periphery contract under `contracts/src/periphery/` (`SafenetFeeSponsor.sol` plus its libraries), relayer tooling in `examples/`, and explorer support. **No change to `Consensus`, `SentinelOracle`, `FROSTCoordinator`, `SafenetGuard`, the validator, or the sentinel.**

Visual explainer, with every usage scenario and the pseudo code: [Safenet Fee Sponsorship](https://claude.ai/artifact/FaWnKnMcpmBYPB3MrvXNxE).

---

## Overview

Every Safe transaction proposed to Safenet costs the proposer the `SentinelOracle` request fee: `0.40` USDC.e on Gnosis Chain today, governed and delay-gated (`scheduleFee`/`applyFee`). The fee is paid by whoever sends `Consensus.proposeTransaction`:

```solidity
// Consensus.proposeTransaction
IOracle(oracle).postRequest(message, msg.sender, oracleData);

// SentinelOracle.postRequest
FEE_TOKEN.safeTransferFrom(sponsor, address(this), currentFee);
```

So today a proposer must hold USDC.e on Gnosis Chain, approve the oracle, and pay xDAI gas for every transaction of every Safe on every chain. This epic moves that cost into prepaid accounts held in a new contract. There are two kinds:

- **Provider pool (subscription).** A provider such as Safe Labs deposits USDC.e into one pool and names the relayers that may spend it. Safe Labs sells Safe Pro in Safe{Wallet}, decides which Pro users' transactions are covered, and tells Rhinestone which ones to propose. Rhinestone proposes them through the contract, and each fee is paid from the pool. The pool is shared by every Pro user, so one user leaving needs no on-chain change and affects nobody else. Pricing, quotas per user, expiry, and Rhinestone's payment are agreed between Safe Labs and Rhinestone, outside this contract.
- **Safe account (pay as you go).** Anyone, usually a Safe's owners, deposits USDC.e for one or more listed Safe addresses. The Safe itself or an accepted relayer can spend it on those Safes' checks.

Neither kind counts checks. Each check costs the oracle's fee at that moment, so the number of checks an account covers is its balance divided by the current fee: 100 USDC.e covers 250 checks at 0.40.

### The core protocol already supports this

`IOracle.postRequest` already separates the trusted caller (`Consensus`) from the `sponsor`, the address that funds a request and is refunded on resolution. `Consensus` sets `sponsor = msg.sender` of `proposeTransaction`, and `proposeTransaction` is permissionless. **A contract that calls `proposeTransaction` therefore becomes the sponsor, pays the fee from its own balance, and receives every refund the oracle owes.** Nothing downstream depends on who the sponsor is:

- Validators and sentinels discover proposals from `Consensus.TransactionProposed` events, not from top-level transaction calldata, so a proposal sent through a contract is indistinguishable from a direct one.
- Validators only honour oracles listed in their config (`oracles = [SentinelOracle]`). The sponsor contract still names the existing `SentinelOracle`, so no validator config changes.
- The attested message is `TransactionProposal(epoch, oracle, oracleData, safeTxHash)`. The sponsor is not part of it, so `SafenetGuard` and the attestation trailer are untouched.

This was verified with a Foundry test against the unmodified `Consensus` and `SentinelOracle`, using a throwaway minimal sponsor that was not committed. It confirmed four things. The request's recorded sponsor is the contract. A caller holding no fee token can propose. A duplicate proposal reverts without charging anyone. The refunds below land on the contract and can be credited back.

The sponsor contract only adds a paid path. Anyone can still call `Consensus.proposeTransaction` directly and pay the fee themselves, exactly as today.

### What the sponsor pays, and what comes back

The sponsor's fee is only consumed when the sentinels vote unanimously, whether they approve or deny. Every other end state refunds it in full, pushed to the sponsor with a plain ERC-20 transfer and no callback:

| Request end state | How it is reached | Sponsor's fee |
| --- | --- | --- |
| `RESOLVED_APPROVED` / `RESOLVED_DENIED`, one side only | `finalize`, or the last `reveal` | Consumed (paid to the winning sentinels and the DAO cut) |
| `RESOLVED_*` after arbitration (both sides revealed) | `resolveDispute` | Refunded in full (winners are paid from the loser's slash) |
| `TIMED_OUT`, nobody revealed | `finalize` | Refunded in full |
| `TIMED_OUT` after a freeze | `timeoutArbitration`, `markOutOfScope` | Refunded in full |

A refunded request is therefore exactly `state == TIMED_OUT || (state is RESOLVED_* && approveSentinelCount > 0 && denySentinelCount > 0)`, readable from `SentinelOracle.getRequest(requestId)`.

---

## Decisions

| Question | Decision |
| --- | --- |
| Who funds checks? | Anyone. Providers such as Safe Labs open provider pools, and Safe owners open Safe accounts. |
| How are checks paid? | USDC.e on Gnosis Chain, the oracle's fee token. |
| Which transactions does a provider pool pay for? | Whatever its funder's relayers propose. The funder decides off-chain, for example Safe Labs telling Rhinestone which Pro users' transactions to propose. |
| Shared or per-user? | One pool shared by all of a provider's users. Users joining or leaving need no on-chain change. |
| Counting checks | Not on-chain. An account holds an amount, and checks left is the balance divided by the current fee. |
| Fee changes | Read live from `SentinelOracle.fee()`, which Safenet governance changes behind its delay. The sponsor has no fee setting of its own. |
| Who may send a sponsored proposal? | For a provider pool, only relayers its funder names that are also on the council's list. For a Safe account, the Safe itself plus, by default, the council's relayers, or the funder's own list. |
| Where relayers come from | Named at deployment (active at once), or added later by the Safenet Proposer Council (active after a delay). A Safe account's funder may also name relayers the council has not approved, for the Safes that account lists. |
| Refunds | The oracle refunds the sponsor contract. The sponsor records which account paid for each request id, and `settle` credits each refund back to that account. |
| Contract owner | The Safenet Proposer Council, set once at deployment. Its only power is the relayer list. |
| Chain scope | A Safe account covers its listed addresses on every chain. |
| Out of scope | Subscription pricing, per-user quotas and expiry, relayer payment, and gas. |

---

## Architecture Decision

### A periphery sponsor contract, not a new oracle and not a core change

Three alternatives were considered and rejected:

| Option | Why not |
| --- | --- |
| **Relayer EOA as sponsor, billing off-chain** | Works today with no code. But it is custodial: users trust the relayer's books, refunds land on the relayer, and nothing on-chain says who paid for what. |
| **A wrapping "paying oracle"** that forwards to `SentinelOracle` | Changes the `oracle` field of the attested message, so every validator's `oracles` allowlist, every sentinel's `oracle` config, and every guard trailer would have to follow it. |
| **`Consensus.proposeTransactionFor(sponsor, ...)`** | Lets anyone spend a third party's standing approval to the oracle. It needs its own authorisation scheme inside audited core code, which a periphery contract can provide without touching it. |

### Accounts

```solidity
enum Scope { LISTED_SAFES, ANY_SAFE }                  // Safe account, provider pool
enum RelayerMode { COUNCIL, OWN_AND_COUNCIL, OWN_ONLY }

struct Account {
    address funder;      // the only address that can change it or withdraw
    Scope scope;
    RelayerMode mode;
    uint128 balance;     // USDC.e; checks left = balance / ORACLE.fee()
    uint96 maxFee;       // optional cap per check, 0 = no cap
    uint32 maxPerDay;    // optional, 0 = no limit
    uint32 usedToday;
    uint32 day;
}
mapping(uint256 id => Account) accounts;
mapping(uint256 id => mapping(address safe => bool)) covers;          // LISTED_SAFES only
mapping(uint256 id => mapping(address relayer => bool)) ownRelayers;
```

A provider pool is an `ANY_SAFE` account and must use `OWN_ONLY`. It pays for any Safe, so the contract cannot tell which Safes its funder means to cover. A relayer may only spend it if the funder named it and it is active on the council's list, and a Safe cannot spend it on itself. A Safe account is a `LISTED_SAFES` account in any of the three modes, and its funder may name any relayer, approved or not, because the account only pays for the Safes it lists.

**Funder functions.** Each only touches the caller's own accounts. The council has no access to any of them.

- `open(scope, mode, safes, relayers, maxFee, maxPerDay, amount)` creates an account owned by `msg.sender`, after the checks in [Opening an account](#opening-an-account).
- `deposit(id, amount)` adds USDC.e. Anyone may deposit into any account, which covers top-ups and gifts.
- `withdraw(id, amount, to)` returns unspent USDC.e to the funder at any time. Fees for checks still in flight come back later through `settle`.
- `setSafes(id, safes, covered)` changes a Safe account's list.
- `setRelayers(id, mode, relayers, allowed)` changes the relayer policy, keeping a provider pool on `OWN_ONLY`.
- `setLimits(id, maxFee, maxPerDay)` sets the optional caps.

A Safe account covers its listed addresses on every chain. Safe proxy addresses come from `CREATE2` over the factory, the singleton, and the setup call, so the same address on two chains normally means the same Safe set up by the same owners.

### Opening an account

Every new account, and every later change to its Safes or relayers, passes these checks, so a setup mistake reverts instead of losing money:

| Check | Safe account | Provider pool |
| --- | --- | --- |
| Funder | The caller | The caller |
| Safe addresses | At least one, none zero | None: a pool covers any Safe |
| Relayer mode | Any of the three | `OWN_ONLY` |
| Named relayers | At least one for an own-list mode, none zero | At least one, none zero |
| Named relayers on the council's list | Not required | Required, active or scheduled, and checked again on every `propose` |
| `maxFee`, if set | At least today's `ORACLE.fee()`, or the account could never pay | Same |
| List sizes per call | Capped (for example 50) to bound gas | Same |
| First deposit | Optional, after approving USDC.e to the sponsor | Same |
| Events | `Opened` lists every Safe and relayer, so relayers can find the account | Same |

Some things the contract cannot check, so funders settle them first: that a relayer address really belongs to the service they mean (take it from the relayer's own published source), that the relayer has agreed to serve them, and that the setup works (`canPay(id, tx, relayer)` before the first real transaction).

### Naming a relayer that is also a council relayer

A Safe account's funder may name Rhinestone, even though Rhinestone is also on the council's list and serves the Safe Labs pool. For example, Alice opens a Safe account for her Safe, chooses `OWN_ONLY`, and names Rhinestone:

- Rhinestone can spend Alice's account, and only for her Safe. It gains no access to any other account.
- Naming Rhinestone does not oblige it to serve Alice. That is between Alice and Rhinestone.
- If Alice is also a Pro user, two accounts can pay for her Safe. Rhinestone names one of them in each request. The duplicate check means the same transaction is never paid twice, and the `Sponsored` event records which account paid.
- If the council removes Rhinestone, every pool refuses it from the next block. Alice's account keeps accepting it until she removes it herself (see [Points to confirm](#points-to-confirm)).
- If Alice removes Rhinestone, her account refuses it from the next block. Checks already in flight still settle back to her account.

### Fee changes

The sponsor stores no fee. At every check it reads `ORACLE.fee()`, which Safenet governance changes in two steps: `scheduleFee`, then the change becomes active after `GOVERNANCE_DELAY` (about 3 days). `fee()` already reports a change that is due but not yet applied, which is exactly what `postRequest` will pull. The sponsor therefore follows every rise or fall automatically, behind the same delay, and can never charge an account a different amount from what the oracle takes. A second fee setting inside the sponsor could only drift from the oracle's and leave checks unpaid, so there is none. During the delay, `ORACLE.pendingFee()` shows the coming value, so funders can top up in time. If the fee rises to 0.50, 100 USDC.e covers 200 checks instead of 250. If it falls to 0.30, it covers 333.

### Who may propose

| Who sends the request | Safe account, `COUNCIL` | Safe account, `OWN_AND_COUNCIL` | Safe account, `OWN_ONLY` | Provider pool |
| --- | --- | --- | --- | --- |
| The Safe itself, from Gnosis Chain | Yes | Yes | Yes | No |
| A council relayer the funder did not name | Yes | Yes | No | No |
| A relayer the funder named that is on the council's list | Yes | Yes | Yes | Yes |
| A relayer the funder named that is not on the council's list | No | Yes | Yes | No |
| Anyone else | No | No | No | No |

Restricting callers answers the main risk of open proposing. Nothing on Gnosis Chain can check that a Safe's owners on another chain wanted a given transaction. If anyone could propose, anyone could invent junk transactions for a funded Safe for a fraction of a cent of gas each, and each would cost the account the full fee. Sentinels are paid from that fee, so a sentinel operator would profit from it. Relayers are expected to propose only transactions their funder or the Safe's owners asked for.

**The council's relayer list** is a `RelayerMap` library that mirrors the existing `SentinelMap`:

- The constructor takes `initialRelayers`, which are active at once. Rhinestone can be one of them.
- `addRelayer(relayer)` is council-only. The relayer becomes active `RELAYER_DELAY` blocks later. `RELAYER_DELAY` is immutable and set at deployment, matching `SentinelOracle.GOVERNANCE_DELAY` (about 3 days on Gnosis Chain). Zero is allowed for devnets.
- `removeRelayer(relayer)` is council-only and takes effect immediately.
- `isRelayer(relayer)` and `relayerActiveAt(relayer)` are public views, and every change emits an event.

The delay exists because an active council relayer can spend every Safe account on a council mode, within each account's caps. Funders who disagree with a new relayer have time to switch to their own list, or to withdraw. A provider pool only starts using a new relayer if its funder names it. Removal is immediate so that a compromised relayer can be cut off at once: every pool refuses it from the next block. A Safe account's funder may also name a relayer the council has not approved, because only that account, and only the Safes it lists, are exposed to it. Mirroring `SentinelMap` rather than reusing it avoids `Sentinel`-named events in the sponsor's ABI, and leaves the audited `SentinelOracle` code untouched.

### The propose path

```solidity
function propose(uint256 id, SafeTransaction.T calldata transaction)
    external returns (bytes32 requestId);
```

1. **Check coverage and caller.** A Safe account must cover `transaction.safe`. The caller must be allowed by the table above.
2. **Check the daily cap**, if the funder set one.
3. **Check for duplicates.** Refuse to pay if this contract's last paid request for the same `safeTxHash` is still `PENDING` or `FROZEN`, or if its message was attested (`CONSENSUS.getAttestationSignatureId(message) != 0`). A legitimate retry after a timeout, a denial, or a signing failure is still paid.
4. **Pay.** Read `fee = ORACLE.fee()`. Require `fee <= maxFee` when a cap is set, and `balance >= fee`, then debit `fee`.
5. **Record.** Compute `requestId` with the existing `ConsensusMessages.transactionProposal(CONSENSUS.domainSeparator(), epoch, ORACLE, keccak256(""), transaction.hash())`, with `epoch` from `CONSENSUS.getActiveEpoch()`. Both are read in the same transaction, so a lazy rollover is reflected consistently. Store the account and fee against `requestId`.
6. **Propose.** `forceApprove(ORACLE, fee)`, call `CONSENSUS.proposeTransaction(ORACLE, "", transaction)`, then `forceApprove(ORACLE, 0)`. The contract never keeps a standing allowance.
7. **Assert.** The fee token balance dropped by exactly `fee`, and `ORACLE.getRequest(requestId).terms.sponsor == address(this)`. The second check guards the `requestId` derivation against any future divergence from `Consensus`.
8. **Emit** `Sponsored(requestId, id, safe, msg.sender, fee)` so indexers and the explorer can attribute the request and the relayer that sent it.

`ORACLE`, `CONSENSUS`, `PROPOSER_COUNCIL`, and `RELAYER_DELAY` are immutables. The oracle and consensus addresses must never be caller-supplied: the contract approves the oracle, so a caller-chosen oracle would be a drain vector.

The sponsor always passes empty `oracleData`. `SentinelOracle` ignores it, and the guard accepts any value, so nothing is lost. Fixing it means a given Safe transaction maps to exactly one request per epoch, so it cannot be paid twice in an epoch by varying `oracleData`. If anyone proposes the same message directly first, `SentinelOracle` reverts with `RequestAlreadyExists` and nothing is charged.

### Settling refunds

From the oracle's side, every sponsored check was proposed by one address, the sponsor contract, so every refund goes to the contract and the oracle never knows which account paid. The sponsor keeps that link itself. In `propose` it records `inFlight[requestId] = (accountId, fee)`, and the request id is the same value `Consensus` signs and `SentinelOracle` uses as its key.

Refunds are pushed by the oracle with no callback, so the contract cannot react to them. Instead, `settle(bytes32[] requestIds)` is permissionless and idempotent. For each final request it reads `ORACLE.getRequest`. If the request was refunded by the rule above, it credits `fee` back to the account recorded for that request id, whether a provider pool or a Safe account. It then deletes the record. Two properties make this safe:

- **The outcome proves the refund.** Each refunding path (`finalize`, `resolveDispute`, `timeoutArbitration`, `markOutOfScope`) sends the refund in the same transaction that sets the final state, so a refunded state means the money has arrived.
- **The refund is the full fee recorded.** The oracle refunds the request's stored fee (for `resolveDispute`, read before the DAO cut is applied), which is the fee the sponsor paid and recorded.

Between the refund and `settle`, the money is still counted as in flight, so `sweep` cannot take it. Indexers can join the sponsor's `Sponsored` event with the oracle's `NewRequest`, `RequestTimedOut`, `DisputeResolved`, `ArbitrationTimedOut` and `DisputeOutOfScope` events on the request id. A request that is still `PENDING` or `FROZEN` is skipped, not reverted, so relayers can batch settlement with their next proposals without pre-filtering. Accounting uses the internal ledger only, never `balanceOf(this)`.

### Safenet Proposer Council

The contract's owner is the Safenet Proposer Council: a multisig fixed at deployment as the immutable `PROPOSER_COUNCIL`, following the immutable `GOVERNANCE` and `ARBITRATOR` pattern of `SentinelOracle`. It may be made up of the same people as an existing Safenet body or of different entities. Rotating its members happens inside the multisig.

The council's power is deliberately limited to its relayer list. It cannot move, freeze, or redirect any account's funds, and it cannot change any account. Its worst-case abuse is approving a malicious relayer. The activation delay, the per-account caps, and each funder's ability to switch to its own list all bound that. Its other failure is removing every relayer. That stops sponsored proposals for Safe accounts on a council mode but loses no funds: withdrawals stay open, provider pools and own-list relayers keep working, and direct proposing still works.

The contract has no pause and no upgrade path. Bugs, or a redeployed `Consensus` or `SentinelOracle`, are handled by deploying a new sponsor, and funders withdraw and move. Stray tokens sent to the contract by mistake are swept by a permissionless `sweep()` to `ORACLE.protocolFundsReceiver()`, the Safenet DAO's receiver. It sends only `balanceOf(this)` minus every account balance and every in-flight fee. That can never exceed the truly unattributed amount, because every refund that arrived before settlement is still counted as in flight.

### Non-goals

- Subscription pricing, per-user quotas, and expiry. Providers handle them with their relayers.
- Paying relayers, and Gnosis Chain or execution-chain gas.
- Any change to the incentive split between sentinels, validators, and the DAO.
- An owner-signature gate. It could be added later as an extra opt-in policy if a funder needs protection from its own relayers.

---

## Security considerations

| Risk | Mitigation |
| --- | --- |
| A stranger drains an account with junk transactions | Only callers in the access table can spend an account. |
| A Safe spends a provider pool on itself | Provider pools accept only relayers their funder named, never the Safe. |
| A council relayer spends a provider pool | A pool only accepts relayers its funder named. |
| A pool names an unvetted relayer | A pool's relayers must also be on the council's list, at opening and on every `propose`. |
| A refund is credited to the wrong account | Each refund is matched to the account recorded under its request id at `propose`. |
| A council relayer goes rogue or is compromised | The council removes it immediately. Daily caps limit the damage to Safe accounts on a council mode until then. |
| A funder's own relayer goes rogue | Only that funder's accounts are exposed. The funder removes it immediately, and daily caps limit the damage until then. |
| The council approves a malicious relayer | It only becomes active after `RELAYER_DELAY`, so funders can switch or withdraw first. The council cannot touch funds. |
| The council removes every relayer | No funds are lost. Withdrawals stay open, provider pools and own-list relayers keep working, Safes on Gnosis Chain can still propose for themselves, and anyone can still propose directly. |
| The same transaction is paid for repeatedly | Fixed empty `oracleData`, so one request per epoch. No new payment while the last request is pending or attested. |
| Oracle pulls more than expected | The fee is read from the oracle itself, approved exactly, and reset to 0 after the call, plus a balance-delta assertion. No standing allowance exists. |
| Governance raises the fee | Funders get about 3 days' notice through `pendingFee()`. An optional per-account `maxFee` stops spending above a cap. |
| Mis-derived `requestId` strands a refund | Post-call assertion that `getRequest(requestId).terms.sponsor == address(this)`. |
| Refund credited twice | `settle` deletes the record before crediting, and only credits final states. |
| One funder spends or changes another funder's account | Every account function checks `msg.sender == funder`. Only `deposit` is open to anyone, and it can only add money. |
| Fee token with transfer hooks lets the sponsor block its own refunds | Already a documented constraint on `SentinelOracle.FEE_TOKEN`. The sponsor never reverts on receipt, so it cannot freeze a request. |
| Reentrancy | The only external calls are to the immutable `Consensus`, `SentinelOracle`, and fee token. Use checks, effects, interactions, plus a reentrancy guard on every function that moves tokens. |

---

## Phases

Each phase is one PR. Solidity code targets 100% test coverage, per the repository guidelines, and follows the library-with-struct-`T` pattern (`FROSTParticipantMap`). Tests run against the real `Consensus` (with `MockCoordinator`) and the real `SentinelOracle`. The proof-of-concept test is the starting point.

1. **Accounts and the council's relayer list.** `RelayerMap`, `initialRelayers`, council-only `addRelayer`/`removeRelayer` with the activation delay, both account kinds and all three relayer modes, `open`, `deposit`, `withdraw`, `setSafes`, `setRelayers`, `setLimits`, `propose`, duplicate checks, exact approval, the post-call sponsor assertion, `settle`, `sweep`, and events. Tests follow the scenarios in the visual explainer, including every opening check and a Safe account that names Rhinestone: every row of the refund table, every row of the access table, a provider pool shared across many Safes, a Safe proposing for itself, the daily cap, a duplicate and a legitimate retry, a fee rise and a fall becoming due mid-flight, and `maxFee`.
2. **Deployment and relayer tooling.** A Forge deploy script in `contracts/script/` taking the council, the delay, and the initial relayers, the Gnosis Chain address in `docs/configuration.md`, and a sponsored path in `examples/attest-safe-tx.ts` that finds a paying account, sends `propose`, and batches `settle`.
3. **Explorer and docs.** Show which account paid for each proposal and which relayer sent it, using the `Sponsored` event, and add a `docs/fee-sponsorship.md` page for Safe owners, providers, relayers, and the council.
4. **Certora rules and audit**, then remove this epic. Rules to prove:
   - only a caller allowed by the access table can cause a debit;
   - no account is debited beyond its balance, or by more than the oracle's fee;
   - a refunded fee is credited at most once, and only to the account that paid it;
   - a provider pool is only ever spent by a relayer its funder named that is active on the council's list;
   - only an account's funder can withdraw from it or change it;
   - the council can never move funds;
   - `sweep` never takes owed funds.

---

## Points to confirm

1. **Should a council removal also stop Safe accounts that named the relayer?** Today it stops every pool at once, but a Safe account that named the relayer keeps accepting it until its funder removes it. Recommendation: give the council a block that refuses an address everywhere. That power can only refuse spending, never move funds.
2. **Who chooses the account when two could pay?** If a Pro user also named Rhinestone on their own Safe account, Rhinestone names the account in each request, and the `Sponsored` event records which one paid. Recommendation: leave the choice to Rhinestone and Safe Labs, and audit it from the events.
