# Plan: Safenet fee sponsorship (PAYG and subscriptions)

Component: a new periphery contract under `contracts/src/periphery/` (`SafenetFeeSponsor.sol` plus its libraries), relayer tooling in `examples/`, and explorer support. **No change to `Consensus`, `SentinelOracle`, `FROSTCoordinator`, `SafenetGuard`, the validator, or the sentinel.**

---

## Overview

Every Safe transaction proposed to Safenet costs the proposer the `SentinelOracle` request fee: `0.40` USDC.e on Gnosis Chain today, governed and delay-gated (`scheduleFee`/`applyFee`). The fee is paid by whoever sends `Consensus.proposeTransaction`:

```solidity
// Consensus.proposeTransaction
IOracle(oracle).postRequest(message, msg.sender, oracleData);

// SentinelOracle.postRequest
FEE_TOKEN.safeTransferFrom(sponsor, address(this), currentFee);
```

So today a proposer must hold USDC.e on Gnosis Chain, approve the oracle, and pay xDAI gas for every transaction of every Safe on every chain. This epic removes that friction with two payment models, both paid in USDC.e on Gnosis Chain and both keyed by the Safe's address:

- **Pay as you go (PAYG):** anyone, usually the Safe's own owners, deposits USDC.e for a Safe address. Each proposal for that Safe is debited the actual fee.
- **Subscription:** a provider (Safe Labs, a third-party wallet, or anyone else) publishes plans. A subscriber buys a plan for a Safe address and gets a number of proposals until an expiry date. Part of every purchase stays locked in the contract to pay for those proposals, so a provider cannot spend money its subscribers are owed.

**Who may propose.** A sponsored proposal can be sent by the Safe itself, or by a relayer. By default, the accepted relayers are the ones approved by the Safenet Proposer Council, which owns the contract. A funder can opt in to its own relayer list instead. A proposal is paid as long as the transaction's `safe` has a PAYG deposit or a subscription that covers it. The relayer only pays Gnosis Chain gas, and reimbursing that gas is out of scope.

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
| Who sells subscriptions? | Anyone. Safe Labs, third parties, and users for their own Safes all use the same permissionless provider role. |
| How are subscriptions paid? | USDC.e on Gnosis Chain, the oracle's fee token. Every subscription is bought on-chain. There is no free tier and no direct grant. |
| What is the quota unit? | The Safe address. A Safe can hold a proposal count (subscription) and a deposited amount (PAYG). |
| Who may send a sponsored proposal? | The Safe itself, plus by default any relayer approved by the Safenet Proposer Council. A funder can opt in to its own relayers, with or without the council's. |
| Contract owner? | The Safenet Proposer Council, set once at deployment. Its only power is managing the default relayer list. |
| Chain scope of an entitlement | A Safe address on every chain. A per-entitlement chain allowlist is added only if a funder needs it. |
| Owner-signature gate | Dropped. Relayers are trusted, funders can limit themselves to relayers they trust, and the gate could not verify passkey or other contract owners. |
| Relayer gas reimbursement? | Out of scope. |

---

## Architecture Decision

### A periphery sponsor contract, not a new oracle and not a core change

Three alternatives were considered and rejected:

| Option | Why not |
| --- | --- |
| **Relayer EOA as sponsor, billing off-chain** | Works today with no code. But it is custodial: users trust the relayer's books, refunds land on the relayer, and nothing on-chain says who paid for what. |
| **A wrapping "paying oracle"** that forwards to `SentinelOracle` | Changes the `oracle` field of the attested message, so every validator's `oracles` allowlist, every sentinel's `oracle` config, and every guard trailer would have to follow it. |
| **`Consensus.proposeTransactionFor(sponsor, ...)`** | Lets anyone spend a third party's standing approval to the oracle. It needs its own authorisation scheme inside audited core code, which a periphery contract can provide without touching it. |

### Entitlements are keyed by Safe address

Two kinds of entitlement exist, each held per Safe address and per funder. Keeping funders apart means no funder can spend or withdraw another funder's money, and gifting a deposit or a subscription never interferes with someone else's.

