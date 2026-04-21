# linux-kernel-trim

嵌入式平台 Linux 内核裁剪 Skill，适用于 [Claude Code](https://docs.anthropic.com/en/docs/claude-code)。

## 功能

自动分析嵌入式 Linux SDK 中的内核配置，识别不必要的子系统、驱动和功能，生成精简的 defconfig 和详细裁剪报告。

**核心能力：**
- 自主扫描 SDK，定位内核源码、defconfig、设备树
- 通过 `make kernelversion` 识别 LTS 版本，确保建议的配置项在目标内核中存在
- 解析设备树 `compatible` 字符串，精确判断板上硬件
- 按 11 个维度系统性分析当前配置，覆盖架构、启动、存储、网络、驱动、电源等
- 分三层（安全/需确认/激进）输出裁剪方案，用户确认后执行
- 生成 `trim.config` 片段 + 新 defconfig + 裁剪报告

## 11 个分析维度

| # | 维度 | 典型裁剪项 |
|---|------|-----------|
| 1 | 架构与平台 | 移除非目标 SoC 的 ARCH 支持 |
| 2 | 引导与启动 | 关闭未用的引导协议、initramfs |
| 3 | 设备树与板级硬件 | 移除 DT 中不存在的硬件驱动 |
| 4 | 存储与文件系统 | 只保留实际使用的文件系统 |
| 5 | 网络协议栈 | 移除未用协议、无线/蓝牙栈 |
| 6 | 多媒体与硬件加速器 | 无屏去 DRM、无音频去 ALSA |
| 7 | 总线与外部接口 | 移除未用的 USB/PCI/SATA |
| 8 | 驱动 | 按 DT compatible 精确保留 |
| 9 | 电源管理与低功耗 | 移除休眠、未用 PM 特性 |
| 10 | 系统调用与功能组件 | 移除 cgroups/namespaces/eBPF 等 |
| 11 | 模块机制 | 纯 built-in 时关闭模块加载 |

## 目录结构

```
linux-kernel-trim/
├── SKILL.md                    # Skill 主入口（工作流 + 裁剪方案模板）
└── references/
    ├── subsystem-guide.md      # 各子系统 Kconfig 选项、依赖链、体积影响
    └── size-analysis.md        # bloat-o-meter/nm/size 等体积分析工具用法
```

## 使用方式

### Claude Code CLI

将本目录放到项目的 `.claude/skills/` 下，或在 `settings.json` 中指定 skill 路径：

```bash
# 方式一：复制到项目 skills 目录
cp -r linux-kernel-trim /path/to/project/.claude/skills/

# 方式二：直接在对话中引用
# 对 Claude 说："帮我裁剪内核"，skill 会自动触发
```

### 触发关键词

以下关键词会触发此 skill：
- 内核裁剪 / 内核精简 / 内核瘦身 / 内核配置优化
- kernel trimming / kernel size reduction / reduce kernel footprint
- defconfig cleanup / disable unused kernel features
- vmlinux 太大 / 内核镜像太大

## 工作流概览

```
阶段 1: 定位内核源码 (make kernelversion)
    ↓
阶段 2: 了解目标 (读 DT + defconfig → 询问用户确认)
    ↓
阶段 3: 11 维度分析 (不确定的功能询问用户)
    ↓
阶段 4: 生成裁剪方案 (Tier 1/2/3 分层)
    ↓
检查点: 用户确认 (未批准不执行)
    ↓
阶段 5: 应用改动 (merge_config.sh → olddefconfig → 编译验证)
    ↓
阶段 6: 度量结果 (bloat-o-meter 对比 → 输出裁剪报告)
```

## License

MIT
