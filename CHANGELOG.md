# SM-T970 构建历史

| 版本 | 提交与构建 | 内容 | 实测边界 |
|---|---|---|---|
| life1-r3 | 本次修复 | 恢复 IKCONFIG_PROC，打包前对两个 Image 验证内嵌配置，保留 r2 补丁与 fq | 待实机验证 |
| life1-r2（KSUN 请勿刷入） | ad43c59b | 关闭配置接口引发 Android Debug.isVmapStack 致命断言 | 50 份 system_server 崩溃记录；已回退第五阶段 |
| 第五阶段 | [9f8ea1c2](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/runs/51710960531) | 上游跟踪、复现归档、草稿校验及文档 | 双版本归档校验通过，KSUN 实机 Image 和配置匹配 |
| 第四阶段 | [32ae59ec](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/runs/51669022645) | life1 文件引用与监听对象修复，分离缓存 | KSUN 实机 Image 与配置一致；长期资源释放未做压力验证 |
| 第三阶段 | [980bc126](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/runs/51665367977) | 双版本、刷前版本提示和草稿开关 | KSUN 启动通过；NoKSU 未刷 |
| 第二阶段 | [3fb2eb99](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/runs/51662943076) | 校验 Clang、配置 Dependabot 和缓存策略 | KSUN 启动与 Image 核验通过 |
| 第一阶段 | [3a60c2ec](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/runs/51660685307) | 固定依赖、配置断言、包校验和失败诊断 | KSUN 基础启动通过 |

后续记录请区分 CI、Recovery 刷入、系统启动、外设与待机实测，不以其中一项代替其他结果。
