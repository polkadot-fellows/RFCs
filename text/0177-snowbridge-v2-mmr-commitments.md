# RFC-0177: JAM-Ready Snowbridge Message Commitments

|                 |                                                                                                                                                                                                         |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Start Date**  | 2026-11-19                                                                                                                                                                                              |
| **Description** | A dependency for JAM: commit to all Snowbridge V2 outbound messages in a Merkle Mountain Range whose root is in every Bridge Hub header, so P→E messages no longer depend on every Bridge Hub header being provable. |
| **Authors**     | Snowbridge team                                                                                                                                                                                         |

## Summary

Snowbridge is the trustless bridge between Polkadot and Ethereum. For it to keep working through the move to JAM, its Polkadot→Ethereum (P→E) proofs must stop assuming that every Bridge Hub header is individually recorded on the relay chain. Today Snowbridge proves a P→E message on Ethereum by showing that the Bridge Hub header of the block that committed it is in the relay chain's `paras.heads` at a BEEFY-finalized relay block. That assumption already fails under elastic scaling, where several Bridge Hub blocks are included per relay block and only the last head is recorded. Under JAM, there is even less guarantee that each parachain header is recorded somewhere provable. This RFC removes the assumption. Migrating Polkadot to JAM therefore depends on it: without it, the move to JAM would break P→E delivery on Snowbridge. It is also needed before Bridge Hub can enable elastic scaling, the closest Polkadot 2.x step toward JAM-style execution.

The change adds a third commitment to the Bridge Hub header digest, `SnowbridgeV2Mmr`. It holds the root of a Merkle Mountain Range (MMR) over every V2 message commitment Bridge Hub has made, and it goes into every Bridge Hub block. Any one provable Bridge Hub header, normally the latest one, can then prove any past V2 message, however Bridge Hub blocks are batched, skipped or recorded by the layer underneath. When JAM arrives, only the outer "header → finality" proof changes. The message commitment scheme defined here stays as it is. The existing V1 and V2 digest items and their verification paths are kept. This RFC covers the on-chain changes to the Bridge Hub pallets and the Ethereum Gateway contracts. Off-chain components such as relayers are only described where they affect the on-chain interface.

## Motivation

Polkadot is moving toward JAM, where parachains run as a service on cores and blocks are processed in batches. Under that model, a design that needs every Bridge Hub header to be individually provable from the relay chain is fragile. Snowbridge's P→E path has exactly that dependency today. It is the single biggest Snowbridge blocker for JAM, and it already shows up now as a blocker for elastic scaling on Bridge Hub.

### How P→E messages are proven today

In every Bridge Hub block that commits outbound V2 messages, `snowbridge-pallet-outbound-queue-v2` builds a binary Merkle tree (Keccak256) over the ABI-encoded messages and adds its root to the header as `DigestItem::Other(SnowbridgeDigestItem::SnowbridgeV2(root))`. V1 does the same with `SnowbridgeDigestItem::Snowbridge(root)`.

To dispatch a message on Ethereum, `Gateway.v2_submit` checks this chain of proofs (`Verification.verifyCommitment`):

1. The message is a leaf of the per-block messages tree, whose root is `commitment`.
2. `commitment` appears in the digest of a supplied Bridge Hub `ParachainHeader`.
3. `keccak256(paraId ++ encode(header))` is a leaf of the parachain heads Merkle tree, whose root is the `leaf_extra` of a relay chain BEEFY MMR leaf (`ParaHeadsRootProvider`, built from `Paras::sorted_para_heads()`).
4. That MMR leaf is in the relay chain MMR whose root, `latestMMRRoot`, is held by `BeefyClient`.

Step 3 requires the header holding the commitment to be the head stored in `paras.heads` at some relay block. Without elastic scaling, every Bridge Hub block is included on its own and passes through `paras.heads`, so every commitment can be proven.

### Why this breaks under elastic scaling and JAM

With elastic scaling (`BLOCK_PROCESSING_VELOCITY > 1`), Bridge Hub may produce several blocks per relay chain block, and several candidates can be included in one relay block. `paras.heads` only records the head of the last one. Earlier blocks are finalized (they are ancestors of a finalized head) but their headers never appear in `paras.heads`, so step 3 cannot be done for them. Any V1 or V2 message committed in such a block is stuck: valid and finalized, but not provable on Ethereum. Because of this, elastic scaling is currently disabled for Bridge Hub.

