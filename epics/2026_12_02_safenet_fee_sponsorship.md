# Plan: Safenet fee sponsorship (pools with private Merkle membership)

Component: a new periphery contract under `contracts/src/periphery/` (`SafenetFeeSponsor.sol` plus its libraries), relayer tooling in `examples/`, and explorer support. **No change to `Consensus`, `SentinelOracle`, `FROSTCoordinator`, `SafenetGuard`, the validator, or the sentinel.**

Visual explainer, with every usage scenario, the pseudo code, the gas measurements, and the settled decisions: [Safenet Fee Sponsorship](https://claude.ai/artifact/T6CuLBHdhosBbKu5yS7SNL).

---

## The problem

Every Safenet check costs `0.40` USDC.e, and the oracle takes it from whoever proposes the transaction. The payer and the proposer are always the same account.

- **A relayer must hold the money.** Safe Labs cannot let a relayer propose without giving it funds, or routing every check through Safe Labs' own Safe, as it does today.
- **No way to pay for some Safes only.** Nothing lets Safe Labs cover only Safe Pro members, or lets a user prepay for their own Safe.
- **Billing per check.** Every check is a separate payment from Safe Labs' Safe, and every refund comes back separately, so each one has to be accounted for.

## Pros and cons

**Pros**

1. **Fewer payments to account for.** Safe Labs records deposits and withdrawals, plus an on-chain log (`Sponsored` events) of each check's spend.
2. **No core changes.** Safenet's contracts and services stay as they are.
3. **Relayers hold no USDC.e.** Switching relayers moves no funds.
4. **Pay as you go becomes possible.** Safe Labs takes its margin at top-up.
5. **Refunds come back on their own** to the pool that paid.
6. **Members stay private.** A pool publishes only a Merkle root.
7. **Same gas as today.** About 239,000 per proposal, against about 244,000 on today's relayed path.

**Cons**

1. **Top-ups.** Safe Labs keeps USDC.e on Gnosis Chain and refills the pool, as today. A daily cap allows a larger balance and fewer top-ups.
2. **Member roots.** Joining or leaving Safe Pro needs a new root, though many changes fit in one. Each root changes every proof, so the relayer needs a proof service.
3. **No counterparty.** Nobody invoices or signs an agreement. Invoices and tax records are arranged outside the contract.
4. **Per-check pricing.** Safe Pro spend varies with usage. Fee changes come with about 3 days' notice, and the event log shows the exact spend.
5. **A new contract** to build, verify formally, audit and maintain. Safe Labs' deposit sits in it.
6. **Off-chain services** to run: the tree builder, the proof service, refund settlement and monitoring.
7. **Relayer trust.** A relayer can spend up to the pool's balance and daily cap. The council can block it and the owner can replace it.

Two points stay open for Safe Labs, whichever design is built: a legal counterparty and a long-term relayer. See [Open for Safe Labs](#open-for-safe-labs).

## Overview

Every Safe transaction proposed to Safenet costs the proposer the `SentinelOracle` request fee: `0.40` USDC.e on Gnosis Chain today, governed and delay-gated (`scheduleFee`/`applyFee`). The fee is paid by whoever sends `Consensus.proposeTransaction`:

```solidity
// Consensus.proposeTransaction
IOracle(oracle).postRequest(message, msg.sender, oracleData);

// SentinelOracle.postRequest
FEE_TOKEN.safeTransferFrom(sponsor, address(this), currentFee);
```

So today a proposer must hold USDC.e on Gnosis Chain, approve the oracle, and pay xDAI gas for every transaction of every Safe on every chain. This epic moves that cost into **pools** held by a new contract:

- **Anyone can create a pool**, fund it with USDC.e, and publish a **Merkle root** of the Safe addresses it pays for. No member list is ever stored on-chain.
- **A subscription is a pool.** Safe Labs creates its own pool for Safe Pro, keeps the member tree off-chain, and publishes only its root. For each Pro user's transaction it hands Rhinestone the transaction and that user's proof. How many checks each user gets, and how Rhinestone is paid, stays between Safe Labs and Rhinestone.
- **A top-up is a pool too.** A pool whose root is one Safe, or a few Safes, is a pay-as-you-go top-up. Safe{Wallet} can create one for a user from a payment bridged from any chain, as described in [Pay as you go with Safe{Wallet}](#pay-as-you-go-with-safewallet). Anyone can deposit into any pool, which is how gifts work.
- **The relayer always names the pool** and attaches the Safe's proof. The contract never chooses a pool and never falls back to another.
- **Each check costs the oracle's fee at that moment**, read from `SentinelOracle.fee()`. No checks are counted on-chain.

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
| Account model | One kind of account, a pool. Anyone can create one. A Safe's own top-up is a pool covering that Safe. |
| Membership | A Merkle root of member leaves, so no member list is kept on-chain. Chosen for scale and for Pro users' privacy. |
| Choosing the payer | The relayer always names the pool. The contract never chooses and never falls back. |
| Deposits and withdrawals | Anyone can create a pool for any owner address and deposit into any pool. Only the pool's owner can withdraw, at any time. |
| Fee | Read from `SentinelOracle` at every check. No fee setting in the sponsor. |
| Contract owner | The Safenet Proposer Council, set once at deployment. |
| Relayers | Each pool's owner names its own relayers, always at least one. There is no council list, and the council cannot approve relayers. |
| Council powers | Block a relayer everywhere (each pool can opt out), and switch to a new `Consensus` and `SentinelOracle`. No power to approve a relayer or move a pool's money. |
| Delays | One `DELAY` of 7 days, for unblocking a relayer and for switching the core contracts. |
| Membership end date | Every leaf has one: `0` for a recurring membership such as monthly Safe Pro, a Unix timestamp for a one-time membership. |
| Refunds | Recorded by request id at `propose`, and credited back to the pool that paid. |
| Chain scope | A leaf covers its Safe address on every chain. |
| Contract version | The lean version, at about 239,000 gas per proposal for a 21-level tree. See [Tree size and gas](#tree-size-and-gas). |
| Out of scope | Subscription pricing, per-user quotas, relayer payment, and gas. |

---

## Architecture Decision

### A periphery sponsor contract, not a new oracle and not a core change

| Option | Why not |
| --- | --- |
| **Relayer EOA as sponsor, billing off-chain** | Works today with no code. But it is custodial: users trust the relayer's books, refunds land on the relayer, and nothing on-chain says who paid for what. |
| **A wrapping "paying oracle"** that forwards to `SentinelOracle` | Changes the `oracle` field of the attested message, so every validator's `oracles` allowlist, every sentinel's `oracle` config, and every guard trailer would have to follow it. |
| **`Consensus.proposeTransactionFor(sponsor, ...)`** | Lets anyone spend a third party's standing approval to the oracle. It needs its own authorisation scheme inside audited core code, which a periphery contract can provide without touching it. |

### Pools

```solidity
struct Pool {
    address owner;        // the only address that can change it or withdraw
    bytes32 root;         // Merkle root of member leaves
    bool ignoreBlocks;    // opted out of council blocks
    uint16 relayerCount;  // always at least 1
    uint128 balance;      // USDC.e; checks covered = balance / fee
    uint96 maxFee;        // optional cap per check, 0 = no cap
    uint32 maxPerDay;     // optional, 0 = no limit
    uint32 usedToday;
    uint32 day;
}
mapping(uint256 poolId => Pool) pools;
mapping(uint256 poolId => mapping(address relayer => bool)) relayers;   // named by the owner
```

**Pool functions.**

- `createPool(owner, root, relayers, ignoreBlocks, maxFee, maxPerDay, amount)` is permissionless, and the owner is a parameter, so anyone can create a pool for any address. The caller only spends its own deposit, so this gives nobody power over anyone else's money.
- `deposit(id, amount)` is open to anyone.
- `withdraw(id, amount, to)`, `setRoot(id, root)`, `setRelayers(...)`, `setLimits(...)` and `transferOwnership(id, newOwner)` are owner-only. `setRoot` and `setRelayers` take effect immediately and only affect that pool.

**Checks when a pool is created or changed.** A setup mistake reverts instead of losing money:

| Check | Rule |
| --- | --- |
| Owner | Any address the caller names. The caller only spends its own deposit. |
| Root | Not zero. A pool for one Safe uses that Safe's leaf as its root, and its proofs are empty. |
| Relayers | At least one, no zero address, at most 50 per call. No council approval exists. `setRelayers` reverts if it would remove the last one. |
| `maxFee`, if set | At least today's `fee()`, or the pool could never pay |
| Events | `PoolCreated` and `RootSet` carry the pool id, owner, root and relayers, so relayers can find pools |

Some things the contract cannot check, so owners settle them first: build a fixed-depth tree with a filler leaf in every slot, and put each Safe in one slot of a free pair, beside a fresh filler; take the relayer's address from a source it publishes, and agree that it will serve the pool; share proofs with that relayer; and call `canPay` before the first real transaction.

### Membership as a Merkle root

Each leaf is `keccak256(bytes.concat(keccak256(abi.encode(safe, validUntil))))`, verified with OpenZeppelin's `MerkleProof.verifyCalldata`, which is already vendored in `contracts/lib/openzeppelin-contracts`. Double hashing follows OpenZeppelin's guidance against second-preimage attacks. There is no salt.

- **`validUntil`.** Every leaf has one. `0` means a recurring membership, such as monthly Safe Pro, which lasts until the owner publishes a root without it. A Unix timestamp means a one-time membership, which lapses by itself at that time with no new root.
- **Fixed slots in pairs.** The owner picks the tree's depth up front (see [Tree size and gas](#tree-size-and-gas)). A new member takes one slot of a free pair, and a leaving member's pair gets two fresh fillers. Nobody else moves, so proofs keep a fixed length and freed pairs can be reused.
- **Pairing rule.** A member's neighbouring slot always holds a filler, and that filler is new whenever the pair's member changes. A filler whose hash was revealed in an earlier proof is never placed beside a new member.
- **Filler leaves.** Every empty slot holds the leaf of `(address(0), r)`, where `r` is a random number over the full 64 bits. To an observer a filler looks exactly like a member, so nobody can tell which slots are empty or how many members a pool has. `r` must be random over the full range: a realistic date could be guessed in seconds.
- **Joining and leaving.** Every change is one new root, published with `setRoot`, however many members change. A new root takes effect immediately, so proofs against the old root stop working at once and relayers refresh them. A failed request charges nothing.
- **Off-chain tree.** Filling slots on-chain would publish every Safe address, so the tree stays with the owner. The contract stores only the root and checks proofs, so it does not depend on the layout.
- **Fillers can never pay.** `propose` refuses any transaction whose `safe` is the zero address, so a filler's proof is useless even to a relayer that knows the tree.
- **Hashing rule.** OpenZeppelin's `MerkleProof` sorts each pair before hashing, so the owner's tree builder must do the same.
- **Scale.** A proof for a million members is about 20 hashes, and verifying it costs a small, fixed amount of gas.
- **Privacy.** A used proof reveals the proposing Safe and its end date. Every other hash in the proof mixes in a random filler, so no other member can be matched, even by hashing every known Safe address, and empty pairs look like members, so a pool's size stays hidden. This holds only while fillers are random over the full 64 bits and never reused beside a new member.

### Who may spend a pool

Each pool's owner names its own relayers, always at least one. A member Safe on Gnosis Chain can also propose for itself, naming in its request a pool it belongs to and attaching its proof. Wallets can pre-fill a relayer for their users, the way Safe{Wallet} would pre-fill Rhinestone.

| Who sends the request | Pool follows council blocks (default) | Pool opted out of council blocks |
| --- | --- | --- |
| The Safe itself, from Gnosis Chain, as a member | Yes | Yes |
| A relayer the owner named | Yes | Yes |
| A relayer the owner named that the council blocked | No | Yes |
| Anyone else | No | No |

Restricting callers answers the main risk of open proposing. Nothing on Gnosis Chain can check that a Safe's owners on another chain wanted a given transaction. If anyone could propose, anyone holding a member's proof could invent junk transactions for that Safe, and each would cost the pool the full fee. Sentinels are paid from that fee, so a sentinel operator would profit from it.

### The propose path

```solidity
function propose(
    uint256 poolId,
    SafeTransaction.T calldata transaction,
    uint64 validUntil,
    bytes32[] calldata proof
) external returns (bytes32 requestId);
```

1. **Pool and caller.** The pool exists. The caller is `transaction.safe`, or a relayer the owner named that is not blocked, unless the pool opted out of blocks.
2. **Membership.** `transaction.safe` is not the zero address, the leaf for `(transaction.safe, validUntil)` verifies against the pool's current root, and `validUntil` is `0` or has not passed.
3. **Limits.** The daily cap, tracked only when the owner set one.
4. **Pay.** Read `fee` from the live oracle. Require `fee <= maxFee` when a cap is set, and `balance >= fee`, then debit the pool. The running total of what the contract owes is unchanged, because the fee is now in flight.
5. **Record.** Compute `requestId` with the existing `ConsensusMessages.transactionProposal(consensus.domainSeparator(), epoch, oracle, keccak256(""), transaction.hash())`, with `epoch` from `consensus.getActiveEpoch()`. Store `inFlight[requestId] = (uint64 poolId, uint96 fee, uint32 core)` in one storage slot.
6. **Propose.** `forceApprove(oracle, fee)`, then call `consensus.proposeTransaction(oracle, "", transaction)`. The oracle's `transferFrom` spends the approval back to zero, so no reset call is needed and no allowance is ever left behind.
7. **Assert.** The allowance is back to zero, which proves the oracle took exactly `fee`, and `oracle.getRequest(requestId).terms.sponsor == address(this)`.
8. **Emit** `Sponsored(requestId, poolId, safe, msg.sender, fee)`.

The sponsor always passes empty `oracleData`. `SentinelOracle` ignores it, and the guard accepts any value. Fixing it means a given Safe transaction maps to exactly one request per epoch, so the oracle's `RequestAlreadyExists` check stops it being paid twice in one epoch, whether the first proposal came through the sponsor or directly. Across epochs the contract does not check: a retry after a timeout, a denial, or a signing failure is paid, and a needless re-proposal is left to the relayers each owner named.

If a Safe is a member of two pools that both named the same relayer, for example a Pro user who also created their own pool naming Rhinestone, the relayer names one of them in each request. Within an epoch the transaction can only be paid once, and the `Sponsored` event records which pool paid.

### Settling refunds

From the oracle's side, every sponsored check was proposed by one address, the sponsor contract, so every refund goes to the contract and the oracle never knows which pool paid. The sponsor keeps that link itself: `propose` records `inFlight[requestId] = (poolId, fee, core)`, and the request id is the same value `Consensus` signs and `SentinelOracle` uses as its key.

`settle(bytes32[] requestIds)` is permissionless and idempotent. For each final request it reads `getRequest` from the oracle recorded for that request. If the request was refunded by the rule above, it credits `fee` back to the recorded pool. It then deletes the record. A request that is still `PENDING` or `FROZEN` is skipped. Two properties make this safe:

- **The outcome proves the refund.** Each refunding path (`finalize`, `resolveDispute`, `timeoutArbitration`, `markOutOfScope`) sends the refund in the same transaction that sets the final state.
- **The refund is the full fee recorded.** The oracle refunds the request's stored fee (for `resolveDispute`, read before the DAO cut is applied).

The contract keeps one running total, `totalOwed`: every pool balance plus every fee still in flight. A refund credits the pool and leaves `totalOwed` unchanged. A spent fee lowers `totalOwed` when it is settled, so only refunded requests need `settle`; settling a spent fee just tidies the books. Between the refund and `settle`, the money is still counted as owed, so `sweep` cannot take it. Indexers can join the sponsor's `Sponsored` event with the oracle's `NewRequest`, `RequestTimedOut`, `DisputeResolved`, `ArbitrationTimedOut` and `DisputeOutOfScope` events on the request id.

### Fee changes

The sponsor stores no fee. At every check it reads the live oracle's `fee()`, which Safenet governance changes in two steps with `GOVERNANCE_DELAY` (about 3 days) in between. `fee()` already reports a change that is due but not yet applied, which is exactly what `postRequest` will pull. During the delay, `pendingFee()` shows the coming value, so pool owners can top up. If the fee rises to 0.50, 100 USDC.e covers 200 checks instead of 250. If it falls to 0.30, it covers 333.

### Tree size and gas

Measured with a Foundry test against a fork of Gnosis Chain mainnet, using the real `Consensus`, `FROSTCoordinator`, `SentinelOracle` and USDC.e, with storage cold as in a real transaction. Totals include the 21,000 base cost and calldata, minus the 19,900 gas refunded when the exact approval is spent back to zero. The benchmark is not committed, because it needs a mainnet RPC.

| Members in the pool | Leaves (member plus its filler) | Levels | Proof size | Off-chain tree |
| --- | --- | --- | --- | --- |
| 1, a Safe's own pool | 1 | 0 | none | one hash |
| Up to about 1 million, the realistic Safe Pro size | 2 million | 21 | 672 bytes | about 130 MB |
| Up to about 134 million, enough for every Safe today (about 70 million) | 268 million | 28 | 896 bytes | about 17 GB |
| Up to about 2 billion | 4.3 billion | 32 | 1,024 bytes | about 275 GB |

| How the check is proposed | Gas per proposal |
| --- | --- |
| Direct call to `Consensus` by an address holding USDC.e | about 170,000 |
| Today's live path: a relayer, a module, and a Safe that pays (from mainnet receipts) | about 244,000 |
| Sponsor, lean version (chosen), 21 levels | about 239,000 |
| Sponsor, lean version (chosen), 28 levels | about 244,000 |
| Sponsor, full version (not chosen), 21 levels | about 317,000 |
| Sponsor, full version (not chosen), 28 levels | about 323,000 |
| `settle` for one refunded request, in a batch | about 26,000 |

- Recent Gnosis Chain gas prices were 0.0002 to 0.04 gwei, and the worst daily average in the validator handbook's sample was 3.4 gwei. At 3.4 gwei a sponsored proposal costs about $0.001 in xDAI, under 0.3% of the 0.40 USDC.e fee.
- Each extra level adds about 700 gas. The contract does not fix the depth, so pools start at 21 levels and move to a deeper tree by publishing its root.
- Only refunded requests need `settle`. A fee the sentinels spent needs no follow-up.

The contract is the lean version. It differs from the full version in five places, which together save about 78,000 gas:

| Full version | Lean version |
| --- | --- |
| A record of the last request per `safeTxHash`, refusing to pay again in a later epoch | Dropped. The oracle already refuses duplicates within an epoch, and only relayers the owner named can propose. |
| A two-slot in-flight record | One slot: `uint64 poolId`, `uint96 fee`, `uint32 core` |
| A daily counter written on every proposal | Written only when the owner set a daily cap |
| Two running totals, plus a balance check after the call | One running total, plus a check that the allowance is back to zero |
| An approval, then a reset to zero | An exact approval, which the oracle's `transferFrom` spends back to zero |

Both keep an exact approval per proposal. A standing approval would save a few thousand more gas, but after a malicious core switch it would let the new oracle drain every pool in one call.

### Safenet Proposer Council

The contract's owner is the Safenet Proposer Council, a multisig fixed at deployment. It has two powers, and neither can approve a relayer or move a pool's money. Every delay in the contract is the same immutable `DELAY` of 7 days (120,960 blocks at Gnosis Chain's 5-second blocks).

| Power | Takes effect | Limit |
| --- | --- | --- |
| `blockRelayer(relayer, reason)` | Immediately | Pools with `ignoreBlocks` set are unaffected. A block can only refuse spending. |
| `unblockRelayer(relayer)` | After `DELAY` | Pools still decide for themselves whether to name it |
| `scheduleCore(consensus, oracle)`, then `applyCore()` | After `DELAY`. The council can `cancelCore` before then. | The new oracle must use the same fee token and accept the new `Consensus` as its `PROPOSER`. Checked at scheduling and again at applying. |

The core switch keeps pools usable if Safenet ever redeploys its core contracts, so no money is stranded. It is also the council's strongest power: a malicious switch could point fees at a contract that charges too much. The protection is the 7-day notice, during which owners can withdraw, plus each pool's optional fee cap. Checks in flight during a switch settle against the oracle recorded for them.

Stray tokens sent to the contract by mistake are swept by a permissionless `sweep()` to the live oracle's `protocolFundsReceiver()`. It sends only `balanceOf(this) - totalOwed`. `applyCore` also sets the old oracle's allowance to zero, so no approval survives a switch.

There is no pause and no upgrade path for the sponsor itself.

### If a relayer goes rogue

A relayer a pool named can spend that pool on its members' Safes. If it goes rogue or its key leaks, it can propose junk transactions for members it holds proofs for, and each one costs the full fee. It cannot withdraw anything or touch another pool.

A Gnosis Chain block holds 17 million gas, which fits about 70 proposals. At 0.40 USDC.e each, a rogue relayer could burn about 28 USDC.e every 5-second block, so a 100 USDC.e pool would be empty in about 20 seconds. Reacting stops further damage, but the pool's balance and caps decide how much can be lost first.

The first version contains it with what is already planned: the council blocks the relayer everywhere, the owner removes it from the pool's list, and the optional daily cap and fee cap bound spending in advance. A pause switch and a per-relayer spending allowance were considered and rejected: a pause does no more than removing or blocking the relayer, and an allowance adds too much to the contract.

Recommendations for pool owners:

- **Name a standby relayer.** A pool must always name at least one, so a second one is what lets the owner drop a rogue relayer at once.
- **Keep the balance moderate.** The balance is the most a rogue relayer can burn. Top up often in smaller amounts.
- **Set a daily cap** a little above normal daily use.
- **Watch the pool.** Alert on unusual numbers of `Sponsored` events, and on proposals for Safes the owner never passed to its relayer.
- **Leave council blocks on** unless the owner runs its own monitoring.

**Possible extension: owner authorization.** Not part of the first version, and documented as a way to remove this risk later. The pool owner's service would sign the pool id, the Safe transaction hash and the current epoch, and `propose` would refuse any request without a valid signature from the key the owner set. A signature is only valid in its epoch, and the oracle already refuses a second request for the same transaction within an epoch, so there is no replay and no extra storage. Spam would then need the owner's key, and the relayer would become a carrier that the owner could replace or multiply freely. A pool whose owner signs every transaction might not need a member tree at all. The costs are an online signing service with a well-protected key, a new signature when a request misses its epoch, and roughly 6,000 more gas per proposal (an estimate).

### Pay as you go with Safe{Wallet}

A user prepays Safenet checks for their own Safe from inside Safe{Wallet}, paying in any token on any chain.

**Relaying covers proposing Safenet checks on Gnosis Chain, and settling refunds, only. Executing the transaction on the Safe's own chain is never covered: it happens as today, paid as today.**

Setting up:

1. The user opens Safenet checks in Safe{Wallet}. The wallet explains that once the guard or Safenet policy is enabled, every covered transaction needs a check, including later top-ups from this Safe, and recommends topping up first.
2. The wallet checks whether this Safe exists on Gnosis Chain at the same address with the same owners and threshold. That decides who owns the pool.
3. The user chooses an amount, where to pay from, and a relayer: Safe{Wallet}'s relaying for up to _n_ proposals, their own relayer, or both.
4. The wallet shows a quote: amount paid, bridging cost, relaying cost, USDC.e reaching the pool, and checks covered at today's fee. For example, 12.00 USDC paid, 0.50 bridging, 1.50 relaying for up to 25 proposals, 10.00 USDC.e reaching the pool, which is 25 checks at 0.40.
5. The user pays, from this Safe or from any other address.
6. Safe{Wallet}'s top-up service bridges the payment to USDC.e on Gnosis Chain and keeps its fee.
7. The first time, the service calls `createPool` for the chosen owner, with this Safe as its only member, end date `0`, the chosen relayers and a daily cap. Later it only calls `deposit`.
8. The wallet shows the top-up as pending until it lands.
9. The user enables the guard or policy. That transaction needs no check, because the guard is not active until it runs.

Using it: the user signs a transaction; the wallet confirms the pool can pay with `canPay`; the chosen relayer proposes it, naming the pool with an empty proof; the wallet attaches the attestation in the wrapper the Safe's guard expects; execution happens as today; Safe{Wallet}'s relayer batches `settle` so refunds return to the pool.

Who owns the pool:

| What the wallet finds on Gnosis Chain | Pool owner |
| --- | --- |
| This Safe, at the same address, with the same owners and threshold | That Safe. Only its owners, signing on Gnosis Chain, control the pool. |
| No Safe at that address, or one with a different setup | An owner address the user chooses. The Safe still uses the pool through its leaf. The wallet warns that for a multisig this puts one person in control. |

The wallet compares the current owners and threshold, not just the address: a copy deployed on Gnosis Chain from the Safe's original setup may hold owners the Safe has since removed. Paying for checks never depends on the owner, because the pool's relayers are named when it is created.

Guard timing: no Safe has the guard or Safenet policy installed today. Before the guard is enabled, a top-up from the Safe needs no check. Once it is enabled, a top-up from the Safe is allowed and its check is paid from the remaining balance, with a warning if less than one fee remains. A top-up from any other address never needs a check, which also sets up a first pool for an already guarded Safe.

Safe{Wallet}'s relaying package and the pool balance are separate: the wallet counts relayed proposals off-chain, and the contract does not know about the package. Safe{Wallet}'s top-up service takes the user's payment, so it is the counterparty for that payment; converting and bridging user funds should get a legal review.

### Open for Safe Labs

Two things Safe Labs needs are outside the contract and stay open whichever design is built.

- **A legal counterparty.** Safe Labs wants a counterparty that takes its deposit. In this design the counterparty is the contract: it holds the USDC.e, pays the oracle for each check, and returns unspent money to the pool owner. No company or legal entity stands on the other side of the deposit, and nobody issues an invoice or signs an agreement for it. If Safe Labs needs one, for accounting, invoicing, tax or a service agreement, it has to be arranged outside the contract, for example with an entity that receives Safe Labs' payment under an agreement and funds the pool on its behalf. The contract works the same either way.
- **A long-term relayer.** Rhinestone is the relayer in every example, but it may not be viable in the long term. The contract does not depend on Rhinestone: a pool names any relayer and switches at once with `setRelayers`. Safe Labs still needs a relayer that will relay Pro users' transactions, propose their checks with the right proofs, and execute the attested transactions. Because a pool must always name at least one relayer, a second, standby relayer also lets Safe Labs drop the first at any time.

### Non-goals

- Subscription pricing, per-user quotas, and how relayers are paid.
- Gnosis Chain or execution-chain gas.
- Any change to the incentive split between sentinels, validators, and the DAO.

---

## Security considerations

| Risk | Mitigation |
| --- | --- |
| A stranger drains a pool with junk transactions | Only the Safe itself or a relayer the pool accepts can spend it, and only for Safes with a valid proof. |
| A non-member is paid for | Every request must carry a proof against the pool's current root. |
| Member list leaks | Only the root is on-chain. The pairing rule puts a fresh random filler beside every member, so a used proof reveals only the proposing Safe. Fillers hide which slots are empty. |
| A filler leaf is used to pay | `propose` refuses the zero address, which only fillers use. |
| A removed member keeps using the pool | A new root invalidates every old proof at once. A one-time member's `validUntil` lapses with no new root. |
| A relayer goes rogue or is compromised | The council blocks it in every pool that follows blocks, at once, and owners can remove it from their own list immediately. Daily caps limit the damage until then. |
| The council pushes a relayer onto pools | Impossible: only a pool's owner can name its relayers. |
| The council switches to malicious core contracts | The 7-day `DELAY`, cancellable, with compatibility checks. Owners can withdraw during the delay. An optional per-pool `maxFee` bounds each charge. |
| The same transaction is paid for repeatedly | Fixed empty `oracleData`, so the oracle allows one request per transaction per epoch. Across epochs, only relayers the owner named can propose, and daily caps bound the damage. |
| Oracle pulls more than expected | The fee is read from the oracle and approved exactly, the oracle's transfer spends it to zero, and `propose` asserts the allowance is zero afterwards. No standing approval exists, even across a core switch. |
| Mis-derived `requestId` strands a refund | Post-call assertion that `getRequest(requestId).terms.sponsor == address(this)`. |
| Refund credited twice, or to the wrong pool | `settle` deletes the record before crediting, and credits only the pool recorded at `propose`. |
| One owner touches another's pool | Every pool function checks `msg.sender == owner`. Only `deposit` is open to anyone, and it can only add money. |
| Fee token with transfer hooks | Already a documented constraint on `SentinelOracle.FEE_TOKEN`. A core switch must keep the same token. |
| Reentrancy | External calls go only to the recorded core contracts and the fee token. Use checks, effects, interactions, plus a reentrancy guard on every function that moves tokens. |

---

## Phases

Each phase is one PR. Solidity code targets 100% test coverage, per the repository guidelines, and follows the library-with-struct-`T` pattern (`FROSTParticipantMap`). Tests run against the real `Consensus` (with `MockCoordinator`) and the real `SentinelOracle`. The proof-of-concept test is the starting point.

1. **Pools, membership and propose.** `createPool`, `deposit`, `withdraw`, `setRoot`, `setRelayers`, `setLimits`, `transferOwnership`, Merkle verification with `validUntil`, the zero-address refusal, per-pool relayer lists, `propose` in its lean form, exact approval, the post-call assertions, `settle`, `sweep`, and events. Tests follow the scenarios in the visual explainer: every row of the refund table and of the relayer table, single-Safe pools with empty proofs, large trees, root updates invalidating old proofs, expired one-time leaves and recurring leaves with `0`, a Safe in two pools, and fee changes becoming due mid-flight.
2. **Council.** `blockRelayer`/`unblockRelayer` with the per-pool opt-out, and `scheduleCore`/`cancelCore`/`applyCore` with in-flight requests settling against their recorded oracle, all behind the single `DELAY`.
3. **Deployment and relayer tooling.** A Forge deploy script in `contracts/script/` taking the core contracts, the council and the delay. The Gnosis Chain address in `docs/configuration.md`. A TypeScript helper in `examples/` that builds a fixed-depth tree of random filler leaves, replaces fillers with members and back, produces proofs, finds a pool, sends `propose`, and batches `settle`.
4. **Explorer and docs.** Show which pool paid for each proposal and which relayer sent it, using the `Sponsored` event. Add a `docs/fee-sponsorship.md` page for pool owners, relayers, and the council.
5. **Certora rules and audit**, then remove this epic. Rules to prove:
   - only the Safe or a relayer the owner named, and not blocked, can cause a debit, and only with a valid proof;
   - no pool is debited beyond its balance, or by more than the live oracle's fee;
   - a refunded fee is credited at most once, and only to the pool that paid;
   - only a pool's owner can withdraw from it or change it;
   - the council can never move a pool's money or name a pool's relayers;
   - `sweep` never takes owed funds.

---

## Settled decisions

Every question raised during planning is settled:

- Anyone can create a pool for any owner address: `createPool` takes the owner as a parameter.
- A pay-as-you-go pool is owned by the Safe itself on Gnosis Chain when it exists there with the same owners and threshold, and otherwise by an owner the user chooses, while the Safe still uses the pool.
- Safe{Wallet}'s relaying covers proposing checks and settling refunds only. Executing transactions is never covered.
- The wallet tells every user that once the guard is enabled, covered transactions need a check. A guarded Safe can top up from itself, with that check paid from the balance, or from any other address.
- Every leaf has an end date: `0` for a recurring membership, a Unix timestamp for a one-time membership. Cancelled recurring members are removed in the owner's next root update.
- Salts are removed. A leaf is the hash of the Safe address and its end date.
- The tree has a fixed depth and is built off-chain. Empty slots hold random filler leaves for the zero address, each member takes one slot of a free pair, and the contract refuses the zero address.
- Every member sits beside its own fresh filler (the pairing rule), so a proof reveals only the proposing Safe.
- Pools start at 21 levels, enough for about 1 million members, and can move to a deeper tree later.
- A new root takes effect immediately.
- Every pool names at least one relayer, and the owner cannot remove the last one.
- A member Safe on Gnosis Chain may propose for itself, naming in its request a pool it belongs to.
- The council can only block relayers and switch the core contracts, both behind one 7-day delay where a delay applies.
- Revealing which pool paid for a Safe, when the pool is used, is accepted.
- Pool ownership can be transferred.
- The contract is the lean version: about 239,000 gas per proposal at 21 levels, the same as today's live path.
- Rogue relayers are contained by the council block and by owners removing them. No pause switch and no per-relayer allowance. Owner authorization is documented as a possible later extension.
