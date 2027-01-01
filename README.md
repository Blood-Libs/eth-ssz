# `eth_ssz` — Pure Blood Zero-Alloc Ethereum Consensus SSZ & SHA-256 Merkleization

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/eth-ssz/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/eth-ssz/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-apache2.svg" alt="Apache-2.0"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/eth-ssz@v0.1.0 --name eth_ssz`
> **Docs & Benchmarks:** [blood-libs.github.io/eth-ssz/](https://blood-libs.github.io/eth-ssz/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Security & Crypto

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 1.081 ms | 5.641 ms | **Blood 5.22× faster** |
| WASM32 `Oz` gz | 10.8 KiB | 28.0 KiB | -62% |
| Native ELF / RSS | 183.6 KiB / 1888 KiB | 349.3 KiB / 2212 KiB | -47% ELF |
| LLVM Tests | 72/72 passed (1.04s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation **Ethereum Consensus Simple Serialize (SSZ)** binary wire
encoder/decoder and streaming SHA-256 Merkleization (`hash_tree_root`) library in pure
**Blood `v0.0.26`**, engineered for semantic parity against
[`ralexstokes/ssz-rs`](https://github.com/ralexstokes/ssz-rs) (`ssz_rs 0.9.0`, 4.63M+
downloads, `MIT OR Apache-2.0`) and the
[Ethereum Consensus SSZ Specification](https://github.com/ethereum/consensus-specs/blob/dev/ssz/simple-serialize.md).

## Capabilities & Scope

- **Core Types & Zero-Alloc Errors (`types.blood`):**
  - Canonical SSZ constants (`BYTES_PER_CHUNK = 32`, `BITS_PER_CHUNK = 256`,
    `BYTES_PER_LENGTH_OFFSET = 4`, `MAX_MERKLE_DEPTH = 64`, `MAX_UNION_VARIANTS = 127`).
  - Zero-allocation `@derive(Copy, Eq, Hash, Show)` `SszError` covering every canonical
    wire & Merkleization failure (`InvalidBool`, `UnexpectedEof`, `TrailingBytes`,
    `InvalidOffset`, `OutOfOrderOffset`, `MissingSentinelBit`, `NonZeroPaddingBits`,
    `ExceedsMaxLength`, `ExactLengthMismatch`, `InvalidBound`, `InvalidUnionSelector`,
    `BufferTooSmall`, `MaxEncodedLengthReached`, `DepthOverflow`, `InvalidHex`).
  - `Root` (`[u8; 32]` Merkle node / `Bytes32`), `U128`, and `U256`
    (`@derive(Copy, Eq, Ord, Hash, Show)`) with canonical little-endian SSZ wire codec,
    checked arithmetic, hex parsing/formatting, and `hash_tree_root`.
- **Zero-Alloc Wire Reader & Writers (`wire.blood`):**
  - `SszReader` (`@derive(Copy)` over `[u8]`): strict `read_bool`, `read_u8`/`u16`/`u32`/
    `u64`/`u128`/`u256`, `read_bytes_32`/`48`/`96`, `read_root`, `read_fixed_bytes`,
    `read_offset`, `read_union_selector`, `validate_bitvector`, `validate_bitlist`,
    `slice_range`, and `finish()`.
  - `SliceSszWriter` (`@derive(Copy)` writing into caller `mut [u8]`) with `reserve_offset`
    and in-place `u32 LE` `patch_offset` / `patch_offset_here` in **0 heap allocations**.
  - Growable `SszWriter` (backed by `std.bytes.Bytes`) with matching API.
  - Strict standalone validators for container offset tables (`validate_container_offsets`),
    variable-element homogeneous lists (`validate_variable_list_offsets`), bitfields, and
    unions.
- **Streaming `O(log N)` Stack SHA-256 Merkleization (`merkle.blood`):**
  - Precomputed 64-level `ZERO_HASHES` table (`depths 0..=63`, 2,048 bytes).
  - Stack-only `hash_nodes`, `mix_in_length`, `mix_in_selector`, and zero-overhead
    small-arity combinators `merkleize_2`..`merkleize_8` built on hardware-accelerated
    `std.crypto.sha256_into`.
  - Streaming `MerkleHasher` and `MerklePacker`: computes `merkleize(chunks, limit)` up to
    `2^63` virtual leaves in `O(log N)` stack space with **0 heap allocations** (no
    `Vec<[u8; 32]>` materialization), plus a compact 8-level fast path for small lists
    (`<= 128` chunks).
  - Complete `hash_tree_root_*` helpers and Merkle proof verification
    (`is_valid_merkle_branch`, `merkle_root_from_branch`).
- **Bitfields & Homogeneous Views (`collections.blood`):**
  - Owned `Bitvector` / `Bitlist` (`get`, `set`, `push`, `pop`, `encode_into`,
    `to_ssz_bytes`, `hash_tree_root`).
  - Zero-allocation `@derive(Copy)` wire views: `BitvectorView`, `BitlistView`,
    `U64ListView`, `FixedListView`, `VariableListView`.
- **Ethereum Consensus Spec Containers (`consensus.blood`):**
  - Ready-to-use `Checkpoint`, `BeaconBlockHeader`, `AttestationData`, `Eth1Data`,
    `DepositData`, `DepositChunk`, `Attestation`, and zero-allocation `AttestationView`
    with canonical encode, strict decode, and exact Ethereum Consensus `hash_tree_root`.

## Design Highlights

- **Pure & freestanding:** `caps: []`, `0 unsafe`, `0 extern service`, **0 external
  dependencies** (`std` only) — compiles identically on native LLVM, BIR VM, and freestanding
  `wasm32-unknown-unknown` (`0` host imports).
- **Proven zero-allocation hot paths (`@budget(max_heap_allocs: 0)`):** primitive/container
  wire encode & decode, bitfield/list views, streaming `MerkleHasher` (verified up to
  depth `63` / `2^63` virtual leaves), `MerklePacker`, Merkle branch verification, and
  full Ethereum Consensus container decode + `hash_tree_root` + re-encode all pass
  `@budget(max_heap_allocs: 0)` verification.
- **Verified & fuzz-hardened:** 72 BIR VM tests (`0 failed`, `0 refused`, `0 lint findings`)
  porting official Ethereum Consensus Spec and `ssz_rs 0.9.0` test vectors, 6
  `@budget(max_heap_allocs: 0)` proofs, 8 `std.Tape` property tests (including streaming
  `MerkleHasher` vs. naive full-tree reference equivalence and Merkle branch proof
  round-trips), and 4 zero-trap fuzz suites.

## Installation

Add `eth_ssz` to your `package.blood`:

```blood
Package {
    name: "my_app"
    src: "."
    deps: [
        Dep { name: "eth_ssz", git: "https://github.com/Blood-Libs/eth-ssz", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Consensus Container Decode, Merkleize & Re-Encode

```blood
let hdr: eth_ssz.BeaconBlockHeader = eth_ssz.BeaconBlockHeader {
    slot: 1000u64,
    proposer_index: 7u64,
    parent_root: eth_ssz.Root.from_bytes([0x11u8; 32]),
    state_root: eth_ssz.Root.from_bytes([0x22u8; 32]),
    body_root: eth_ssz.Root.from_bytes([0x33u8; 32]),
}

let buf: [u8; 128] = [0u8; 128]
let w: eth_ssz.SliceSszWriter = eth_ssz.SliceSszWriter.new()
hdr.encode_into(mut w, mut buf)?
let decoded: eth_ssz.BeaconBlockHeader = eth_ssz.BeaconBlockHeader.decode(buf[0u64..w.written_len()])?
assert decoded == hdr

let root: [u8; 32] = decoded.hash_tree_root()
assert eth_ssz.bytes_to_hex(root) == "0xfd6b385f95dd5e07f39f3e884830c7e6331406d7bcd9a01ea6b0968cc3a1fbe8"
```

### Streaming `O(log N)` Zero-Alloc `MerkleHasher`

```blood
let h: eth_ssz.MerkleHasher = eth_ssz.MerkleHasher.new()
let i: u64 = 0u64
while i < 70u64 {
    h.push_chunk([1u8; 32])
    i += 1u64
}
// 70 chunks padded virtually to 2^63 leaves in 0 heap allocations:
let root: [u8; 32] = h.finish_with_limit(1u64 << 63u64)?
assert eth_ssz.bytes_to_hex(root) == "0x9317695d95b5a3b46e976b5a9cbfcfccb600accaddeda9ac867cc9669b862979"
```

## Parity & Coverage vs Upstream `ssz_rs 0.9.0`

| Capability | Upstream `ssz_rs 0.9.0` | `eth_ssz` `v0.1.0` |
|---|---|---|
| Basic types (`bool`, `u8`..`u64`, `U128`, `U256`, `Root`/`Node`) | Yes | Yes (`@derive(Copy, Eq, Ord, Hash, Show)`, zero-alloc) |
| Strict canonical wire decoding (offsets, bools, padding, sentinel) | Yes | Yes (`SszReader`, `validate_*`, zero-alloc) |
| Fixed & variable containers with `u32 LE` offset framing | Yes (`#[derive(SimpleSerialize)]`) | Yes (`SliceSszWriter` / `SszWriter` in-place offset patching + Consensus containers) |
| `Bitvector<N>` & `Bitlist<N>` | Yes (note: `Bitlist::pop` dirty-bit bug in `0.9.0`) | Yes (owned + zero-alloc `BitvectorView` / `BitlistView`; `pop()` clears bit cleanly) |
| `Vector<T, N>` & `List<T, N>` (fixed & variable elements) | Yes | Yes (`U64ListView`, `FixedListView`, `VariableListView`, `hash_tree_root_*`) |
| `Union` / `Option` selector wire & `mix_in_selector` | Yes | Yes |
| SHA-256 Merkleization (`pack`, `merkleize`, `mix_in_length`, `ZERO_HASHES[0..=63]`) | Yes (heap `Vec` layers) | Yes (streaming `O(log N)` stack `MerkleHasher` / `MerklePacker`, `@budget(max_heap_allocs: 0)`) |
| Merkle branch proof verification (`is_valid_merkle_branch`) | Yes | Yes (`is_valid_merkle_branch` + `merkle_root_from_branch`) |
| Ethereum Consensus containers (`Checkpoint`, `BeaconBlockHeader`, `Attestation*`, `Eth1Data`, `DepositData`) | User-derived | Built-in (`consensus.blood`) |
| `serde` / JSON hex serialization | Optional feature | Out of scope (pure core, zero external deps; `bytes_to_hex` / `parse_hex_32` included) |

## Known Limitations

- Blood `v0.0.26` does not have Rust-style procedural derive macros (`#[derive(SimpleSerialize)]`);
  custom user containers compose cleanly with `SszReader`, `SliceSszWriter.reserve_offset` /
  `patch_offset_here`, and `merkleize_2`..`merkleize_8` / `MerkleHasher` (as demonstrated in
  `consensus.blood`), and all core Ethereum Consensus types are provided out of the box.
- Optional `serde` / JSON integration is omitted to keep `eth_ssz` 100% dependency-free
  (`std` only).

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `ssz_rs` 0.9.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`15792600919049549501`), ABBA interleaving, and `5×` liveness gates. Full harness and all 290 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 286-eth-ssz Benchmark Workload (Ethereum Consensus SSZ Decode, SHA-256 Merkleization & Re-Encode)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 1.081 ms/call | 5.641 ms/call | **Blood 5.22× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1888 KiB | 2212 KiB | -15% |
| **Native ELF binary** (stripped release) | 183.6 KiB | 349.3 KiB | -47% |
| **Release build time** (cold) | 2.5s | 6.2s | 2.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 5.077 ms/call | 10.693 ms/call | **Blood 2.11× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 26.7 KiB / **11.8 KiB** | 65.6 KiB / 25.4 KiB | -54% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 20.9 KiB / **10.8 KiB** | 65.5 KiB / 28.0 KiB | -62% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=72 executed=72 passed=72 failed=0 skipped=0 refused=0` (1.04s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 5.22× faster natively** (`1.081 ms` vs `5.641 ms`) and **Blood is 2.11× faster in WASM32** (-62% `Oz` gz), with `0 unsafe`, `caps: []`, -47% native ELF, and -15% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## Credits & License

- Licensed under the **Apache License, Version 2.0** (see [`LICENSE`](LICENSE)).
- Upstream attribution and specification notes are documented in [`NOTICE.md`](NOTICE.md).
