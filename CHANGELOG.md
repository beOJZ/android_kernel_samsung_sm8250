# SM-T970 构建历史

| 版本 | 提交与构建 | 内容 | 实测边界 |
|---|---|---|---|
| life1-r2 | 见本次 Actions | 追加上游修复、内核版本标签、配置接口收敛、默认 fq 和 ZIP 来源证明 | 待刷后验证 |
| 第五阶段 | [9f8ea1c2](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/runs/51710960531) | 上游跟踪、复现归档、草稿校验及文档 | 双版本归档校验通过，KSUN 实机 Image 和配置匹配 |
| 第四阶段 | [32ae59ec](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/runs/51669022645) | life1 文件引用与监听对象修复，分离缓存 | KSUN 实机 Image 与配置一致；长期资源释放未做压力验证 |
| 第三阶段 | [980bc126](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/runs/51665367977) | 双版本、刷前版本提示和草稿开关 | KSUN 启动通过；NoKSU 未刷 |
| 第二阶段 | [3fb2eb99](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/runs/51662943076) | 校验 Clang、配置 Dependabot 和缓存策略 | KSUN 启动与 Image 核验通过 |
| 第一阶段 | [3a60c2ec](https://github.com/beOJZ/android_kernel_samsung_sm8250/actions/runs/51660685307) | 固定依赖、配置断言、包校验和失败诊断 | KSUN 基础启动通过 |

后续记录请区分 CI、Recovery 刷入、系统启动、外设与待机实测，不以其中一项代替其他结果。
