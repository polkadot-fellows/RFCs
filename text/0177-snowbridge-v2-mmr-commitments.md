# RFC-0177: JAM-Ready Snowbridge Message Commitments

|                 |                                                                                                                                                                                                         |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Start Date**  | 2026-11-19                                                                                                                                                                                              |
| **Description** | A dependency for JAM: commit to all Snowbridge V2 outbound messages in a Merkle Mountain Range whose root is in every Bridge Hub header, so P→E messages no longer depend on every Bridge Hub header being provable. |
| **Authors**     | Snowbridge team                                                                                                                                                                                         |

## Summary

Snowbridge is the trustless bridge between Polkadot and Ethereum. Today it proves a Polkadot→Ethereum (P→E) message on Ethereum by showing that the Bridge Hub header of the block that committed it is in the relay chain's `paras.heads` at a BEEFY-finalized relay block. This assumes every Bridge Hub header is individually recorded on the relay chain. The assumption already fails under elastic scaling, where several Bridge Hub blocks can be included per relay block and only the last head is recorded. It is not expected to hold under JAM either. This RFC removes that assumption from Snowbridge. Without it, Bridge Hub cannot enable elastic scaling without breaking P→E delivery, and any JAM migration that does not record every Bridge Hub header would do the same. That makes it a dependency for JAM as well as for elastic scaling on Bridge Hub.

