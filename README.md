# Railway Agent Design Assets

铁路主题智能体 App 图标、Logo、吉祥物和动效的设计参考库。目标是为 GPT Image 等图像生成工作提供统一、可追溯、有视觉依据的参考素材，避免直接复制现有品牌标志。

## 从这里开始

- [10 种 AI 图标风格图鉴](ai-icons/styles/README.md)：按主造型整理，点开每类看代表案例。
- [完整 LobeHub SVG 目录](ai-icons/lobehub/README.md)：固定版本 1.107.0，360 个独立基础标志，1001 个 SVG 变体；[机器可读索引](ai-icons/catalog.json)。
- [铁路元素素材](railway/README.md)：轨道、列车、隧道、制服、帽子、信号灯等，含矢量与有明确许可的照片。
- [拟物立体卡通角色](mascots/README.md)：Doyo 白鸟和 UI Framework Next 机器人，包括分层原始素材及动效说明。
- [动效设计经验](docs/motion-design.md)：分层、时间轴、状态机、性能、无障碍、验证。
- [GPT Image 出图工作流与提示词](docs/gpt-image-workflow.md)：提炼铁路意象、组合参考、分层素材和评审规范。
- [管理与许可](NOTICE.md)：每个素材保留原来源和许可，品牌标识仅作参考。

## 结构

| 目录 | 内容 |
|---|---|
| `ai-icons/lobehub/svg/` | 官方 SVG 原文件，不改动原标志 |
| `ai-icons/styles/` | 十类视觉语言、代表图标和用法 |
| `railway/vector/` | 线性、剪影、原创无品牌铁路母题 |
| `railway/photos/` | 可追溯的真实铁路外观和历史服装照片 |
| `mascots/` | 静态角色、可动画图层、动作数据、参考预览 |
| `docs/` | 设计经验、出图与评审方法 |

## 推荐的起点

企业平台 App 图标：先试极简几何 / 环绕互锁；对话首页角色：铁路乘务员、列车拟人或温柔的拟物立体卡通。统一颜色与轮廓，不能把所有铁路元素堆到同一个小图标里。先通过 24/32/64px 缩小测试，再做复杂动效。

本仓库是设计参考集合，**不代表任何铁路运输企业、品牌或软件的官方授权**。不自动延伸第三方许可；具体权利看 [NOTICE](NOTICE.md) 与各目录的来源说明。