```solidity
// PAYG: one pot per (safe, depositor). The depositor is whoever called `deposit`.
struct Deposit {
    uint128 balance;    // USDC.e reserved for this Safe
    uint96 maxFee;      // never pay more than this per proposal
    uint32 maxPerDay;   // 0 = unlimited
    uint32 usedToday;
    uint32 day;
}
mapping(address safe => mapping(address depositor => Deposit)) deposits;

// Subscriptions.
struct Provider {
    uint128 balance;          // the provider's own money: margins, released reserves, top-ups
    uint32 maxPerDayPerSafe;  // 0 = unlimited
}
struct Plan {                 // a provider's on-chain offer
    uint128 price;            // USDC.e paid by the subscriber
    uint96 reservePerProposal; // locked per proposal; proposals × reservePerProposal ≤ price
    uint32 proposals;
    uint32 duration;          // seconds
    bool active;
}
struct Grant {                // one per (safe, provider), created only by buying a plan
    uint128 reserve;          // locked USDC.e backing `remaining`
    uint32 remaining;
    uint64 expiresAt;
    uint32 usedToday;
    uint32 day;
}
mapping(address provider => Provider) providers;
mapping(address provider => mapping(uint256 planId => Plan)) plans;
mapping(address safe => mapping(address provider => Grant)) grants;

// Relayer choice. The zero value means "the council's relayers", which is the default.
struct RelayerPolicy {
    bool custom;              // opted in to an own list
    bool includeCouncil;      // with `custom`: still accept the council's relayers too
    mapping(address relayer => bool) own;
}
mapping(address safe => mapping(address depositor => RelayerPolicy)) depositRelayers;
mapping(address provider => RelayerPolicy) providerRelayers;
```

The entitlement is keyed by the `safe` address alone, not by `(chainId, safe)`, so it covers that address on every chain. Safe proxy addresses come from `CREATE2` over the factory, the singleton, and the setup call, so the same address on two chains normally means the same Safe set up by the same owners.

**Funding and management functions.** All are permissionless, and each only touches the caller's own deposit, provider account, or plans. The council has no access to any of them.

