# Plan: Safenet fee sponsorship (PAYG and subscriptions)

Component: a new periphery contract under `contracts/src/periphery/` (`SafenetFeeSponsor.sol` plus its libraries), optional relayer and explorer support. **No change to `Consensus`, `SentinelOracle`, `FROSTCoordinator`, `SafenetGuard`, the validator, or the sentinel.**

---

## Overview

Every Safe transaction proposed to Safenet costs the proposer the `SentinelOracle` request fee: `0.40` USDC.e on Gnosis Chain today, governed and delay-gated (`scheduleFee`/`applyFee`). The fee is paid by whoever sends `Consensus.proposeTransaction`:

```solidity
// Consensus.proposeTransaction
IOracle(oracle).postRequest(message, msg.sender, oracleData);

// SentinelOracle.postRequest
FEE_TOKEN.safeTransferFrom(sponsor, address(this), currentFee);
```

So today a proposer must hold USDC.e on Gnosis Chain, approve the oracle, and pay xDAI gas, for every transaction of every Safe on every chain. That is the friction this epic removes. We want:

- **Pay as you go (PAYG):** a Safe owner, organisation, or wallet prepays a balance once and is debited per proposal.
- **Subscription:** an operator (a wallet provider, Safe{Wallet}, a custodian, a DAO) sells a flat-price plan with a proposal quota, and pays the network fee on its subscribers' behalf.
- **Relayer-friendly:** proposing can be delegated to a relayer that holds no fee token and only pays gas.

### The core protocol already supports this

`IOracle.postRequest` already separates the trusted caller (`Consensus`) from the `sponsor`, the address that funds a request and is refunded on resolution. `Consensus` sets `sponsor = msg.sender` of `proposeTransaction`, and `proposeTransaction` is permissionless. **A contract that calls `proposeTransaction` therefore becomes the sponsor, pays the fee from its own balance, and receives every refund the oracle owes.** Nothing downstream depends on who the sponsor is:

- Validators and sentinels discover proposals from `Consensus.TransactionProposed` events, not from top-level transaction calldata, so a proposal sent through a contract is indistinguishable from a direct one.
- Validators only honour oracles listed in their config (`oracles = [SentinelOracle]`). Because the sponsor contract still names the existing `SentinelOracle`, no validator config changes.
- The attested message is `TransactionProposal(epoch, oracle, oracleData, safeTxHash)`. The sponsor is not part of it, so `SafenetGuard` and the attestation trailer are untouched.

This was verified with a Foundry test against the unmodified `Consensus` and `SentinelOracle` (a throwaway minimal sponsor, not committed). It confirmed that the request's recorded sponsor is the contract, that a relayer holding no fee token can propose, that a duplicate proposal reverts without charging the payer, and that the refunds below land on the contract and can be credited back.

### What the sponsor pays, and what comes back

Reading `SentinelOracle` and `SentinelOracleRequests`, the sponsor's fee is only consumed when the sentinels vote unanimously. Every other end state refunds it in full, pushed to the sponsor with a plain ERC-20 transfer (no callback):

