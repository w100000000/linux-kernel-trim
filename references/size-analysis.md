# 内核体积分析方法

理解内核二进制体积来源的工具和技巧，找出最大消耗者，度量配置变更的影响。

## 目录

- [快速体积检查](#快速体积检查)
- [bloat-o-meter](#bloat-o-meter)
- [nm 分析](#nm-分析)
- [Section 分析](#section-分析)
- [按目录分解](#按目录分解)
- [配置二分法](#配置二分法)

---

## 快速体积检查

### 镜像大小

```bash
# 压缩内核镜像（写入 Flash 的实际大小）
ls -lh arch/<arch>/boot/*Image*

# 未压缩 ELF（如果 CONFIG_DEBUG_INFO=y 会包含调试信息）
ls -lh vmlinux

# text/data/bss 分解
size vmlinux
#    text    data     bss     dec     hex filename
# 8234567  1234567  567890 10036924  993fcc vmlinux
```

压缩镜像大小才是 Flash 占用的真实指标。`size` 输出含义：
- **text**：可执行代码
- **data**：已初始化数据（有值的全局变量）
- **bss**：未初始化数据（启动时零填充，占 RAM 不占 Flash）

### 模块大小（如果使用模块）

```bash
# 所有模块总大小
find . -name "*.ko" -exec ls -l {} \; | awk '{total += $5} END {print total/1024/1024 " MB"}'

# 最大的模块
find . -name "*.ko" -exec ls -l {} \; | sort -k5 -n -r | head -20
```

---

## bloat-o-meter

内核自带工具，逐符号对比两次构建的差异。

```bash
# 构建旧配置
make -j$(nproc)
cp vmlinux vmlinux.old

# 应用改动，重新构建
make olddefconfig
make -j$(nproc)

# 对比
scripts/bloat-o-meter vmlinux.old vmlinux
```

输出显示哪些符号增长、缩小或增删，按影响排序：

```
add/remove: 0/356 grow/shrink: 12/45 up/down: 234/-98765 (-98531)
Function                             old     new   delta
some_removed_driver_init            1234       -   -1234
...
Total: Before=8234567, After=8136036, chg -1.20%
```

这是理解配置变更影响**最有用的单一工具**。

---

## nm 分析

用 `nm` 找内核中最大的符号：

### 最大的函数（text）

```bash
nm --size-sort -r vmlinux | grep " [tT] " | head -30
```

### 最大的数据对象

```bash
nm --size-sort -r vmlinux | grep " [dDbB] " | head -30
```

### 按前缀分组（近似按子系统统计）

```bash
nm --size-sort vmlinux | awk '
/drivers\/net/  { net += strtonum("0x"$1) }
/drivers\/usb/  { usb += strtonum("0x"$1) }
/fs\//          { fs  += strtonum("0x"$1) }
/net\//         { nw  += strtonum("0x"$1) }
END {
    print "网络驱动: " net/1024 " KB"
    print "USB 驱动: " usb/1024 " KB"
    print "文件系统: " fs/1024 " KB"
    print "网络栈:   " nw/1024 " KB"
}'
```

---

## Section 分析

### 查看 ELF sections

```bash
# 列出所有 section 及大小
readelf -S vmlinux | grep -E "\.text|\.data|\.bss|\.rodata|\.init" | awk '{print $2, $6}'

# 或用 objdump
objdump -h vmlinux | grep -E "\.text|\.data|\.bss|\.rodata|\.init"
```

关键 sections：
- `.text` — 代码
- `.rodata` — 只读数据（字符串、const 表）
- `.data` — 已初始化可变数据
- `.bss` — 未初始化数据（仅占 RAM，不占 Flash）
- `.init.text` / `.init.data` — 启动后释放（计入启动但可回收）

### Init section（启动后可回收）

```bash
# 内核 init 后释放多少内存
readelf -S vmlinux | grep "\.init\." | awk '{sum += strtonum("0x"$6)} END {print sum/1024 " KB 启动后可回收"}'
```

---

## 按目录分解

构建内核后按目标文件追踪大小：

```bash
# 找到最大的目标文件
find . -name "*.o" -not -name "built-in.o" -exec size {} \; 2>/dev/null | \
    sort -k4 -n -r | head -30
```

或用内核自带的按目录汇总：

```bash
# 各目录 built-in 大小
find . -name "built-in.a" -exec size {} \; 2>/dev/null | sort -k4 -n -r | head -20
```

---

## 配置二分法

需要找出哪个配置项导致体积大幅增加时：

### 手动二分

1. 从 `allnoconfig` 开始（最小内核——不能启动但给出体积下限）
2. 分组启用选项，重建，度量
3. 二分查找最大贡献者

### 用 `scripts/config` 自动化

```bash
# 关闭一组选项并度量影响
scripts/config --disable CONFIG_DRM
scripts/config --disable CONFIG_SOUND
scripts/config --disable CONFIG_USB_SUPPORT
make olddefconfig
make -j$(nproc)
size vmlinux
```

### 对比两份配置的差异

```bash
# 显示配置差异
scripts/diffconfig .config.old .config
# 输出格式：OPTION 旧值 -> 新值
```

---

## 实战工作流

典型嵌入式内核裁剪流程：

1. **基线**：编译当前配置，记录 `size vmlinux` 和镜像大小
2. **速赢**：关闭明显未用的子系统（Tier 1），重建，bloat-o-meter 对比
3. **深入分析**：如需更多节省，用 `nm --size-sort` 找最大符号，反向追溯到其配置项
4. **迭代**：关闭更多选项（Tier 2/3），每次重建后 bloat-o-meter
5. **最终报告**：裁剪前后总对比，附完整裁剪片段确保可复现