JAM generalises the same pattern. Parachain execution becomes work packages processed on cores, and there is no guarantee that each individual Bridge Hub header is recorded in a place an Ethereum light client can prove against. What JAM can reasonably be expected to provide is a provable commitment to *some* recent Bridge Hub state. Snowbridge therefore needs a commitment scheme where one recent provable Bridge Hub header is enough to prove every message committed before it. Doing this before JAM means Snowbridge does not block JAM migration timelines, and in the meantime Bridge Hub can enable elastic scaling.

### Requirements

* Every V2 message committed on Bridge Hub MUST be provable on Ethereum from any later Bridge Hub header that is provable through the BEEFY light client, even if the header of the block that committed the message is not, so the scheme carries over unchanged to JAM.
* Proof cost on Ethereum SHOULD grow at most logarithmically with the number of commitments, and SHOULD NOT depend on how many Bridge Hub blocks were skipped.
* Existing V1 and V2 commitments and their verification paths MUST keep working, so the change can be rolled out without a flag day.
* Ethereum MUST NOT need to verify Substrate-specific hashing (Blake2) or trie proofs.

## Stakeholders

* **Snowbridge maintainers**, who implement and operate the Bridge Hub and Gateway changes.
* **JAM implementers and the Polkadot Fellowship**, for whom Snowbridge is a system-level bridge that has to keep working through the JAM migration, and who want elastic scaling enabled on Bridge Hub in the meantime.
* **Snowbridge relayers**, who need to generate a new proof shape for P→E messages.
* **Snowbridge users and integrators**, who benefit from lower P→E latency once Bridge Hub can use elastic scaling, and see no interface change.
* **Polkadot OpenGov**, which approves the Bridge Hub runtime upgrade and the Gateway upgrade.

