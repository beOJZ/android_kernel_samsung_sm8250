# Galaxy Tab S7+ Wi-Fi · SM-T970

LineageOS 24.0 / gts7xlwifi，三星 4.19 内核。仅用于对应设备。本仓库不是官方固件下载站。

[构建与下载](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/workflows/build-ksun.yml) · [上游检查](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/workflows/upstream-watch.yml) · [刷机及回退核对](SM-T970.md) · [历史](CHANGELOG.md) · [原内核 README](README)

> **不要刷入 ad43c59b 的 KSUN life1-r2。** 缺少 /proc/config.gz 导致 LineageOS 24 的 system_server 循环退出。9abee10c（life1-r3）与 af0c1e10（驱动修复）均已完成实机开机核验；当前默认构建为 life1-r4，实测状态见 [CHANGELOG.md](CHANGELOG.md)。

## 选择产物

| 使用场景 | Actions 附件 | 说明 |
|---|---|---|
| 保留当前 KSUN | gts7xlwifi-KernelSU-Next-AnyKernel3 | 默认 e3292239 + life1-r4，UAPI 5，Kprobes，配 [Manager v3.4.2](https://github.com/KernelSU-Next/KernelSU-Next/releases/tag/v3.4.2) |
| 不注入 KSUN | gts7xlwifi-NoKSU-AnyKernel3 | 使用设备默认配置，不是原厂 boot |
| 校验与复现 | 同版本 Image 附件 | Image、配置、差异、构建记录、校验值及 repro 压缩包 |

先解压 Actions 外层附件，用同一次运行、同一变体的 .sha256 核对内层 ZIP。只选一个内层 ZIP。保留同机、同系统版本可用的 boot 备份。Recovery 如果读不到 ROM 信息会警告后继续，须自行确认版本。OTA 后重新检查。不要把 CI 成功当作实机通过。

## 维护流程

- push 到 lineage-24.0 默认构建两个变体，文档、模板和上游检查工作流单独变动不触发内核编译。手动构建的 baseline_only 会去掉 life1-r4 补丁组（保留 KSUN 配置调整与内核驱动修复）。
- 每天 UTC 03:17（北京时间 11:17）检查 LineageOS、KSUN legacy 的提交与 UAPI、最新正式 Manager Release 的 APK。可在 Actions 手动执行。只提示，不合并或升级。正式版标签不能证明 UAPI 兼容。
- 上游检查工作流本身发生变化时只预览。定时或手动运行发现新变化且 Issues 已启用时，创建或更新同一条未关闭的机器人跟踪 Issue；内容没变不重复更新。若仍有变化，关闭后可能重建。Issues 关闭时看 Actions 摘要。fork 需确认定时工作流已启用。
- 仅在默认分支手动勾选 draft_release，保留默认 pin、kprobes 且不选 baseline_only，才会尝试生成未发布草稿。发布前核对两个变体、SHA256SUMS、源码与许可、实测记录。默认不会创建标签或公开发布。

## 对应源码与故障反馈

从 Image 附件取出同名变体的 repro.tar.gz，在空目录解包并执行 sha256sum -c SHA256SUMS。kernel.commit 指向本仓库的内核基线，kernel-tracked.patch 是 CI 结束时已跟踪文件相对基线的变化，kernel.config 为实际配置。anykernel.sh 为生成的安装脚本。KSUN 额外包含已跟踪源码快照、注入阶段和编译后的两份差异，二者均相对固定基线，不要叠加应用。快照已含这些更改。复现还需同提交工作流中的集成步骤、工具链与 AnyKernel3；压缩包并非完整内核源码或独立构建环境。

来源：[LineageOS](https://github.com/LineageOS/android_kernel_samsung_sm8250/tree/lineage-24.0)、[KernelSU Next](https://github.com/KernelSU-Next/KernelSU-Next)、[AnyKernel3](https://github.com/osm0sis/AnyKernel3)。参见 [COPYING](COPYING) 及各上游许可证。

反馈时用[故障模板](.github/ISSUE_TEMPLATE/kernel.md)，只附脱敏片段。自 af0c1e10 / life1-r4 起已消除多处三星驱动开机假警告、格式串警告与指纹周期刷屏；原机 DTB 触发的 dd.c:266、一次性 memcontrol WARN_ONCE 及第三方模块自身 sepolicy.rule 失败属已知项，请标明是否较上一个版本新增。
