# 2026-12-12 每日生图社区发现

- **北京时间与时间窗**：GitHub 优先检查 12 月 11 日约 04:04 至 12 月 12 日 04:05 的新增和实质变化。两贴吧、B 站、Hugging Face 和 Civitai 仍以 [12 月 10 日](../2026-12-10/README.md#来源覆盖与检索记录)的实际读取范围为准。Reddit 缺口待补。
- **检索类型**：无具体差距要求的每日广泛发现。
- **执行状态**：部分完成。通过 GitHub 收录 10 项。云端启动的执行器能力查询失败，终端不可用，其他固定来源的原生检索未执行。未编译／加载、原样复跑／偏离复现、生成图片或检验收益。用户认可未记录。
- 感谢社区作者与维护者。以下是中文概述和本库整理的适用方向与设计思路，完整资料请回原文。

## 今日值得阅读

- Photo Finish 的旧照范例把修复图的色彩与原扫描的细纹理合成，有一张可以直接查看的三联对照。
- Krea2 场景台先审核构图卡，再填角色外观。配图中的湿玻璃与铁轨展示了不同的前景和纵深处理。
- HappyWan 提示增强和 H3 多轨修复分别补了参考素材的分工和二采时间表。漫画抠图、Ming 分层及分块精修也有可查版本。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 旧照修复／公开范例 | [Photo Finish v0.1.8 的 Color Only 保脸范例](#n01) | 老照片修复、局部对照｜用原扫描补回上色修复后的面部细节 | 设计思路：色彩与纹理分工｜沿用修复图的明暗和色彩，在未受损处借回扫描纹理 | bardisty · [v0.1.8 发布](https://github.com/bardisty/comfyui-photo-finish/releases/tag/v0.1.8) · [范例 08 JSON](https://github.com/bardisty/comfyui-photo-finish/blob/b66ba428fd13ee52b67787003860d5a10ff2032b/examples/08_keep_the_original_faces_in_any_restoration.json) | 把修复图的色彩和粗尺度明暗同原扫描细节合成，保留已处理的损伤区域。 | 发布、JSON 和作者三联裁图已读。 |
| 构图提示教程／工具更新 | [Krea2 场景台的构图卡与角色占位](#n02) | 提示词组织、构图控制｜先确认镜头与接触关系再写场景正文 | 设计思路：构图卡、角色占位｜先写景别、透视和遮挡，再单独接入角色外观 | Youtich-A · [固定操作手册](https://github.com/Youtich-A/Krea2-com-Scenario-Prompt-Generator/blob/4efc5b4167f0d911b8c59ee82103f68211162844/docs/USER_GUIDE.md) · [示例目录](https://github.com/Youtich-A/Krea2-com-Scenario-Prompt-Generator/blob/4efc5b4167f0d911b8c59ee82103f68211162844/resources/catalog.json) | 分步审核构图卡和正文，资源库补上可并读的提示词与图。 | 说明、示例目录、两张作者配图已读。精确生成配置未知。 |
| 视频提示与参考绑定 | [T8 v1.46.0 的 HappyWan 提示词增强](#n03) | 多参考控制、视频提示｜为图像、音频和源片分开指定参考用途 | 设计思路：素材分工、分段时轴｜先锁定哪段改什么，再把片段正文和参考分别交给下游 | T8mars · [v1.46.0 说明](https://github.com/T8mars/comfyui-minimax-h3-prompt-enhancer-T8/releases/tag/v1.46.0) · [中文指南](https://github.com/T8mars/comfyui-minimax-h3-prompt-enhancer-T8/blob/b3a11bbf3d6d90e002acf1b5ef2c9a87efb3afb5/docs/HAPPYWAN.md) | 把源片、首尾帧、普通参考和逐段正文按任务拆开。 | 发布、指南、参考示例 JSON 已读。视频示范未读。 |
| 视频续接／采样更新 | [Easy-Media 1.3.4 的 H3 多轨二采时间表](#n04) | 视频续接、采样精修｜检查多轨上下文片段的第二遍调度与来源 | 设计思路：分辨率分段、按段选片｜低分和高分各取对应上下文，再挑每段采用的结果 | yolain · [固定中文说明](https://github.com/yolain/ComfyUI-Easy-Media/blob/52edede684cfa743a9bec9d1fdc4a97c8ea3b388/README_CN.md) · [二采修复 #160](https://github.com/yolain/ComfyUI-Easy-Media/pull/160) | 补多轨使用说明，修复二采上下文缺少专用 sigmas 时的回退。 | 项目版本、中文说明与修复差异已读。视频未看。 |
| 漫画素材／版本更新 | [Comic Creator v1.81.0 的 BiRefNet 选型](#n05) | 漫画排版、图层合成｜在素材编辑与页面布局复用抠图模型选择 | 设计思路：前景分层、边缘保留｜先在素材层核对发丝和细线，再放进页面版式 | ketle-man · [固定变更](https://github.com/ketle-man/comfyui-comic-creator/blob/7210860aba86fb690da716d55975b744bca1250a/DEVLOG.md) · [布局手册](https://github.com/ketle-man/comfyui-comic-creator/blob/7210860aba86fb690da716d55975b744bca1250a/docs/manual/en/06_Chapter6_Layout_Tab_Part1.md) | Image 与 Layout 的背景移除共享 BiRefNet 文件选择，支持 v2 列表。 | 变更、布局与 Image 手册已读。抠图样片未核。 |
| 工作流与节点修正 | [Impact Pack 的 SEGS 插值、蒙版传递与调度终点](#n06) | 采样精修、兼容排错｜排查分块放大与细化过程中被忽略的条件 | — | ltdrdata／ComfyUI-Impact-Pack · [SEGS 与蒙版 #1374](https://github.com/ltdrdata/ComfyUI-Impact-Pack/pull/1374) · [调度终点 #1375](https://github.com/ltdrdata/ComfyUI-Impact-Pack/pull/1375) | 分块放大传递 latent 噪声蒙版，SEGS 采用所选插值，迭代钩子到达终值。 | 两份提交说明、实现差异和项目用例已读。 |
| 分层工作流／版本更新 | [VNCCS Utils 0.7.12／0.7.13 的 UniCanvas 图层拆分](#n07) | 图层合成、素材编辑｜把一张图拆成可独立改动的透明层 | 设计思路：按层指定内容、整体撤销｜为各层补充分拆描述，把结果作为一次操作加入画布 | AHEKOT · [固定变更日志](https://github.com/AHEKOT/ComfyUI_VNCCS_Utils/blob/dee8a33d0381465eabf04043777fc941fa4cb520/CHANGELOG.md) · [0.7.12 原始提交](https://github.com/AHEKOT/ComfyUI_VNCCS_Utils/commit/b7220971bbdb74cdbefc75e123d2523b6723450f) | UniCanvas 的栅格层可用 Ming-Image 拆成多个独立图层。 | 两个版本的变更与分层实现已读。实际图层未核。 |
| 图库检索／版本更新 | [Universal Extractor 2.0.0 的颜色与双引擎搜图](#n08) | 素材检索、配方整理｜用近似色或参考图找回图库中的变体与配方 | 设计思路：色板回查、画面对照｜从示例主色回查近色素材，再用参考图缩小候选 | Tera-Dark · [固定 2.0.0 发布记录](https://github.com/Tera-Dark/ComfyUI-Universal-Extractor/blob/921535a8769106747b65696e0d7a9438f703705f/docs/releases/2.0.0.json) · [中文检索说明](https://github.com/Tera-Dark/ComfyUI-Universal-Extractor/blob/921535a8769106747b65696e0d7a9438f703705f/docs/image-search.zh-CN.md) | 图库增主色筛选、镜像和中心裁切匹配，以及可选本地语义索引。 | 发布记录及使用说明已读。匹配率及资源占用未测。 |
| 区域 LoRA／兼容修正 | [MOSS BBOX Prompter 的区域 DoRA 检查](#n09) | 构图控制、兼容排错｜检查分框适配器是否能按区域施加 | — | ukr8b3g-cmyk · [兼容修正提交](https://github.com/ukr8b3g-cmyk/MossImage-BBOX-Prompter/commit/46f42db994a873a2081da293b5d75b4d70e39ed6) | 区域 LoHa 和 LoKr 也会在发现 DoRA 幅值时明确报错。 | 代码差异与作者说明已读。未核打包版本或加载效果。 |
| 配方与模型预设／发布确认 | [LoRA Manager v1.3.3 的模型采样预设](#n10) | 资源选型、配方整理｜为切换或随机选择的底模取用对应采样设置 | — | willmiao · [v1.3.3 Release](https://github.com/willmiao/ComfyUI-Lora-Manager/releases/tag/v1.3.3) | 发布说明确认旧视频配方修复入包，并为实际加载的模型选采样预设。 | 正式发布正文已读。未复核推荐参数来源图或运行结果。 |

## 当日分享

<a id="n01"></a>

### N01 Photo Finish v0.1.8 的 Color Only 保脸范例

**适用方向：老照片修复、局部对照｜用原扫描补回上色修复后的面部细节**

**设计思路：色彩与纹理分工｜沿用修复图的明暗和色彩，在未受损处借回扫描纹理**

- bardisty 于 12 月 11 日 16:55 发布 v0.1.8，新增范例 08。先对齐扫描与已修复图，Color Only 将低频颜色和明暗取自修复图，面部与头发的细纹理取自高分辨率扫描。启用 remove_damage 后把去尘、去划痕等区域的修复保留。JSON 中修复图来自作者的 Fibo 2 范例，Face Identity Check 分别连接合成前后，阈值预设 0.80。Color Only 本身无需生成模型，人脸分数节点初次使用需要 FaceNet 权重。 [版本说明](https://github.com/bardisty/comfyui-photo-finish/releases/tag/v0.1.8) · [固定范例](https://github.com/bardisty/comfyui-photo-finish/blob/b66ba428fd13ee52b67787003860d5a10ff2032b/examples/08_keep_the_original_faces_in_any_restoration.json)
- 实看作者的一张三联裁图。中间上色修复例使面颊更平滑，右侧 Color Only 例恢复部分纸面和肤面颗粒，仍保留上色。图示该脸分数由 0.94 到 0.98。作者报告另一个 Ideogram 4.6 案例只由 0.86 到 0.89，并提醒较大的脸形改动会沿用修复图。分数为作者工具输出。 [作者三联图](https://github.com/bardisty/comfyui-photo-finish/blob/b66ba428fd13ee52b67787003860d5a10ff2032b/docs/images/any_restoration.jpg)

<a id="n02"></a>

### N02 Krea2 场景台的构图卡与角色占位

**适用方向：提示词组织、构图控制｜先确认镜头与接触关系再写场景正文**

**设计思路：构图卡、角色占位｜先写景别、透视和遮挡，再单独接入角色外观**

- Youtich-A 于 12 月 12 日 01:58 更新源码和示例资源。作者先从中文描述及标签生成构图卡，核对景别、视角、空间层次、遮挡与接触面，再生成正文。人物台可单独审查外貌和服装，普通场景用 [CHARACTER] 将角色外观留给下游。程序内 Qwen 写词，Krea 2 等图像模型由外部工作流选择；手册说明也可手工复制提示。 [固定 README](https://github.com/Youtich-A/Krea2-com-Scenario-Prompt-Generator/blob/4efc5b4167f0d911b8c59ee82103f68211162844/README.md) · [操作手册](https://github.com/Youtich-A/Krea2-com-Scenario-Prompt-Generator/blob/4efc5b4167f0d911b8c59ee82103f68211162844/docs/USER_GUIDE.md)
- 实看目录中的两张 16:9 配图。便利店例用两侧湿玻璃门框夹出中景，地砖倒影接到门外冷光；月台例让近景两人和行李留在左侧，铁轨收向暖光，顶棚冷白光照亮湿地。示例条目提供画面提示与说明，逐图实际生效模型、LoRA 和采样配置未知。 [雨天便利店](https://github.com/Youtich-A/Krea2-com-Scenario-Prompt-Generator/blob/4efc5b4167f0d911b8c59ee82103f68211162844/resources/images/example_01.jpg) · [黄昏月台](https://github.com/Youtich-A/Krea2-com-Scenario-Prompt-Generator/blob/4efc5b4167f0d911b8c59ee82103f68211162844/resources/images/example_08.jpg)

<a id="n03"></a>

### N03 T8 v1.46.0 的 HappyWan 提示词增强

**适用方向：多参考控制、视频提示｜为图像、音频和源片分开指定参考用途**

**设计思路：素材分工、分段时轴｜先锁定哪段改什么，再把片段正文和参考分别交给下游**

- T8mars 于 12 月 12 日 00:26 发布 v1.46.0。HappyWanPromptEnhancerT8 提供文生、首尾帧、图／视频／音频参考、局部编辑和单向延长。作者将当前段正文、生成设置、素材绑定、所有段及诊断分成五路。Comfy 端引用按实际连接重新编号，槽名与目标编号需以绑定输出对照。作者的 85 秒写词示例为 40＋45 秒，各段时间从 0 起算。 [发布说明](https://github.com/T8mars/comfyui-minimax-h3-prompt-enhancer-T8/releases/tag/v1.46.0) · [中文指南](https://github.com/T8mars/comfyui-minimax-h3-prompt-enhancer-T8/blob/b3a11bbf3d6d90e002acf1b5ef2c9a87efb3afb5/docs/HAPPYWAN.md)
- 固定多参考示例只有一条图片输入。视频和保存节点处于禁用状态，视频节点保留 720P、adaptive、5 秒的示例预设。作者声明已用本机 Qwen4 GGUF 跑通写词，本库只读配置与说明。双向延长、桥接与 Remix 在作者指南中属于创作方案输出。 [参考示例 JSON](https://github.com/T8mars/comfyui-minimax-h3-prompt-enhancer-T8/blob/b3a11bbf3d6d90e002acf1b5ef2c9a87efb3afb5/example_workflows/happywan_reference_example.json)

<a id="n04"></a>

### N04 Easy-Media 1.3.4 的 H3 多轨二采时间表

**适用方向：视频续接、采样精修｜检查多轨上下文片段的第二遍调度与来源**

**设计思路：分辨率分段、按段选片｜低分和高分各取对应上下文，再挑每段采用的结果**

- yolain 于 12 月 11 日 17:38 合入多轨指南和演示入口，17:58 合入二采修复。该提交项目版本为 1.3.4。继[上次的上下文窗口](../2026-12-08/README.md#n07)，作者说明时间线可为每段保留提示词与参考，二采沿用上一段最终高分结果，输出环节可先预览并选择同段版本再合并。 [固定中文说明](https://github.com/yolain/ComfyUI-Easy-Media/blob/52edede684cfa743a9bec9d1fdc4a97c8ea3b388/README_CN.md) · [多轨指南 #158](https://github.com/yolain/ComfyUI-Easy-Media/pull/158)
- 代码在专用 context sigmas 未定义时沿用普通二采 sigmas，并统一识别后续上下文任务。作者用自定义、medium 和旧预设路径覆盖这个回退。具体项目的有效数值按接线和所选预设决定，本库未取得演示成片或复跑。 [二采修复](https://github.com/yolain/ComfyUI-Easy-Media/commit/52edede684cfa743a9bec9d1fdc4a97c8ea3b388)

<a id="n05"></a>

### N05 Comic Creator v1.81.0 的 BiRefNet 选型

**适用方向：漫画排版、图层合成｜在素材编辑与页面布局复用抠图模型选择**

**设计思路：前景分层、边缘保留｜先在素材层核对发丝和细线，再放进页面版式**

- ketle-man 于 12 月 11 日 16:54 提交 v1.81.0。继库内[气泡排版条目](../2026-12-08/README.md#n06)，本次变更在 Layout 的图片区和 Image 的 BG Remove 共用 BiRefNet 模型选择。手册列出 dis5k 通用、lite 轻量、hrsod 高分照片、cod 低前景对比等用途。Mask Editor One v0.1.14 起提供模型列表，旧版缺该字段时维持默认。BiRefNet-v2 还需要支持它的 ComfyUI。本库未核发丝或透明边缘输出。 [变更](https://github.com/ketle-man/comfyui-comic-creator/blob/7210860aba86fb690da716d55975b744bca1250a/DEVLOG.md) · [Image 手册](https://github.com/ketle-man/comfyui-comic-creator/blob/7210860aba86fb690da716d55975b744bca1250a/docs/manual/en/09_Chapter9_Image_Tab.md)

<a id="n06"></a>

### N06 Impact Pack 的 SEGS 插值、蒙版传递与调度终点

**适用方向：采样精修、兼容排错｜排查分块放大与细化过程中被忽略的条件**

- 12 月 11 日 19:56、21:46 的两笔提交接续库内[早前的迭代超分钩子修复](../2026-12-10/README.md#n10)。#1374 将 SEGS 重采样参数以 resample 传入，修正因位置参数错误而始终用 bicubic 的问题；分块采样前也透传输入 latent 已有的 noise_mask。 [#1374 固定提交](https://github.com/ltdrdata/ComfyUI-Impact-Pack/commit/18ca64f861968d805aadb918fb6fc46c4ea653c5)
- #1375 让放大与 Detailer 的 Noise Injection／Unsampler 在两轮及以上走到终值，仅一次时仍取初值。作者示例从 2.0 到 1.0 的四次迭代，此前末次为 1.25。已查代码和随附用例，发行包纳入情况及旧图受影响程度待核。 [#1375 固定提交](https://github.com/ltdrdata/ComfyUI-Impact-Pack/commit/6ec0f2a08534883f6c1ca142f99cd6da09ddb2b3)

<a id="n07"></a>

### N07 VNCCS Utils 0.7.12／0.7.13 的 UniCanvas 图层拆分

**适用方向：图层合成、素材编辑｜把一张图拆成可独立改动的透明层**

**设计思路：按层指定内容、整体撤销｜为各层补充分拆描述，把结果作为一次操作加入画布**

- AHEKOT 于 12 月 11 日 15:32 提交 0.7.12，17:13 提交 0.7.13。继库内[0.7.11 姿态相机记录](../2026-12-08/README.md#n05)，这次新读到 UniCanvas 将一个栅格层交给 Ming-Image 0.2 Design-Layer，支持 1–16 个带透明的可命名层。作者说明 Prompt Enhancer 可以结合图像和逐层说明，结果作为一次可撤销操作加入画布。0.7.13 的新增主要在编辑器连接。逐层 alpha、边界重建和成图未知。 [固定变更日志](https://github.com/AHEKOT/ComfyUI_VNCCS_Utils/blob/dee8a33d0381465eabf04043777fc941fa4cb520/CHANGELOG.md) · [分层实现](https://github.com/AHEKOT/ComfyUI_VNCCS_Utils/blob/dee8a33d0381465eabf04043777fc941fa4cb520/nodes/unicanvas/decompose.py)

<a id="n08"></a>

### N08 Universal Extractor 2.0.0 的颜色与双引擎搜图

**适用方向：素材检索、配方整理｜用近似色或参考图找回图库中的变体与配方**

**设计思路：色板回查、画面对照｜从示例主色回查近色素材，再用参考图缩小候选**

- Tera-Dark 于 12 月 11 日 23:59 提交 2.0.0。作者说明主色提取改用 OKLab／OKLCH，可以从十六进制色值或作品的主色块查找近色素材。图像指纹查询新增水平镜像和 84% 中心裁切变体。可选语义路径要求已有的本地视觉编码器及相应运行时，模型未配置时继续走指纹。另可查看配方中 LoRA 在本地是否存在并按条应用。源码版本已核，本库没有导入图库。 [固定 2.0.0 发布记录](https://github.com/Tera-Dark/ComfyUI-Universal-Extractor/blob/921535a8769106747b65696e0d7a9438f703705f/docs/releases/2.0.0.json) · [中文说明](https://github.com/Tera-Dark/ComfyUI-Universal-Extractor/blob/921535a8769106747b65696e0d7a9438f703705f/docs/image-search.zh-CN.md)

<a id="n09"></a>

### N09 MOSS BBOX Prompter 的区域 DoRA 检查

**适用方向：构图控制、兼容排错｜检查分框适配器是否能按区域施加**

- ukr8b3g-cmyk 于 12 月 11 日 22:05 提交修正。按代码差异，该区域路径对 LoRA、LoHa、LoKr 各自读取不同的 DoRA 幅值字段，遇到 DoRA 明确停止。目前该区域路径采用加性前向增量，核心实现不会在此应用 DoRA 幅值。记录范围限于 MOSS BBOX 分框入口。最近确认的发布标记为 v2.2.1，这笔提交在其之后。 [修正](https://github.com/ukr8b3g-cmyk/MossImage-BBOX-Prompter/commit/46f42db994a873a2081da293b5d75b4d70e39ed6)

<a id="n10"></a>

### N10 LoRA Manager v1.3.3 的模型采样预设

**适用方向：资源选型、配方整理｜为切换或随机选择的底模取用对应采样设置**

- willmiao 于 12 月 11 日 09:01 发布 v1.3.3。Model Sampling Preset 提供 Recommended、Custom、Manual，输出 steps、CFG、sampler 和 scheduler。前两种按执行时实际载入的模型解析，若本机缺采样器或调度器会提示替代。Recommended 源于样图推断，仍需回对应作品核某次运行实值。正式发布说明还确认[昨日提到的旧视频配方重导入](../2026-12-11/README.md#n07)已入包。 [Release 正文](https://github.com/willmiao/ComfyUI-Lora-Manager/releases/tag/v1.3.3)

## 来源覆盖与检索记录

| 来源 | 实际覆盖与限制 |
|---|---|
| 百度贴吧 stablediffusion | 云端启动时无法取得执行器配置能力，终端不可用。aiotieba 4.8.2 本轮未运行，CREATE 列表、stable diffusion 入口及全站类别词均未重查。沿用[上次范围](../2026-12-10/README.md#来源覆盖与检索记录)。 |
| 百度贴吧 comfyui | 同一执行器不可用。该吧 CREATE 列表、全站补查和楼主首楼本轮均未读取。Astron 备用同样需要进程环境，本轮未启用。 |
| bilibili | 指定 SDK 的按 pubdate 搜索、频道投稿、简介、字幕和抽帧本轮均未执行。Sena404 的历史记录仍为定位至投稿第 39 期，核读至投稿第 35 期／片内第 45 期。第 36–39 期片内标签与画面待补。 [系列索引](../2026-11-09/notes/Sena404画师串与相关分享.md) |
| Reddit | 终端不可用，当前工具无原生网页检索入口。本轮未查 r/StableDiffusion、r/comfyui 列表和原文。 |
| Hugging Face | 本轮未检查原生模型列表、模型卡与社区讨论。项目文档所列模型入口仅作为引用来源，未推断 Hugging Face 新增量。 |
| GitHub | 实际检索 ComfyUI workflow、prompt、LoRA、ControlNet、model、image node、inpaint、upscale 八组近期仓库，核对入选项目的固定版本、Release、公开 JSON、代码差异和部分作者图。另查 [DFloat11 的 Ideogram 兼容提交](https://github.com/mingyi456/ComfyUI-DFloat11-Extended/commit/92666c235dd56892c40bafbf6e2767efce5fb2fb)，改动限于所读适配规则，未独立入选。 |
| Civitai 社区／论坛 | 本轮未检查原生文章、模型与版本讨论、工作流、作品配方和经验分享。LoRA Manager 的 Civitai 视频用法来自 GitHub 作者 Release。 |
| 补充来源 | 读到 GitHub 作者示范与说明所附模型入口，本轮未查其他独立论坛。 |

## 后续关注

- 两贴吧和 B 站接回 12 月 10 日可读水位。重查 Sena404 最新投稿与第 36–39 期的片内标签，补读 Reddit、Hugging Face 和 Civitai 的原生内容。
- 对照 Photo Finish 的脸形变化限制，补查 UniCanvas 分层的实际透明边界，以及 HappyWan／H3 工作流示例的下游成片。
