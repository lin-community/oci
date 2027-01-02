# Roadmap — `oci`

Target ecosystem tier: **Tier 2 Cloud-Native Container Runtime & Image Unpacker** (Pure-Lin OCI Spec + MicroVM Lifecycle).

## Maturity Tiers & Exit Criteria

| Stage | Target Grade | Exit Criteria |
| :--- | :---: | :--- |
| **Stage 1 (Current `0.1.4`)** | **A** | Acyclic 4-layer DAG (`oci.spec` -> `oci.image`/`oci.isolation` -> `oci.runtime` -> `oci`), OCI Runtime v1.0/1.2 & Image v1.0/1.1 codecs, hardened `.tar`/`.tar.gz`/`.tar.zst` + whiteout unpacker, constant-time SHA-256 verification, S3 blob mirror adapter, default-deny isolation validator, `ContainerManager[B, D, N]` over `vmm`/`fs-bare`/`net-bare`, cross-target `lin check --deny-warnings` (`native`, `x86_64-linux`, `x86_64-windows`, `wasm32-wasi`), clean `lin test --no-cache` (`def`, `--opt speed`, `--race`), and Tier 2 docs suite. |
| **Stage 2 (`0.2.x` Distribution Pull & Hardware Backends)** | **A+** | OCI Distribution Spec v1.1 HTTP registry client (`WWW-Authenticate` Bearer token flow, manifest/index resolution, multi-arch platform matching), `oci-layout` directory loader, and end-to-end microVM boot tests wired to live `kvm` (Linux) / `hvf` (macOS) `HypervisorBackend` adapters. |
| **Stage 3 (`0.3.x` Production MicroVM Runtime)** | **S** | Read-only shared base layer caching with per-container COW overlays in `fs-bare`, OCI lifecycle hooks & structured audit logging, seccomp-BPF filter compilation checks, and sustained multi-container Linux boot/teardown soak. |

## Prerequisites & Upstream Dependencies

- `lin-community/vmm` (`HypervisorBackend` DIP contract & `MicroVm`, compatible with `0.3.0` upgrade path)
- `lin-community/fs-bare`, `lin-community/net-bare` (storage and virtual NIC layers)
- `lin-community/tar`, `lin-community/gzip`, `lin-community/zstd-pure`, `lin-community/s3`, `lin-community/bytes`

## Tracked Work Items

1. **OCI Distribution Spec v1.1 Client**: Implement registry v2 manifest/blob pull with Bearer auth challenge handling and strict digest verification alongside the existing S3 mirror adapter.
2. **Align `vmm` Dependency Range**: Track `vmm >= 0.3.0` SMP / VirtIO MMIO v2 features while maintaining zero breaking changes in `oci`.
3. **Live Hardware Hypervisor E2E**: Add optional integration harness running real Linux initramfs/rootfs images through `ContainerManager` on KVM (`x86_64-linux` / `aarch64-linux`) and HVF (`aarch64-macos`).
4. **CLI Bundle Runner (`cmd/oci`)**: Optional thin CLI exposing `create`, `start`, `state`, `kill`, `delete`, and `unpack` over local OCI bundles.
