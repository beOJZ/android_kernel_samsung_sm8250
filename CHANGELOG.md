# SM-T970 构建历史

| 版本 | 提交与构建 | 内容 | 实测边界 |
|---|---|---|---|
| FTS 中断初始化 | [102d9cfb](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/runs/51989037710) | FTS1BA90A 在注册 IRQ 前跳过中断开关，不修改通用 IRQ 或固件校验 | KSUN 刷入并启动；早期日志未再出现 FTS `__irq_startup` 告警，驱动绑定、输入设备注册，IRQ 375 累计 1,324 次。多点、S Pen、熄屏唤醒待实测 |
| 电量与充电日志精简 | [553a2d9a](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/runs/51987486555) | MAX77705 取消强制 DEBUG，电压、电量计数及 PCA9468 ADC 常规读数降为调试日志；保留错误与充电逻辑 | KSUN 刷入并启动；等长 150 秒样本中，电流、平均电流、QH、电压与 ADC 五类日志合计从 361 条降至 0 条；USB 充电从 99% 到 100%，未测快充 |
| I/O 与日志收口 | [d91dd330](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/runs/51764274699) | 默认 I/O 调度器由 CFQ 切换为 deadline（适配 UFS 3.0）；将三星 kernel/signal.c 的 Send signal 11 刷屏日志降为 pr_debug | KSUN 连续运行 31h55m，未见系统崩溃，oom_kill=0；sda–sdd 为 deadline，近期未见 Send signal 11 刷屏。优化模块同时设置 deadline 和 4 GiB ZSTD；USB 供电下 suspend 仅 132 ms，离电待测。FTS IRQ 警告与部分 BPF 统计加载失败仍在；NoKSU 未刷 |
| 安全与性能加固 | [40cccb92](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/runs/51759101717) | 开启 SLAB_FREELIST_RANDOM/HARDENED、BPF_UNPRIV_DEFAULT_OFF、LOG_BUF_SHIFT=18；ZRAM 默认切换为 lz4；修复 S6TUUM3 ACL 缺失格式参并将高频调光/VRR/ACL LCD_INFO 降为 LCD_DEBUG | KSUN 实机开机、SLAB/BPF 编译配置（不代表运行时限制）/LOG_BUF_SHIFT=18、zram0 [lz4]、7 应用轮番压测零崩溃零 OOM 及 SDE 刷屏消除均已验证；NoKSU 未刷 |
| life1-r4 | [cd83596c](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/runs/51751052204) | 新增 4 项 KSUN legacy 上游修复（共 12 项，UAPI 5 不变），内嵌配置强校验补齐 CONFIG_VMAP_STACK=y，同步文档 | KSUN 实机开机、config.gz 摘要一致、logd->ksu getattr 生效、低亮度 120Hz 80% 无警告、wlan0 5× fq 已验证；外设/待机与 NoKSU 未测 |
| 驱动修复 | [af0c1e10](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/runs/51729952954) | 修复 S6TUUM3/sde_encoder 格式串、sec_gps_bcm4753 无条件 WARN、rear_flash show 接口、gw9558x 11s 刷屏与空闲唤醒 | KSUN 实机开机、Enforcing、Manager、rear_flash 读取及 dmesg 警告消除均已验证；NoKSU 未刷 |
| life1-r3 | [9abee10c](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/runs/51720247873) | 恢复 IKCONFIG_PROC，打包前对两个 Image 验证内嵌配置，保留 r2 补丁与 fq | KSUN 实机开机、解锁、system_server 稳定、UID 0、Enforcing、/proc/config.gz 及 wlan0 5× fq 已验证 |
| life1-r2（KSUN 请勿刷入） | ad43c59b | 关闭配置接口引发 Android Debug.isVmapStack 致命断言 | 50 份 system_server 崩溃记录；已回退第五阶段 |
| 第五阶段 | [9f8ea1c2](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/runs/51710960531) | 上游跟踪、复现归档、草稿校验及文档 | 双版本归档校验通过，KSUN 实机 Image 和配置匹配 |
| 第四阶段 | [32ae59ec](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/runs/51669022645) | life1 文件引用与监听对象修复，分离缓存 | KSUN 实机 Image 与配置一致；长期资源释放未做压力验证 |
| 第三阶段 | [980bc126](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/runs/51665367977) | 双版本、刷前版本提示和草稿开关 | KSUN 启动通过；NoKSU 未刷 |
| 第二阶段 | [3fb2eb99](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/runs/51662943076) | 校验 Clang、配置 Dependabot 和缓存策略 | KSUN 启动与 Image 核验通过 |
| 第一阶段 | [3a60c2ec](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/runs/51660685307) | 固定依赖、配置断言、包校验和失败诊断 | KSUN 基础启动通过 |

## 2026-12-27 两批实机复查（SM-T970 / LineageOS 24.0）

- 两批的 KernelSU Next 和 NoKSU 均通过 CI 构建与包校验。仅刷入 KernelSU Next，均确认运行版本、Root 和 SELinux Enforcing。第二批包含第一批改动；开机约 4 分钟内未见内核 OOM 或系统崩溃，未验证长期稳定性和离电待机。
- **模块与内核分开验证**：第一批初测时，外部内存优化模块 v1.0 已创建 4 GiB ZRAM，但未启用交换。更新至 v1.1 后，第一批重启及第二批开机均自动启用 4 GiB ZSTD 交换区（优先级 32758），确认有换入、换出。此容量并非内核默认值。
- **仍待排查**：两批均记录到进程退出时的 `mm/memcontrol.c:1194` 告警（`lru_size -1`，`WARN_ONCE` 不能反映发生次数）。第二批约第 76 秒再次记录；启动期间 LMKD 因低水位回收后台进程，不等同于内核 OOM。PMIC、振动升压依赖超时及部分 BPF 统计加载失败仍在。

后续记录请区分 CI、Recovery 刷入、系统启动、外设与待机实测，不以其中一项代替其他结果。