| Request end state | How it is reached | Sponsor's fee |
| --- | --- | --- |
| `RESOLVED_APPROVED` / `RESOLVED_DENIED`, one side only | `finalize`, or the last `reveal` | Consumed (paid to the winning sentinels and the DAO cut) |
| `RESOLVED_*` after arbitration (both sides revealed) | `resolveDispute` | Refunded in full (winners are paid from the loser's slash) |
| `TIMED_OUT`, nobody revealed | `finalize` | Refunded in full |
| `TIMED_OUT` after a freeze | `timeoutArbitration`, `markOutOfScope` | Refunded in full |

A refunded request is therefore exactly `state == TIMED_OUT || (state is RESOLVED_* && approveSentinelCount > 0 && denySentinelCount > 0)`, readable from `SentinelOracle.getRequest(requestId)`.

---

## Architecture Decision

### A periphery sponsor contract, not a new oracle and not a core change

Three alternatives were considered and rejected:

| Option | Why not |
| --- | --- |
| **Relayer EOA as sponsor, billing off-chain** | Works today with no code, and remains a valid fallback. But it is custodial: users trust the relayer's books, refunds land on the relayer, and nothing on-chain says who paid for what. |
| **A wrapping "paying oracle"** that forwards to `SentinelOracle` | Changes the `oracle` field of the attested message, so every validator's `oracles` allowlist, every sentinel's `oracle` config, and every guard trailer would have to follow it. Large blast radius for no gain. |
| **`Consensus.proposeTransactionFor(sponsor, ...)`** | Lets anyone spend a third party's standing approval to the oracle. It needs its own authorisation scheme in the core contract, which is exactly what a periphery contract can do without touching audited code. |

The sponsor contract is the **proposer** that the relayer works with. It holds pooled fee-token balances, decides on-chain whether a given proposal is entitled to be paid for, pays the fee, and settles refunds.

### One primitive: an account that pays for listed Safes under a policy

PAYG and subscriptions differ only in who funds the account and how the per-Safe allowance is set. Both are served by one primitive:

```solidity
struct Account {
    address owner;          // manages the account; may be an EOA, a Safe on Gnosis Chain, or a plan contract
    uint128 balance;        // fee-token balance this account can spend
    uint96 maxFee;          // never pay more than this per proposal, whatever governance schedules
    uint96 relayerTip;      // optional fee-token tip per proposal to `msg.sender`, default 0
}

struct Allowance {          // keyed by (accountId, SafeId)
    uint32 period;          // seconds, 0 = no periodic limit
    uint32 quota;           // proposals per period, 0 = unlimited
    uint64 expiresAt;       // 0 = never
    uint32 used;            // in the current period
    uint64 periodStart;
}
```

`SafeId` is the existing `SafeId.create(chainId, safe)`, so a single account can cover the same Safe on several chains, or one chain only.

- **PAYG.** A user creates an account, deposits USDC.e, and adds their own Safes with an unlimited allowance. Each proposal debits the fee from `balance`.
- **Subscription.** An operator creates an account and funds it from subscription revenue. When a customer subscribes, the operator grants that customer's Safe an allowance such as 100 proposals per 30 days until `expiresAt`. Payment for the plan can happen off-chain (fiat, card, another chain) or on-chain through an optional plan contract (Phase 4) that owns the account and grants allowances automatically on payment.
- **Hybrid.** Several accounts may cover the same Safe. The relayer names the account to charge, so a subscriber can fall back to their own PAYG account when the operator's quota is used up.

Allowances are keyed by `(accountId, SafeId)` and are not exclusive. That avoids a squatting attack where someone claims a Safe first under their own account to block its real owner from registering it. Paying for someone else's Safe is harmless to that Safe.

### Who may spend an account: relayers and vouchers

An allowance limits _what_ an account pays for. It does not say _who_ may trigger a payment, and the Safe's own owner signatures cannot be checked on Gnosis Chain for a Safe that lives on another chain. Without a second check, anyone could propose junk transactions for a covered Safe and burn its quota. Each account therefore authorises spending in one or both of two ways:

1. **Relayer allowlist.** The account owner allowlists relayer addresses. The relayer is trusted not to spam. This fits a wallet provider running its own relayer, and is what "the relayer works directly with the proposer contract" looks like.
2. **Signed voucher (EIP-712).** The account owner, or a signer it designates, signs `Sponsorship(accountId, safeTxHash, oracleDataHash, maxFee, validUntil)`, and any relayer can submit it. ERC-1271 signers are supported, so the signer can be the operator's backend key or a Safe. The voucher binds one Safe transaction, so it cannot be reused for another. Each voucher is single-use (`usedVoucher[digest]`), so it cannot pay for the same transaction again in a later epoch. This fits a third-party or open relayer network.

Defence in depth against a compromised relayer or signer comes from the per-Safe `quota`, the per-account `maxFee`, and the owner's ability to revoke relayers and signers immediately.

A third mode is a possible extension: for Safes deployed on Gnosis Chain itself (`chainId == 100`), the contract could verify the Safe owners' own signatures with `ISafe.checkSignatures`, so no account-level authorisation is needed at all. It does not generalise to other chains, so it is out of scope for the first version.

### The propose path

```solidity
function propose(
    uint256 accountId,
    bytes calldata oracleData,
    SafeTransaction.T calldata transaction,
    uint96 maxFee,
    bytes calldata voucher        // empty when msg.sender is an allowlisted relayer
) external returns (bytes32 requestId);
```

1. Check `msg.sender` is an allowlisted relayer, or that `voucher` is a valid, unused signature from an authorised signer that binds `safeTxHash` and `oracleDataHash`.
2. Load the `(accountId, SafeId)` allowance. Roll the period if it has elapsed, then check expiry and quota and increment `used`.
3. Read `fee = ORACLE.fee()`. This already reports a governance change that is due but not yet applied, which is exactly the amount `postRequest` will pull. Require `fee <= min(maxFee, account.maxFee)` and `balance >= fee + relayerTip`, then debit.
4. Compute `requestId` with the existing `ConsensusMessages.transactionProposal(CONSENSUS.domainSeparator(), epoch, ORACLE, keccak256(oracleData), transaction.hash())`, with `epoch` from `CONSENSUS.getActiveEpoch()`. It is read in the same transaction, so a lazy rollover is reflected consistently. Record `payer[requestId] = (accountId, fee)`.
5. `forceApprove(ORACLE, fee)`, call `CONSENSUS.proposeTransaction(ORACLE, oracleData, transaction)`, then `forceApprove(ORACLE, 0)`. The contract never keeps a standing allowance.
6. Assert the fee token balance dropped by exactly `fee`, and that `ORACLE.getRequest(requestId).terms.sponsor == address(this)`. The second check guards the `requestId` derivation against any future divergence from `Consensus`.
7. Pay `relayerTip` to `msg.sender` if set, and emit `Sponsored(requestId, accountId, safeId, fee)` so indexers and the explorer can attribute the request.

`ORACLE` and `CONSENSUS` are immutables. They must never be caller-supplied: the contract approves the oracle, so a caller-chosen oracle would be a drain vector.

If anyone, including the relayer itself, proposes the same message directly first, `SentinelOracle` reverts with `RequestAlreadyExists` and the account is not charged. This was confirmed in the proof-of-concept test.

### Settling refunds

Refunds are pushed by the oracle with no callback, so the contract cannot react to them. Instead:

- `settle(bytes32[] requestIds)` is permissionless and idempotent. For each request it reads `ORACLE.getRequest`. If the request is final and refunded by the rule above, it credits `fee` back to the paying account's `balance`. For a subscription account, it can also return the quota unit when still in the same period. It then deletes `payer[requestId]`. A request that is still `PENDING` or `FROZEN` is skipped, not reverted, so a relayer can batch settlement without pre-filtering.
- Accounting uses the internal ledger only, never `balanceOf(this)`. Any unattributed surplus, such as a stray transfer, is swept by the contract owner to a configured receiver.
- The relayer runs `settle` as a keeper, typically in the same batch as later proposals, following the same EIP-7702 batching pattern the validator uses with `Safenet7702Executor`.

### Funding, withdrawal, and fee changes

- `deposit(accountId, amount)` is callable by anyone, so customers, operators, or third parties can top up. A `depositWithPermit` variant can be added if the fee token supports EIP-2612.
- `withdraw(accountId, amount, to)` is owner-only and allowed at any time. Refunds for in-flight requests are credited later by `settle`.
- **Fee changes.** Governance changes the fee with a delay of about 3 days. `fee()` exposes the pending value, so operators can reprice plans in time. Existing subscriptions are the operator's risk. `Account.maxFee` caps exposure: above it, proposals revert and the relayer can fall back to another account.
- **Cross-chain users.** All balances live on Gnosis Chain in the oracle's fee token, because that is where the fee is paid. Users elsewhere either bridge, or pay an operator off-chain and are credited through an allowance. Accepting payment on other chains is an operator concern and stays out of this contract.

### Non-goals

- Paying gas for executing the Safe transaction on its own chain. That stays with Safe's `gasPrice` refund mechanism or the relayer's own arrangement.
- Upgradeability. The contract is immutable. If Safenet redeploys `Consensus` or `SentinelOracle`, deploy a new sponsor and let accounts withdraw and re-deposit.
- Any change to the incentive split between sentinels, validators, and the DAO.

---

## Security considerations

| Risk | Mitigation |
| --- | --- |
| Anyone drains an account by proposing junk for a covered Safe | Spending needs an allowlisted relayer or a voucher bound to a specific `safeTxHash`. Per-Safe quotas limit damage from a compromised relayer or signer. |
| Voucher replay across epochs | `usedVoucher[digest]`, plus `validUntil`. Within one epoch, the oracle already rejects a duplicate `requestId`. |
| Oracle pulls more than expected | Exact `forceApprove` of `fee`, reset to 0 after the call, plus a balance-delta assertion. No standing allowance exists. |
| Governance raises the fee | Caller `maxFee` and `Account.maxFee`, with about 3 days' notice through `pendingFee()`. |
| Mis-derived `requestId` strands a refund | Post-call assertion that `getRequest(requestId).terms.sponsor == address(this)`. |
| Refund credited twice | `settle` deletes `payer[requestId]` before crediting, and only credits final states. |
| Fee token with transfer hooks lets the sponsor block its own refunds | Already a documented constraint on `SentinelOracle.FEE_TOKEN`. The sponsor contract never reverts on receipt, so it cannot freeze a request. |
| Allowance squatting | Allowances are per `(account, Safe)` and non-exclusive. |
| Reentrancy | The only external calls are to the immutable `Consensus`, `SentinelOracle`, and fee token. Use checks, effects, interactions, plus a reentrancy guard on `propose`, `settle`, and `withdraw`. |

---

## Phases

Each phase is one PR. Solidity code targets 100% test coverage, per the repository guidelines, and follows the library-with-struct-`T` pattern (`FROSTParticipantMap`).

1. **`SponsorAccounts` library and `SafenetFeeSponsor` PAYG core.** Accounts, deposit and withdraw, per-Safe allowances, relayer allowlist, `propose` with exact approval and the post-call sponsor assertion, `settle`, and events. Tests run against the real `Consensus` (with `MockCoordinator`) and the real `SentinelOracle`, covering every row of the refund table, a duplicate proposal, a fee change becoming due mid-flight, `maxFee`, quota rollover, and unauthorised callers. The proof-of-concept test is the starting point.
2. **EIP-712 vouchers.** EOA and ERC-1271 signers, single-use digests, `validUntil`, and signer management. Add Certora rules for "no account is debited without authorisation" and "a refunded fee is credited at most once".
3. **Deployment and relayer tooling.** A Forge deploy script in `contracts/script/`, Gnosis Chain addresses in `docs/configuration.md`, and a sponsored path in `examples/attest-safe-tx.ts` that sends through `propose` and batches `settle`.
4. **Optional on-chain subscription plans.** A `SubscriptionPlans` contract that owns a sponsor account. Customers pay a plan price in the fee token, and the contract grants the corresponding allowance. Pricing and the plan catalogue are operator-governed. Skip this phase if subscriptions are sold off-chain.
5. **Explorer and docs.** Show "sponsored by account N" on proposals using the `Sponsored` event, and add a `docs/fee-sponsorship.md` page for operators and relayers.
6. **Audit**, then remove this epic.

---

## Open questions

These change scope, so they need an answer before Phase 1 starts:

1. **Who operates subscriptions?** Safe Labs or Safe{Wallet} only, third-party wallets, or fully self-serve? This decides whether Phase 4 is needed.
2. **How are subscriptions paid?** On-chain USDC.e on Gnosis Chain, fiat or card off-chain, or stablecoins on other chains?
3. **What is the quota unit?** Per Safe, per organisation covering many Safes, or per signer? Is overage blocked, or billed PAYG?
4. **Which relayers?** Only first-party relayers, which makes the allowlist enough, or open or third-party networks such as Gelato, which makes vouchers required in Phase 1?
5. **Should relayers be reimbursed** for Gnosis Chain gas in USDC.e through `relayerTip`, or is that handled commercially?
6. **Who owns the deployment and sweeps surplus?** The Safenet DAO, an operator, or a fully ownerless contract?
