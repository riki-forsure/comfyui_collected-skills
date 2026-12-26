# 2026-12-27 每日生图社区发现

- **日期与时间窗**　北京时间 12 月 27 日 03:59–04:02。GitHub 搜索重叠覆盖 [12 月 26 日](../2026-12-26/README.md)实际检索以来的近期提交；其他平台沿用各自上次成功水位。
- **类型与状态**　每日广泛发现**部分完成**，归档 5 项 GitHub 资料。云端环境报告启动失败，终端 `pwd` 返回环境不可用；状态接口显示离线、启动中。两贴吧和 B 站指定工具未执行，不将执行器故障当成站点拒绝，也不据此判断无新增。
- **署名与证据**　感谢社区作者分享。以下为本库中文概述和浏览标注，请回原文查看完整内容及许可证。未实际看图；原作者的结果、配置与本库读取范围分别注明。未安装节点、下载大模型、加载、复跑、成图或验证收益。

## 今日值得阅读

- [AnimaChouka](#n01)将角色固定词、随机场景和色调分开组织。
- [Krea 2 局部编辑](#n02)说明蒙版扩展、周边上下文与回贴。
- [多人组图实践](#n05)先在共同画面设定画风，再分别细化人物；结论仅限作者记录的样本。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 提示词与角色 | [AnimaChouka：角色固定与随机提示组合](#n01) | 人物插画、提示词组织｜固定角色描述后随机组合场景、服装和画风 | 设计思路：身份与随机池分工｜保留角色外貌锚点，再按场景与色调抽取标签 | mimiuuuu · [原文](https://github.com/mimiuuuu/comfyui-random-prompt-lora-workflow/blob/31b33133bb79ec7a26bb22682bd6761f50e9398d/README.md) | 作者在 Anima Base v1 工作流中用角色 LoRA 与 identity 文本保留角色特征，将随机池拆为场景、构图、画风与色调；过滤部分可能冲突的发色和眼睛词。 | 已读 README、[节点手册](https://github.com/mimiuuuu/comfyui-random-prompt-lora-workflow/blob/31b33133bb79ec7a26bb22682bd6761f50e9398d/docs/anima-node.md)，取得优化版 JSON，未查看示例图、加载或运行。 |
| 局部编辑 | [Pose & Expression：Krea 2 局部裁切与回贴](#n02) | 局部重绘、提示词组织｜裁切蒙版周围区域并用编辑指令重绘 | 设计思路：局部与上下文｜扩大蒙版周围上下文，重绘后用羽化接回原图 | kujira16 · [原文](https://github.com/kujira16/PoseExpressionPromptGenerator/blob/3d3a5b7afef6661eb5ad8881e75ec97d84f88f0a/README.md) | 作者分享从下拉选项生成姿态、表情和镜头描述的节点，并新增 Krea 2 局部裁切、回贴和 Edit Instruction 工作流。 | 已读日文 README，取得 partial_edit_lora JSON；未观察示例画面、安装节点或复跑。 |
| MOSS 实践 | [MOSS Image：RX 9060 XT 配置与多场景提示](#n03) | 模型配置、提示词组织｜参考 MOSS 的显存配置和多场景文字样例 | 设计思路：任务拆解与画面描述｜分开检查文字、手部、空间和材质等场景要素 | TONYBTK · [原文](https://github.com/TONYBTK/moss-image-comfyui-rx9060xt/blob/209b4905b8be8e1c0845bd19c92fbd876e9a6ec6/SAMPLES.md) | 作者公布 14 张 MOSS Image 样图对应的提示与种子，覆盖人像、手冲咖啡、书店文字、静物数量和车站空间等；其说明把这些作为观察项目，不能只根据提示词认定生成结果准确。 | 已读图集文字、提示与参数及环境说明；未打开样图或 PNG 元数据，也未运行或核实作者速度。 |
| 图像超分 | [SeedVR2 与 VOSR2：单图双分支超分工作流](#n04) | 采样精修、图像超分｜比较两条图像放大分支的配置与输出 | — | daily233 · [原文](https://github.com/daily233/comfyui-upscale-kit/blob/3ff9d20738a2815159b420bc35931344a76760b9/README.md) | 作者发布 SeedVR2 3B INT8 与 VOSR 2.0 1.4B 的两条独立图像超分工作流，并提供单图双分支滑动比较入口；README 对人物材质和文字几何的效果描述属于作者判断。 | 已读 README 并取得 SeedVR2 与 A/B 比较 JSON；未加载、查看对比图、测量显存或复跑。 |
| 多人物设计实践 | [先在同一张角色组图统一画风](#n05) | 人物插画、多主体关系｜先统一角色组图，再逐个细化人物 | 设计思路：组图定风格｜先让多位角色共享画面，再用组图和裁切图细化 | Ho-Gyu-Lee 仓库实践记录（个人作者待核） · [原文](https://github.com/Ho-Gyu-Lee/hello-omp/blob/8673a2c8f85008e281a298073e62394fe918e571/okf/development/ai-asset-generation.md) | 韩文实践记录称，分别生成人物后再以单张风格图编辑，原有脸部比例可能保留；将六名角色先置于一张 2 行 3 列组图，再结合全图和个人裁切图细化，可在该组实践中保持较统一的脸部比例、明暗与笔触。 | 已读固定版本韩文文字并概述；未取得示例图、完整提示或每张实际参数，也未做本库复现。 |

## 当日分享

<a id="n01"></a>

### N01 AnimaChouka：角色固定与随机提示组合

适用方向：人物插画、提示词组织｜固定角色描述后随机组合场景、服装和画风

设计思路：身份与随机池分工｜保留角色外貌锚点，再按场景与色调抽取标签

**作者与原文**　mimiuuuu · [AnimaChouka：角色固定与随机提示组合](https://github.com/mimiuuuu/comfyui-random-prompt-lora-workflow/blob/31b33133bb79ec7a26bb22682bd6761f50e9398d/README.md)；GitHub，2026-12-27 02:02 提交。

**作者分享**　作者在 Anima Base v1 工作流中用角色 LoRA 与 identity 文本保留角色特征，将随机池拆为场景、构图、画风与色调；过滤部分可能冲突的发色和眼睛词。新提交提供 18 节点优化版，并输出随机标签供检查。过滤规则不等于保证身份不漂移。

**公开配置与条件**　作者对比的主力版为 30 步、CFG 5、er_sde/beta；优化版为 21 步、CFG 4.4、Euler/simple，角色 LoRA 示例权重 0.65。随机标签还依赖外部 Danbooru 词库；背景重绘与重打光链仅为未公开 JSON 的实验思路。

**读取与验证状态**　已读 README、[节点手册](https://github.com/mimiuuuu/comfyui-random-prompt-lora-workflow/blob/31b33133bb79ec7a26bb22682bd6761f50e9398d/docs/anima-node.md)，取得优化版 JSON，未查看示例图、加载或运行。

<a id="n02"></a>

### N02 Pose & Expression：Krea 2 局部裁切与回贴

适用方向：局部重绘、提示词组织｜裁切蒙版周围区域并用编辑指令重绘

设计思路：局部与上下文｜扩大蒙版周围上下文，重绘后用羽化接回原图

**作者与原文**　kujira16 · [Pose & Expression：Krea 2 局部裁切与回贴](https://github.com/kujira16/PoseExpressionPromptGenerator/blob/3d3a5b7afef6661eb5ad8881e75ec97d84f88f0a/README.md)；GitHub，2026-12-26 11:12 提交。

**作者分享**　作者分享从下拉选项生成姿态、表情和镜头描述的节点，并新增 Krea 2 局部裁切、回贴和 Edit Instruction 工作流。蒙版边缘也会因 grow、feather 扩展而变化；可另用参考编辑 LoRA，但身份保持效果仍取决于实际输入。

**公开配置与条件**　普通 partial_edit 面向 Krea 2 Turbo，作者建议 denoise 从 0.85 试起；LoRA 路径要求 comfyui-krea2edit 2.0.0 及以上，general_edit_v2 与 identity_edit_v2 分别针对不同编辑任务。作者注明该 LoRA 个人非商业免费，商业使用须查原作者许可。

**读取与验证状态**　已读日文 README，取得 partial_edit_lora JSON；未观察示例画面、安装节点或复跑。

<a id="n03"></a>

### N03 MOSS Image：RX 9060 XT 配置与多场景提示

适用方向：模型配置、提示词组织｜参考 MOSS 的显存配置和多场景文字样例

设计思路：任务拆解与画面描述｜分开检查文字、手部、空间和材质等场景要素

**作者与原文**　TONYBTK · [MOSS Image：RX 9060 XT 配置与多场景提示](https://github.com/TONYBTK/moss-image-comfyui-rx9060xt/blob/209b4905b8be8e1c0845bd19c92fbd876e9a6ec6/SAMPLES.md)；GitHub，2026-12-26 21:03 提交。

**作者分享**　作者公布 14 张 MOSS Image 样图对应的提示与种子，覆盖人像、手冲咖啡、书店文字、静物数量和车站空间等；其说明把这些作为观察项目，不能只根据提示词认定生成结果准确。另有 [环境与工作流说明](https://github.com/TONYBTK/moss-image-comfyui-rx9060xt/blob/209b4905b8be8e1c0845bd19c92fbd876e9a6ec6/README.md)。

**公开配置与条件**　作者列示 RX 9060 XT 16GB、Windows、ComfyUI 0.50.0；样例用 MOSS SFT INT8 ConvRot、指定 GGUF 文本编码器、1280×720、Euler/simple、25 步、CFG 3。首个人像种子 97061086，多个场景使用 20261226；均为作者公开样例参数。

**读取与验证状态**　已读图集文字、提示与参数及环境说明；未打开样图或 PNG 元数据，也未运行或核实作者速度。

<a id="n04"></a>

### N04 SeedVR2 与 VOSR2：单图双分支超分工作流

适用方向：采样精修、图像超分｜比较两条图像放大分支的配置与输出

**作者与原文**　daily233 · [SeedVR2 与 VOSR2：单图双分支超分工作流](https://github.com/daily233/comfyui-upscale-kit/blob/3ff9d20738a2815159b420bc35931344a76760b9/README.md)；GitHub，2026-12-26 22:31 提交。

**作者分享**　作者发布 SeedVR2 3B INT8 与 VOSR 2.0 1.4B 的两条独立图像超分工作流，并提供单图双分支滑动比较入口；README 对人物材质和文字几何的效果描述属于作者判断。

**公开配置与条件**　作者说明 SeedVR2 使用分块 VAE，VOSR2 使用 DiT/VAE 双分块，默认均为 4×；资源准备及模型使用条件应查看各自上游。

**读取与验证状态**　已读 README 并取得 SeedVR2 与 A/B 比较 JSON；未加载、查看对比图、测量显存或复跑。

<a id="n05"></a>

### N05 先在同一张角色组图统一画风

适用方向：人物插画、多主体关系｜先统一角色组图，再逐个细化人物

设计思路：组图定风格｜先让多位角色共享画面，再用组图和裁切图细化

**作者与原文**　Ho-Gyu-Lee 仓库实践记录（个人作者待核） · [先在同一张角色组图统一画风](https://github.com/Ho-Gyu-Lee/hello-omp/blob/8673a2c8f85008e281a298073e62394fe918e571/okf/development/ai-asset-generation.md)；GitHub 记录，2026-12-25 实践、12 月 26 日用户接受。

**作者分享**　韩文实践记录称，分别生成人物后再以单张风格图编辑，原有脸部比例可能保留；将六名角色先置于一张 2 行 3 列组图，再结合全图和个人裁切图细化，可在该组实践中保持较统一的脸部比例、明暗与笔触。记录中的观察和接受是原项目报告。

**公开配置与条件**　作者记录使用 gpt-image-2-codex、六名角色、1536×1024 组图与三种画风；与每人单独编辑的比较样本有限，不能推广为所有模型的规律。

**读取与验证状态**　已读固定版本韩文文字并概述；未取得示例图、完整提示或每张实际参数，也未做本库复现。


## 来源覆盖与检索记录

| 来源 | 本次实际范围与结论 |
|---|---|
| stable diffusion／stablediffusion 吧 | **未执行** aiotieba 4.8.2 两吧 CREATE 检索；终端不可用，不能认定无新增。保留 [12 月 25 日实际水位](../2026-12-25/README.md#来源覆盖与检索记录)，恢复后核对吧名与入口重定向并补查中断时段。 |
| comfyui 吧 | **未执行**指定脚本；未取得列表或正文，不推进上次成功检索水位。 |
| bilibili | **未执行** SDK 检索、Sena404 投稿、字幕和媒体工具。是否有新稿未知；保留 12 月 25 日第 44 期水位及第 36–44 期画面待核记录。 |
| Reddit r/StableDiffusion | **原站未检查**。GitHub 连接器按原站路径和日期搜到 [转引来源](https://github.com/domoxiaojun/ai-digest/blob/5857a610a9a7449cbc21a92598612f8d46d3fc83/2026-12-26.html) 中的 [H3 Motion Context 原帖](https://www.reddit.com/r/StableDiffusion/comments/1yt69fn/h3_motion_context_v10_is_out_nexus_the_whole/)；原帖日期与内容待核，转引不能算原站覆盖。 |
| Reddit r/comfyui | **原站未检查**；GitHub 路径关键词搜索无匹配结果，不表示原站没有新帖。 |
| Hugging Face | **原站未检查**；GitHub 文档引用的模型或 LoRA 不等于模型卡、修订及讨论已读。保留此前成功水位。 |
| GitHub | 连接器查询 ComfyUI workflow、image prompt tutorial、Anima LoRA、MOSS Image、Krea 2 workflow、Illustrious LoRA、LoKr、ControlNet、upscale 与 inpainting 共 10 组近期提交，按固定提交读候选 README 和部分工作流 JSON；没有声称全站覆盖。 |
| Civitai | **原站未检查**，文章、模型与版本讨论、工作流和带配方作品均待补；原有作品流缺口继续保留。 |
| 其他来源 | 未另行访问；第三方站点转引仅为线索。 |

## 后续关注

1. 云端恢复后从两贴吧、B 站、Hugging Face 和 Civitai 各自上次实际成功水位继续补查；12 月 26–27 日部分日报不推进缺站水位。
2. 两个 Reddit 板块补查原帖；转引先核对原帖日期、作者及正文。
3. 按需核看 N01/N03 示例图及 N05 原项目角色组图，分别核实配置和许可；Sena404 第 36–44 期视频画面与词重仍待核。
