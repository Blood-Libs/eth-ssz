# Changelog

All notable changes to `eth_ssz` (`Blood-Libs/eth-ssz`) are documented here.

## [0.1.0] - 2026-12-31

### Added
- **Core Types & Zero-Alloc Errors (`types.blood`):** Ethereum Consensus SSZ spec constants
  (`BYTES_PER_CHUNK`, `BITS_PER_CHUNK`, `BYTES_PER_LENGTH_OFFSET`, `MAX_MERKLE_DEPTH`,
  `MAX_UNION_VARIANTS`, `MAX_ENCODED_LENGTH`), `@derive(Copy, Eq, Hash, Show)` `SszError`
  covering all canonical wire/Merkleization failures, `Root` (`[u8; 32]`), canonical
  little-endian `U128` and `U256` (`@derive(Copy, Eq, Ord, Hash, Show)`) with checked
  arithmetic and hex parsing/formatting, plus SIMD-accelerated 32B/48B/96B chunk helpers.
- **Zero-Alloc Wire Layer (`wire.blood`):** `@derive(Copy)` `SszReader`, zero-allocation
  in-place `SliceSszWriter` with `u32 LE` offset reservation and patching, growable
  `SszWriter`, and strict canonical validators for primitives, bitfields, container offsets,
  variable-element homogeneous lists, and SSZ unions.
- **Streaming `O(log N)` SHA-256 Merkleization (`merkle.blood`):** precomputed 64-level
  `ZERO_HASHES` table (`0..=63`), zero-allocation `hash_nodes`, `mix_in_length`,
  `mix_in_selector`, direct `merkleize_2`..`merkleize_8` combinators, streaming stack
  `MerkleHasher` and `MerklePacker` (up to `2^63` virtual leaves in zero heap allocations),
  `hash_tree_root_*` helpers for all SSZ types, and `is_valid_merkle_branch` /
  `merkle_root_from_branch`.
- **Collections & Views (`collections.blood`):** owned `Bitvector` / `Bitlist` and
  zero-allocation `@derive(Copy)` wire views (`BitvectorView`, `BitlistView`,
  `U64ListView`, `FixedListView`, `VariableListView`).
- **Ethereum Consensus Containers (`consensus.blood`):** `Checkpoint`,
  `BeaconBlockHeader`, `AttestationData`, `Eth1Data`, `DepositData`, `DepositChunk`,
  `Attestation`, and zero-allocation `AttestationView` with encode, decode, and
  `hash_tree_root`.
- **Verification Suite:** 72 BIR VM tests across `ssz_tests.blood`, `merkle_tests.blood`,
  and `budget_property_tests.blood` covering official Ethereum Consensus / `ssz_rs 0.9.0`
  vectors, 6 `@budget(max_heap_allocs: 0)` proofs, 8 `std.Tape` property tests (including
  streaming `MerkleHasher` vs. full-tree reference equivalence), and 4 zero-trap fuzz suites.
