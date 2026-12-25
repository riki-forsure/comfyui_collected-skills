# 2026-12-26 每日生图社区发现

- **日期与时间窗**　北京时间 12 月 26 日 03:56–03:58。GitHub 搜索重叠覆盖 [12 月 25 日](../2026-12-25/README.md#来源覆盖与检索记录)以来的近期提交；其他平台按各自上次实际成功水位保留缺口。
- **类型与状态**　每日广泛发现**部分完成**，归档 5 项 GitHub 原作者资料。选定云端环境报告启动失败，`pwd` 多次调用均返回环境不可用；状态接口同时显示离线、启动中。未执行指定贴吧与 B 站脚本，亦不能据此判断各站无更新。
- **署名与证据**　感谢原作者分享。以下为本库中文概述与用途分类，请回原文阅读完整资料、许可与更新。未实际看图；文字中的画风和效果均归于原作者。未安装节点、下载模型、加载、复跑、成图、验证收益或取得用户评价。

## 今日值得阅读

- [染风双阶段](#n01)把人物肤质与衣服、背景笔触分开描述，并在二采调整 LoRA 强度。
- [Attention transport](#n02)尝试用提示词注意力区分角色 LoRA，作者也说明了接触人物等失败条件。
- [Krea 2 新手包](#n03)将基础出图、二采和两种控姿路径分开介绍。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 画风工作流 | [染风 Ranfeng：Krea 2 厚涂双阶段](#n01) | 画风搭配、采样精修｜分两阶段组织人物肤质与背景笔触 | 美术风格方向：厚涂油画、古典人物｜按作者描述，以斜扫宽笔触和逆光组织画面 | LosterAndy · [原文](https://github.com/LosterAndy/comfyui-ranfeng/blob/1bd3a442b8e081aff33ec83935e2c8ce4103749e/README.md) | 作者分享 Krea 2 Turbo FP8 双阶段文生图工作流：第一段建立构图和油画笔触，经像素放大后第二段降低厚涂 LoRA 权重和重绘强度，试图保留衣料与背景笔势，同时维持脸部细腻。 | 已读 README 和工作流 JSON 节点、权重与提示；终端不可用，未查看示例图、加载节点或成图。 |
| 多主体 LoRA | [Attention transport：按角色触发词分配 LoRA](#n02) | 多主体关系、LoRA 搭配｜按触发词将角色 LoRA 分配至注意力区域 | 设计思路：角色身份分工｜在正向提示分别命名并描述人物，按注意力分配适配器 | Nominy · [原文](https://github.com/Nominy/attention-transport/blob/b13b1589fafb8a97bd3ca08bbdf270716d842a35/README.md) | 作者提出在 Anima 采样时按提示词注意力估计人物归属，将最多三个角色 LoRA 的作用分开，并提供归属图预览。 | 已读固定提交 README 及工作流 JSON；未看原图、安装节点或复跑。 |
| Krea 工作流 | [Krea 2 新手包：四套工作流与 LoRA 图鉴](#n03) | 画风搭配、构图姿态｜浏览 Krea 2 工作流、LoRA 清单与控姿入口 | 设计思路：风格与姿态分工｜按角色、画风、光影分类选择，再按任务选控体路径 | 歳歳念知音（仓库 xih512750-cmd） · [原文](https://github.com/xih512750-cmd/Krea2-ComfyUI-Workflow/blob/de44ccc4f818542b84b566f11089b1f3726a1461/README.md) | 作者整理零插件文生图、高清二采、PoseAtlas 深度控体与骨架控体四套入口，并介绍内置 LoRA 侧栏和 48 款资源的参考目录。 | 仅阅读固定提交 README；未读取 PDF、画册、实际工作流 JSON、原图或第三方 LoRA 许可，未安装或验证。 |
| 构图与蒙版 | [Workflow Studio：ControlNet 子页与局部修补](#n04) | 构图姿态、局部重绘｜集中管理深度姿态控制和蒙版修补入口 | 设计思路：结构与局部分工｜先用深度或姿态确定结构，再用蒙版限制重绘区域 | ketle-man · [原文](https://github.com/ketle-man/ComfyUI-Workflow-Studio/blob/141bf6d272775a4b3319983ee56f24c198d37b39/README.md) | 作者为 GenerateUI 增加 ControlNet 子页，可选择图像、预处理器和至多三个控制条件；后续提交介绍 Qwen-Image 2.1 Fun 等蒙版修补。 | 已读两个固定提交的 README 中相关章节；未读取具体示例工作流、图像、安装或验证兼容性。 |
| 低显存加速 | [1660BOLT+：Anima INT8 的 CFG 与合并层](#n05) | 采样加速、兼容排错｜核对 GTX 16 系列与 Anima INT8 的测试条件 | — | Silveroni；Anima 扩展贡献者 aivv73 · [原文](https://github.com/Silveroni/ComfyUI-1660BOLT-Plus/blob/bc69bb20d771ba9369e9f195817f49bbbd8a4695/README.md) | 作者为 GTX 16 系列的 ComfyUI 加速节点增加 Anima／Cosmos Predict2 路径，并修正 CFG 大于 1 时的合并层执行与缓存。 | 已读固定提交 README 中 Anima 性能表、环境与限制；未查看图片、安装节点或测量速度。 |

## 当日分享

<a id="n01"></a>

### N01 染风 Ranfeng：Krea 2 厚涂双阶段

适用方向：画风搭配、采样精修｜分两阶段组织人物肤质与背景笔触

美术风格方向：厚涂油画、古典人物｜按作者描述，以斜扫宽笔触和逆光组织画面

**作者与原文**　LosterAndy · [染风 Ranfeng：Krea 2 厚涂双阶段](https://github.com/LosterAndy/comfyui-ranfeng/blob/1bd3a442b8e081aff33ec83935e2c8ce4103749e/README.md)；GitHub，2026-12-25 14:16 提交。

**作者分享**　作者分享 Krea 2 Turbo FP8 双阶段文生图工作流：第一段建立构图和油画笔触，经像素放大后第二段降低厚涂 LoRA 权重和重绘强度，试图保留衣料与背景笔势，同时维持脸部细腻。原文列出上游底模、超分和各 LoRA 来源及各自许可。

**公开配置与条件**　固定版本 README 与 [工作流 JSON](https://github.com/LosterAndy/comfyui-ranfeng/blob/1bd3a442b8e081aff33ec83935e2c8ce4103749e/ranfeng.json) 中：首段 1280×672、8 步、降噪 1；4x-UltraSharp 后 Lanczos ×0.5；次段 2560×1344、8 步、降噪 0.28、种子 43，均 Euler/simple、CFG 1。首段种子 707392798 但 UI 设为运行后随机。作者建议面部肤质与衣服、背景笔触分开描述；实际画质与收益未验证。

**读取与验证状态**　已读 README 和工作流 JSON 节点、权重与提示；终端不可用，未查看示例图、加载节点或成图。

<a id="n02"></a>

### N02 Attention transport：按角色触发词分配 LoRA

适用方向：多主体关系、LoRA 搭配｜按触发词将角色 LoRA 分配至注意力区域

设计思路：角色身份分工｜在正向提示分别命名并描述人物，按注意力分配适配器

**作者与原文**　Nominy · [Attention transport：按角色触发词分配 LoRA](https://github.com/Nominy/attention-transport/blob/b13b1589fafb8a97bd3ca08bbdf270716d842a35/README.md)；GitHub，2026-12-25 09:21 提交。

**作者分享**　作者提出在 Anima 采样时按提示词注意力估计人物归属，将最多三个角色 LoRA 的作用分开，并提供归属图预览。作者报告有限样本中 AI 评审 18 图由 5 图通过升至 14 图，涉及同一模型上的三个角色，不代表其他场景稳定；贴近或接触的人物以及只写名字的提示仍可能失败。

**公开配置与条件**　作者说明只测试 Anima、ComfyUI 0.28 与 0.47；单图、普通正负提示，不支持 ControlNet、区域或定时提示。正向词不得带括号、权重或 embedding，限制 512 个 T5 token；触发词区分大小写，同一 LoRA 不应再通过普通加载器重复全局加载。DoRA、LyCORIS 与文本编码器 LoRA 不支持。

**读取与验证状态**　已读固定提交 README 及工作流 JSON；未看原图、安装节点或复跑。

<a id="n03"></a>

### N03 Krea 2 新手包：四套工作流与 LoRA 图鉴

适用方向：画风搭配、构图姿态｜浏览 Krea 2 工作流、LoRA 清单与控姿入口

设计思路：风格与姿态分工｜按角色、画风、光影分类选择，再按任务选控体路径

**作者与原文**　歳歳念知音（仓库 xih512750-cmd） · [Krea 2 新手包：四套工作流与 LoRA 图鉴](https://github.com/xih512750-cmd/Krea2-ComfyUI-Workflow/blob/de44ccc4f818542b84b566f11089b1f3726a1461/README.md)；GitHub，2026-12-26 03:27 提交。

**作者分享**　作者整理零插件文生图、高清二采、PoseAtlas 深度控体与骨架控体四套入口，并介绍内置 LoRA 侧栏和 48 款资源的参考目录。作者建议区分角色、画风与光影 LoRA；这是该分享者的组合经验，不能据此保证叠加上限或效果。

**公开配置与条件**　README 推荐 Krea 2 Turbo FP8／INT8、Qwen3-VL 4B 文本编码器与 Qwen Image VAE；深度／骨架工作流分别需要其列出的 PoseAtlas 和控制节点、适配器。作者对主力工作流描述首采 10–15 步、CFG 1，再放大 1.5 倍二采；具体节点是否如此仍需打开对应 JSON 核对。

**读取与验证状态**　仅阅读固定提交 README；未读取 PDF、画册、实际工作流 JSON、原图或第三方 LoRA 许可，未安装或验证。

<a id="n04"></a>

### N04 Workflow Studio：ControlNet 子页与局部修补

适用方向：构图姿态、局部重绘｜集中管理深度姿态控制和蒙版修补入口

设计思路：结构与局部分工｜先用深度或姿态确定结构，再用蒙版限制重绘区域

**作者与原文**　ketle-man · [Workflow Studio：ControlNet 子页与局部修补](https://github.com/ketle-man/ComfyUI-Workflow-Studio/blob/141bf6d272775a4b3319983ee56f24c198d37b39/README.md)；GitHub，2026-12-25 22:49 提交。

**作者分享**　作者为 GenerateUI 增加 ControlNet 子页，可选择图像、预处理器和至多三个控制条件；后续提交介绍 Qwen-Image 2.1 Fun 等蒙版修补。README 列出 SD1.5、SDXL、Flux、Anima LLLite 与 MOSS 控制 LoRA 等路径，具体模型、节点及权重仍须逐项核对。

**公开配置与条件**　作者写明姿态、深度、线稿预处理使用 comfyui_controlnet_aux；不同底模支持的 ControlNet 和 inpaint 路径不同，不能将列表理解成任意互换。关联 [ControlNet 子页提交](https://github.com/ketle-man/ComfyUI-Workflow-Studio/commit/efdb559eada0c8d64ae1328d3dfb95f5a1b9665c)。

**读取与验证状态**　已读两个固定提交的 README 中相关章节；未读取具体示例工作流、图像、安装或验证兼容性。

<a id="n05"></a>

### N05 1660BOLT+：Anima INT8 的 CFG 与合并层

适用方向：采样加速、兼容排错｜核对 GTX 16 系列与 Anima INT8 的测试条件

**作者与原文**　Silveroni；Anima 扩展贡献者 aivv73 · [1660BOLT+：Anima INT8 的 CFG 与合并层](https://github.com/Silveroni/ComfyUI-1660BOLT-Plus/blob/bc69bb20d771ba9369e9f195817f49bbbd8a4695/README.md)；GitHub，2026-12-26 00:15 提交。

**作者分享**　作者为 GTX 16 系列的 ComfyUI 加速节点增加 Anima／Cosmos Predict2 路径，并修正 CFG 大于 1 时的合并层执行与缓存。作者报告在 GTX 1660 Ti 6GB 上，Anima Turbo v1.1 INT8 ConvRot、832×1248、10 步、CFG 1 的重复提示平均用时 31.1 秒对 14.3 秒；仅为所述环境的结果。

**公开配置与条件**　作者列明 Linux、ComfyUI 0.43.0、CUDA 13、指定 comfy-kitchen 与 INT8 ConvRot 格式；Windows、AMD、Intel 及其他架构并未由此得到支持。更激进的 1660LS+ 通过减少负向分支运算进一步加速，作者提醒细节可能变化。

**读取与验证状态**　已读固定提交 README 中 Anima 性能表、环境与限制；未查看图片、安装节点或测量速度。


## 来源覆盖与检索记录

| 来源 | 本次实际范围与结论 |
|---|---|
| stable diffusion／stablediffusion 吧 | **未执行** aiotieba 4.8.2：选定云端环境不可用，未取得 CREATE 列表或原帖正文，不能认定无新增。保留 [12 月 25 日实际水位](../2026-12-25/README.md#来源覆盖与检索记录)；别名与跳转恢复后重核。 |
| comfyui 吧 | **未执行**指定脚本；未取得列表或原帖正文，不推进该吧水位，恢复后补查自 12 月 25 日以来的中断时段。 |
| bilibili | **未执行**指定 SDK、字幕与媒体工具；Sena404 无新投稿与否本次未知，保留 [12 月 25 日的第 44 期水位](../2026-12-25/README.md#来源覆盖与检索记录)，36–44 期画面和权重仍待核。 |
| Reddit r/StableDiffusion | **原站未检查**：终端不可用。GitHub 连接器搜索原帖引用，结果仅可作为线索，不能算原站覆盖；保留原有缺口。 |
| Reddit r/comfyui | **原站未检查**：GitHub 引用检索未找到匹配结果，这不表示原站无新帖；保留原有缺口。 |
| Hugging Face | **原站未检查**；GitHub 作者文档提及的模型不等于模型卡或社区讨论已读。保留 12 月 25 日水位，恢复后补查。 |
| GitHub | 连接器按近期提交检索 ComfyUI workflow、image prompt tutorial、Anima LoRA、MOSS Image、Krea 2 workflow、Illustrious LoRA、LoKr、Stable Diffusion ControlNet、upscale 与 inpainting 等 10 组词；读取所选项目固定提交 README，N01、N02 另取得工作流 JSON。搜索和阅读存在范围限制。 |
| Civitai | **原站未检查**：未读取文章、模型版本讨论、工作流和作品流；GitHub README 内引用的作者页仅是线索。保留 12 月 25 日水位及此前作品流缺口。 |
| 其他来源 | 本次未另行访问。仅靠 GitHub 可读资料整理本次条目，不将引用记为跨站覆盖。 |

## 后续关注

1. 云端恢复后先按两个贴吧、B 站、Hugging Face、Civitai 各自上次成功水位补查，分别记录真实列表、正文与版本；不让本次部分归档推进缺站水位。
2. 继续补查两个 Reddit 板块原帖及此前缺口，GitHub 转引保留为待核线索。
3. 核看 N01 示例图与 N03 的实际 JSON、LoRA 来源及许可，再判断对应配置；Sena404 36–44 期画师名与权重仍待画面核对。
