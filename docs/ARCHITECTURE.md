# Architecture — `oci` (`0.1.4`)

Pure-Lin lightweight OCI / microVM container runtime and image unpacker built as a strictly acyclic layered DAG (`lin >= 0.22.0`, Apache-2.0, zero FFI, zero duplicated VMM or archive/compression codecs).

## 1. Layered Acyclic DAG (`0` Import Cycles)

```text
Layer 3 (Facade):
  src/oci.lin                      Root package facade re-exporting spec, image, isolation & runtime APIs
          │
Layer 2 (MicroVM Container Runtime):
  src/runtime/manager.lin          ContainerManager[B, D, N] (Create, Start, Step, State, Kill, Delete, List)
  src/runtime/rootfs_disk.lin      MaterializeRootfsToFsBare, BuildSyntheticInitElf64, NewContainerLoopbackNic
          │
     ┌────┴────┐
Layer 1 (Image Unpacking & Default-Deny Isolation):
  src/image/blob_store.lin         Content-addressable BlobStore & BlobSource trait
  src/image/s3_adapter.lin         S3BlobSourceConfig (SigV4) & HAS_NET-gated S3RegistryBlobSource
  src/image/unpack.lin             OCI layer unpacker (.tar, .tar.gz, .tar.zst), whiteout (.wh.*) overlays
  src/image/unpack_path.lin        Hardened path normalization & anti-traversal / symlink-pivot checks
  src/isolation/policy.lin         Default-deny capabilities, seccomp, non-root, RO rootfs & namespace policy
     └────┬────┘
          │
Layer 0 (Leaf Spec & Digest Codecs):
  src/spec/error.lin               OciError & error kinds
  src/spec/digest.lin              Constant-time sha256: Digest verification (std.crypto)
  src/spec/image_spec.lin          OCI Image Spec v1.0/1.1 (ImageIndex, ImageManifest, Descriptor)
  src/spec/runtime_spec.lin        OCI Runtime Spec v1.0/1.2 (OciConfig, ContainerState)
  src/spec/runtime_json.lin        JSON serialization/deserialization helpers
  src/spec/runtime_cursor.lin      Streaming JSON cursor primitives
  src/spec/runtime_stream_core.lin Streaming parser for core OCI runtime config sections
  src/spec/runtime_stream_linux.lin Streaming parser for Linux namespaces, cgroups, rlimits, capabilities, seccomp
```

External pure-Lin dependencies (`lin.toml`, zero duplication):
- `lin-community/vmm ^0.1.0` (`vmm.machine.MicroVm` & `vmm.backend.HypervisorBackend` DIP)
- `lin-community/fs-bare ^0.1.0` (`FsBare` dual-slot COW rootfs disk & `BlockDevice`)
- `lin-community/net-bare ^0.1.0` (`NetDevice` & `LoopbackNetDevice`)
- `lin-community/tar ^0.2.1`, `lin-community/gzip ^0.3.1`, `lin-community/zstd-pure ^0.2.4` (layer codecs)
- `lin-community/s3 ^0.3.1` (S3 registry mirror addressing, SigV4 presigning & blob fetch)
- `lin-community/bytes ^0.3.6` (hex digest encoding/decoding)

## 2. Core Contracts & Invariants

1. **Zero-Duplication DIP Architecture**:
   - `ContainerManager[B, D, N]` is parameterized over any `vmm.backend.HypervisorBackend` (`MockHypervisorBackend`, `kvm`, `hvf`), `fs_bare.BlockDevice`, and `net_bare.NetDevice`, keeping `oci` 100% pure Lin across native Linux/macOS/Windows and `wasm32-wasi`.
2. **Hardened Layer Unpacking (`oci.image`)**:
   - Verifies every blob digest in constant time (`std.crypto.Sha256` + `std.crypto.ConstantTimeEq`) before unpacking.
   - Implements OCI whiteout (`.wh.<name>`) and opaque directory (`.wh..wh..opq`) overlay semantics across `.tar`, `.tar.gz`, and `.tar.zst`.
   - Rejects `..` traversal, absolute paths, Windows drive letters/backslashes, absolute or escaping relative symlinks, symlink-ancestor directory pivots, and decompression bombs (bounded compressed/uncompressed bytes, entry count, and file size).
3. **Default-Deny Isolation Policy (`oci.isolation`)**:
   - `DefaultStrict()` rejects dangerous Linux capabilities (`CAP_SYS_ADMIN`, `CAP_SYS_PTRACE`, `CAP_SYS_MODULE`, `CAP_NET_ADMIN`, `CAP_BPF`, etc.), enforces read-only rootfs, `noNewPrivileges`, non-root UID/GID, isolated namespaces (blocking host namespace paths), default-deny seccomp profiles, mount hygiene, and bounded memory/CPU/PIDs/rlimits.

## 3. Failure & Degradation Behavior

| Failure Mode | Contract & Error Surface |
| :--- | :--- |
| Digest mismatch on local or S3-fetched blob | Rejected before unpack/store commit (`OciError`) |
| Path traversal, escaping symlink, or symlink-ancestor pivot in layer tar | Unpack aborted immediately; no escaping entry materialized |
| Compressed/uncompressed size or entry count exceeds unpack cap | Fails closed prior to OOM decompression bomb |
| Privileged capability, root UID, host namespace path, or missing seccomp | Denied by `oci.isolation` policy before `ContainerManager.Create` boots VM |
| Non-networked targets (`wasm32-wasi`) | `S3RegistryBlobSource` gated behind `HAS_NET`; `BlobStore`, `S3BlobSourceConfig`, unpack, isolation, and mock VMM lifecycle remain available |

## 4. Non-Goals & Known Boundaries

- Pure-Lin container spec, hardened unpacker, policy validator, and `vmm`-backed microVM lifecycle orchestrator — does **not** invoke Linux kernel `clone`/`pivot_root`/`cgroups` syscalls directly (hardware hypervisor ioctls live in external FFI backends implementing `vmm.backend.HypervisorBackend`).
- Registry transport currently integrates S3-compatible blob mirrors (`lin-community/s3`); full OCI Distribution Spec v1.1 Docker Registry v2 OAuth2/Bearer pull client is not bundled yet.
- Cross-target verified via `lin check --deny-warnings` across native, `x86_64-linux`, `x86_64-windows`, and `wasm32-wasi`.
