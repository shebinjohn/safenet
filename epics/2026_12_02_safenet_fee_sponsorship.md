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

So today a proposer must hold USDC.e on Gnosis Chain, approve the oracle, and pay xDAI gas for every transaction of every Safe on every chain. This epic removes that friction with two payment models, both funded in USDC.e on Gnosis Chain and both keyed by the Safe's address:

- **Pay as you go (PAYG):** anyone, usually the Safe's own owners, deposits USDC.e for a Safe address. Each proposal for that Safe is debited the actual fee.
- **Subscription:** a provider (Safe Labs, a third-party wallet, or anyone else) grants a Safe address a number of proposals until an expiry date, and pays the network fee from its own pool. Grants are bought on-chain in USDC.e from a provider's plan, or given directly by the provider.

**Anyone may propose.** A proposal is paid as long as the transaction's `safe` has a PAYG deposit or a subscription grant that can cover it. The proposer only pays Gnosis Chain gas, and reimbursing that gas is out of scope.

### The core protocol already supports this

`IOracle.postRequest` already separates the trusted caller (`Consensus`) from the `sponsor`, the address that funds a request and is refunded on resolution. `Consensus` sets `sponsor = msg.sender` of `proposeTransaction`, and `proposeTransaction` is permissionless. **A contract that calls `proposeTransaction` therefore becomes the sponsor, pays the fee from its own balance, and receives every refund the oracle owes.** Nothing downstream depends on who the sponsor is:

- Validators and sentinels discover proposals from `Consensus.TransactionProposed` events, not from top-level transaction calldata, so a proposal sent through a contract is indistinguishable from a direct one.
- Validators only honour oracles listed in their config (`oracles = [SentinelOracle]`). The sponsor contract still names the existing `SentinelOracle`, so no validator config changes.
- The attested message is `TransactionProposal(epoch, oracle, oracleData, safeTxHash)`. The sponsor is not part of it, so `SafenetGuard` and the attestation trailer are untouched.