## Explanation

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
  leaf_k = keccak256(abi.encode(uint8 version, uint32 blockNumber, bytes32 messagesRoot))
  ```

  with `version = 0`, `blockNumber = k` and `messagesRoot` the same root that is put in the `SnowbridgeV2` digest of block `k`. The block number is not needed for security. It lets relayers and auditors map a leaf to its block, and the contract can emit it. The version byte leaves room to change the leaf format later. The leaf preimage is 96 bytes and an MMR inner node preimage is 64 bytes, so a leaf can never be passed off as an inner node.
* **Hashing and node merging.** The MMR MUST use Keccak256 and the same `mmr-lib` node merging and peak bagging as the relay chain BEEFY MMR (`sp-mmr-primitives`). Proofs then reduce to an ordered list of siblings with order bits, which the existing `MMRProof.sol` library already checks for the BEEFY MMR.
* **Append rule.** In `commit()`, when at least one message was committed in the block (`count > 0`), the pallet appends `leaf_k` to the MMR after building `messagesRoot`. Blocks without messages do not add a leaf. This keeps the MMR, and therefore proof sizes, in line with message volume instead of block count. Block count grows a lot faster with elastic scaling.
* **Root in every block.** From the first appended leaf on, `on_finalize` MUST add `SnowbridgeV2Mmr(mmr_root)` to the header digest of **every** Bridge Hub block, including blocks that commit no messages. This is the key property: whichever header ends up in `paras.heads` carries the current root, and proves every earlier commitment. If the root were only added in blocks with messages, a quiet block could become the provable head and the problem would come back.
* **Storage.** On-chain, the pallet stores the leaf count and the current peaks, at most `⌈log2(leaves)⌉ + 1` hashes. That is all that is needed to append and compute the root. Like `pallet-mmr`, it writes all nodes to the offchain database through the offchain indexing API, so nodes with indexing enabled can serve proofs. The full MMR can also be rebuilt from the `MessagesCommitted` event history, so proofs do not depend on any single node's offchain database (see Unresolved Questions).
* **Events.** A new event `MessagesCommittedToMmr { block_number, leaf_index, messages_root, mmr_root }` is emitted when a leaf is appended. The existing `MessagesCommitted` event stays the same, so indexers that use it are not affected.
* **Runtime API.** `OutboundQueueV2Api` gets `prove_message_mmr(leaf_index: u64, at_leaf_count: u64) -> Option<MmrProof>`. It returns a proof for `leaf_index` against the MMR as it was when it had `at_leaf_count` leaves, the same idea as `pallet-mmr`'s historical proofs. The relayer calls it with the leaf count of the Bridge Hub block it is anchoring to. The existing `prove_message`, which gives the proof from a message to its block's `messagesRoot`, does not change.

`pallet-mmr` itself is not reused as an instance. It appends a leaf in `on_initialize` of every block, which does not fit the append rule above. It also keeps its root in storage instead of the digest. The pallet SHOULD reuse `sp-mmr-primitives` / `mmr-lib` for the MMR logic, so the node format is the same one the Ethereum side already verifies.

#### Weight and PoV

Appending a leaf costs at most `log2(leaves)` Keccak merges plus a read and write of the peaks (about 1 KiB at most). Adding the digest in a block without messages costs one read of the peaks. `commit()` and `on_initialize` weights MUST be re-benchmarked. The extra cost is O(log n) and small next to the existing per-block Merkle tree build. Each Bridge Hub header grows by 35 bytes (digest item tag, compact length, variant byte, hash).

### Ethereum changes

#### Verification library

* Add `DIGEST_ITEM_OTHER_SNOWBRIDGE_V2_MMR = 0x02`, and generalise `isCommitmentInHeaderDigest` to take the expected variant byte instead of an `isV2` flag. The existing callers pass `0x00` / `0x01`.
* Add the proof type:

  ```solidity
  struct MessagesMMRProof {
      // Bridge Hub block number that committed the message's messagesRoot
      uint32 blockNumber;
      // Sibling hashes from the leaf up to the bagged MMR root
      bytes32[] proof;
      // Order bitfield, same semantics as BeefyClient MMR proofs
      uint256 proofOrder;
  }
  ```

* Add `MMRProof.computeRoot(leafHash, proof, proofOrder) returns (bytes32)`, which folds the proof and returns the result. The existing `verifyLeafProof` becomes a wrapper around it. The `MAXIMUM_PROOF_SIZE` limit still applies.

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

1. Revert with `InvalidNonce` if `message.nonce` is already set in `inboundNonce`, then set it. The bitmap is the one `v2_submit` uses, so a message can be dispatched only once whichever path is used.
2. Compute `messagesRoot = MerkleProof.processProof(leafProof, keccak256(abi.encode(message)))`, as `v2_submit` does.
3. Compute `mmrLeaf = keccak256(abi.encode(uint8(0), mmrProof.blockNumber, messagesRoot))` and `mmrRoot = MMRProof.computeRoot(mmrLeaf, mmrProof.proof, mmrProof.proofOrder)`.
4. Check that `mmrRoot` is in `headerProof.header`'s digest as variant `0x02`, and that the header is finalized by `BeefyClient`, using the existing `Verification.verifyCommitment` logic. Revert with `InvalidProof` otherwise.
5. Dispatch and emit `InboundMessageDispatched` exactly as `v2_submit` does.

After the proof check the two entry points share the dispatch code, so command handling, gas checks and rewards are the same. `IGatewayV2` gets the new function. The change ships as a normal Gateway logic upgrade through the existing `Upgrade` command from Bridge Hub.

The contract does not need to check that `mmrProof.blockNumber` is at most `headerProof.header.number`, or anything else about the leaf position. MMR membership under a root in a BEEFY-finalized header is enough, and the block number is part of the leaf hash, so a wrong value just fails the proof.

### V1 messages

V1 is deprecated and gets no MMR commitment. V1 messages committed in a header that is skipped under elastic scaling would be unprovable. So V1 outbound MUST be fully drained and closed (no new V1 commitments, all committed V1 messages delivered) before elastic scaling is enabled on Bridge Hub. The `Snowbridge` (V1) digest item can be removed at that point, or in a later upgrade.

### Rollout

1. **Bridge Hub runtime upgrade.** Adds the MMR and starts adding `SnowbridgeV2Mmr` to every header. Existing digests are unchanged. Elastic scaling stays off.
2. **Gateway upgrade.** Adds `v2_submitMMR`. This can go before or after step 1. Until step 1 is live there is no MMR digest, so the new path cannot succeed.
3. **Relayers** switch to `v2_submitMMR` for messages committed after the MMR was activated, and keep `v2_submit` for messages from before. Messages committed before activation are all in non-skipped headers, because elastic scaling is still off, so the legacy proof always works for them.
4. **Close V1** (see above).
5. **Enable elastic scaling** on Bridge Hub.

No migration of existing state is needed. The MMR starts empty, and leaf 0 is the first block after activation that commits messages.

## Drawbacks

* **More Bridge Hub state and header size.** A few hundred bytes of peaks in state, plus 35 bytes in every header (in `paras.heads` and in the header calldata on Ethereum, about 560 gas).
* **Bigger P→E proofs.** A `v2_submitMMR` call carries about `log2(leaves) + peaks` extra hashes. With 10⁵ to 10⁶ leaves that is 18 to 22 hashes, about 10–15k gas of calldata and hashing, on top of a P→E dispatch that costs much more.
* **Proof generation needs MMR nodes.** Relayers need access to the full MMR, through offchain indexing on the RPC node they use or by rebuilding it from events. This is a new operational dependency, though the same model already works for the BEEFY MMR.
* **Two V2 submit paths.** For a while the Gateway accepts both the legacy and the MMR proof. They share the nonce bitmap, so this is safe, but it is more code to audit.

## Testing, Security, and Privacy

### Testing

* **Pallet unit tests:** a leaf is appended only when `count > 0`; the `SnowbridgeV2Mmr` digest is in every block after the first leaf, including blocks without messages; the root matches a reference `mmr-lib` Keccak MMR; historical proofs from `prove_message_mmr` verify against the root at `at_leaf_count`; weight bounds hold at large leaf counts.
* **Cross-language test vectors:** Rust-generated (message, leaf proof, MMR proof, header) fixtures, checked by Foundry tests against `Verification` and `Gateway.v2_submitMMR`, as already done for the BEEFY and V2 commitment fixtures.
* **Foundry tests:** valid proofs dispatch; a wrong digest variant, a tampered `blockNumber`, a wrong order bitfield or an oversized proof is rejected; a message dispatched through `v2_submit` cannot be replayed through `v2_submitMMR` and the other way round.
* **Integration (zombienet):** run Bridge Hub with elastic scaling (velocity > 1), commit messages in blocks known to be skipped from `paras.heads`, and relay them end to end using a later anchor header.
* **Fork tests** of the upgraded Gateway against mainnet state, as for previous Gateway upgrades.

### Security

* **Trust assumptions do not change.** The MMR root is in a Bridge Hub header that is finalized through BEEFY, the same root of trust as today. Anything committed under that root was produced by Bridge Hub's state transition function, which validators check, in a block that is an ancestor of, or the same as, the finalized head.
* **Domain separation.** Leaf preimages (96 bytes) and inner node preimages (64 bytes) differ in length, and the leaf includes a version byte. Faking an MMR leaf would take a Keccak256 second preimage.
* **Replay.** Both submit paths use the same `inboundNonce` bitmap.
* **Liveness.** The root MUST be added to every block. A bug that leaves it out of some blocks only hurts liveness (relayers wait for or pick a header that has it), not safety. Tests should cover this explicitly.
* **Implementation pitfalls.** The node merging and peak bagging order on Bridge Hub must match what relayers turn into `proofOrder`. A mismatch fails safe (proofs are rejected) but stops P→E delivery, so the cross-language fixtures are required before release.

### Privacy

No impact. All committed data is already public.

## Performance, Ergonomics, and Compatibility

### Performance

Bridge Hub does O(log n) extra work per block that commits messages, and O(1) extra work per block that does not. On Ethereum, a P→E dispatch costs about 10–15k more gas than the legacy path, and that cost no longer depends on how many Bridge Hub blocks were skipped. This is what makes higher Bridge Hub throughput through elastic scaling possible without breaking P→E delivery.

### Ergonomics

End users and integrators see no change. Relayers get a new proof shape and a new runtime API. They can always anchor to the most recently finalized Bridge Hub head they can prove, without looking for the exact header that committed a message.

### Compatibility

* `SnowbridgeDigestItem` gets a new variant at index 2. Existing variants and their encoding do not change. Decoders that only match variants 0 and 1, including the current Gateway, ignore it.
* `v2_submit`, the `SnowbridgeV2` digest and the V1 path keep working.
* New pallet storage defaults to empty, so no state migration is needed.
* The new pallet event and runtime API method are additive.

## Prior Art and References

* The relay chain BEEFY MMR (`pallet-mmr`, `pallet-beefy-mmr`) and its Ethereum verifier `MMRProof.sol` in the Snowbridge contracts, which this RFC reuses.
* Merkle Mountain Ranges: [Peter Todd, "Merkle Mountain Ranges"](https://github.com/opentimestamps/opentimestamps-server/blob/master/doc/merkle-mountain-range.md), and `mmr-lib` as used by `sp-mmr-primitives`.
* [JAM Gray Paper](https://graypaper.com), for the JAM execution model this RFC prepares Snowbridge for.
* Elastic scaling: [RFC-0103, Introduce core index commitment](./0103-introduce-core-index-commitment.md) and the Polkadot SDK elastic scaling guide.
* Snowbridge V2 outbound queue: `bridges/snowbridge/pallets/outbound-queue-v2` in the Polkadot SDK.

## Unresolved Questions

* **MMR node availability.** Should all MMR nodes also be kept in on-chain state, so proof generation does not depend on offchain indexing? At current V2 volume, tens of thousands of message-carrying blocks over two years, this is only a few MB. But it is unbounded growth in Bridge Hub state. The current draft keeps only the peaks on-chain.
* **Leaf granularity.** One leaf per message-carrying block, as proposed, keeps the existing per-block tree and its `prove_message` API. One leaf per message would remove a proof layer but needs more appends per block. The draft keeps one leaf per block.
* **Retiring the `SnowbridgeV2` digest.** Once all relayers use the MMR path, should the per-block `SnowbridgeV2` digest and `v2_submit` be deprecated? Keeping them is cheap, but removing them shrinks the audit surface.

### Alternative considered: walking parent hashes back from a provable head

Instead of adding an MMR, the Gateway could accept a chain of Bridge Hub headers `[h_k, h_k+1, …, h_n]`. Here `h_k` contains the existing `SnowbridgeV2` commitment, `h_n` is a head provable in `paras.heads` (the nearest later relay block where Bridge Hub's head changed), and each `h_i+1.parentHash == blake2_256(SCALE(h_i))`. The contract would check the links and then verify `h_n` with the existing header proof.

Advantages:

* No Bridge Hub runtime change, no new digest and no new state. The change is contained in the Gateway.
* Relayers already fetch and encode Bridge Hub headers.

Disadvantages:

* **Cost grows with the number of skipped headers.** Each extra header is about 250–600 bytes of calldata plus a Blake2b-256 hash done through the `BLAKE2F` precompile (EIP-152), roughly 10–15k gas per header. With elastic scaling the gap is usually `velocity - 1` headers, but there is no hard bound: missed inclusions and JAM's different head recording can make it larger.
* **Blake2b-256 on the EVM.** This needs a correct Blake2b implementation on top of `BLAKE2F`, which is new security-critical code.
* **Exact header re-encoding.** Every skipped header has to be SCALE-encoded exactly on Ethereum, including every digest item kind that can appear. `encodeDigestItem` reverts on unknown kinds, so a future digest kind on Bridge Hub would break P→E delivery until a Gateway upgrade. Today this only affects the one committing header. With walk-back it affects every header in the gap.
* It does not give the "prove against any recent header" property that JAM needs. Under JAM the gap between the committing header and a provable one has no known bound, so the gas cost of a walk-back proof has no bound either.

The MMR design is preferred because its cost is logarithmic and independent of the gap, and it does not need Blake2 on Ethereum. The walk-back approach is still a workable fallback if Bridge Hub runtime changes are not wanted, or as a short-term measure.

Other options were rejected early. Proving the commitment from Bridge Hub state through a storage proof needs Blake2 trie proofs on Ethereum. Having the relay chain record every included candidate head in the BEEFY leaf is a relay chain change outside Snowbridge's scope, and does not carry over to JAM.

## Future Directions and Related Material

* **JAM finality proof.** This RFC makes the message commitment scheme independent of how Bridge Hub heads are recorded. A follow-up RFC will define the JAM-side outer proof (Bridge Hub header or state commitment → JAM finality → Ethereum light client) that replaces the `paras.heads` + BEEFY MMR step. The MMR, leaf format and `v2_submitMMR` message path defined here are designed to stay unchanged across that switch. Only `headerProof` changes.
* **Inbound (E→P) symmetry.** No change is needed. E→P verification uses the Ethereum beacon light client and does not depend on Bridge Hub headers.
* **Removing legacy paths.** After V1 is closed and relayers have moved over, the `Snowbridge` and `SnowbridgeV2` digest items and `v1_submit`/`v2_submit` can be retired in a later upgrade.
* **Related RFCs:** [RFC-0166, Snowbridge Emergency Pause Pallet](./0166-snowbridge-emergency-pause-pallet.md) and [RFC-0167, Snowbridge Circuit Breakers](./0167-snowbridge-circuit-breakers.md). An emergency halt that holds outbound messages uncommitted does not interact with the MMR: held messages get a leaf when they are committed after resume.
