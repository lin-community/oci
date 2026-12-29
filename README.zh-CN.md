# oci

[English](README.md) | 简体中文

纯 Lin 实现的轻量级 OCI / microVM 容器运行时与镜像解包器，采用严格无环分层 DAG 架构（`0` 导入环），直接复用 `vmm`、`tar`、`gzip`、`zstd-pure`、`s3`、`fs-bare`、`net-bare` 与 `bytes`，零重复造 VMM 或归档/压缩编解码器。需要 Lin `>=0.22.0`。

## 严格无环分层 DAG 架构（`0` 导入环）

```text
Layer 3 (门面):      oci           (src/oci.lin)
                       │
Layer 2 (运行时):    oci.runtime   (src/runtime/{rootfs_disk,manager}.lin)
                       │
          ┌────────────┴────────────┐
Layer 1:  oci.image         oci.isolation
          (src/image/{blob_store,   (src/isolation/policy.lin)
           s3_adapter,unpack}.lin)
          └────────────┬────────────┘
                       │
Layer 0 (叶子):      oci.spec      (src/spec/{error,digest,runtime_spec,image_spec}.lin)
```

- **严格零重复**：
  - 容器执行层直接复用 `lin-community/vmm`（`vmm.machine.MicroVm` 与 `vmm.backend.HypervisorBackend` DIP 契约）。
  - 根文件系统块设备直接复用 `lin-community/fs-bare`（`fs_bare.FsBare` 与 `fs_bare.BlockDevice`）。
  - 虚拟网卡挂载直接复用 `lin-community/net-bare`（`net_bare.NetDevice` 与 `net_bare.LoopbackNetDevice`）。
  - 镜像层归档与压缩编解码直接复用 `lin-community/tar`、`lin-community/gzip` 与 `lin-community/zstd-pure`。
  - S3 镜像仓对象寻址、AWS SigV4 预签名与网络传输直接复用 `lin-community/s3`。
  - 十六进制摘要编解码直接复用 `lin-community/bytes`。

## 核心特性

- **OCI Runtime Spec v1.0/1.2 与 Image Spec v1.0/1.1（`oci.spec`）**：
  - 基于 `std.json` 的完整 `OciConfig`（`ociVersion`、`root`、`process`、`mounts`、`linux` 命名空间/cgroups/rlimits/capabilities/seccomp）与 `ContainerState` JSON 编解码。
  - `ImageIndex`、`ImageManifest`、`Descriptor` 与常量时间 `sha256:` `Digest` 校验（`std.crypto.Sha256` + `std.crypto.ConstantTimeEq`）。
- **安全加固的 OCI 镜像解包器与 S3 制品仓适配器（`oci.image`）**：
  - 内容寻址 `BlobStore`、`BlobSource` 契约、跨目标 `S3BlobSourceConfig`（对象键映射与 AWS SigV4 预签名）以及 `HAS_NET` 门控的 `S3RegistryBlobSource`（封装 `s3.S3Client` 并在下载后强制执行 SHA-256 校验）。
  - 支持原始 `.tar`、`.tar.gz`（`gzip`）与 `.tar.zst`（`zstd-pure`）镜像层，完整实现 OCI 白化标记（`.wh.<name>`）与不透明目录白化（`.wh..wh..opq`）。
  - 严格抗攻击防护：拒绝 `..` 路径穿越、绝对路径、Windows 盘符/反斜杠、绝对或越界相对符号链接、符号链接祖先目录跳板攻击、摘要不匹配以及压缩体积/解压体积/条目数/单文件上限炸弹防护。
- **默认拒绝隔离策略校验器（`oci.isolation`）**：
  - 默认拒绝危险 Linux Capabilities（`CAP_SYS_ADMIN`、`CAP_SYS_PTRACE`、`CAP_SYS_MODULE`、`CAP_NET_ADMIN`、`CAP_BPF` 等）并支持白名单限制。
  - 强制只读根文件系统、`noNewPrivileges`、非 root UID/GID、必需隔离命名空间（拒绝共享宿主命名空间路径）、默认拒绝 Seccomp 策略、安全挂载检查及内存/CPU/PIDs/rlimits 配额校验。
