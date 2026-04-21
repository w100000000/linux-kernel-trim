# 各子系统裁剪指南

按子系统分类的 Kconfig 选项详解，包含依赖链、典型体积影响和移除判据。

## 目录

- [网络](#网络)
- [文件系统](#文件系统)
- [设备驱动](#设备驱动)
- [调试与追踪](#调试与追踪)
- [安全](#安全)
- [多媒体](#多媒体)
- [内核核心功能](#内核核心功能)
- [压缩与优化](#压缩与优化)

---

## 网络

### 完全移除网络栈（离线传感器、无网络设备）

```
# CONFIG_NET is not set
```

单个选项关闭整个网络栈（~500KB-1MB 节省）。仅适用于真正无网络的设备。

### IPv6

```
# CONFIG_IPV6 is not set
```

设备仅用 IPv4 时可安全移除，节省 ~100-150KB。注意部分用户空间假设有 AF_INET6 socket 支持（systemd、部分网络管理器）。

### 无线

| 配置项 | 控制内容 | 体积影响 |
|--------|---------|----------|
| CONFIG_WIRELESS | 无线扩展（旧 API） | ~20KB |
| CONFIG_CFG80211 | 现代 WiFi 配置框架 | ~150KB |
| CONFIG_MAC80211 | 软件 MAC 层（多数 WiFi 驱动需要） | ~300KB |
| CONFIG_BT | 蓝牙协议栈 | ~200-400KB |
| CONFIG_BT_BREDR | 经典蓝牙 | ~150KB（BT 内） |
| CONFIG_BT_LE | 低功耗蓝牙 | ~100KB（BT 内） |
| CONFIG_NFC | NFC 子系统 | ~50KB |

无 WiFi 芯片则关闭 CFG80211 + MAC80211 + 所有 wifi 驱动。无蓝牙则整体关闭 CONFIG_BT。

### 不常用协议（几乎总是可安全移除）

```
# CONFIG_HAMRADIO is not set          # 业余无线电
# CONFIG_CAN is not set               # CAN 总线（车载保留！）
# CONFIG_ISDN is not set              # ISDN
# CONFIG_ATM is not set               # ATM 网络
# CONFIG_DECNET is not set            # DECnet
# CONFIG_ECONET is not set            # Econet
# CONFIG_PHONET is not set            # Nokia Phonet
# CONFIG_IEEE802154 is not set        # 低速 WPAN（Zigbee/Thread 保留！）
# CONFIG_BATMAN_ADV is not set        # B.A.T.M.A.N. mesh
# CONFIG_OPENVSWITCH is not set       # Open vSwitch
# CONFIG_BRIDGE is not set            # 以太网桥接（Docker/容器保留）
```

### Netfilter / iptables

```
# CONFIG_NETFILTER is not set
```

无防火墙或 NAT 需求则关闭，节省 ~100-200KB。

如果保留 netfilter 但精简：
- 不需要有状态防火墙则移除 CONFIG_NF_CONNTRACK
- 移除未用的 table/match 模块
- 只保留 CONFIG_NETFILTER_XTABLES + 实际需要的 matches/targets

---

## 文件系统

### 常见可移除文件系统

| 配置项 | 文件系统 | 保留条件 | 体积 |
|--------|---------|----------|------|
| CONFIG_EXT2_FS | ext2 | 仅遗留系统 | ~80KB |
| CONFIG_EXT3_FS | ext3 | 有 ext4 则不需要 | ~0（薄封装） |
| CONFIG_BTRFS_FS | btrfs | 桌面/服务器 | ~200KB |
| CONFIG_XFS_FS | XFS | 服务器负载 | ~300KB |
| CONFIG_NTFS_FS | NTFS（只读） | Windows USB 存储 | ~80KB |
| CONFIG_FAT_FS | FAT12/16/32 | SD 卡、U 盘 | ~60KB |
| CONFIG_VFAT_FS | VFAT（长文件名） | 通常配合 FAT | ~10KB |
| CONFIG_FUSE_FS | FUSE | 用户空间文件系统 | ~30KB |
| CONFIG_NFS_FS | NFS 客户端 | 网络启动/调试阶段保留 | ~150KB |
| CONFIG_CIFS | SMB/CIFS | Windows 文件共享 | ~200KB |
| CONFIG_JFFS2_FS | JFFS2 | 裸 NOR Flash | ~80KB |
| CONFIG_UBIFS_FS | UBIFS | 裸 NAND Flash | ~100KB |
| CONFIG_SQUASHFS | squashfs | 只读 rootfs（常见） | ~50KB |
| CONFIG_OVERLAYFS_FS | overlayfs | squashfs 上的读写层 | ~30KB |
| CONFIG_TMPFS | tmpfs | 几乎总是需要（/tmp, /run） | ~20KB |
| CONFIG_PROC_FS | procfs | 几乎总是需要 | ~50KB |
| CONFIG_SYSFS | sysfs | 几乎总是需要 | ~40KB |

策略：只保留 rootfs 和数据分区实际使用的文件系统，加上 proc/sys/tmp。

### 可审查的伪文件系统

```
# CONFIG_HUGETLBFS is not set          # 大页（服务器特性）
# CONFIG_CONFIGFS_FS is not set        # 仅 USB gadget configfs 或 NVME target 使用
# CONFIG_EFIVARFS_FS is not set        # EFI 变量（仅 x86 UEFI）
```

---

## 设备驱动

### 策略

设备树（`.dts` / `.dtsi`）是最好的参照：

```bash
# 找到板级设备树中所有 compatible 字符串
dtc -I dts -O dts <board>.dts | grep "compatible" | sort -u
# 然后查哪些驱动匹配这些 compatible
grep -rl "compatible_string" drivers/
```

设备树中 compatible 没有引用的驱动都是移除候选（平台无关驱动除外）。

### 显示 / GPU（无屏设备）

```
# CONFIG_DRM is not set                # 整个 DRM/GPU 子系统（~300-500KB）
# CONFIG_FB is not set                 # 遗留 framebuffer
# CONFIG_VGA_CONSOLE is not set        # VGA 文本控制台
# CONFIG_FRAMEBUFFER_CONSOLE is not set
# CONFIG_LOGO is not set               # 启动 Logo
# CONFIG_BACKLIGHT_CLASS_DEVICE is not set
```

### 声音（无音频）

```
# CONFIG_SOUND is not set              # 整个 ALSA + 声音子系统（~100-300KB）
```

### USB（无 USB 口）

```
# CONFIG_USB_SUPPORT is not set        # 整个 USB 栈（~100-200KB）
# CONFIG_USB is not set                # USB 主机
# CONFIG_USB_GADGET is not set         # USB 设备/gadget
```

保留 USB 但精简时：关闭除板上 SoC 控制器（EHCI/OHCI/XHCI/DWC2/DWC3/MUSB）外的所有 host 驱动。关闭未用的 class 驱动（CONFIG_USB_STORAGE、CONFIG_USB_HID、CONFIG_USB_ACM 等）。

### 输入设备

```
# CONFIG_INPUT_MOUSEDEV is not set     # 无鼠标
# CONFIG_INPUT_JOYDEV is not set       # 无游戏手柄
# CONFIG_INPUT_KEYBOARD is not set     # 无键盘（GPIO 按键保留！）
# CONFIG_INPUT_TOUCHSCREEN is not set  # 无触摸屏
```

### 硬件监控 / 杂项

```
# CONFIG_HWMON is not set              # 硬件监控（温度传感器、风扇）
# CONFIG_THERMAL is not set            # 温控管理（注意——SoC 可能需要）
# CONFIG_WATCHDOG is not set           # 看门狗（嵌入式通常保留！）
# CONFIG_RTC_CLASS is not set          # RTC（通常保留）
```

### PCI（多数嵌入式 SoC 没有 PCI）

```
# CONFIG_PCI is not set                # 节省显著空间（~50KB + 所有 PCI 驱动）
```

---

## 调试与追踪

量产构建中 ROI 最高的移除项——开发阶段的调试基础设施经常被遗留。

### 量产必须移除

```
# CONFIG_DEBUG_INFO is not set         # DWARF 调试信息（ELF 省数 MB）
# CONFIG_DEBUG_FS is not set           # debugfs 挂载（~30KB）
# CONFIG_FTRACE is not set             # 函数跟踪器（~100-200KB）
# CONFIG_KPROBES is not set            # 动态探针（~30KB）
# CONFIG_PROFILING is not set          # 性能分析支持
# CONFIG_STACKTRACE is not set         # 栈回溯支持
# CONFIG_DEBUG_KERNEL is not set       # 很多调试选项的总开关
# CONFIG_DETECT_HUNG_TASK is not set   # 挂起任务检测
# CONFIG_DEBUG_PREEMPT is not set      # 抢占调试
# CONFIG_DEBUG_MUTEXES is not set
# CONFIG_DEBUG_SPINLOCK is not set
# CONFIG_DEBUG_ATOMIC_SLEEP is not set
# CONFIG_DEBUG_LIST is not set
# CONFIG_PROVE_LOCKING is not set      # 锁依赖检查（非常昂贵！）
# CONFIG_MAGIC_SYSRQ is not set        # Magic SysRq 键（~10KB）
# CONFIG_KALLSYMS is not set           # 内核符号表（~100-500KB！）。移除后 oops 不可读，但节省可观。
```

### printk 调优

```
# 减小日志缓冲区（默认通常 256KB+）
CONFIG_LOG_BUF_SHIFT=14               # 16KB 日志缓冲区

# 极端：完全关闭 printk
# CONFIG_PRINTK is not set             # 省 ~100KB 但完全没有内核消息
```

---

## 安全

### 不需要时可移除

```
# CONFIG_SECURITY is not set           # 整个 LSM 框架
# CONFIG_SECURITY_SELINUX is not set   # SELinux（~200KB）
# CONFIG_SECURITY_APPARMOR is not set  # AppArmor
# CONFIG_AUDIT is not set              # 审计框架（~50KB）
# CONFIG_IMA is not set                # 完整性度量
# CONFIG_EVM is not set                # 扩展验证
```

### Crypto 子系统精简

内核加密子系统可以很大。只保留实际使用的算法：

```bash
# 检查 .config 中引用了哪些加密算法
grep "CONFIG_CRYPTO_" .config | grep "=y\|=m"
```

常见保留：AES、SHA256、CRC32。常见移除：DES、BLOWFISH、CAMELLIA、CAST5/6、SERPENT、TWOFISH、MD4、RIPEMD、所有测试模块。

---

## 多媒体

### Video4Linux（无摄像头）

```
# CONFIG_MEDIA_SUPPORT is not set      # V4L2、DVB、media controller（~100-200KB）
```

---

## 内核核心功能

### 容器/虚拟化特性（嵌入式通常不需要）

```
# CONFIG_CGROUPS is not set            # 控制组（~50KB）。systemd 和容器需要。
# CONFIG_NAMESPACES is not set         # 命名空间隔离。容器需要。
# CONFIG_VHOST_NET is not set          # Vhost（虚拟机）
# CONFIG_VIRTIO is not set             # Virtio（仅虚拟机）
# CONFIG_KVM is not set                # KVM 虚拟化
```

注意：如果 init 系统是 systemd，则需要 CONFIG_CGROUPS。BusyBox init 不需要。

### 调度器特性

```
# CONFIG_CGROUP_SCHED is not set       # 如果 cgroups 已关闭
# CONFIG_FAIR_GROUP_SCHED is not set
# CONFIG_RT_GROUP_SCHED is not set
# CONFIG_SCHED_AUTOGROUP is not set    # 桌面特性
```

### 内存管理

```
# CONFIG_TRANSPARENT_HUGEPAGE is not set  # 服务器/桌面特性
# CONFIG_COMPACTION is not set            # 内存压缩（大页相关）
# CONFIG_KSM is not set                  # 内核同页合并（虚拟机特性）
# CONFIG_ZSWAP is not set                # 压缩 swap 缓存
# CONFIG_ZRAM is not set                 # 压缩 RAM 磁盘
```

### 杂项

```
# CONFIG_PERF_EVENTS is not set        # perf 基础设施（~50KB）
# CONFIG_RELAY is not set              # relay/debugfs 通道
# CONFIG_BPF_SYSCALL is not set        # eBPF（~50-100KB，持续增长）
# CONFIG_USERFAULTFD is not set        # Userfaultfd（虚拟机在线迁移）
```

---

## 压缩与优化

### 编译器优化

| 配置项 | 效果 | 权衡 |
|--------|------|------|
| CONFIG_CC_OPTIMIZE_FOR_SIZE=y | gcc -Os | ~5-10% 更小，略慢 |
| CONFIG_CC_OPTIMIZE_FOR_PERFORMANCE=y | gcc -O2 | 默认，最佳速度 |

### 内核镜像压缩

| 格式 | 配置项 | 压缩率 | 启动速度 |
|------|--------|--------|----------|
| gzip | CONFIG_KERNEL_GZIP | 良好 | 中等 |
| LZMA | CONFIG_KERNEL_LZMA | 很好 | 慢 |
| XZ | CONFIG_KERNEL_XZ | 最佳 | 最慢 |
| LZO | CONFIG_KERNEL_LZO | 一般 | 快 |
| LZ4 | CONFIG_KERNEL_LZ4 | 一般 | 最快 |
| Zstd | CONFIG_KERNEL_ZSTD | 很好 | 快 |

Flash 受限设备：XZ 或 Zstd（最小镜像）。
快速启动设备：LZ4 或 LZO（最快解压）。

### 内存分配器

| 分配器 | 配置项 | 体积 | 适用场景 |
|--------|--------|------|----------|
| SLUB | CONFIG_SLUB | 默认 | 通用，性能好 |
| SLAB | CONFIG_SLAB | 更大 | 遗留 |
| SLOB | CONFIG_SLOB | 最小 | 极小系统（<16MB RAM）。新内核已废弃（6.4+） |

### 链接时优化

```
CONFIG_LTO_CLANG_THIN=y    # 需要 Clang。通过死代码消除可省 ~5-10%。
```

### CONFIG_EMBEDDED 解锁的其他选项

启用 `CONFIG_EMBEDDED=y` 后解锁：

```
# CONFIG_COMPAT_BRK is not set          # 堆随机化兼容
# CONFIG_SHMEM is not set               # 共享内存（注意 tmpfs 依赖此项）
CONFIG_BASE_SMALL=1                      # 更小的哈希表
# CONFIG_VM_EVENT_COUNTERS is not set    # /proc/vmstat 中的 VM 统计
# CONFIG_SLUB_DEBUG is not set           # SLUB 分配器调试
# CONFIG_COMPAT_32BIT_TIME is not set    # 32 位时间兼容（纯 64 位用户空间时）
```
