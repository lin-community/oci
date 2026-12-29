# oci-runtime

English | [简体中文](README.zh-CN.md)

Pure-Lin lightweight OCI / microVM container runtime and image unpacker organized as a strictly acyclic layered DAG (`0` import cycles), reusing `vmm`, `tar`, `gzip`, `zstd-pure`, `s3`, `fs-bare`, `net-bare`, and `bytes` with zero duplicated VMM or archive/compression codecs. Requires Lin `>=0.22.0`.

## Layered Acyclic DAG Architecture (`0` Import Cycles)

```text
Layer 3 (facade):    oci_runtime           (src/oci_runtime.lin)
                       │
Layer 2 (runtime):   oci_runtime.runtime   (src/runtime/{rootfs_disk,manager}.lin)
                       │
          ┌────────────┴────────────┐
Layer 1:  oci_runtime.image         oci_runtime.isolation
          (src/image/{blob_store,   (src/isolation/policy.lin)
           s3_adapter,unpack}.lin)
          └────────────┬────────────┘
                       │
Layer 0 (leaf):      oci_runtime.spec      (src/spec/{error,digest,runtime_spec,image_spec}.lin)
```

- **Zero Duplication**:
  - Container execution directly reuses `lin-community/vmm` (`vmm.machine.MicroVm` & `vmm.backend.HypervisorBackend` DIP).
  - Rootfs block storage directly reuses `lin-community/fs-bare` (`fs_bare.FsBare` & `fs_bare.BlockDevice`).
  - Virtual NIC attachment directly reuses `lin-community/net-bare` (`net_bare.NetDevice` & `net_bare.LoopbackNetDevice`).
  - Layer archive & compression codecs directly reuse `lin-community/tar`, `lin-community/gzip`, and `lin-community/zstd-pure`.
  - Registry mirror blob addressing, AWS SigV4 presigning, and networked object transport directly reuse `lin-community/s3`.
  - Hex digest encoding/decoding reuses `lin-community/bytes`.

## Features

- **OCI Runtime Spec v1.0/1.2 & Image Spec v1.0/1.1 (`oci_runtime.spec`)**:
  - Full `OciConfig` (`ociVersion`, `root`, `process`, `mounts`, `linux` namespaces/cgroups/rlimits/capabilities/seccomp) and `ContainerState` JSON codec via `std.json`.
  - `ImageIndex`, `ImageManifest`, `Descriptor`, and constant-time `sha256:` `Digest` verification (`std.crypto.Sha256` + `std.crypto.ConstantTimeEq`).
- **Hardened OCI Image Unpacker & S3 Blob Mirror (`oci_runtime.image`)**:
  - Content-addressable `BlobStore` + `BlobSource` trait + `S3BlobSourceConfig` (cross-target addressing & SigV4 presigning) + `HAS_NET`-gated `S3RegistryBlobSource` (`s3.S3Client`) enforcing post-download SHA-256 verification.
  - Supports raw `.tar`, `.tar.gz` (`gzip`), and `.tar.zst` (`zstd-pure`) layers with OCI whiteout (`.wh.<name>`) and opaque directory (`.wh..wh..opq`) overlay semantics.
  - Strict security guards: rejects `..` traversal, absolute paths, Windows drive letters/backslashes, absolute or escaping relative symlinks, symlink-ancestor directory pivots, digest mismatches, and compressed/uncompressed/entry-count/file-size decompression bomb caps.
- **Default-Deny Isolation Validator (`oci_runtime.isolation`)**:
  - Denies dangerous capabilities (`CAP_SYS_ADMIN`, `CAP_SYS_PTRACE`, `CAP_SYS_MODULE`, `CAP_NET_ADMIN`, `CAP_BPF`, etc.) with capability allowlisting.
  - Enforces read-only rootfs, `noNewPrivileges`, non-root UID/GID, required isolated namespaces (rejecting host namespace paths), default-deny seccomp profiles, mount hygiene, and bounded memory/CPU/PIDs/rlimits.
- **MicroVM OCI Lifecycle Manager (`oci_runtime.runtime`)**:
  - `ContainerManager[B, D, N]` implementing `Create`, `Start`, `Step`, `State`, `Kill`, `Delete`, and `List` over any `HypervisorBackend` (`MockHypervisorBackend`, `hvf`, `kvm`), `fs_bare.BlockDevice`, and `net_bare.NetDevice`.
  - `MaterializeRootfsToFsBare` populates a formatted `fs-bare` dual-slot COW rootfs disk directly from `UnpackedRootfs`.

## Usage

```toml
[dependencies]
oci_runtime = { pkg = "lin-community/oci-runtime", version = "^0.1.0" }
vmm = { pkg = "lin-community/vmm", version = "^0.1.0" }
fs_bare = { pkg = "lin-community/fs-bare", version = "^0.1.0" }
net_bare = { pkg = "lin-community/net-bare", version = "^0.1.0" }
```

```lin
import fs_bare
import net_bare
import oci_runtime
import oci_runtime.runtime as oci_rt
import vmm

fun RunContainer(rootfs: oci_runtime.UnpackedRootfs) -> oci_runtime.ContainerState ! oci_runtime.OciError {
	let disk = try oci_runtime.MaterializeRootfsToFsBare(rootfs, oci_runtime.DEFAULT_ROOTFS_BLOCKS)
	let mac: Array[U8, 6] = [0x02u8, 0x00u8, 0x00u8, 0x10u8, 0x20u8, 0x30u8]
	let nic = oci_rt.NewContainerLoopbackNic(mac, net_bare.DEFAULT_MTU)
	let initElf = oci_rt.BuildSyntheticInitElf64(.Aarch64, vmm.DEFAULT_RAM_BASE, 0)

	var mgr = oci_rt.ContainerManager[vmm.MockHypervisorBackend, fs_bare.MemoryBlockDevice, net_bare.LoopbackNetDevice].DefaultStrict()
	var hyp = vmm.MockHypervisorBackend.New()
	let cfg = oci_runtime.OciConfig.DefaultMinimal(["/bin/init"])
	_ = try mgr.Create(oci_runtime.ContainerCreateOptions.New("app-01", "/bundles/app-01", cfg), var hyp, disk.device, nic, initElf.AsSlice())
	let runRes = try mgr.Start("app-01", 16u64)
	try mgr.Delete("app-01", false)
	.Ok(runRes.state)
}
```

## Benchmarks

Measured with `lin bench --samples 3 --time 150ms .` on `aarch64-macos` (`lin 0.22.0-dev`):

| Benchmark | Median | Mean | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchOciSpecParseValidate` | `62.5 us` | `60.3 us` | `19.9 MB/s` | `20.8 KB` | `161` |
| `BenchLayerUnpackGzip` | `80.6 us` | `104.2 us` | `4.3 MB/s` | `37.1 KB` | `146` |
| `BenchLayerUnpackZstd` | `72.1 us` | `71.1 us` | `4.9 MB/s` | `40.0 KB` | `175` |

## Cross-Target Verification

Passes `lin check --deny-warnings` (`0` warnings) across:
- `native --include-tests`
- `--target x86_64-linux`
- `--target aarch64-linux`
- `--target wasm32-wasi`

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE).