- **MicroVM OCI 生命周期管理器（`oci.runtime`）**：
  - `ContainerManager[B, D, N]` 完整实现 `Create`、`Start`、`Step`、`State`、`Kill`、`Delete`、`List`，泛型对接任意 `HypervisorBackend`（`MockHypervisorBackend`、`hvf`、`kvm`）、`fs_bare.BlockDevice` 与 `net_bare.NetDevice`。
  - `MaterializeRootfsToFsBare` 可将解包后的 `UnpackedRootfs` 直接写入双槽位 COW `fs-bare` 块卷。

## 快速开始

```toml
[dependencies]
oci = { pkg = "lin-community/oci", version = "^0.1.2" }
vmm = { pkg = "lin-community/vmm", version = "^0.1.0" }
fs_bare = { pkg = "lin-community/fs-bare", version = "^0.1.0" }
net_bare = { pkg = "lin-community/net-bare", version = "^0.1.0" }
```

```lin
import fs_bare
import net_bare
import oci
import oci.runtime as oci_rt
import vmm

fun RunContainer(rootfs: oci.UnpackedRootfs) -> oci.ContainerState ! oci.OciError {
	let disk = try oci.MaterializeRootfsToFsBare(rootfs, oci.DEFAULT_ROOTFS_BLOCKS)
	let mac: Array[U8, 6] = [0x02u8, 0x00u8, 0x00u8, 0x10u8, 0x20u8, 0x30u8]
	let nic = oci_rt.NewContainerLoopbackNic(mac, net_bare.DEFAULT_MTU)
	let initElf = oci_rt.BuildSyntheticInitElf64(.Aarch64, vmm.DEFAULT_RAM_BASE, 0)

	var mgr = oci_rt.ContainerManager[vmm.MockHypervisorBackend, fs_bare.MemoryBlockDevice, net_bare.LoopbackNetDevice].DefaultStrict()
	var hyp = vmm.MockHypervisorBackend.New()
	let cfg = oci.OciConfig.DefaultMinimal(["/bin/init"])
	_ = try mgr.Create(oci.ContainerCreateOptions.New("app-01", "/bundles/app-01", cfg), var hyp, disk.device, nic, initElf.AsSlice())
	let runRes = try mgr.Start("app-01", 16u64)
	try mgr.Delete("app-01", false)
	.Ok(runRes.state)
}
```

## 基准测试

在 Apple Silicon（`aarch64-macos`，`Lin 0.22.0-rc.1`）上执行 `lin bench . --samples 5 --time 200ms`：

| 基准项 | `0.1.1` | `0.1.2` | 加速比 | 堆分配 (`0.1.1 -> 0.1.2`) |
| :--- | ---: | ---: | ---: | ---: |
| `BenchOciSpecParseValidate` | `51.1 us` (`24.3 MB/s`) | **`14.9 us`** (`83.2 MB/s`) | **3.43×** | `20.9 KB / 162a` -> **`3.4 KB / 50a`** |
| `BenchLayerUnpackZstd` | `57.7 us` (`6.1 MB/s`) | **`26.1 us`** (`13.5 MB/s`) | **2.21×** | `38.8 KB / 149a` -> **`23.2 KB / 51a`** |
| `BenchLayerUnpackGzip` | `65.4 us` (`5.4 MB/s`) | **`36.1 us`** (`10.1 MB/s`) | **1.81×** | `37.0 KB / 146a` -> **`19.6 KB / 47a`** |

## 跨目标验证

通过 `lin check --deny-warnings`（`0` 警告）：
- `native --include-tests`
- `--target x86_64-linux --include-tests`
- `--target x86_64-windows --include-tests`
- `--target wasm32-wasi`

## 许可证

基于 Apache License 2.0 许可协议开源，详见 [LICENSE](LICENSE)。