- `deposit(safe, amount)` and `withdraw(safe, amount, to)` let a depositor manage its own PAYG deposit. `setDepositPolicy(safe, maxFee, maxPerDay)` sets its limits. Withdrawals are always open.
- `setPlan(planId, price, reservePerProposal, proposals, duration, active)` publishes or changes a provider's plan. It requires `proposals × reservePerProposal ≤ price`. Changing a plan never affects subscriptions already bought.
- `withdrawProvider(amount, to)` lets a provider take its own balance, and `topUpProvider(provider, amount)` lets anyone add to it. Locked reserves are never part of that balance.
- `subscribe(provider, planId, safe)` is callable by anyone, usually a Safe owner. See [Subscriptions are backed by locked funds](#subscriptions-are-backed-by-locked-funds).
- `release(safe, provider)` is permissionless. After a grant expires, it moves the grant's leftover reserve to the provider's balance.

### Subscriptions are backed by locked funds

When a subscriber buys a plan, the contract splits the payment in two:

- **The locked reserve**, `proposals × reservePerProposal`, is added to the subscriber's grant. Only that Safe's proposals can spend it. The provider cannot withdraw it.
- **The provider's margin**, `price − reserve`, goes to the provider's balance at once, and the provider can withdraw it.

`subscribe` also requires `reservePerProposal ≥ ORACLE.fee()` at purchase time, so every proposal sold is fully funded at today's fee.

For example, with the fee at `0.40` USDC.e, a provider might offer 100 proposals for 60 USDC.e with a reserve of `0.50` per proposal:

| Step | Grant's locked reserve | Provider's balance |
| --- | --- | --- |
| Subscriber pays 60 | 50 (100 × 0.50) | +10 margin |
| One proposal is paid | −0.50, of which 0.40 goes to the oracle | +0.10 once settled |
| The oracle refunds a proposal | +0.50, and the proposal is given back | no change |
| The plan expires with 30 proposals unused | 0 after `release` | +15 |

Each proposal takes one unit, `reserve / remaining`, from the grant. A stacked renewal at a different reserve per proposal is therefore handled correctly. If the fee has risen above that unit, the difference is taken from the provider's balance. If the provider's balance cannot cover it, the proposal reverts. So a provider who sets the reserve too low bears the cost of a fee rise, up to the money it holds in the contract.

Unused proposals at expiry go to the provider, as with any subscription. Returning them to the subscriber instead would be a one-line change to `release`.

### Who may propose

`propose` accepts the Safe itself (`msg.sender == transaction.safe`) in every case. A Safe that exists at that address on Gnosis Chain can therefore always sponsor its own proposals without a relayer.

Every other caller is checked against the relayer policy of the entitlement that pays:

| Policy | Accepted relayers |
| --- | --- |
| Default (nothing set) | Any active council relayer |
| Own list, council included | The funder's own relayers plus any active council relayer |
| Own list only | The funder's own relayers only |

A depositor sets the policy for its own deposit with `setDepositRelayers(safe, custom, includeCouncil, relayers, allowed)`. A provider sets one policy for all its subscriptions with `setProviderRelayers(custom, includeCouncil, relayers, allowed)`, for example so that Safe Labs subscriptions are only proposed by Safe Labs' own relayer. A funder's own relayers take effect immediately and need no council approval, because only that funder's entitlement is exposed to them.

Restricting callers answers the main risk of open proposing. Nothing on Gnosis Chain can check that a Safe's owners on another chain wanted a given transaction. If anyone could propose, anyone could invent junk transactions for a funded Safe for a fraction of a cent of gas each, and each would cost the entitlement the full fee. Sentinels are paid from that fee, so a sentinel operator would profit from it. Relayers are expected to propose only transactions that owners have actually signed, for example ones collected by a Safe transaction service.

**The council's relayer list** is a `RelayerMap` library that mirrors the existing `SentinelMap`:

- `addRelayer(relayer)` is council-only. The relayer becomes active `RELAYER_DELAY` blocks later. `RELAYER_DELAY` is immutable and set at deployment, matching `SentinelOracle.GOVERNANCE_DELAY` (about 3 days on Gnosis Chain). Zero is allowed for devnets.
- `removeRelayer(relayer)` is council-only and takes effect immediately.
- `isRelayer(relayer)` and `relayerActiveAt(relayer)` are public views, and every change emits an event.

The delay exists because an active council relayer can spend from every entitlement on the default policy, within each one's caps. Funders who disagree with a new relayer have time to opt out to their own list, or to withdraw. Removal is immediate so that a compromised relayer can be cut off at once. Mirroring `SentinelMap` rather than reusing it avoids `Sentinel`-named events in the sponsor's ABI, and leaves the audited `SentinelOracle` code untouched.

### The propose path

```solidity
enum Source { DEPOSIT, GRANT }

function propose(
    Source source,
    address funder,                       // the depositor or the provider whose entitlement pays
    SafeTransaction.T calldata transaction
) external returns (bytes32 requestId);
```

1. **Pick the entitlement** at `(transaction.safe, funder)` for `source`. Relayers discover entitlements from the `Deposited` and `Subscribed` events, or with a `canPay(source, funder, transaction, relayer)` view.
2. **Check the caller** is `transaction.safe`, or is accepted by the entitlement's relayer policy.
3. **Check limits.** For a grant, it must not be expired and `remaining` must be positive. Roll the day counter, then check the daily cap.
4. **Check for duplicates.** Refuse to pay if this contract's last paid request for the same `safeTxHash` is still `PENDING` or `FROZEN`, or if its message was attested (`CONSENSUS.getAttestationSignatureId(message) != 0`). A legitimate retry after a timeout, a denial, or a signing failure is still paid.
5. **Pay.** Read `fee = ORACLE.fee()`. This already reports a governance change that is due but not yet applied, which is exactly what `postRequest` will pull. For a deposit, require `fee <= maxFee` and debit `fee` from its balance. For a grant, take one unit from its reserve and one from `remaining`, plus any shortfall from the provider's balance, as described above.
6. **Record.** Compute `requestId` with the existing `ConsensusMessages.transactionProposal(CONSENSUS.domainSeparator(), epoch, ORACLE, keccak256(""), transaction.hash())`, with `epoch` from `CONSENSUS.getActiveEpoch()`. Both are read in the same transaction, so a lazy rollover is reflected consistently. Store the source, funder, Safe, fee, and the amount held for it against `requestId`.
7. **Propose.** `forceApprove(ORACLE, fee)`, call `CONSENSUS.proposeTransaction(ORACLE, "", transaction)`, then `forceApprove(ORACLE, 0)`. The contract never keeps a standing allowance.
8. **Assert.** The fee token balance dropped by exactly `fee`, and `ORACLE.getRequest(requestId).terms.sponsor == address(this)`. The second check guards the `requestId` derivation against any future divergence from `Consensus`.
9. **Emit** `Sponsored(requestId, safe, source, funder, msg.sender, fee)` so indexers and the explorer can attribute the request and the relayer that sent it.

`ORACLE`, `CONSENSUS`, `PROPOSER_COUNCIL`, and `RELAYER_DELAY` are immutables. The oracle and consensus addresses must never be caller-supplied: the contract approves the oracle, so a caller-chosen oracle would be a drain vector.

The sponsor always passes empty `oracleData`. `SentinelOracle` ignores it, and the guard accepts any value, so nothing is lost. Fixing it means a given Safe transaction maps to exactly one request per epoch, so it cannot be paid twice in an epoch by varying `oracleData`. If anyone proposes the same message directly first, `SentinelOracle` reverts with `RequestAlreadyExists` and nothing is charged.

### Settling refunds

Refunds are pushed by the oracle with no callback, so the contract cannot react to them. Instead, `settle(bytes32[] requestIds)` is permissionless and idempotent. For each final request it reads `ORACLE.getRequest`, then:

| Source | Fee refunded by the oracle | Fee consumed |
| --- | --- | --- |
| Deposit | `fee` goes back to the deposit's balance | Nothing more to do |
| Grant, not expired | The unit goes back to the reserve and `remaining` grows by one. Any shortfall the provider covered goes back to the provider. | The unused part of the held amount goes to the provider |
| Grant, expired | Everything held goes to the provider | The unused part of the held amount goes to the provider |

It then deletes the record. A request that is still `PENDING` or `FROZEN` is skipped, not reverted, so callers can batch without pre-filtering. Accounting uses the internal ledger only, never `balanceOf(this)`.

### Fee changes

Governance changes the fee with a delay of about 3 days, and `ORACLE.pendingFee()` exposes the new value. Each deposit sets its own `maxFee`. If the fee rises above it, proposals from that deposit revert until the depositor raises the cap. For subscriptions, a fee rise above a plan's reserve per proposal is the provider's cost, paid from its balance. Providers can raise the reserve on new plans with `setPlan`.

### Safenet Proposer Council

The contract's owner is the Safenet Proposer Council: a multisig fixed at deployment as the immutable `PROPOSER_COUNCIL`, following the immutable `GOVERNANCE` and `ARBITRATOR` pattern of `SentinelOracle`. It may be made up of the same people as an existing Safenet body or of different entities. Rotating its members happens inside the multisig.

The council's power is deliberately limited to the default relayer list. It cannot move, freeze, or redirect anyone's deposit, reserve, or balance, and it cannot change fees, caps, plans, or anyone's own relayer list. Its worst-case abuse is approving a malicious relayer. The activation delay, the per-entitlement daily caps, and each funder's ability to opt out to its own list all bound that. Its other failure is removing every relayer. That stops sponsored proposals for funders on the default policy but loses no funds: withdrawals stay open, own-list relayers keep working, and direct proposing still works.

The contract has no pause and no upgrade path. Bugs, or a redeployed `Consensus` or `SentinelOracle`, are handled by deploying a new sponsor. Depositors and providers withdraw and move. Locked subscription reserves stay usable in the old contract until they expire. Stray tokens sent to the contract by mistake are swept by a permissionless `sweep()` to `ORACLE.protocolFundsReceiver()`, the Safenet DAO's receiver. It sends only `balanceOf(this)` minus every deposit, provider balance, grant reserve, and amount held for an in-flight request. That can never exceed the truly unattributed amount, because every refund that arrived before settlement is still counted as held.

### Non-goals

- Reimbursing relayers for Gnosis Chain gas.
- Paying gas for executing the Safe transaction on its own chain.
- Any change to the incentive split between sentinels, validators, and the DAO.
- An owner-signature gate. It was considered and dropped, as recorded under [Decisions](#decisions). It could be added later as an extra opt-in policy if a funder needs protection from its own relayers.

---

## Security considerations

| Risk | Mitigation |
| --- | --- |
| A stranger drains an entitlement with junk transactions | Only the Safe itself or a relayer accepted by the entitlement's policy can send a sponsored proposal. |
| A council relayer goes rogue or is compromised | The council removes it immediately. Daily caps limit the damage until then, and funders who opted in to their own list only are unaffected. |
| A funder's own relayer goes rogue | Only that funder's entitlement is exposed. The funder removes it immediately, and daily caps limit the damage until then. |
| The council approves a malicious relayer | It only becomes active after `RELAYER_DELAY`, so funders can opt out or withdraw first. The council cannot touch funds directly. |
| The council removes every relayer | No funds are lost. Withdrawals stay open, own-list relayers keep working, Safes on Gnosis Chain can still propose for themselves, and anyone can still propose directly. |
| A provider spends money owed to subscribers | A purchase locks `proposals × reservePerProposal` in the grant. The provider can only withdraw its margin, released reserves, and its own top-ups. |
| The same transaction is paid for repeatedly | Fixed empty `oracleData`, so one request per epoch. No new payment while the last request is pending or attested. |
| Oracle pulls more than expected | Exact `forceApprove` of `fee`, reset to 0 after the call, plus a balance-delta assertion. No standing allowance exists. |
| Governance raises the fee | Per-deposit `maxFee`, and for subscriptions the provider covers the difference. Both get about 3 days' notice through `pendingFee()`. |
| Mis-derived `requestId` strands a refund | Post-call assertion that `getRequest(requestId).terms.sponsor == address(this)`. |
| Refund credited twice | `settle` deletes the record before crediting, and only credits final states. |
| A gift or a third-party subscription changes who may spend an entitlement | Caps, `maxFee`, and relayer policy belong to each entitlement's funder only. |
| Fee token with transfer hooks lets the sponsor block its own refunds | Already a documented constraint on `SentinelOracle.FEE_TOKEN`. The sponsor never reverts on receipt, so it cannot freeze a request. |
| Reentrancy | The only external calls are to the immutable `Consensus`, `SentinelOracle`, and fee token. Use checks, effects, interactions, plus a reentrancy guard on every function that moves tokens. |

---

## Phases

Each phase is one PR. Solidity code targets 100% test coverage, per the repository guidelines, and follows the library-with-struct-`T` pattern (`FROSTParticipantMap`). Tests run against the real `Consensus` (with `MockCoordinator`) and the real `SentinelOracle`. The proof-of-concept test is the starting point.

1. **PAYG core and the council's relayer list.** `RelayerMap`, council-only `addRelayer`/`removeRelayer` with the activation delay, deposits, withdrawals, deposit policy (`maxFee`, `maxPerDay`), `propose` with the `DEPOSIT` source on the default relayer policy, duplicate checks, exact approval, the post-call sponsor assertion, `settle`, `sweep`, and events. Tests cover every row of the refund table, a stranger being rejected, a relayer before and after activation and after removal, the Safe proposing for itself, the daily cap, a duplicate and a legitimate retry, a fee change becoming due mid-flight, and `maxFee`.
2. **Own relayer lists.** `RelayerPolicy`, `setDepositRelayers`, and the three policy modes, with tests for each.
3. **Subscriptions.** Providers, plans, `subscribe` with the locked reserve, stacked renewals, the `GRANT` source, provider top-ups for a fee rise, `setProviderRelayers`, expiry, `release`, and the grant rows of the settlement table.
4. **Deployment and relayer tooling.** A Forge deploy script in `contracts/script/` taking the council and the delay, the Gnosis Chain address in `docs/configuration.md`, and a sponsored path in `examples/attest-safe-tx.ts` that finds a paying entitlement, sends `propose`, and batches `settle`.
5. **Explorer and docs.** Show which funder paid for each proposal and which relayer sent it, using the `Sponsored` event, and add a `docs/fee-sponsorship.md` page for Safe owners, providers, relayers, and the council.
6. **Certora rules and audit**, then remove this epic. Rules to prove:
   - only the Safe or an accepted relayer can cause a debit;
   - no entitlement is debited beyond its balance or count;
   - a refunded fee is credited at most once;
   - one funder can never move another funder's money;
   - a provider can never withdraw a locked reserve;
   - the council can never move funds;
   - `sweep` never takes owed funds.

---

## Assumptions to confirm

1. **Unused subscription proposals go to the provider at expiry**, as with a typical subscription. Returning them to the subscriber instead is a one-line change.
2. **Subscribers do not set their own relayers.** A subscription follows its provider's relayer policy. A subscriber who wants only their own relayer can use a PAYG deposit instead, or pick a provider whose policy suits them.
