# NOTICE

`eth_ssz` (`Blood-Libs/eth-ssz`) is an independent, clean-room pure Blood
implementation of the Ethereum Consensus Simple Serialize (SSZ) canonical binary
wire format and SHA-256 Merkleization (`hash_tree_root`).

## Upstream Reference & Specification Studied

- **Project:** `ralexstokes/ssz-rs` (crate `ssz_rs` `0.9.0`, 4.63M+ downloads on crates.io,
  together with `ssz_rs_derive` `0.9.0`)
  - **Repository:** <https://github.com/ralexstokes/ssz-rs>
  - **Crates.io `ssz_rs 0.9.0` VCS SHA (`.cargo_vcs_info.json`):** `ef2bbd2cae79da5341c305f62e436b273fc11c98`
  - **Original Author / Copyright:** Alex Stokes (`<r.alex.stokes@gmail.com>`) and `ssz-rs` contributors
  - **Original License:** Dual-licensed under MIT License OR Apache License, Version 2.0 (`MIT OR Apache-2.0`)
- **Specification:** Ethereum Consensus Specification — Simple Serialize (SSZ)
  - <https://github.com/ethereum/consensus-specs/blob/dev/ssz/simple-serialize.md>

## Semantics Implemented

- **Canonical SSZ wire encoding & strict validation (`types.blood`, `wire.blood`):**
  little-endian `u8`, `u16`, `u32`, `u64`, `U128`, `U256`, strict `bool` (`0x00`/`0x01`),
  32-byte `Root`, fixed-size arrays (`48`/`96` bytes for BLS keys/signatures), fixed vs.
  variable container offset framing (`u32 LE` monotonic non-decreasing offsets, first
  offset equal to fixed part size, no gaps/overlaps/trailing bytes), `Union` selector
  validation (`0..127`, no trailing bytes after `None`), zero-allocation `SszReader` and
  `SliceSszWriter`, and growable `SszWriter`.
- **Zero-allocation streaming SHA-256 Merkleization (`merkle.blood`):** precomputed
  `ZERO_HASHES` table for depths `0..=63`, stack-only `hash_nodes`, `mix_in_length`,
  `mix_in_selector`, direct small-arity `merkleize_2`..`merkleize_8`, `O(log N)` stack
  streaming `MerkleHasher` and `MerklePacker` supporting virtual zero-subtree padding up
  to `2^63` leaves, complete `hash_tree_root_*` helpers, and `is_valid_merkle_branch`.
- **Bitfields & collections (`collections.blood`):** owned `Bitvector` / `Bitlist` and
  zero-allocation borrowed wire views (`BitvectorView`, `BitlistView`, `U64ListView`,
  `FixedListView`, `VariableListView`) with strict padding-bit and terminating sentinel-bit
  enforcement. Note: `eth_ssz`'s `Bitlist.pop()` clears the removed bit cleanly in line
  with the Ethereum Consensus SSZ Spec (fixing a subtle dirty-bit leak present in
  `ssz_rs 0.9.0`'s `Bitlist::pop()` + `as_raw_slice()`).
- **Ethereum Consensus containers (`consensus.blood`):** `Checkpoint`, `BeaconBlockHeader`,
  `AttestationData`, `Eth1Data`, `DepositData`, `DepositChunk`, `Attestation`, and
  zero-allocation `AttestationView`.

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original implementations written in Blood `v0.0.26` and licensed under the
Apache License, Version 2.0 (see `LICENSE`).
