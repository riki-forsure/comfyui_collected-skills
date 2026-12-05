# 2026-12-06 每日生图社区发现

- **北京时间与时间窗**：承接 12 月 5 日约 04:05 的归档水位，截至 12 月 6 日约 04:00。原始发布与更新分别记载，日期除另注均为北京时间。
- **检索类型**：无具体差距要求的每日广泛发现。
- **执行状态**：部分受限，精选 7 项。云端执行器启动失败，终端无法使用。贴吧和 bilibili 的指定脚本未运行，原平台列表水位未推进。Civitai 原生页面及部分 HF 模型卡不可读。编译／加载、原样复跑／偏离复现、实际成图及收益验证未执行，用户认可未记录。
- 感谢各位社区作者和维护者。本页为中文概述及本库学习备注，完整分享与后续更新请回原作者渠道阅读。

## 今日值得阅读

Easygoing 为八步 MOSS 合并模型更新了反推与放大工作流，公开附件可核采样值。Muse 分享 WAI v16 的四张角色制作流程图，将画风叠加、深度构图、透明素材及超分拆开。Krea 2 Turbo 的社区实践给出整单计时和提示组织顺序，另收录 H3 人物参考与口播、ComfyUI 子图复用及蒙版锐化。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 后训练模型／更新 | [MOSS-Image-8steps_clear BF16 与反推放大工作流](#n01) | 人物插画、自动提示、采样精修｜用反推描述生成八步插画并接放大 | 美术风格方向：明亮动画插画、高反差｜按作者描述，合并版突出明亮肤色与较强反差 | きまま／Easygoing（easygoing0114） · [note 原文](https://note.com/ai_image_journey/n/nf1c5b870a0ab) · [Civitai BF16 v3501307](https://civitai.com/models/3073205?modelVersionId=3501307) | MOSS-Image-SFT 合并 8 步 DMD LoRA 后再调权重，更新了反推提示与放大串接图。 | 原文、BF16 档案及作者 JSON 的关键节点已读。 |
| 角色插画工作流 | [Muse 的 WAI v16 四套工作流（2026 年 12 月版）](#n02) | 人物插画、深度控图、图层合成｜分开组织画风叠加、定构图与透明素材 | 设计思路：分阶段制作、深度约束｜用深度做取景模板，人物与背景分开处理 | Museと歩む画像生成 · [note 原文](https://note.com/hisho_no_kiroku/n/nd99aea2f665e) | 将日常角色制作拆为基础生图、深度控制、透明抠图和 2× 放大。 | 公开导读与依赖列表已读，付费附件未取。 |
| 图生图 LoRA | [H3 Image Reference Fidelity · Epoch 10](#n03) | 角色一致性、参考图编辑｜在换姿态和环境时保留参考人物特征 | 设计思路：保形与变姿、参考分工｜把人物身份和服饰交给参考，姿态留给编辑 | foolycoolywitch（HF 链接账号 banyenbkk） · [Reddit 原帖](https://www.reddit.com/r/StableDiffusion/comments/1yd7vzq/h3_image_reference_fidelity_lora/) · [作者 HF 入口](https://huggingface.co/banyenbkk/H3_Image_Reference_Fidelity) | 作者尝试减少参考人物改姿势时的脸、体量和肤色漂移。 | 主帖、部分评论及帖子时间元数据已读，模型卡与逐图配方未取。 |
| 采样与提示实践 | [Krea 2 Turbo 的整单耗时和提示词组织](#n04) | 采样精修、提示词组织｜查看批量竖图的采样取值和提示顺序 | 设计思路：描述分段｜按主体、场景、光线、相机顺序组织提示 | Thick_Chain4708 · [Reddit 原帖](https://www.reddit.com/r/FluxAI/comments/1yd5e34/krea_2_turbo_in_production_8_steps_cfg_1/) | 作者分别给出近期整单计时和更长时间段的角色 LoRA 使用比例。 | 主帖和发布时间元数据已读，无公开日志原件与图内配方。 |
| 工作流组织教程 | [ComfyUI 子图与 Blueprint（实验室第 25 回）](#n05) | 自动化工作流、流程复用｜将抠图与底色合成打包为可复用节点 | — | さくらプログラミングスクール · [note 原文](https://note.com/sakura_p_school/n/n204103aac6e9) · [ComfyUI 子图文档](https://docs.comfy.org/interface/features/subgraph) | 教程以 3D 前处理为示例，解释跨边界连线、控件提升和独立实例。 | 公开教程主要步骤、版本记录与官方蓝图文档已读。 |
| 上游节点变更 | [ComfyUI ImageSharpen 增加 MASK 支持](#n06) | 采样精修、蒙版处理｜把锐化节点直接接到支持蒙版的分支 | — | comfyanonymous · [合并 PR #18203](https://github.com/Comfy-Org/ComfyUI/pull/18203) · [固定提交](https://github.com/Comfy-Org/ComfyUI/commit/8c0b9b2e2c908dc4c708eae46b65b08ee90a9d6a) | 同一个 ImageSharpen ID 可接受 IMAGE 或 MASK，并返回相同类型。 | 合并状态、提交时间和节点差异已读。 |
| 视频教程 | [MiniMax H3 与 LongMedia 的角色表、口播分段](#n07) | 角色一致性、视频续接｜用多角度角色表约束分段生成的口播 | 设计思路：角色表、静态表演｜用多视角固定服饰和脸，先做动作克制的镜头 | ハカセ アイ（Ai-Hakase） · [note 原文](https://note.com/ai_hakase/n/nf597e94e5ddd) | 作者在 H3 Ref2VA 前准备角色表，再按段延长口播。 | 公开方法、适用场景与失败说明已读，会员附件未取。 |

## 当日分享

<a id="n01"></a>

### N01 MOSS-Image-8steps_clear BF16 与反推放大工作流

**适用方向：人物插画、自动提示、采样精修｜用反推描述生成八步插画并接放大**

**美术风格方向：明亮动画插画、高反差｜按作者描述，合并版突出明亮肤色与较强反差**

- **原作者与原文**：きまま／Easygoing（easygoing0114） · [note 原文](https://note.com/ai_image_journey/n/nf1c5b870a0ab) · [Civitai BF16 v3501307](https://civitai.com/models/3073205?modelVersionId=3501307)
- **时间与原作者分享**：note 原题《MOSS-Image-8steps_clear を公開！ 肌色を明るく描写する高速なアニメ向きモデル》，北京时间 12 月 4 日 16:05 发布。作者在 12 月 5 日更新工作流。底模为 OpenMOSS-Team 的 MOSS-Image-SFT，DMD LoRA 由 lodestones 提供。作者用 RTX 4060 Ti 16GB 记录耗时，称八步版相较常规 SFT 用时约五分之一，并报告部分写实画面容易过曝，成图可能有噪感、变化较少。
- **两种设置来源**：BF16 版本档案转录的作者通用建议是 Euler／normal、CFG 1、8–12 步。对照作者的 [12 月 5 日工作流 JSON](https://note.com/api/v2/attachments/download/ce85b86efd61a3ff9870f342d3b4c9f0)，采样节点保存 8 步、CFG 1、Euler／normal、denoise 1，空 latent 预设 1024×1024、batch 1。可见模型文件 `MOSS-Image-8steps_clear_BF16.safetensors`、编码器 `qwen3.5_9b_bf16.safetensors`、VAE `flux2-vae_small.safetensors` 和 TextGenerate 节点。以上是附件值，未取得示范图内嵌实值。
- **证据范围及旧记录**：原生 Civitai 版本页和 HF 卡本次未加载。BF16 版本 ID、作者建议和文件名来自 [CivArchive 公开档案](https://civarchive.com/models/3073205?modelVersionId=3501307) 与作者文章交叉核对。示范画风依据作者文字。本条为合并八步权重和新工作流，与 [12 月 4 日归档的 60K 四步 LoRA 资料](../2026-12-04/README.md#n01) 属于不同发布。

<a id="n02"></a>

### N02 Muse 的 WAI v16 四套工作流（2026 年 12 月版）

**适用方向：人物插画、深度控图、图层合成｜分开组织画风叠加、定构图与透明素材**

**设计思路：分阶段制作、深度约束｜用深度做取景模板，人物与背景分开处理**

- **原作者与原文**：Museと歩む画像生成 · [note 原文](https://note.com/hisho_no_kiroku/n/nd99aea2f665e)
- **时间与原作者分享**：北京时间 12 月 5 日 09:42，原题《ComfyUIワークフローパック［2026年12月版］》。作者用原创角色西園ミラ贯穿四张图。作者称用深度模板固定人物举相机看取景器的构图，并单独输出透明人物以便换背景。
- **公开条件**：基础为 Illustrious 系 WAI v16（`waiIllustriousSDXL_v160.safetensors`）。公开文字列 GEN(illust) 0.2v、IFL_v1.0_IL、sos_goofy_il、Almondman [style]-Illus，深度路径用 Xinsir SDXL Depth 和 Depth Anything V2 ViT-L，2× 放大路径用 Real-CUGAN 系 `up2x-latest-conservative.pth`。作者提供的基准尺寸是 1248×1824。
- **读取与本库备注**：读到公开演示说明和四个 JSON 文件名。附件与后半说明在付费段，未核节点连线、各 LoRA 权重、示范图及逐图实值。分图有助于明确每个阶段要保持的条件。

<a id="n03"></a>

### N03 H3 Image Reference Fidelity · Epoch 10

**适用方向：角色一致性、参考图编辑｜在换姿态和环境时保留参考人物特征**

**设计思路：保形与变姿、参考分工｜把人物身份和服饰交给参考，姿态留给编辑**

- **原作者与原文**：foolycoolywitch（HF 链接账号 banyenbkk） · [Reddit 原帖](https://www.reddit.com/r/StableDiffusion/comments/1yd7vzq/h3_image_reference_fidelity_lora/) · [作者 HF 入口](https://huggingface.co/banyenbkk/H3_Image_Reference_Fidelity)
- **时间与原作者分享**：北京时间 12 月 5 日 11:47:46，原题 *H3 Image Reference Fidelity Lora*。作者认为适配器可以在 H3 Image 图生图中多保留人物脸部、体量、服饰和颜色，同时允许姿势变化。与 H3 Video Image 路线的角色表 A/B 仍有限。
- **公开条件**：作者推荐 Epoch 10、strength 1，无触发词。作者称单独用于文生图或短提示的表现欠佳，和别的 LoRA 叠加可能改变表现。实际权重文件名、版本 ID、完整提示和对照设置待核。
- **证据范围**：Reddit 原帖和部分讨论已读，图片入口回到帖子，仅取得图像替代文本。HF 模型卡及 [作者给的 Civitai 入口](https://civitai.red/models/3074253/h3-image-reference-fidelity) 均受限。评论中的兴趣和使用倾向没有作为效果验证。

<a id="n04"></a>

### N04 Krea 2 Turbo 的整单耗时和提示词组织

**适用方向：采样精修、提示词组织｜查看批量竖图的采样取值和提示顺序**

**设计思路：描述分段｜按主体、场景、光线、相机顺序组织提示**

- **原作者与原文**：Thick_Chain4708 · [Reddit 原帖](https://www.reddit.com/r/FluxAI/comments/1yd5e34/krea_2_turbo_in_production_8_steps_cfg_1/)
- **时间与原作者分享**：北京时间 12 月 5 日 09:37:55。作者线上工作流用 INT8 Krea 2 Turbo、batch 1、8 步、CFG 1、ER-SDE／beta，可加载用 Krea 2 Raw 训练的角色 LoRA。作者称近期 100 个完成任务中位数 22 秒、范围 22–25 秒，含后处理。7 月 13 日到 10 月 18 日的 21,111 次请求里，64% 用角色 LoRA、93% 为 9:16。
- **证据限制**：两组数字来自不同统计窗口。作者未公开日志原件、具体 GPU、量化文件名或完整工作流，且没有做 CFG 0 与 1 的受控比较。约 1,100 字符是作者提示长度中位数，可参考的是主体→场景→光线→相机的顺序。
- **本库备注**：这次可复查的是作者报出的 ComfyUI 设置及统计定义，精度取舍和同图结果待核。

<a id="n05"></a>

### N05 ComfyUI 子图与 Blueprint（实验室第 25 回）

**适用方向：自动化工作流、流程复用｜将抠图与底色合成打包为可复用节点**

- **原作者与原文**：さくらプログラミングスクール · [note 原文](https://note.com/sakura_p_school/n/n204103aac6e9) · [ComfyUI 子图文档](https://docs.comfy.org/interface/features/subgraph)
- **时间与原作者分享**：北京时间 12 月 5 日 10:42，原题《ComfyUI実験室 第25回 サブグラフとブループリント：大きなワークフローをすっきり》。教程将底色图、抠图模型加载与合成等四个节点封装为子图。跨边界的连线成为输入输出，常调项可提升到外部。
- **版本条件**：作者用 ComfyUI 0.46.0、前端 1.59.6，另注明子图需前端 1.24.3 起，保存 Blueprint 需 1.27.7 起。官方文档确认蓝图发布到节点库及独立编辑。作者在工作流 JSON 的 `definitions.subgraphs` 观察到实例定义，示例蓝图保存在 `user/default/subgraphs`。
- **本库备注**：适合复用模型已固定、仍需暴露少量参数的局部流程。读了教程步骤和官方说明，未加载示例图，也未检查本机蓝图路径。

<a id="n06"></a>

### N06 ComfyUI ImageSharpen 增加 MASK 支持

**适用方向：采样精修、蒙版处理｜把锐化节点直接接到支持蒙版的分支**

- **原作者与原文**：comfyanonymous · [合并 PR #18203](https://github.com/Comfy-Org/ComfyUI/pull/18203) · [固定提交](https://github.com/Comfy-Org/ComfyUI/commit/8c0b9b2e2c908dc4c708eae46b65b08ee90a9d6a)
- **时间与原作者变更**：北京时间 12 月 5 日 15:53 合并。节点 ID 仍为 `ImageSharpen`，标题为 `Sharpen Image/Mask`，类型绑定使输入图像返回图像、输入蒙版返回蒙版。提交差异显示卷积前后使用图像／蒙版布局转换。
- **公开配置与状态**：显示参数仍有 `sharpen_radius`、`sigma`、`alpha`，默认值各为 1。精确证据为提交 `8c0b9b2e2c908dc4c708eae46b65b08ee90a9d6a`。已核进入主分支，稳定包首个包含版本待核。
- **本库备注**：节点类型更新可减少为后期锐化而绕行的转换。资料未提供蒙版边缘画质对照。

<a id="n07"></a>

### N07 MiniMax H3 与 LongMedia 的角色表、口播分段

**适用方向：角色一致性、视频续接｜用多角度角色表约束分段生成的口播**

**设计思路：角色表、静态表演｜用多视角固定服饰和脸，先做动作克制的镜头**

- **原作者与原文**：ハカセ アイ（Ai-Hakase） · [note 原文](https://note.com/ai_hakase/n/nf597e94e5ddd)
- **时间与原作者分享**：北京时间 12 月 4 日 17:41。原文介绍 ComfyUI、P-H3-Image 角色表、MiniMax H3 和 LongMedia 的组合。可由一张输入图先生成角度／表情不同的角色参考，或提交现有角色表，可选输入声音，再分段生成约 30 秒口播。
- **版本与限制**：原文以 H3 Ref2VA 为路线，称单段 4–15 秒。作者称大笑、站起或大幅挥手容易让口部或背景变形，建议先看静态说话。未取得会员段的工作流或 Notebook，精确量化、分段重叠和逐镜设置待核。
- **本库备注**：与 [H3 四向场景参考](../2026-12-05/README.md#n05) 同样把视角准备放在生成前，本条的参考对象是人物和服装，应用是分段口播。未看视频或逐帧对照。

## 来源覆盖与检索记录

| 平台／吧名 | 实际入口或查询 | 读取范围及结果 |
|---|---|---|
| 百度贴吧 stablediffusion | aiotieba 4.8.2 脚本无法启动。网页仅试了 `stablediffusion` 和带空格的 `stable diffusion` 入口，并查 Anima／工作流类别。 | 两入口网页均不可读。搜索结果泛化到其他吧，未取得本窗首楼及 CREATE 列表，未复核本轮重定向。上次脚本实际查询中，带空格返回 `stable`，见[上轮记录](../2026-12-05/README.md#实际平台覆盖)。 |
| 百度贴吧 comfyui | aiotieba 4.8.2 脚本无法启动。网页仅试了 `comfyui` 入口及工作流／教程／模型搜索。 | 入口不可读，未取得本窗 CREATE 列表、首楼与日期。Astron 也需要执行环境，本轮未启用。两吧均保留为有访问缺口。 |
| bilibili | 网页补搜 ComfyUI 教程、模型、工作流、提示词／构图，尝试按发布时间的站内入口、Sena404 UID 视频页及第 36、37 期直达链接。 | 网页索引只见旧教程或无关结果，站内最新及 UID 入口未取得；指定 17.4.2 只读脚本未运行。简介、字幕、画面、OCR、ASR 与配置均无本轮可用增量。 |
| Reddit | 分别检查 `r/StableDiffusion`、`r/comfyui` 的网页新帖入口，交叉以 LoRA、工作流、构图控制、提示与配方搜索，并补 `r/FluxAI`。 | 网页列表为较旧快照。个帖读到 H3 LoRA 主帖和部分评论、Krea 主帖，个帖 JSON 核对发布时间。另查 Anima Prompting、Qwen 多参考与 GCMP，按现有索引去重。 |
| Hugging Face | 查文生图近期更新列表、图生图列表和 Anima／Illustrious／NoobAI、LoRA 关键词，打开 NTELoras 等候选卡和 MOSS／H3 作者链接。 | 可读列表网页、部分模型卡。按更新排序的图生图入口、H3 与 MOSS 作者模型卡和提交入口未取得。NTELoras 取得卡页，公示版本时间未核，本轮仅留线索。 |
| GitHub | 以更新区间查工作流、LoRA、提示词、ControlNet，四类回传 12／12／12／4 条候选，跨类有重叠。 | 补查 LoRA Pipeline、NH-Nodes、EasyUseAnima、Workflow Studio 与 ComfyUI 提交。阅读 ImageSharpen PR 和固定提交差异，另打开官方工作流包 v0.11.126 发布记录。 |
| Civitai 社区／论坛 | 尝试文章教程、模型版本、新工作流和作品入口与检索。从作者原帖跟到 MOSS-Image-8steps_clear BF16 与 H3 Reference Fidelity。 | 原生文章、最新页、模型 API 和选定版本入口均未读到正文。MOSS 的具体 BF16 版本资料来自作者文章和 CivArchive，对应的版本讨论、工作流列表及带配方作品仍有缺口。 |
| 其他作者资料 | 日文交叉查询角色、LoRA、工作流、3D 姿态及教程，打开 note 作者分享和 ComfyUI 官方子图文档。 | 取得 Easygoing 文章及更新 JSON、Muse 公开导读、子图教程和 H3 口播公开段。付费／会员附件未取得。 |

### Sena404 系列跟进

尝试访问 UID 341674866 视频页、[投稿第 36 期](https://www.bilibili.com/video/BV1TF1CzwEfq/)和[投稿第 37 期](https://www.bilibili.com/video/BV12CkszME9J/)，网页未取得内容。第 38 期的网页关键词未命中可核投稿。上次确认的最新已定位投稿为第 37 期，完整收录水位为投稿 35／片内 45。第 36、37 期的画面、参数卡和片内号仍待核，见[系列索引](../2026-11-09/notes/Sena404画师串与相关分享.md)。

## 后续关注

- 贴吧与 bilibili 的指定工具下次可用时，从 12 月 5 日约 04:05 的成功水位回补，优先补两吧首楼日期、Sena404 投稿列表和第 36、37 期画面。
- 跟进 H3 Reference Fidelity 的精确文件及同图配置、MOSS 合并版的量化文件条件和 ComfyUI 蒙版锐化首次进入的稳定版本。
- Civitai 原生入口恢复后补版本讨论与带配方作品。已读的作者资料、档案和公开 JSON 保留本轮读取范围。