This was verified with a Foundry test against the unmodified `Consensus` and `SentinelOracle`, using a throwaway minimal sponsor that was not committed. It confirmed four things. The request's recorded sponsor is the contract. A caller holding no fee token can propose. A duplicate proposal reverts without charging anyone. The refunds below land on the contract and can be credited back.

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
| How are subscriptions paid? | USDC.e on Gnosis Chain, the oracle's fee token. |
| What is the quota unit? | The Safe address. A Safe can hold a proposal count (subscription) and a deposited amount (PAYG). |
| Who may propose? | Anyone, as long as the Safe has an entitlement that covers the proposal. |
| Relayer gas reimbursement? | Out of scope. |
| Contract owner? | None. See [No contract owner](#no-contract-owner). |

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

Two kinds of entitlement exist, each held per Safe address and per funder. Keeping funders apart means no funder can spend or withdraw another funder's money, and gifting a deposit or a grant never interferes with someone else's.

```solidity
// PAYG: one pot per (safe, depositor). The depositor is whoever called `deposit`.
struct Deposit {
    uint128 balance;    // USDC.e reserved for this Safe
    uint96 maxFee;      // never pay more than this per proposal
    uint32 maxPerDay;   // 0 = unlimited
    uint32 usedToday;
    uint32 day;
    bool gated;         // require a listed signer's signature, see "Optional signer gate"
}
mapping(address safe => mapping(address depositor => Deposit)) deposits;

// Subscriptions: a provider funds one pool that pays for all its grants.
struct Provider {
    uint128 pool;       // USDC.e that pays fees for this provider's grants
    uint96 maxFee;
    uint32 maxPerDayPerSafe;
    bool gated;
}
struct Plan {           // a provider's on-chain offer
    uint128 price;      // USDC.e, paid into the provider's pool
    uint32 proposals;
    uint32 duration;    // seconds
    bool active;
}
struct Grant {          // one per (safe, provider)
    uint32 remaining;
    uint64 expiresAt;
    uint32 usedToday;
    uint32 day;
}
mapping(address provider => Provider) providers;
mapping(address provider => mapping(uint256 planId => Plan)) plans;
mapping(address safe => mapping(address provider => Grant)) grants;
```

The entitlement is keyed by the `safe` address alone, not by `(chainId, safe)`, so it covers that address on every chain. Safe proxy addresses come from `CREATE2` over the factory, the singleton, and the setup call, so the same address on two chains normally means the same Safe set up by the same owners. A funder who wants one chain only is an [open question](#open-questions).

**Funding and management functions.** All are permissionless, and each only touches the caller's own pot, pool, or plans:

- `deposit(safe, amount)` and `withdraw(safe, amount, to)` let a depositor manage its own PAYG pot. `setDepositPolicy(safe, maxFee, maxPerDay, gated)` sets its limits. Withdrawals are always open.
- `fundPool(provider, amount)` is callable by anyone. `withdrawPool(amount, to)`, `setProviderPolicy(...)`, and `setPlan(planId, price, proposals, duration, active)` are callable by the provider only.
- `subscribe(provider, planId, safe)` is callable by anyone, usually a Safe owner. It pulls `price` into the provider's pool and grants `proposals` until `max(expiresAt, now) + duration`. An expired grant's leftover count is dropped first.
- `grant(safe, proposals, expiresAt)` lets a provider add proposals directly, for off-chain sales or a free tier such as Safe Labs giving every Safe a few sponsored proposals. It only adds. A provider cannot reduce a grant, so a purchased subscription cannot be revoked.

### The propose path

```solidity
enum Source { DEPOSIT, GRANT }

function propose(
    Source source,
    address funder,                       // the depositor or the provider whose entitlement pays
    SafeTransaction.T calldata transaction,
    bytes calldata signature              // empty unless the entitlement is gated
) external returns (bytes32 requestId);
```

1. **Pick the entitlement** at `(transaction.safe, funder)` for `source`. Anyone may call, and any caller may choose any funder that covers the Safe: every funder at that key has already agreed to pay for this Safe. Relayers discover entitlements from the `Deposited`, `Subscribed`, and `Granted` events, or with a `canPay(source, funder, transaction)` view.
2. **Check limits.** For a grant, it must not be expired and `remaining` must be positive. Roll the day counter, then check the daily cap. If the entitlement or provider is gated, check the signature.
3. **Check for duplicates.** Refuse to pay if this contract's last paid request for the same `safeTxHash` is still `PENDING` or `FROZEN`, or if its message was attested (`CONSENSUS.getAttestationSignatureId(message) != 0`). A legitimate retry after a timeout, a denial, or a signing failure is still paid.
4. **Pay.** Read `fee = ORACLE.fee()`. This already reports a governance change that is due but not yet applied, which is exactly what `postRequest` will pull. Require `fee <= maxFee`, then debit the deposit `balance`, or the provider `pool` and one `remaining`.
5. **Record.** Compute `requestId` with the existing `ConsensusMessages.transactionProposal(CONSENSUS.domainSeparator(), epoch, ORACLE, keccak256(""), transaction.hash())`, with `epoch` from `CONSENSUS.getActiveEpoch()`. Both are read in the same transaction, so a lazy rollover is reflected consistently. Store the source, funder, Safe, and fee against `requestId`.
6. **Propose.** `forceApprove(ORACLE, fee)`, call `CONSENSUS.proposeTransaction(ORACLE, "", transaction)`, then `forceApprove(ORACLE, 0)`. The contract never keeps a standing allowance.
7. **Assert.** The fee token balance dropped by exactly `fee`, and `ORACLE.getRequest(requestId).terms.sponsor == address(this)`. The second check guards the `requestId` derivation against any future divergence from `Consensus`.
8. **Emit** `Sponsored(requestId, safe, source, funder, fee)` so indexers and the explorer can attribute the request.

`ORACLE` and `CONSENSUS` are immutables. They must never be caller-supplied: the contract approves the oracle, so a caller-chosen oracle would be a drain vector.

The sponsor always passes empty `oracleData`. `SentinelOracle` ignores it, and the guard accepts any value, so nothing is lost. Fixing it means a given Safe transaction maps to exactly one request per epoch, so it cannot be paid twice in an epoch by varying `oracleData`. If anyone proposes the same message directly first, `SentinelOracle` reverts with `RequestAlreadyExists` and nothing is charged.

### Settling refunds

Refunds are pushed by the oracle with no callback, so the contract cannot react to them. Instead:

- `settle(bytes32[] requestIds)` is permissionless and idempotent. For each final request it reads `ORACLE.getRequest`. If the request was refunded by the rule above, it credits the fee back to where it came from: the deposit `balance`, or the provider `pool`, plus one `remaining` if the grant has not expired. It then deletes the record. A request that is still `PENDING` or `FROZEN` is skipped, not reverted, so callers can batch without pre-filtering.
- Accounting uses the internal ledger only, never `balanceOf(this)`.

### Fee changes

Governance changes the fee with a delay of about 3 days, and `ORACLE.pendingFee()` exposes the new value. Each deposit and provider sets its own `maxFee`. If the fee rises above it, proposals from that entitlement revert until its controller raises the cap. For subscriptions, a fee rise is the provider's cost, because the grant is a number of proposals rather than an amount.

### Open proposing and the drain risk

Allowing anyone to propose has a cost that must be designed for. Nothing on Gnosis Chain can check that a Safe's owners on another chain wanted a given transaction. So anyone can invent junk transactions for a funded Safe address, at a cost of a fraction of a cent of Gnosis Chain gas each. Each one costs the entitlement the full fee whenever the sentinels vote unanimously, and they are expected to vote unanimously on junk, whether they approve or deny it. Sentinels are paid from that fee, so a sentinel operator would profit from draining funded Safes.

The design bounds that risk without giving up open proposing:

- **Subscriptions are bounded by construction.** A grant is a number of proposals, so a drain can use up at most the remaining count. The provider's pool only pays for proposals that a grant covers.
- **Daily caps.** `maxPerDay` on a deposit and `maxPerDayPerSafe` on a provider limit how fast an entitlement can be drained, and give the funder time to react and withdraw.
- **Duplicate checks.** The checks above stop the same transaction from being paid more than once per legitimate attempt.

### Optional signer gate

For a funder who wants a hard guarantee, an entitlement can be marked `gated`. A gated entitlement only pays when `signature` is an ECDSA signature over `transaction.hash()` by a signer the funder has listed with `setSigners(safe, signers, allowed)`. `transaction.hash()` is the Safe's own EIP-712 transaction hash, the exact message Safe owners already sign to approve a transaction. Listing the owners' addresses therefore adds no new step for them, and the relayer forwards one of the signatures it already holds. Anyone can still submit the proposal. Only the funder of an entitlement can list signers for it, so a gift or a subscription bought by someone else can never change who may spend it. Owners that are contracts (ERC-1271) or other Safes cannot be verified across chains, so they cannot be listed signers.

Recommended defaults: gate on for PAYG deposits, which can otherwise be fully drained, and off for subscriptions, where the count bounds the loss. A provider such as Safe Labs can gate its grants on its own transaction-service signing key.

### No contract owner

The contract has no owner, no admin, no pause, and no upgrade path. Every role it has is a per-entitlement controller: depositors manage their own deposits, and providers manage their own pools, plans, and grants. None of them can touch anyone else's funds.

In the first draft, a contract owner had exactly one job: sweeping stray tokens that someone sent to the contract by mistake. That becomes a permissionless `sweep()` to `ORACLE.protocolFundsReceiver()`, the Safenet DAO's receiver. It sends only `balanceOf(this) − Σ deposit balances − Σ provider pools − Σ in-flight fees`, which can never exceed the truly unattributed amount, because every refund that arrived before settlement is still counted as in flight.

A contract owner could otherwise have offered four things. This design gives them up deliberately:

| Owner capability | Without an owner |
| --- | --- |
| Pause in an emergency | Not possible. Exposure is limited because withdrawals are always open and balances are small prepayments. Audit and Certora rules (Phase 6) carry the weight. |
| Upgrade to fix a bug | Deploy a new sponsor. Funders withdraw from the old one and deposit into the new one. |
| Follow a redeployed `Consensus` or `SentinelOracle` | Same: deploy a new sponsor. |
| Tune protocol-wide defaults | There are none. Every limit belongs to an entitlement's own controller. |

### Non-goals

- Reimbursing relayers for Gnosis Chain gas.
- Paying gas for executing the Safe transaction on its own chain.
- Any change to the incentive split between sentinels, validators, and the DAO.

---

## Security considerations

| Risk | Mitigation |
| --- | --- |
| Anyone drains an entitlement with junk transactions | Subscriptions are bounded by their count. Daily caps limit the rate. The optional signer gate removes the risk entirely. See [Open proposing and the drain risk](#open-proposing-and-the-drain-risk). |
| The same transaction is paid for repeatedly | Fixed empty `oracleData`, so one request per epoch. No new payment while the last request is pending or attested. |
| Oracle pulls more than expected | Exact `forceApprove` of `fee`, reset to 0 after the call, plus a balance-delta assertion. No standing allowance exists. |
| Governance raises the fee | Per-entitlement `maxFee`, with about 3 days' notice through `pendingFee()`. |
| Mis-derived `requestId` strands a refund | Post-call assertion that `getRequest(requestId).terms.sponsor == address(this)`. |
| Refund credited twice | `settle` deletes the record before crediting, and only credits final states. |
| A gift or a third-party subscription changes who may spend an entitlement | Signers, caps, and `maxFee` belong to the funder of each entitlement only. |
| A provider withdraws its pool and leaves subscribers' grants unpaid | Accepted for the first version: a subscription is as good as its provider's pool, as with any subscription. See [Open questions](#open-questions). |
| Fee token with transfer hooks lets the sponsor block its own refunds | Already a documented constraint on `SentinelOracle.FEE_TOKEN`. The sponsor never reverts on receipt, so it cannot freeze a request. |
| Reentrancy | The only external calls are to the immutable `Consensus`, `SentinelOracle`, and fee token. Use checks, effects, interactions, plus a reentrancy guard on `propose`, `settle`, `withdraw`, `withdrawPool`, and `sweep`. |

---

## Phases

Each phase is one PR. Solidity code targets 100% test coverage, per the repository guidelines, and follows the library-with-struct-`T` pattern (`FROSTParticipantMap`). Tests run against the real `Consensus` (with `MockCoordinator`) and the real `SentinelOracle`. The proof-of-concept test is the starting point.

1. **PAYG core.** Deposits, withdrawals, deposit policy (`maxFee`, `maxPerDay`), `propose` with the `DEPOSIT` source, duplicate checks, exact approval, the post-call sponsor assertion, `settle`, `sweep`, and events. Tests cover every row of the refund table, a stranger proposing for a funded Safe, the daily cap, a duplicate and a legitimate retry, a fee change becoming due mid-flight, and `maxFee`.
2. **Subscriptions.** Providers, pools, plans, `subscribe`, direct `grant`, the `GRANT` source, expiry, and count restoration on refund.
3. **Signer gate.** `setSigners`, `gated` on deposits and providers, and verification against the Safe transaction hash for both plain and `eth_sign`-style ECDSA signatures.
4. **Deployment and relayer tooling.** A Forge deploy script in `contracts/script/`, the Gnosis Chain address in `docs/configuration.md`, and a sponsored path in `examples/attest-safe-tx.ts` that finds a paying entitlement, sends `propose`, and batches `settle`.
5. **Explorer and docs.** Show which funder paid for each proposal using the `Sponsored` event, and add a `docs/fee-sponsorship.md` page for Safe owners, providers, and relayers.
6. **Certora rules and audit**, then remove this epic. Rules to prove: no entitlement is debited beyond its balance or count, a refunded fee is credited at most once, one funder can never move another funder's money, and `sweep` never takes owed funds.

---

## Open questions

The main decisions are settled above. Three smaller ones remain, each with a recommendation:

1. **Default for the signer gate on PAYG deposits.** Recommendation: gated by default, because an ungated deposit can be drained by anyone, sentinels included. A depositor can still opt out.
2. **Protecting subscribers from a provider emptying its pool.** Options are a withdrawal delay on pools, or grants that lock `proposals × fee` when they are bought. Recommendation: lock funds for purchased grants only, and leave free-tier grants unbacked.
3. **Chain scope.** Entitlements cover a Safe address on every chain. Recommendation: keep that, and add an optional per-entitlement chain allowlist only if a funder needs it.
