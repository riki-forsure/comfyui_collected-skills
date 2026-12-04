# 2026-12-05 每日生图社区发现

- **北京时间与时间窗**：从 2026-12-04 约 04:00 的归档水位查到 12 月 5 日约 04:05。原始发布和版本更新日期分别记载。跨平台日期除另注均为北京时间。
- **检索类型**：无具体差距要求的每日广泛发现。
- **执行状态**：精选 8 项。两贴吧、B 站投稿列表、Hugging Face、GitHub 及 Civitai 部分公开内容可读。Reddit 原生最新列表、所尝试的 B 站字幕及公开媒体、部分 Civitai 附件与作品配置受限。编译／加载、原样复跑／偏离复现、实际成图和收益验证未执行。用户认可未记录。
- 感谢社区原作者和维护者。本页为中文摘要与本库学习备注，原文收录完整分享及后续更新。

## 今日值得阅读

BravikronLabs 用两颗种子寻找 LoRA 最低可用权重，还公开了两份五档工作流。FramebyDean 的 RelayVSR 实测区分了成片放大和重跑生成的耗时。另收录 H3 四向场景参考、视频续接与剪接、Krea 角色肖像、一步非配对图像转换、ComfyUI 长会话性能及 Kandinsky 剪枝版加载条件。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| LoRA 教程 | [Z-Image Base／Turbo 角色 LoRA 权重网格](#n01) | 画风／LoRA 搭配、角色一致性｜用固定种子找角色成形且细节未过载的权重 | 设计思路：变量控制、局部细察｜先固定场景和随机种子，再放大检查脸部和材质 | BravikronLabs · [Civitai 原文](https://civitai.com/articles/40586) · [作者完整版](https://bravikron.com/how-to-test-lora-strength.html) | 用 0 权重作基线，换第二颗种子确认，再选择最低够用权重。 | 正文、Wren 拼图和两份 UI JSON 已读。 |
| 视频超分实测 | [RelayVSR：8 秒成片的 2× 放大](#n02) | 采样精修、视频超分｜按模型和解码器配对放大已生成的视频 | — | FramebyDean · [B 站原视频](https://www.bilibili.com/video/BV1H3kszcEEn/) · [Comfy-Org 资源清单](https://huggingface.co/Comfy-Org/RelayVSR/tree/202c35eb0a5bb64b7017d5a09ea9acea87b7a081) | 作者把 1024×768 的 8 秒视频放大到 2048×1536。 | 完整简介、分 P 元数据和资源文件清单已读。 |
| 社区排错 | [ComfyUI 长会话卡顿与历史队列性能](#n03) | 兼容排错、性能调优｜按历史请求、缩略图和画布定位长会话卡顿 | — | marres／xmarre · [Reddit 原帖](https://www.reddit.com/r/StableDiffusion/comments/1yc51us/comfyuis_longsession_performance_issues_and_a/) · [前端议题 #24775](https://github.com/Comfy-Org/ComfyUI_frontend/issues/24775) · [后端议题 #18142](https://github.com/Comfy-Org/ComfyUI/issues/18142) | 把长会话开销拆为历史分页、原尺寸缩略图、重复请求与画布生命周期。 | 主帖、部分评论、两议题和三项 PR 状态已读。 |
| 图像转换模型 | [CycleDrift／CycleDrift-Z 一步非配对图像转换](#n04) | 线稿转图、图像转换｜查阅鞋类轮廓及动物域转换的任务模型 | — | Diiego-HA · [固定模型卡](https://huggingface.co/Diiego-HA/CycleDrift/blob/7c208a13f89657ec198333ee0253928ece5522fa/README.md) · [鞋类线稿元数据](https://huggingface.co/Diiego-HA/CycleDrift/blob/7c208a13f89657ec198333ee0253928ece5522fa/edges2shoes/cycledrift/AB/metadata.json) | 逐任务发布 256×256、DiT-B/2 的方向模型，Z 版增加离散条件。 | 固定卡、文件清单和鞋类 AB 元数据已读。 |
| 空间工作流 | [H3 Spatial Scene Mosaic v1.0](#n05) | 构图控制、场景一致性｜从单张参考提选四个方向供后续镜头使用 | 设计思路：多视角场景、四格参考｜先生成环转，再选清晰帧补足画外空间 | Crimson009 · [Civitai 固定版本](https://civitai.com/models/3073857?modelVersionId=3502246) · [H3 Toolkit 固定说明](https://github.com/Crimson009/ComfyUI-H3-Toolkit/blob/2c703aec838477110581e5760edc614ae149fa6d/README.md) | 从 4 秒环转筛出四个视角，拼成 MiniMax H3 的场景参考。 | 版本正文和节点说明已读，工作流附件受限。 |
| 角色 LoRA | [Ahros Melancholy v1.0](#n06) | 人物肖像、角色 LoRA｜用作者的短发描述切换原创角色的造型 | 美术风格方向：写实肖像、户外自然光｜两张示范以短金发、方下颌和柔光表现人物 | MelanchoIy · [Civitai 固定版本](https://civitai.com/models/3073910?modelVersionId=3502351) · [示范一](https://civitai.com/images/151156328) · [示范二](https://civitai.com/images/151156165) | 作者提供默认棕色寸头与短金发两种描述线索。 | 版本正文、文件名和两张作者示范已读。 |
| 视频教程 | [Prophetero Shot Builder v0.1.0-beta.1](#n07) | 镜头设计、视频续接｜比较两版镜头并用选定帧续接下一个镜头 | 设计思路：连续镜头、声画过渡｜保留角色与光线，挑连续帧并试听环境声衔接 | Prophetero · [Civitai 教程](https://civitai.com/articles/40569) · [GitHub 固定发布](https://github.com/artoftomworks-debug/prophetero-shot-builder/releases/tag/v0.1.0-beta.1) | 把相同起始种子的 A/B 镜头、续接帧、声音摘段和剪接放进同一流程。 | 教程、版本说明、发布附件清单和资源封面已读。 |
| 超分解读 | [Kandinsky ImageSR 2.0 Prune 2.7B 的专用加载路径](#n08) | 采样精修、兼容排错｜按 PyTorch 或 MLX 定位剪枝版加载路径 | — | ローカルAI実測ラボ，原模型 lvladikov · [note 原文](https://note.com/localai_jissoku/n/nb8341888fb80) · [固定模型卡](https://huggingface.co/lvladikov/Kandinsky-ImageSR-2.0-Prune-2.7B/blob/861ff98b005359230c6331ad3d73e90e06e1baf4/README.md) | 新解读回链现有权重，核对 Apple Silicon 所需的专用节点及 NVIDIA 数据口径。 | note 正文、固定模型卡和元数据已读。 |

## 分享详情

<a id="n01"></a>

### N01 Z-Image Base／Turbo 角色 LoRA 权重网格

**适用方向：画风／LoRA 搭配、角色一致性｜用固定种子找角色成形且细节未过载的权重**

**设计思路：变量控制、局部细察｜先固定场景和随机种子，再放大检查脸部和材质**

- **原作者与原文**：BravikronLabs · [Civitai 原文](https://civitai.com/articles/40586) · [作者完整版](https://bravikron.com/how-to-test-lora-strength.html)
- **发布时间和分享内容**：2026-12-05 02:42。原题 *How to Test LoRA Strength with a Grid (Why Z-Image Turbo Needs ~2.0)*。同一底模内固定配置，提示词保留触发词、人物类别和场景，把发色、眼色等身份线索留给 LoRA。两颗种子分别比较身份成形和过强后纹理／背景串入的阈值。
- **作者数据**：Wren、Mika Vale 是作者的 Z-Image Base 训练案例。作者给出 Base 28 步、CFG 4、约 1.0，Turbo 8 步、CFG 1、约 1.8–2.0。另列 Qwen-Image-2512 上自家 Detective Crumpet 的 0.8–1.0。倍率属于这些 LoRA 的经验。Base 和 Turbo 的步数及引导设置本身有差异。
- **公开配置**：读了 [Base UI JSON](https://bravikron.com/assets/workflows/strength_grid_base.json) 与 [Turbo UI JSON](https://bravikron.com/assets/workflows/strength_grid_turbo.json)。两份模板用 `wren_z_v1_1.safetensors`、`res_multistep`、`simple`，五个采样分支连至共享种子。Base 五档为 0／0.5／1／1.5／2，Turbo 为 0／1／1.5／1.8／2。作者站 Wren 拼图每行七档，标注种子 11 和 22。所阅预览可见渐深的铜红卷发与部分背景出现书架，皮肤局部判读以作者描述为准。
- **本库学习备注**：固定身份以外的描述，可以看出角色由哪一路条件带出。公开模板、拼图标注和作者总结各自保留。没有加载模板，也未取得每张示范图的嵌入参数。

<a id="n02"></a>

### N02 RelayVSR：8 秒成片的 2× 放大

**适用方向：采样精修、视频超分｜按模型和解码器配对放大已生成的视频**

- **原作者与原文**：FramebyDean · [B 站原视频](https://www.bilibili.com/video/BV1H3kszcEEn/) · [Comfy-Org 资源清单](https://huggingface.co/Comfy-Org/RelayVSR/tree/202c35eb0a5bb64b7017d5a09ea9acea87b7a081)
- **发布时间和分享内容**：2026-12-04 21:07，原题《RelayVSR 实测：ComfyUI 视频放大 2 倍，65 秒 vs 300 秒｜附工作流》。作者用独立模板处理成片，约 65 秒是后处理阶段，约 300 秒是工作台重跑生成并放大，两个数字所含步骤不同。
- **公开配置**：简介写明 `Load Video → RelayVSR Video Upscaler → Save Video`，2× 和 4× 各使用成对模型与解码器。资源清单可见 2× 模型 `relayvsr_x2_lightx2v_int8_convrot.safetensors` 和 `relayvsr_flash_vae_x2_fp32.safetensors`，本次未从画面复核作者实际选中的文件。作者称其 8 秒示范未接默认 5 秒裁切，帧率、时长和声音保持原样。
- **读取范围**：P1 共 253 秒，已读 SDK 完整简介。`zh-CN` 字幕要求登录，公开媒体主地址返回 403，同响应一个备用返回 567。硬件、逐帧画质、时间轴、工作流附件与实际参数未核。

<a id="n03"></a>

### N03 ComfyUI 长会话卡顿与历史队列性能

**适用方向：兼容排错、性能调优｜按历史请求、缩略图和画布定位长会话卡顿**

- **原作者与原文**：marres／xmarre · [Reddit 原帖](https://www.reddit.com/r/StableDiffusion/comments/1yc51us/comfyuis_longsession_performance_issues_and_a/) · [前端议题 #24775](https://github.com/Comfy-Org/ComfyUI_frontend/issues/24775) · [后端议题 #18142](https://github.com/Comfy-Org/ComfyUI/issues/18142)
- **时间和分享内容**：Reddit 原帖于本轮读取时显示当日新帖，分钟级发布时间待核。前后端跟踪议题于 2026-12-03 20:00 和 20:01 创建，为本轮经原帖关联补读。作者区分后端整段历史扫描、前端重复读取作业、队列缩略图解码原图、旧预览请求及重复渲染循环。
- **作者数据**：后端在 10,000 条保留作业的合成测试中，历史页读取由约 312 ms 降至约 34 ms。社区回复有人也感到长会话界面卡顿，原因仍需逐例核对。作者的两次会话网络抓包长度和请求组成有差异，适合用来辨认请求放大的现象。
- **状态与学习备注**：两跟踪议题开放，已查的 [历史分页 #18107](https://github.com/Comfy-Org/ComfyUI/pull/18107)、[有界缩略图 #18108](https://github.com/Comfy-Org/ComfyUI/pull/18108)、[轻量输出索引 #18136](https://github.com/Comfy-Org/ComfyUI/pull/18136) 当时均未合并。诊断记录里可分开量队列提交延迟、网络传输与采样耗时。其余 PR 的合并状态及不同工作流受益情况留待后续。

<a id="n04"></a>

### N04 CycleDrift／CycleDrift-Z 一步非配对图像转换

**适用方向：线稿转图、图像转换｜查阅鞋类轮廓及动物域转换的任务模型**

- **原作者与原文**：Diiego-HA · [固定模型卡](https://huggingface.co/Diiego-HA/CycleDrift/blob/7c208a13f89657ec198333ee0253928ece5522fa/README.md) · [鞋类线稿元数据](https://huggingface.co/Diiego-HA/CycleDrift/blob/7c208a13f89657ec198333ee0253928ece5522fa/edges2shoes/cycledrift/AB/metadata.json)
- **发布时间和分享内容**：2026-12-04 20:37 建立、20:50 更新，版本 `7c208a13f89657ec198333ee0253928ece5522fa`。模型卡列鞋类轮廓转图、AFHQ 动物域转换等任务，每种任务各有 CycleDrift 与带离散条件的 CycleDrift-Z。模型按任务、方法和变化方向拆开。
- **公开配置和条件**：作者写明 256×256、DiT-B/2 EMA 权重与 `stabilityai/sd-vae-ft-mse` 潜空间。抽读 `edges2shoes/cycledrift/AB` 元数据，标注 checkpoint step 30000、EMA decay 0.999。此处 step 是训练记录，模型卡所述推理为一步。卡页列 CC BY-NC 4.0 并要求遵循训练集限制，代码由作者标为 MIT。
- **本库学习备注**：鞋类线稿是此权重的公开输入范围，泛化到任意线稿、其他尺寸及 ComfyUI 接入均待查。卡页链接的 GitHub 说明接口返回 404，本轮依据 Hugging Face 资料，未取得代码或范例输出。

<a id="n05"></a>

### N05 H3 Spatial Scene Mosaic v1.0

**适用方向：构图控制、场景一致性｜从单张参考提选四个方向供后续镜头使用**

**设计思路：多视角场景、四格参考｜先生成环转，再选清晰帧补足画外空间**

- **原作者与原文**：Crimson009 · [Civitai 固定版本](https://civitai.com/models/3073857?modelVersionId=3502246) · [H3 Toolkit 固定说明](https://github.com/Crimson009/ComfyUI-H3-Toolkit/blob/2c703aec838477110581e5760edc614ae149fa6d/README.md)
- **发布时间和分享内容**：2026-12-05 01:17，v1.0，版本 ID 3502246。作者让 H3 从单张场景生成约四秒的环转，再筛选四帧可辨认方向拼成一张图，随后把拼图喂给 H3 作为参考。原作者报告室内案例更稳定，环转有时须重跑。
- **公开资料**：Toolkit README 写明 Video Mosaic 支持把已有环转视频拼图，另列生成环转的范例图。本轮读取固定提交 `2c703aec838477110581e5760edc614ae149fa6d` 的说明。Civitai 附件访问落入登录页，未解析该版本图节点、采样参数与拼图效果。
- **本库学习备注**：工作流把约束提前放进参考图。方向之间门窗、墙角与家具仍需要一致，便于后续判断环转独立生成的画外内容是否可用。

<a id="n06"></a>

### N06 Ahros Melancholy v1.0

**适用方向：人物肖像、角色 LoRA｜用作者的短发描述切换原创角色的造型**

**美术风格方向：写实肖像、户外自然光｜两张示范以短金发、方下颌和柔光表现人物**

- **原作者与原文**：MelanchoIy · [Civitai 固定版本](https://civitai.com/models/3073910?modelVersionId=3502351) · [示范一](https://civitai.com/images/151156328) · [示范二](https://civitai.com/images/151156165)
- **发布时间和作者说明**：2026-12-05 03:40，v1.0，版本 ID 3502351。Ahros 是作者 OC，LoRA 用 Gemini 生成的图像训练。作者说无需专门触发词，默认棕色寸头，写入 `blonde short hair` 选择短金发，推荐 0.8，范围 0.8–1.0。
- **本库看图**：两张预览都是白 T 恤户外半身，短金发、较平直的粗眉、轮廓分明的下颌和浅胡茬在两张均可见。示范一为侧身回看、神情收敛，示范二为正面坐姿开口笑，露出的肩臂体量较明显。虚化的绿植背景和柔和光线突出面部，两张画幅对腿部及完整头身比的观察有限。
- **版本条件和证据**：正文写 `KREA2`，Civitai 版本元数据为 `Krea 2 Turbo`，文件名 `ahros-krea-2-base-epoch-10.safetensors` 含 `base`。两张预览的作品元数据无配方，实际底模、权重、完整正负提示和跨检查点表现待核。

<a id="n07"></a>

### N07 Prophetero Shot Builder v0.1.0-beta.1

**适用方向：镜头设计、视频续接｜比较两版镜头并用选定帧续接下一个镜头**

**设计思路：连续镜头、声画过渡｜保留角色与光线，挑连续帧并试听环境声衔接**

- **原作者与原文**：Prophetero · [Civitai 教程](https://civitai.com/articles/40569) · [GitHub 固定发布](https://github.com/artoftomworks-debug/prophetero-shot-builder/releases/tag/v0.1.0-beta.1)
- **发布时间和分享内容**：教程发布于 2026-12-04 23:24，Civitai 资源版本 3502090 于 23:26 发布。作者用车站旅人做两镜头例子，固定主体、衣服、背景与光线，每个镜头只指定简洁动作和机位变化。续接帧可用尾帧、暂停帧或附近更清晰的帧，前移选帧时可同步裁短前镜头。
- **输入和公开配置**：Windows 初版 beta，Node.js 22+、FFmpeg、运行中的本地 ComfyUI，以及相应 H3 或 LTX 2.5 的模型与节点。起始图 PNG／JPG／WebP，小于 8 MiB。A/B 从同种子开始，可再各自改模型、节奏或提示，跨设置的结果适合比较成片取舍。环境声摘段会带入其中混有的对话和音乐。
- **读取范围和验证**：读了 [Civitai 资源版本](https://civitai.com/models/3073754?modelVersionId=3502090) 与 GitHub Windows、源码、Companion Workflows ZIP 的附件名，未取 ZIP 或逐镜配置。作者写 Windows 启动器及编辑能力用本地样例测试，独立干净安装的 H3／LTX GPU 全程还待验证。

<a id="n08"></a>

### N08 Kandinsky ImageSR 2.0 Prune 2.7B 的专用加载路径

**适用方向：采样精修、兼容排错｜按 PyTorch 或 MLX 定位剪枝版加载路径**

- **原作者与原文**：ローカルAI実測ラボ，原模型 lvladikov · [note 原文](https://note.com/localai_jissoku/n/nb8341888fb80) · [固定模型卡](https://huggingface.co/lvladikov/Kandinsky-ImageSR-2.0-Prune-2.7B/blob/861ff98b005359230c6331ad3d73e90e06e1baf4/README.md)
- **发布时间和分享内容**：note 解读 2026-12-05 01:07，北京时间。权重发布于 11 月 29 日，固定卡版本更新于 11 月 30 日，此处收录新解读。50 个块的注意力头由每块 20 减至 12，FFN 减半并经蒸馏，保留 1×／2×／4× 选项。
- **配置和数据来源**：模型作者卡页给出 NVIDIA H200、PyTorch、BF16 的对照，权重 GPU 内存 4.45 对 8.01 GB，1024 px 单瓦片 Transformer 0.098 对 0.144 秒。作者提供专用 PyTorch、Apple MLX 节点，PyTorch 路径含 NVIDIA、MPS、CPU。2.17 GB 是 INT8 权重文件大小，作者说明 MLX 当前没有对应的 INT8 速度或内存收益。
- **本库学习备注**：文章作者明确仅解读公开资料。用 H200 的测量理解剪枝方向，Mac 耗时及画质需另测。对照 [12 月 4 日 Native Upscaler v2.0](../2026-12-04/README.md#n08) 可按各自节点检查所需模型文件与形状条件。本轮未读范例图和实际工作流。

## 实际平台覆盖

| 平台／入口 | 实际范围与读取状态 |
|---|---|
| 百度贴吧 stablediffusion | aiotieba 4.8.2，`CREATE` 第 1 页 30 条，普通帖从 12 月 5 日 00:39 至 12 月 2 日 14:08，跨过上次水位。带空格的 `stable diffusion` 返回另一个 `stable` 吧，首条普通帖在 2 月，按实际回传吧名区分。全站最新补搜“工作流 提示词”“模型 LoRA”“教程 分享”，顺序为 26／30／30 条原始结果，逐帖按 tid、吧名和楼主首楼日期去重。读到 [Anima 在 RX 6750 XT 的分步骤排查讨论](https://tieba.baidu.com/p/11256217479)、[工作流展示](https://tieba.baidu.com/p/11257478904)等，取得首楼和部分回复文字，未核图片。速度讨论缺分项实测，展示帖缺公开配方，本轮无独立精选。 |
| 百度贴吧 comfyui | aiotieba 4.8.2，`CREATE` 第 1 页 30 条，普通帖从 12 月 4 日 21:53 至 11 月 29 日 01:52，跨过上次水位。结合上述全站类目搜索，并读[写实 LoRA 的皮肤网格问题](https://tieba.baidu.com/p/11256322511)首楼及 1 条回复。回复提低重绘二采，无按图配置和对照，本轮无独立精选。两吧均使用主工具。 |
| bilibili | bilibili-api-python 17.4.2，以 `pubdate` 查“ComfyUI 教程”12 页共 240 条原始列表记录，日期从 12 月 5 日 00:58 覆盖到 12 月 2 日 15:46。另查“生图 模型”“Anima 生图”“LoRA 画风”“AI生图 提示词”“ComfyUI 姿态 深度”各第 1 页，最后一组在本窗无命中。按 BV 去重读 RelayVSR、MOSS 工作流、超分工具汇总、H3 展示及 Sena 第 36、37 期完整简介。四个视频尝试指定 `zh-CN` 字幕和必要 P1 公开媒体，字幕需登录，媒体主、备地址均受限。没有取得抽样帧、OCR 或 ASR。 |
| Reddit | `r/StableDiffusion` 与 `r/comfyui` 原生 `/new.json` 均返回 403。经网页关键词和个帖补读长会话性能、[四向房间一致性讨论](https://www.reddit.com/r/StableDiffusion/comments/1ycigcm/how_to_make_a_consistent_location_on_4_sides/)及 [LoRA Manager 识别问题](https://www.reddit.com/r/comfyui/comments/1yc4kof/help_needed_with_a_workflow_issue_caused_by/)。长会话入选，房间帖以求助为主，LoRA 帖留作排错线索。网页索引补读覆盖部分个帖。 |
| Hugging Face | 生图按更新查 70 条、按创建查 35 条，图像编辑按更新查 35 条，并查 Anima、Illustrious、NoobAI 各 15 个候选。打开 CycleDrift 与其他多张候选模型卡，核对任务、文件、创建时间和 commit。RelayVSR 用固定文件清单核对配对关系。近期 DWD 的原卡版本早于本次水位，未列为当天新增。 |
| GitHub | 工作流、提示／节点、LoRA 类目更新结果分别抽查 25、10、20 条。查看项目 README、版本或近期提交，并关联长会话前后端议题、3 项具体 PR，打开 H3 Toolkit 和 Shot Builder 固定入口。CycleDrift 的原作者代码说明接口返回 404。 |
| Civitai | 文章 30、工作流 20、模型 40 条列表，并逐项读入选文章、模型／版本正文，检查工作流、版本讨论入口及作品记录。读了 LoRA 权重、视频续接教程与若干经验正文。抽读作品元数据，实看 Ahros 两张作者预览，其逐图 `meta` 为空。H3 Mosaic 和 RefMod Maker 附件落入登录页，部分作品预览未完整取得。未把 API 可读计作评论或逐图配方已读。 |
| 其他来源 | 日语 note 关键词最新 15 条，读 Kandinsky 剪枝解读并对照固定模型卡。Bravikron 作者站的完整文章、Wren 拼图与两个 JSON 已读。Comfy 官方论坛最新接口可达，抽查返回议题，未增选条目。 |

<a id="sena404"></a>

### Sena404 系列跟进

UID 341674866 投稿第 1 页返回 30 条，跨度为 10 月 21 日至 12 月 4 日。最新 [投稿第 37 期](https://www.bilibili.com/video/BV12CkszME9J/) 发布于 12 月 4 日 18:12:23，P1 107 秒。既有待补 [投稿第 36 期](https://www.bilibili.com/video/BV1TF1CzwEfq/) 发布于 12 月 2 日 17:53:13，P1 54 秒。两条完整简介都是单一连字符。各自媒体主地址返回 403，同一 SDK 响应内一个备用地址返回 567。指定 `zh-CN` 轨提示登录。片内号、标签、参数卡和画面仍待核，已核水位保留为投稿 35／片内 45。详见[系列索引](../2026-11-09/notes/Sena404画师串与相关分享.md)。

## 后续关注

- 追踪 Sena404 第 36、37 期公开媒体与参数卡。RelayVSR 有画面证据时补核硬件、加载文件和测量区间。
- 关注 ComfyUI 长会话议题与 PR 合并、H3 Mosaic 的公开配置，以及 Shot Builder 的独立 GPU 运行记录。
- Ahros 的 Krea 2 Base／Turbo 条件有作者说明或同图配方时再更新。Kandinsky 的 Apple Silicon 用时按芯片、节点和精度分别记录。
