# kernel_samsung_sm8750

面向高通骁龙 8 Elite（SM8750）三星 Galaxy S25 系列的自定义 GKI 内核，基于 Google ACK `android15-6.6`（`6.6.161` / KMI `8`），**仅维护 KernelSU 官方 LKM 模式**。

## 支持机型

| 机型 | 型号 | 代号 |
| :--- | :--- | :--- |
| Galaxy S25 | SM-S931 | `pa1q` |
| Galaxy S25+ | SM-S936 | `pa2q` |
| Galaxy S25 Ultra | SM-S938 | `pa3q` |
| Galaxy S25 Edge | SM-S937 | `psq` |

## 内置特性

- **KernelSU 官方 LKM**：内置 `KPROBES` / `KRETPROBES` / `KALLSYMS`，不内置任何 Root 实现，刷入后配合官方 KernelSU 管理器加载 LKM 即可。
- **Re:Kernel 11.6**：官方 Generic Netlink 通信，支持墓碑/冻结器联动。
- **Baseband-guard**：基带分区写保护（LSM 钩子）。
- **快充温度 Hook**：`/proc/yucca_fast_charge`（默认 `0` 关闭，写入 `1` 开启，安全上限 `45.0°C`）。
- **NTSync**：`/dev/ntsync`，供 Wine / Proton / 容器同步使用。
- **Droidspaces 容器支持**：`SYSVIPC`（KABI 槽位兼容）、`POSIX_MQUEUE`、`IPC_NS`、`PID_NS`、`DEVTMPFS`。
- **网络与文件系统**：默认 `FQ + BBR`、`IPv6 NAT`、`ipset`（含 `xt_set`）、`xt_HL`、`NTFS3`、`TMPFS` xattr / ACL / inode64。

## 编译与产物

使用配套工具链 `clang-r510928`：

```bash
./build.sh lkm --pack
```

构建完成后在 `out/lkm/` 下同时生成：
- **AnyKernel3 刷机包**：`SM8750_LKM_*.zip`（启用 `do.devicecheck=1`）
- **三星 v4 内核镜像**：`SM8750_LKM_*_boot.img`（kernel-only + `SEANDROIDENFORCE`，可直接刷入 `boot` 分区）

仓库内已配置独立的 GitHub Actions 工作流（`.github/workflows/build.yml`），支持手动触发构建。

## 许可

GPL-2.0。基于 Google ACK `android15-6.6` 与三星 SM8750 开源内核树维护。
