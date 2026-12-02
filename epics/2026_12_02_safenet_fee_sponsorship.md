# Plan: Safenet fee sponsorship (PAYG and subscriptions)

Component: a new periphery contract under `contracts/src/periphery/` (`SafenetFeeSponsor.sol` plus its libraries), relayer tooling in `examples/`, and explorer support. **No change to `Consensus`, `SentinelOracle`, `FROSTCoordinator`, `SafenetGuard`, the validator, or the sentinel.**

Visual explainer: [Safenet Fee Sponsorship](https://claude.ai/artifact/FaWnKnMcpmBYPB3MrvXNxE).

---

## Overview

Every Safe transaction proposed to Safenet costs the proposer the `SentinelOracle` request fee: `0.40` USDC.e on Gnosis Chain today, governed and delay-gated (`scheduleFee`/`applyFee`). The fee is paid by whoever sends `Consensus.proposeTransaction`:

```solidity
// Consensus.proposeTransaction
IOracle(oracle).postRequest(message, msg.sender, oracleData);

// SentinelOracle.postRequest
FEE_TOKEN.safeTransferFrom(sponsor, address(this), currentFee);
```

So today a proposer must hold USDC.e on Gnosis Chain, approve the oracle, and pay xDAI gas for every transaction of every Safe on every chain. This epic moves that cost into a prepaid **credit account** that someone funds in USDC.e for one or more Safe addresses. Two ways of funding it use the same account:

- **Subscription:** a provider prepays a number of checks for its customers' Safes. For example, Safe Labs sells Safe Pro in Safe{Wallet}, and each plan includes _n_ Safenet checks. Safe Labs deposits exactly _n_ × 0.40 USDC.e (100 USDC.e for 250 checks) and takes no cut in this contract. How long a subscription lasts, and what happens when it ends, is up to the provider and outside this project.
- **Pay as you go (PAYG):** a Safe's owners deposit USDC.e for their own Safe, with no check limit. Each check is debited the actual fee.

**Who may propose.** A sponsored proposal can be sent by the Safe itself, or by a relayer the account accepts. By default an account accepts the relayers approved by the Safenet Proposer Council, which owns the contract. A funder can opt in to its own relayer list instead. In the Safe Pro example, Safe Labs sets its accounts to accept only Rhinestone, which relays Safe Pro transactions and starts their checks. Safe Labs pays Rhinestone for relaying outside this contract, and Rhinestone pays its own Gnosis Chain gas.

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
| Who funds checks? | Anyone. Safe Labs, other wallets, and Safe owners all open the same kind of credit account. |
| How are checks paid? | USDC.e on Gnosis Chain, the oracle's fee token. |
| What does a subscription hold? | A number of checks and exactly the USDC.e to pay for them at today's fee. No margin, no plans, no expiry. |
| What does PAYG hold? | A USDC.e balance with no check limit. |
| What is the quota unit? | The Safe address. An account lists the Safe addresses it pays for. |
| Who may send a sponsored proposal? | The Safe itself, plus by default any relayer approved by the Safenet Proposer Council. A funder can opt in to its own relayers, with or without the council's. |
| Contract owner? | The Safenet Proposer Council, set once at deployment. Its only power is managing the default relayer list. |
| Chain scope | An account covers its Safe addresses on every chain. |
| Owner-signature gate | Dropped. Relayers are trusted, funders can limit themselves to relayers they trust, and the gate could not verify passkey or other contract owners. |
| Relayer payment and gas | Out of scope. |

---

## Architecture Decision

### A periphery sponsor contract, not a new oracle and not a core change

Three alternatives were considered and rejected:

| Option | Why not |
| --- | --- |
| **Relayer EOA as sponsor, billing off-chain** | Works today with no code. But it is custodial: users trust the relayer's books, refunds land on the relayer, and nothing on-chain says who paid for what. |
| **A wrapping "paying oracle"** that forwards to `SentinelOracle` | Changes the `oracle` field of the attested message, so every validator's `oracles` allowlist, every sentinel's `oracle` config, and every guard trailer would have to follow it. |
| **`Consensus.proposeTransactionFor(sponsor, ...)`** | Lets anyone spend a third party's standing approval to the oracle. It needs its own authorisation scheme inside audited core code, which a periphery contract can provide without touching it. |

### The credit account

A subscription and PAYG are one data structure. The only difference is whether the account limits the number of checks.

```solidity
struct Account {
    address funder;       // opened the account; the only one who can change it or withdraw
    uint128 balance;      // USDC.e that pays for checks
    uint32 checks;        // checks left; ignored when `limited` is false
    bool limited;         // true for a subscription, false for PAYG
    uint96 maxFee;        // never pay more than this per check
    uint32 maxPerDay;     // 0 = unlimited
    uint32 usedToday;
    uint32 day;
    RelayerPolicy relayers;
}
mapping(uint256 accountId => Account) accounts;
mapping(address safe => mapping(uint256 accountId => bool)) covers;   // which Safes an account pays for

struct RelayerPolicy {    // the zero value means "the council's relayers", the default
    bool custom;          // opted in to an own list
    bool includeCouncil;  // with `custom`: still accept the council's relayers too
    mapping(address relayer => bool) own;
}
```

**Funder functions.** Each only touches the caller's own accounts. The council has no access to any of them.

- `open(safes, checks, limited, maxFee, maxPerDay)` creates an account owned by `msg.sender`. For a subscription, `open` pulls `checks × ORACLE.fee()` USDC.e, so 250 checks cost exactly 100 USDC.e at today's fee. For PAYG, the funder deposits separately.
- `addChecks(accountId, checks)` buys more checks the same way. `deposit(accountId, amount)` adds USDC.e, for PAYG or to top up a subscription after a fee rise. Anyone may deposit into any account.
- `setSafes(accountId, safes, covered)` adds or removes Safe addresses.
- `setLimits(accountId, maxFee, maxPerDay)` and `setRelayers(accountId, custom, includeCouncil, relayers, allowed)` set the account's policy.
- `withdraw(accountId, amount, to)` returns unspent USDC.e to the funder at any time. This is the only hook the contract offers for ending a subscription. When and why a provider uses it stays outside this project. Withdrawing a subscription's balance below what its checks need leaves those checks unpaid until it is topped up.

An account covers its Safe addresses on every chain. Safe proxy addresses come from `CREATE2` over the factory, the singleton, and the setup call, so the same address on two chains normally means the same Safe set up by the same owners.

### When the fee changes

A subscription is sold as a number of checks, but each check is paid at the fee of the moment. Governance changes the fee with a delay of about 3 days, and `ORACLE.pendingFee()` exposes the new value. A check is paid only while both a check and enough balance are left, so the account stops at whichever runs out first. If the fee rises to 0.50, 100 USDC.e covers 200 checks, and the funder tops up to honour the other 50. If the fee falls, the leftover balance stays with the account and can be withdrawn or used for more checks. `maxFee` caps what any single check can cost.

### Who may propose

`propose` accepts the Safe itself (`msg.sender == transaction.safe`) in every case. A Safe that exists at that address on Gnosis Chain can therefore always sponsor its own proposals without a relayer.

Every other caller is checked against the paying account's relayer policy:

| Policy | Accepted relayers |
| --- | --- |
| Default (nothing set) | Any active council relayer |
| Own list, council included | The funder's own relayers plus any active council relayer |
| Own list only | The funder's own relayers only |

A funder's own relayers take effect immediately and need no council approval, because only that funder's account is exposed to them. Safe Labs would put Rhinestone on its own list for its Safe Pro accounts.

Restricting callers answers the main risk of open proposing. Nothing on Gnosis Chain can check that a Safe's owners on another chain wanted a given transaction. If anyone could propose, anyone could invent junk transactions for a funded Safe for a fraction of a cent of gas each, and each would cost the account the full fee. Sentinels are paid from that fee, so a sentinel operator would profit from it. Relayers are expected to propose only transactions that owners have actually signed.

**The council's relayer list** is a `RelayerMap` library that mirrors the existing `SentinelMap`:

- `addRelayer(relayer)` is council-only. The relayer becomes active `RELAYER_DELAY` blocks later. `RELAYER_DELAY` is immutable and set at deployment, matching `SentinelOracle.GOVERNANCE_DELAY` (about 3 days on Gnosis Chain). Zero is allowed for devnets.
- `removeRelayer(relayer)` is council-only and takes effect immediately.
- `isRelayer(relayer)` and `relayerActiveAt(relayer)` are public views, and every change emits an event.

The delay exists because an active council relayer can spend from every account on the default policy, within each account's caps. Funders who disagree with a new relayer have time to opt out to their own list, or to withdraw. Removal is immediate so that a compromised relayer can be cut off at once. Mirroring `SentinelMap` rather than reusing it avoids `Sentinel`-named events in the sponsor's ABI, and leaves the audited `SentinelOracle` code untouched.

### The propose path

```solidity
function propose(uint256 accountId, SafeTransaction.T calldata transaction)
    external returns (bytes32 requestId);
```

1. **Check coverage.** The account must cover `transaction.safe`. Relayers find accounts from the `Opened` and `SafesSet` events, or with a `canPay(accountId, transaction, relayer)` view.
2. **Check the caller** is `transaction.safe`, or is accepted by the account's relayer policy.
3. **Check limits.** For a limited account, `checks` must be positive. Roll the day counter, then check the daily cap.
4. **Check for duplicates.** Refuse to pay if this contract's last paid request for the same `safeTxHash` is still `PENDING` or `FROZEN`, or if its message was attested (`CONSENSUS.getAttestationSignatureId(message) != 0`). A legitimate retry after a timeout, a denial, or a signing failure is still paid.
5. **Pay.** Read `fee = ORACLE.fee()`. This already reports a governance change that is due but not yet applied, which is exactly what `postRequest` will pull. Require `fee <= maxFee` and `balance >= fee`, then debit `fee`, and one check for a limited account.
6. **Record.** Compute `requestId` with the existing `ConsensusMessages.transactionProposal(CONSENSUS.domainSeparator(), epoch, ORACLE, keccak256(""), transaction.hash())`, with `epoch` from `CONSENSUS.getActiveEpoch()`. Both are read in the same transaction, so a lazy rollover is reflected consistently. Store the account and fee against `requestId`.
7. **Propose.** `forceApprove(ORACLE, fee)`, call `CONSENSUS.proposeTransaction(ORACLE, "", transaction)`, then `forceApprove(ORACLE, 0)`. The contract never keeps a standing allowance.
8. **Assert.** The fee token balance dropped by exactly `fee`, and `ORACLE.getRequest(requestId).terms.sponsor == address(this)`. The second check guards the `requestId` derivation against any future divergence from `Consensus`.
9. **Emit** `Sponsored(requestId, accountId, safe, msg.sender, fee)` so indexers and the explorer can attribute the request and the relayer that sent it.

`ORACLE`, `CONSENSUS`, `PROPOSER_COUNCIL`, and `RELAYER_DELAY` are immutables. The oracle and consensus addresses must never be caller-supplied: the contract approves the oracle, so a caller-chosen oracle would be a drain vector.

The sponsor always passes empty `oracleData`. `SentinelOracle` ignores it, and the guard accepts any value, so nothing is lost. Fixing it means a given Safe transaction maps to exactly one request per epoch, so it cannot be paid twice in an epoch by varying `oracleData`. If anyone proposes the same message directly first, `SentinelOracle` reverts with `RequestAlreadyExists` and nothing is charged.

### Settling refunds

Refunds are pushed by the oracle with no callback, so the contract cannot react to them. Instead, `settle(bytes32[] requestIds)` is permissionless and idempotent. For each final request it reads `ORACLE.getRequest`. If the request was refunded by the rule above, it credits `fee` back to the account's balance, and one check for a limited account. It then deletes the record. A request that is still `PENDING` or `FROZEN` is skipped, not reverted, so relayers can batch settlement with their next proposals without pre-filtering. Accounting uses the internal ledger only, never `balanceOf(this)`.

### Safenet Proposer Council

The contract's owner is the Safenet Proposer Council: a multisig fixed at deployment as the immutable `PROPOSER_COUNCIL`, following the immutable `GOVERNANCE` and `ARBITRATOR` pattern of `SentinelOracle`. It may be made up of the same people as an existing Safenet body or of different entities. Rotating its members happens inside the multisig.

The council's power is deliberately limited to the default relayer list. It cannot move, freeze, or redirect any account's funds, and it cannot change any account's Safes, checks, limits, or own relayer list. Its worst-case abuse is approving a malicious relayer. The activation delay, the per-account daily caps, and each funder's ability to opt out to its own list all bound that. Its other failure is removing every relayer. That stops sponsored proposals for accounts on the default policy but loses no funds: withdrawals stay open, own-list relayers keep working, and direct proposing still works.

The contract has no pause and no upgrade path. Bugs, or a redeployed `Consensus` or `SentinelOracle`, are handled by deploying a new sponsor, and funders withdraw and move. Stray tokens sent to the contract by mistake are swept by a permissionless `sweep()` to `ORACLE.protocolFundsReceiver()`, the Safenet DAO's receiver. It sends only `balanceOf(this)` minus every account balance and every in-flight fee. That can never exceed the truly unattributed amount, because every refund that arrived before settlement is still counted as in flight.

### Non-goals

- Subscription plans, pricing, margins, and expiry. Providers handle them in their own systems.
- Paying relayers, and Gnosis Chain or execution-chain gas.
- Any change to the incentive split between sentinels, validators, and the DAO.
- An owner-signature gate. It could be added later as an extra opt-in policy if a funder needs protection from its own relayers.

---

## Security considerations

| Risk | Mitigation |
| --- | --- |
| A stranger drains an account with junk transactions | Only the Safe itself or a relayer accepted by the account can send a sponsored proposal. |
| A council relayer goes rogue or is compromised | The council removes it immediately. Daily caps limit the damage until then, and accounts on an own list only are unaffected. |
| A funder's own relayer goes rogue | Only that funder's accounts are exposed. The funder removes it immediately, and daily caps limit the damage until then. |
| The council approves a malicious relayer | It only becomes active after `RELAYER_DELAY`, so funders can opt out or withdraw first. The council cannot touch funds. |
| The council removes every relayer | No funds are lost. Withdrawals stay open, own-list relayers keep working, Safes on Gnosis Chain can still propose for themselves, and anyone can still propose directly. |
| The same transaction is paid for repeatedly | Fixed empty `oracleData`, so one request per epoch. No new payment while the last request is pending or attested. |
| Oracle pulls more than expected | Exact `forceApprove` of `fee`, reset to 0 after the call, plus a balance-delta assertion. No standing allowance exists. |
| Governance raises the fee | Per-account `maxFee`, and checks stop when the balance runs short. Funders get about 3 days' notice through `pendingFee()`. |
| Mis-derived `requestId` strands a refund | Post-call assertion that `getRequest(requestId).terms.sponsor == address(this)`. |
| Refund credited twice | `settle` deletes the record before crediting, and only credits final states. |
| One funder spends or changes another funder's account | Every account function checks `msg.sender == funder`. Only `deposit` is open to anyone, and it can only add money. |
| Fee token with transfer hooks lets the sponsor block its own refunds | Already a documented constraint on `SentinelOracle.FEE_TOKEN`. The sponsor never reverts on receipt, so it cannot freeze a request. |
| Reentrancy | The only external calls are to the immutable `Consensus`, `SentinelOracle`, and fee token. Use checks, effects, interactions, plus a reentrancy guard on every function that moves tokens. |

---

## Phases

Each phase is one PR. Solidity code targets 100% test coverage, per the repository guidelines, and follows the library-with-struct-`T` pattern (`FROSTParticipantMap`). Tests run against the real `Consensus` (with `MockCoordinator`) and the real `SentinelOracle`. The proof-of-concept test is the starting point.

1. **Credit accounts and the council's relayer list.** `RelayerMap`, council-only `addRelayer`/`removeRelayer` with the activation delay, `open`, `addChecks`, `deposit`, `withdraw`, `setSafes`, `setLimits`, `propose` on the default relayer policy, duplicate checks, exact approval, the post-call sponsor assertion, `settle`, `sweep`, and events. Tests cover every row of the refund table for both limited and unlimited accounts, a stranger being rejected, a relayer before and after activation and after removal, the Safe proposing for itself, several Safes sharing one account's checks, the daily cap, a duplicate and a legitimate retry, a fee rise leaving checks short until a top-up, and `maxFee`.
2. **Own relayer lists.** `RelayerPolicy`, `setRelayers`, and the three policy modes, with tests for each.
3. **Deployment and relayer tooling.** A Forge deploy script in `contracts/script/` taking the council and the delay, the Gnosis Chain address in `docs/configuration.md`, and a sponsored path in `examples/attest-safe-tx.ts` that finds a paying account, sends `propose`, and batches `settle`.
4. **Explorer and docs.** Show which account paid for each proposal and which relayer sent it, using the `Sponsored` event, and add a `docs/fee-sponsorship.md` page for Safe owners, providers, relayers, and the council.
5. **Certora rules and audit**, then remove this epic. Rules to prove:
   - only the Safe or an accepted relayer can cause a debit;
   - no account is debited beyond its balance or its checks;
   - a refunded fee is credited at most once;
   - only an account's funder can withdraw from it or change it;
   - the council can never move funds;
   - `sweep` never takes owed funds.

---

## Points to confirm

1. **One account, several Safes.** A Safe Pro account covers all of a subscriber's Safes, and they share its checks. The alternative is a separate count for each Safe.
2. **Funders can withdraw what is unspent.** That is all the contract offers for ending a subscription.
3. **A fee change stops whichever runs out first**, checks or balance. The funder tops up after a fee rise.
4. **Rhinestone sits on Safe Labs' own relayer list**, so it needs no council approval to serve Safe Pro. The council's list is for relayers that serve everyone.