The change adds a third commitment to the Bridge Hub header digest, `SnowbridgeV2Mmr`. It holds the root of a Merkle Mountain Range (MMR) over every V2 message commitment Bridge Hub has made, and it goes into every Bridge Hub block. Any one provable Bridge Hub header, normally the latest one, can then prove any past V2 message, however Bridge Hub blocks are batched, skipped or recorded underneath. The normative commitment is the MMR root itself. The header digest is how it is carried today, and it is also kept in a well-known storage item, so a future JAM-era proof can reach it another way (see [JAM assumptions](#jam-assumptions)). The existing V1 and V2 digest items and their verification paths are kept. This RFC covers the on-chain changes to the Bridge Hub pallets and the Ethereum Gateway contracts. Off-chain components such as relayers are only described where they affect the on-chain interface.

## Motivation

Polkadot is moving toward JAM, where parachains run as a service on cores and blocks are processed in batches. Under that model, a design that needs every Bridge Hub header to be individually provable from the relay chain is fragile. Snowbridge's P→E path has exactly that dependency today, and it already blocks elastic scaling on Bridge Hub.

### How P→E messages are proven today

In every Bridge Hub block that commits outbound V2 messages, `snowbridge-pallet-outbound-queue-v2` builds a binary Merkle tree (Keccak256, sorted pairs, compatible with OpenZeppelin `MerkleProof`) over the ABI-encoded messages. It adds the tree's root to the header as `DigestItem::Other(SnowbridgeDigestItem::SnowbridgeV2(root))`. V1 does the same with `SnowbridgeDigestItem::Snowbridge(root)`.

To dispatch a message on Ethereum, `Gateway.v2_submit` checks this chain of proofs (`Verification.verifyCommitment`):

1. The message is a leaf of the per-block messages tree, whose root is `commitment`.
2. `commitment` appears in the digest of a supplied Bridge Hub `ParachainHeader`.
3. `keccak256(paraId_le ++ compact(len) ++ encode(header))`, the SCALE encoding of `(ParaId, HeadData)`, is a leaf of the parachain heads Merkle tree. That tree's root is the `leaf_extra` of a relay chain BEEFY MMR leaf (`ParaHeadsRootProvider`, built from `Paras::sorted_para_heads()` plus whitelisted parathreads).
4. That MMR leaf is in the relay chain MMR whose root, `latestMMRRoot`, is held by `BeefyClient`.

Step 3 requires the header holding the commitment to be the head stored in `paras.heads` at some relay block. `paras.heads` is overwritten every time a candidate is enacted (`note_new_head`), so it only holds the latest head in each relay block. Without elastic scaling, every Bridge Hub block is included on its own and passes through `paras.heads`, so every commitment can be proven.

### Why this breaks under elastic scaling and JAM

With elastic scaling (`BLOCK_PROCESSING_VELOCITY > 1`), Bridge Hub headers can stay out of `paras.heads` in two ways:

* **Several candidates per relay block.** Several cores include Bridge Hub candidates in the same relay block, and `paras.heads` keeps only the last head.
* **Several blocks per candidate.** One PoV can carry several Bridge Hub blocks (`ParachainBlockData` with multiple blocks). Only the last block's head is enacted, even on a single core.

In both cases the earlier blocks are finalized, because they are ancestors of a finalized head, but their headers never appear in `paras.heads`, so step 3 cannot be done for them. Any V1 or V2 message committed in such a block is stuck: valid and finalized, but not provable on Ethereum. Polkadot Bridge Hub currently runs at velocity 1, and Snowbridge's proof dependency is a known reason it cannot be raised.

JAM generalises the same pattern. Parachain execution becomes work packages processed on cores. This RFC does not assume that every Bridge Hub header will be recorded somewhere an Ethereum light client can prove against. It assumes only that some recent Bridge Hub commitment will be provable. Snowbridge therefore needs a scheme where a single recent provable commitment is enough to prove every message committed before it.

### Requirements

* Every V2 message committed on Bridge Hub MUST be provable on Ethereum from any later Bridge Hub header that is provable through the BEEFY light client, even if the header of the block that committed the message is not.
* Proof cost on Ethereum SHOULD grow at most logarithmically with the number of commitments, and SHOULD NOT depend on how many Bridge Hub blocks were skipped.
* Existing V1 and V2 commitments and their verification paths MUST keep working, so the change can be rolled out without a flag day.
* Ethereum MUST NOT need to verify Substrate-specific hashing (Blake2) or trie proofs.
* The commitment SHOULD be a single 32-byte root that can be carried by whatever proof JAM provides, without changing the message proof format.

## Stakeholders

* **Snowbridge maintainers**, who implement and operate the Bridge Hub and Gateway changes.
* **JAM implementers and the Polkadot Fellowship**, for whom Snowbridge is a system-level bridge that has to keep working through the JAM migration, and who want elastic scaling enabled on Bridge Hub in the meantime.
* **Bridge Hub collators and RPC providers**, whose nodes serve the historical events and state that relayers use to build proofs.
* **Snowbridge relayers**, who need to generate a new proof shape for P→E messages.
* **Snowbridge users and integrators**, who benefit from lower P→E latency once Bridge Hub can use elastic scaling, and see no interface change.
* **Polkadot OpenGov**, which approves the Bridge Hub runtime upgrade and the Gateway upgrade.

Socialization: so far this design has only been discussed within the Snowbridge team. This RFC is its first public presentation. We especially want feedback from JAM implementers on the assumptions in [JAM assumptions](#jam-assumptions), and from Bridge Hub collators on the elastic scaling rollout.

## Explanation

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT" and "MAY" are to be interpreted as described in [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119).

### Overview

```
message ──(per-block merkle proof, unchanged)──▶ messagesRoot_k        (block k, maybe skipped)
messagesRoot_k ──▶ MMR leaf_k ──(MMR proof)──▶ mmrRoot_n               (block n ≥ k, in paras.heads)
mmrRoot_n ∈ digest(header_n) ──(paras heads proof + BEEFY MMR proof, unchanged)──▶ BeefyClient
```

The Bridge Hub MMR adds one link between the existing per-block messages tree and the existing header proof. The per-block tree, header encoding, parachain heads proof and BEEFY MMR proof are unchanged.

### Bridge Hub changes

#### New digest item

`snowbridge_core::digest_item::SnowbridgeDigestItem` gets a new variant:

```rust
pub enum SnowbridgeDigestItem {
	#[codec(index = 0)]
	Snowbridge(H256),
	#[codec(index = 1)]
	SnowbridgeV2(H256),
	/// Root of the MMR over all Snowbridge V2 message commitments.
	#[codec(index = 2)]
	SnowbridgeV2Mmr(H256),
}
```

It is added as `DigestItem::Other`, like the existing variants. Its encoding is `0x02 ++ mmr_root`, 33 bytes, so the Ethereum digest scan can tell it apart from V1 (`0x00`) and V2 (`0x01`).

#### MMR maintained by the outbound queue

`snowbridge-pallet-outbound-queue-v2` keeps an append-only MMR. Each leaf stands for one Bridge Hub block that committed V2 messages.

* **Leaf content.** The leaf for block `k` is

  ```
  leaf_k = keccak256(abi.encodePacked(uint8 version, bytes32 messagesRoot))
  ```

  with `version = 0` and `messagesRoot` the same root that is put in the `SnowbridgeV2` digest of block `k`. The preimage is 33 bytes: the version byte followed by the root. The version byte leaves room to change the leaf format later. The leaf holds no block number or position, because the Gateway never uses them (see [Proof soundness](#proof-soundness)). The `MessagesCommittedToMmr` event gives relayers the block for each leaf. A test vector will be added to this RFC with the reference implementation.
* **Hashing and node merging.** The MMR merge, peak bagging and leaf hash MUST use Keccak256 directly, whatever the pallet's configured `T::Hashing` is. They MUST use the same node merging and peak bagging as the relay chain BEEFY MMR. That means `mmr-lib`'s `merge(left, right) = H(left ++ right)` and right-to-left peak bagging, `merge_peaks(right, left) = H(right ++ left)`. Proofs then reduce to an ordered list of siblings with order bits, which the existing `MMRProof.sol` library already checks for the BEEFY MMR. `pallet-mmr` keeps its `Merge` implementation and storage adaptor in a private module, so the pallet needs its own implementation. Appending with peaks only is simple: pop and merge peaks while the low bits of the leaf count are 1, then push. Then bag right to left. `mmr-lib` SHOULD be used as a test oracle instead of being wired to a peaks-only storage adaptor. A cross-check test vector against the relay chain BEEFY MMR is required.
* **Append rule.** In `commit()`, when at least one message was committed in the block (`count > 0`), the pallet appends `leaf_k` to the MMR after building `messagesRoot`. Blocks without messages do not add a leaf. Following `mmr-lib`, the root of a one-leaf MMR is the leaf itself, and with a single peak the root is that peak. No root exists while the MMR is empty, and no zero root is ever deposited.
* **Root in every block.** From the first appended leaf on, `on_finalize` MUST add `SnowbridgeV2Mmr(mmr_root)` to the header digest of **every** Bridge Hub block, including blocks that commit no messages. This is the key property: whichever header ends up in `paras.heads` carries the current root, and proves every earlier commitment. If the root were only added in blocks with messages, a quiet block could become the provable head and the problem would come back. The root MUST also be added on every early-return path, while outbound processing is halted (RFC-0166), and in blocks running multi-block migrations.
* **Ordering within a block.** If block `k` appends a leaf, the root added to block `k`'s digest MUST already include `leaf_k`. That way messages committed in a head block can be proven against that same head. In practice this means the append happens inside `commit()`, which runs from `on_finalize`, before the digest is added.
* **On-chain storage.** The pallet stores:
  * `MmrLeafCount: u64`.
  * `MmrPeaks`: the current peaks, `popcount(leaf_count)` hashes. That is at most 64 for a `u64` count, and about 20 in practice.
  * `MmrRoot: H256`: the bagged root, recomputed only on append.

  Blocks without messages read only `MmrRoot`, 32 bytes, and do no hashing. At the end of every block, `MmrPeaks.len() == popcount(MmrLeafCount)` and `MmrRoot == bag(MmrPeaks)` MUST hold. MMR storage MUST NOT be reset or migrated. A future leaf format change appends new-version leaves to the same MMR. Inner nodes are not stored on-chain and are not written to the offchain database (see [Proof generation](#proof-generation)).
* **Events.** A new event `MessagesCommittedToMmr { block_number, leaf_index, messages_root, mmr_root, prev_leaf_block }` is emitted when a leaf is appended. `prev_leaf_block` is the block number of the previous leaf, `None` for leaf 0. It is kept in a `MmrLastLeafBlock` storage value. With it, relayers can walk the leaf history backwards from any block without scanning every block. The existing `MessagesCommitted` event stays the same, so indexers that use it are not affected.

#### Proof generation

The MMR is fully determined by the ordered list of `messagesRoot` values in finalized `MessagesCommittedToMmr` events. The normative way to generate an MMR proof is to rebuild the MMR from those events, up to the anchor block's leaf count, and derive the proof from it. Only finalized events are used, so Bridge Hub forks do not matter. Rebuilding is cheap: one Keccak per node, and the number of leaves is the number of message-carrying blocks.

We do not reuse `pallet-mmr`'s offchain indexing model. It writes nodes under fork-specific temporary keys and depends on the `mmr-gadget` client task to canonicalize them after finality. That task assumes one leaf per block and is only wired into relay chain nodes, not into cumulus or omni-node collators. Making it work with sparse leaves on Bridge Hub nodes would be a client change with little benefit over rebuilding from events.

To let relayers check a rebuild, `OutboundQueueV2Api` is bumped to the next `api_version` and gets:

```rust
/// Leaf count and root of the outbound message MMR at the queried block's state.
fn mmr_state() -> MmrState; // struct MmrState { leaf_count: u64, root: H256 }
```

A relayer queries `mmr_state` at the anchor block and compares it with its rebuilt MMR before submitting. The existing `prove_message(leaf_index)` is unchanged. It still has to be called at the committing block `k`'s state, because `Messages` is cleared in the next block's `on_initialize`. Events are stored in state, so rebuilding and `prove_message` both need historical state. Relayers MUST have access to an archive node or an equivalent indexer covering the history since activation. Under elastic scaling the default pruning window of 256 blocks covers only a few minutes.

#### Weight and PoV

Appending a leaf costs at most `⌊log2(leaves)⌋ + 1` Keccak merges plus bagging, and a read and write of the peaks (about 640 bytes in practice, 2 KiB at most). A block without messages reads `MmrRoot` (32 bytes) and adds the digest. The `commit()` and `on_initialize` weights will need re-benchmarking. Each Bridge Hub header grows by 35 bytes (digest item tag, compact length, variant byte, hash).

### Ethereum changes

#### Verification library

* Add `DIGEST_ITEM_OTHER_SNOWBRIDGE_V2_MMR = 0x02`.
* Replace the `bool isV2` parameter of `verifyCommitment` and `isCommitmentInHeaderDigest` with `bytes1 digestKind`, the expected variant byte. The Gateway's `_verifyCommitment` is updated to pass `0x00`, `0x01` or `0x02`. The scan still requires `kind == DIGEST_ITEM_OTHER`, `data.length == 33` and an exact variant byte match, so variants cannot be confused.
* Add the proof type:

  ```solidity
  struct MessagesMMRProof {
      // Sibling hashes from the leaf up to the bagged MMR root
      bytes32[] proof;
      // Order bitfield, same semantics as BeefyClient MMR proofs
      uint256 proofOrder;
  }
  ```

* Reuse the simplified MMR proof scheme `BeefyClient` already uses: a flat list of sibling hashes and an order bitfield, folded by `MMRProof.sol`. Relayers produce it from an `mmr-lib` proof with the same conversion they use for BEEFY MMR leaf proofs. The only contract change is `MMRProof.computeRoot(leafHash, proof, proofOrder) returns (bytes32)`, which folds the proof and returns the result. The existing `verifyLeafProof` becomes a wrapper around it. The `MAXIMUM_PROOF_SIZE` limit still applies.

#### Gateway

Add a new entry point next to `v2_submit`:

```solidity
function v2_submitMMR(
    InboundMessageV2 calldata message,
    bytes32[] calldata leafProof,                       // message -> messagesRoot (unchanged format)
    Verification.MessagesMMRProof calldata mmrProof,    // messagesRoot -> mmrRoot
    Verification.Proof calldata headerProof,            // mmrRoot -> BEEFY (unchanged format)
    bytes32 rewardAddress
) external nonreentrant;
```

It MUST:

1. Apply every pre-dispatch check that `v2_submit` applies, in the same order. The Gateway checks from [RFC-0166](./0166-snowbridge-emergency-pause-pallet.md) (emergency pause) and [RFC-0167](./0167-snowbridge-circuit-breakers.md) (circuit breakers), and any per-message state they keep, are defined in those RFCs. Those RFCs need to cover `v2_submitMMR` as well as `v2_submit`.
2. Revert with `InvalidNonce` if `message.nonce` is already set in `inboundNonce`, then set it. The bitmap is the one `v2_submit` uses, so a message can be dispatched only once whichever path is used.
3. Compute `messagesRoot = MerkleProof.processProof(leafProof, keccak256(abi.encode(message)))`, as `v2_submit` does.
4. Compute `mmrLeaf = keccak256(abi.encodePacked(uint8(0), messagesRoot))` and `mmrRoot = MMRProof.computeRoot(mmrLeaf, mmrProof.proof, mmrProof.proofOrder)`.
5. Check that `mmrRoot` is in `headerProof.header`'s digest as variant `0x02`, and that the header is finalized by `BeefyClient`, using `Verification.verifyCommitment`. Revert with `InvalidProof` otherwise.
6. Dispatch and emit `InboundMessageDispatched` exactly as `v2_submit` does.

After the proof check the two entry points share the dispatch code, so command handling, gas checks and rewards are the same. `IGatewayV2` gets the new function. The change ships as a normal Gateway logic upgrade through the existing `Upgrade` command from Bridge Hub. No new storage slots are needed.

#### Proof soundness

The Gateway only needs to know that a message is authentic. It never uses where the message sits in either tree, and it deduplicates dispatch by nonce. So the MMR does not need to separate leaves from inner nodes, and it does not need to commit to its size or leaf count.

The two proofs together form one chain of `H(acc ‖ sibling)` steps, starting at `keccak256(abi.encode(message))` and ending at the root in the digest. Every value on a chain that ends at an honest root must be an honest node, unless someone finds a Keccak256 collision. So the starting hash must equal some honest hash X. Every inner node of both trees, and every bagged peak, has a 64-byte preimage. The ABI encoding of an `InboundMessage` is always at least 192 bytes. So X must be an honest message leaf, and the message is an honest message, unless someone finds a Keccak256 collision. Collision resistance, not just second-preimage resistance, is the property relied on, because an attacker can choose the contents of honest messages. A relayer can shorten or reshape the path, for example by treating an inner node as a leaf. That only proves an honest message at a misleading position, and nothing reads the position. Unused high bits of `proofOrder` make the calldata malleable for the same reason.

This argument holds only while two rules hold:

* The Gateway MUST NOT give any meaning to where a leaf sits: its index, the block it came from, or the shape of its path. A committed message can be revoked only by its nonce.
* Every Keccak256 input in the message tree, the MMR and the peak bagging MUST be exactly one of:
  * the ABI encoding of an `InboundMessage`, which is at least 192 bytes and a multiple of 32;
  * exactly 64 bytes, two child hashes;
  * exactly 33 bytes, `0x00 ‖ messagesRoot`.

  A new message format or leaf version MUST keep its preimage length out of the other two classes. For example, `abi.encode(uint8, bytes32)` is 64 bytes and would break the rule, which is why the leaf uses `encodePacked`.

The leaf's version byte is not needed for soundness. It is there for versioning, and as an extra safeguard. If a future feature needs positions, for example consistency proofs between cached roots or leaf ordering, it MUST introduce a new leaf or root version that separates leaves from nodes and commits to the leaf count.

### JAM assumptions

This RFC makes the message proof independent of how Bridge Hub heads are recorded. On Ethereum, `v2_submitMMR` splits into a message part (`leafProof`, `mmrProof`) and an outer part (`headerProof`). Moving to JAM is expected to replace only the outer part, **as long as** JAM offers a light-client-provable commitment that either:

* attests a Bridge Hub header, whose digest then carries `SnowbridgeV2Mmr`, or
* can be made to carry the MMR root directly, for example as a service output.

If JAM only exposes a Bridge Hub state root, the root can be read from the `MmrRoot` storage item, but that needs a trie proof on Ethereum, which the requirements above rule out. In that case a small follow-up change to how the root is carried would be needed. The MMR, leaf format and message proof would stay the same. Confirming which of these JAM will offer is an unresolved question for JAM implementers.

### V1 messages

V1 is deprecated and gets no MMR commitment. V1 messages committed in a header that is skipped under elastic scaling would be unprovable. V1 Gateway nonces are sequential per channel, so one unprovable V1 message would also block every later message on that channel.

This RFC assumes the V1 path is fully deprecated before elastic scaling or JAM is enabled on Bridge Hub. Every V1 channel, including the primary governance channel, is set to a paused operating mode, all committed V1 messages are delivered, and no new V1 messages can be committed. The V1 pallets may stay in the runtime. Governance commands, including the Gateway `Upgrade` and `SetOperatingMode`, go through `snowbridge-pallet-system-v2`, which already provides `upgrade` and `set_operating_mode`. The V1 outbound queue's own halt exempts the primary governance channel, so the deprecation has to close that channel too. The `Snowbridge` (V1) digest item can be removed then, or in a later upgrade.

### Rollout

1. **Testnet.** Deploy everything below on Westend (and Paseo) first, including an elastic scaling trial on the testnet Bridge Hub.
2. **Bridge Hub runtime upgrade.** Adds the MMR and starts adding `SnowbridgeV2Mmr` to every header. Existing digests are unchanged. Elastic scaling stays off.
3. **Gateway upgrade.** Adds `v2_submitMMR`. This can go before or after step 2. Until step 2 is live there is no MMR digest, so the new path cannot succeed.
4. **Relayers** use `v2_submitMMR` for a message if and only if its committing block emitted `MessagesCommittedToMmr` and the Gateway exposes `v2_submitMMR`. Otherwise they use `v2_submit`, which is only valid while elastic scaling is off. Messages committed before activation are all in non-skipped headers, because elastic scaling is still off, so the legacy proof always works for them.
5. **V1 fully deprecated** (see above).
6. **Enable elastic scaling** on Bridge Hub, and later JAM.

This RFC assumes every relayer, including those that deliver governance and emergency commands, has been updated to `v2_submitMMR`, and the Bridge Hub and Gateway changes are deployed, before step 6. After that, any P→E message, including an emergency `SetOperatingMode` or an `Upgrade`, can land in a skipped block and only be deliverable through `v2_submitMMR`.

No migration of existing state is needed. The MMR starts empty, and leaf 0 is the first block after activation that commits messages.

### Alternatives considered

#### A `pallet-mmr` instance

Bridge Hub could run a second `pallet-mmr` instance with Keccak hashing. Its leaf would be the previous block's V2 `messagesRoot` (or zero) plus the block number, and its `OnNewRoot` hook would add the root to the digest. The hook is documented for exactly this. Advantages: it reuses audited append, peak and weight code, and the existing historical `generate_proof` API. Disadvantages:

* **Latency.** `pallet-mmr` appends in `on_initialize` using data from the parent block. A message committed in block `k` is only covered by the root in block `k + 1`, so a head block's own messages cannot be proven against that head.
* **Per-block cost.** It appends a leaf in every block, including empty ones. With elastic scaling that is several times the block rate, compared with one leaf per message-carrying block. On Ethereum this only makes proofs about `log2(blocks / messageBlocks)` hashes longer, roughly 1–3k gas, but on Bridge Hub it adds Keccak work and PoV in every block.
* **Proof serving.** Proofs would still need offchain indexing and `mmr-gadget` on Bridge Hub nodes, which they do not run today (see [Proof generation](#proof-generation)).

A dedicated MMR in the outbound queue avoids the extra block of latency and the work in empty blocks, at the cost of a small new implementation. We consider that the better trade-off, but it is a close one (see Unresolved Questions).

#### Walking parent hashes back from a provable head

Instead of adding an MMR, the Gateway could accept a chain of Bridge Hub headers `[h_k, h_k+1, …, h_n]`. Here `h_k` contains the existing `SnowbridgeV2` commitment, `h_n` is a head provable in `paras.heads` (the nearest later relay block where Bridge Hub's head changed), and each `h_i+1.parentHash == blake2_256(SCALE(h_i))`. The contract would check the links and then verify `h_n` with the existing header proof.

Advantages:

* No Bridge Hub runtime change, no new digest and no new state. The change is contained in the Gateway.
* Relayers already fetch and encode Bridge Hub headers.

Disadvantages:

* **Cost grows with the number of skipped headers.** Each extra header is about 250–600 bytes of SCALE header, which becomes more once ABI-encoded as calldata. It also needs SCALE re-encoding and a Blake2b-256 hash done through the `BLAKE2F` precompile (EIP-152). That is roughly 10–15k gas per header, mostly calldata and re-encoding; the `BLAKE2F` compressions themselves are cheap. With elastic scaling the gap is usually `velocity - 1` headers, but there is no hard bound: missed inclusions and JAM's head recording can make it larger.
* **Blake2b-256 on the EVM.** This needs a correct Blake2b implementation on top of `BLAKE2F`, which is new security-critical code.
* **Exact header re-encoding.** Every skipped header has to be SCALE-encoded exactly on Ethereum, including every digest item kind that can appear. `encodeDigestItem` reverts on unknown kinds, so a future digest kind on Bridge Hub would break P→E delivery until a Gateway upgrade. Today this only affects the one committing header. With walk-back it affects every header in the gap.
* **Unbounded under JAM.** Walk-back can prove against any later header, but only at a cost linear in the gap, and under JAM the gap has no known bound.

The MMR design is preferred because its cost is logarithmic and independent of the gap, and it does not need Blake2 on Ethereum. The walk-back approach is still a workable fallback if Bridge Hub runtime changes are not wanted, or as a short-term measure.

#### Other options

* **Storage proofs.** Proving the commitment from Bridge Hub state through a storage proof needs Blake2 trie proofs on Ethereum.
* **Relay chain changes.** Having the relay chain record every included candidate head in the BEEFY leaf is a relay chain change outside Snowbridge's scope, and does not carry over to JAM.
* **Committing only in the last block of a bundle.** This would fix the several-blocks-per-PoV case, but not the several-candidates-per-relay-block case.
* **Caching verified MMR roots on Ethereum.** The Gateway could verify a header and BEEFY proof once, store its `mmrRoot`, and accept later submissions with only the message proof and MMR proof. This is complementary and can be added later (see Future Directions).

## Drawbacks

* **More Bridge Hub state and header size.** A few hundred bytes of peaks and the root in state, plus 35 bytes in every header. Those bytes are in `paras.heads` and in the header calldata on Ethereum. ABI-encoded as a `DigestItem`, they add about 1.5–3k gas per submission, including the digest scan and header re-encoding. This applies to both `v2_submit` and `v2_submitMMR`.
* **Bigger P→E proofs.** A `v2_submitMMR` call carries at most `⌊log2(leaves)⌋ + 2` extra hashes. With 10⁴ to 10⁶ leaves that is about 15 to 22 hashes, about 8–15k gas of calldata and hashing, on top of a P→E dispatch that costs much more. V2 has had about 28,000 transfers since launch, so 10⁴–10⁵ leaves is the realistic range for years.
* **Proof generation needs history.** Relayers need the full history of `MessagesCommittedToMmr` events and historical state for the committing block, from an archive node or an indexer. This is a new operational dependency.
* **Two V2 submit paths.** For a while the Gateway accepts both the legacy and the MMR proof. They share the nonce bitmap, so this is safe, but it is more code to audit, and other Gateway features (RFC-0166, RFC-0167) have to cover both paths.

## Testing, Security, and Privacy

### Testing

* **Pallet unit tests:**
  * a leaf is appended only when `count > 0`;
  * the `SnowbridgeV2Mmr` digest is in every block after the first leaf, exactly once, including blocks without messages, blocks where message processing yielded on `MaxMessagesPerBlock`, halted blocks, multi-block migration blocks and runtime upgrade blocks;
  * the peak and root invariants hold at the end of every block;
  * the root in block `k` includes `leaf_k`;
  * the root matches a reference `mmr-lib` Keccak MMR for every size from 1 to 2049, and a relay chain BEEFY MMR test vector;
  * `mmr_state` matches an MMR rebuilt from events;
  * weight bounds hold at large leaf counts.
* **Cross-language test vectors:** Rust-generated (message, leaf proof, MMR proof, header) fixtures, checked by Foundry tests against `Verification` and `Gateway.v2_submitMMR`, as already done for the BEEFY and V2 commitment fixtures.
* **Foundry tests:**
  * valid proofs dispatch;
  * a wrong digest variant, a wrong leaf version, a wrong order bitfield or an oversized proof is rejected;
  * a message dispatched through `v2_submit` cannot be replayed through `v2_submitMMR`, and the other way round;
  * edge cases: a one-message block with a one-leaf MMR (both proofs empty), a leaf in the first peak and a leaf in the last peak;
  * aliasing fuzzing: starting the proof at an inner node, an MMR leaf or a `messagesRoot` either reverts or dispatches an honest message.
* **Integration (zombienet):** run Bridge Hub with elastic scaling (velocity > 1), commit messages in blocks known to be skipped from `paras.heads`, and relay them end to end using a later anchor header. This includes proofs rebuilt from events across a Bridge Hub runtime upgrade.
* **Fork tests** of the upgraded Gateway against mainnet state, as for previous Gateway upgrades.

### Security

* **Trust assumptions do not change.** The MMR root is in a Bridge Hub header that is finalized through BEEFY, the same root of trust as today. Anything committed under that root was produced by Bridge Hub's state transition function, which validators check, in a block that is an ancestor of, or the same as, the finalized head. Under elastic scaling, `validate_block` executes every block in a candidate and each candidate is approval-checked, so skipped blocks are validated too.
* **Assumptions shared with the existing paths:**
  * The relay chain leaves para heads shorter than 64 bytes out of the para heads root (`MIN_PARA_HEAD_LEN`). The para heads tree has no leaf/node separation, so this filter is what stops a 64-byte head being passed off as an inner node. Any JAM outer proof MUST keep an equivalent separation.
  * Bridge Hub head data is exactly the SCALE-encoded header, with no custom validation head data.
  * Bridge Hub stays inside the relay chain's `MAX_PARA_HEADS` limit.
  * `Verification.encodeDigestItem` supports every digest kind that can appear in an anchor header, including the pre-runtime items added by elastic scaling.
* **Soundness without positions.** Forging a message needs a Keccak256 collision, because the preimage lengths of message leaves, inner nodes and MMR leaves never overlap. This holds as long as the Gateway never uses leaf positions (see [Proof soundness](#proof-soundness)).
* **Replay.** Both submit paths use the same `inboundNonce` bitmap, set before dispatch, and both are `nonreentrant`.
* **Revocation.** A committed message stays provable forever from any later anchor, as it already does today through the BEEFY MMR history. It can only be revoked by its nonce.
* **Digest invariant.** Any runtime-deposited `DigestItem::Other` of 33 bytes starting with `0x02` is treated as an MMR root. Only the runtime can deposit digest logs, and no other Bridge Hub pallet produces such an item today. Future pallets MUST NOT produce one.
* **Liveness.** A bug that leaves the root out of some blocks only hurts liveness (relayers wait for or pick a header that has it), not safety.
* **Implementation pitfalls.** The node merging and peak bagging order on Bridge Hub must match what relayers turn into `proofOrder`. A mismatch fails safe (proofs are rejected) but stops P→E delivery, so the cross-language fixtures are required before release.

### Privacy

No impact. All committed data is already public.

## Performance, Ergonomics, and Compatibility

### Performance

* **Bridge Hub, blocks with messages:** O(log n) extra work per block.
* **Bridge Hub, blocks without messages:** one 32-byte storage read and a 35-byte digest.
* **Ethereum:** a P→E dispatch through `v2_submitMMR` costs about 8–15k more gas than `v2_submit`, and that cost no longer depends on how many Bridge Hub blocks were skipped. Both paths pay about 1.5–3k gas for the larger header. All gas figures will be re-measured against the Ethereum gas schedule in force at deployment, as calldata and storage repricings are planned.

### Ergonomics

End users and integrators see no change. Relayers get a new proof shape and a new way to build it (rebuild from events, check against `mmr_state`). They can always anchor to the most recently finalized Bridge Hub head they can prove, without looking for the exact header that committed a message.

### Compatibility

* `SnowbridgeDigestItem` gets a new variant at index 2. Existing variants and their encoding do not change.
* Decoders that match on the prefix byte, including the current Gateway and the Snowbridge relayer, ignore the new variant. Rust tooling that decodes every `DigestItem::Other` as `SnowbridgeDigestItem` with an older version of the type will get a decode error on `0x02`. It needs updating or should skip unknown variants.
* `v2_submit`, the `SnowbridgeV2` digest and the V1 path keep working. `InboundMessageDispatched` is unchanged, so delivery receipts and rewards on Bridge Hub are not affected.
* New pallet storage defaults to empty, so no state migration is needed.
* The new pallet event is additive. The runtime API gets a version bump with one added method.

## Prior Art and References

* The relay chain BEEFY MMR (`pallet-mmr`, `pallet-beefy-mmr`, `mmr-gadget`) and its Ethereum verifier `MMRProof.sol` in the Snowbridge contracts, which this RFC reuses.
* Merkle Mountain Ranges: [Peter Todd, "Merkle Mountain Ranges"](https://github.com/opentimestamps/opentimestamps-server/blob/master/doc/merkle-mountain-range.md), and `mmr-lib` as used by `sp-mmr-primitives`.
* [JAM Gray Paper](https://graypaper.com), for the JAM execution model this RFC prepares Snowbridge for.
* Elastic scaling: [RFC-0103, Introduce core index commitment](./0103-introduce-core-index-commitment.md) and the Polkadot SDK elastic scaling guide.
* Snowbridge V2 outbound queue: `bridges/snowbridge/pallets/outbound-queue-v2` in the Polkadot SDK.

## Unresolved Questions

* **JAM outer proof.** Will JAM offer a light-client-provable commitment that attests a Bridge Hub header, or that can carry a service-defined 32-byte root? This decides whether "only `headerProof` changes" holds (see [JAM assumptions](#jam-assumptions)). We are asking JAM implementers to confirm.
* **Dedicated MMR or `pallet-mmr` instance.** This RFC proposes a dedicated MMR in the outbound queue. A `pallet-mmr` instance reuses more audited code, at the cost of one block of latency and per-block work (see [Alternatives considered](#alternatives-considered)).
* **On-chain inner nodes.** Should inner nodes also be kept on-chain (about two hashes per leaf), so a runtime API can serve proofs directly and relayers need no event history? At realistic volume this is a few MB, but it is unbounded state growth. The draft keeps only peaks and root on-chain.
* **Leaf granularity.** One leaf per message-carrying block, as proposed, keeps the existing per-block tree and its `prove_message` API. One leaf per message would remove a proof layer but needs more appends per block.
* **Single combined proof.** OZ sorted-pair hashing is `H(min ‖ max)`, which can be expressed as order bits. If the MMR leaf were `messagesRoot` itself, without the version prefix, `leafProof` and `mmrProof` would merge into one simplified proof checked by the existing `MMRProof.verifyLeafProof` against the root read from the digest. This is equally sound (see [Proof soundness](#proof-soundness)) and has a simpler interface, but it gives up the leaf version byte.
* **V1 deprecation timeline.** Elastic scaling on Bridge Hub cannot be enabled until V1 is fully deprecated (see [V1 messages](#v1-messages)). That timeline is set by the separate V1 deprecation work.
* **Retiring the `SnowbridgeV2` digest.** Once all relayers use the MMR path, should the per-block `SnowbridgeV2` digest and `v2_submit` be deprecated? Keeping them is cheap, but removing them shrinks the audit surface.

## Future Directions and Related Material

* **JAM outer proof.** A follow-up RFC will define the JAM-side outer proof (Bridge Hub commitment → JAM finality → Ethereum light client) that replaces the `paras.heads` + BEEFY MMR step, subject to the assumptions above.
* **Anchor caching and batching on Ethereum.** The Gateway could store verified MMR roots, so later submissions skip the header and BEEFY proofs, and could accept several messages under one anchor in a single call.
* **Inbound (E→P) symmetry.** No change is needed. E→P verification uses the Ethereum beacon light client and does not depend on Bridge Hub headers.
* **Removing legacy paths.** After V1 is closed and relayers have moved over, the `Snowbridge` and `SnowbridgeV2` digest items and `v1_submit`/`v2_submit` can be retired in a later upgrade.
* **Dispatch monitoring.** A watcher that checks every `InboundMessageDispatched(nonce, topic)` on Ethereum against `MessageAccepted` and `PendingOrders` on Bridge Hub would shorten the time to detect an exploit for the RFC-0166 halt. This applies to both submit paths.
* **Binding `rewardAddress`.** `rewardAddress` is not bound to the submitter, so the delivery reward can be front-run. This is the same on both paths and already the case today. A later version could bind it to `msg.sender` or rely on private order flow.
* **Related RFCs:**
  * [RFC-0166, Snowbridge Emergency Pause Pallet](./0166-snowbridge-emergency-pause-pallet.md). Its Bridge Hub hold keeps outbound messages uncommitted, so they get new nonces and new MMR leaves when committed after resume. Its Gateway operating-mode check, and the exemption for the command that resumes the bridge, are defined there and need to cover `v2_submitMMR`.
  * [RFC-0167, Snowbridge Circuit Breakers](./0167-snowbridge-circuit-breakers.md). Its Gateway breaker state (held, queued, released and dropped transfers) is defined there and needs to cover both submit paths. We recommend keying that state by `message.nonce`, never by roots, headers or proof data, and enforcing a drop by marking the nonce as used. Otherwise a transfer dropped on one path could be released through the other.
