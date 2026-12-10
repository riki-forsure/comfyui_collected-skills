# 2026-12-11 每日生图社区发现

- **北京时间与时间窗**：GitHub 优先查 12 月 10 日约 04:13 至 12 月 11 日 04:04 的新增和变化。Krea_xp Finisher 按原始发布时间补录。两贴吧和 B 站列表沿用 12 月 10 日脚本检索水位，Hugging Face、Civitai 沿用 12 月 10 日各自实际已读范围；Reddit 缺口尚未补齐。
- **检索类型**：无具体差距要求的每日广泛发现。
- **执行状态**：部分完成。GitHub 收录 8 项。云端执行器配置能力查询失败，终端不可用，其余固定来源未完成原生检索。编译／加载、原样复跑／偏离复现、实际成图和收益验证未执行，用户认可未记录。
- 感谢原作者和维护者。本页保留署名与直达链接，摘要、适用方向与设计思路为本库整理，完整资料请回原文。

## 今日值得阅读

- HaDeS MOSS Suite 可选脸、眼睛或手局部精修。XenoForge 的 SDXL 示例展示了怎么划分蒙版、裁切上下文与回贴边缘。
- Wildcard Pipeline 能把变量带到下一帧。Storyboard Generator 用中性角色名启动新分镜，保留逐片段提示的工作方式。
- FLUX 3.1 Video 模板分出首帧和多参考入口。Krea_xp Finisher 作为历史补录，提供可分别开关的局修与分块超分。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 局部重绘／版本更新 | [HaDeS MOSS Suite 1.0.7 的眼睛与手部精修](#n01) | 采样精修、局部重绘｜在 MOSS 流程内按脸、眼睛和手选择重绘范围 | 设计思路：局部取样、羽化回贴｜先从脸部裁图定位眼睛，再只对目标区域补细节 | DeVilDoNia · [1.0.7 变更](https://github.com/Devildonia/HaDeS-MOSS-Suite/blob/6cac38fcb8a51e0e4e7f96d2cf05e04442a7e735/CHANGELOG.md) · [Face Detailer JSON](https://github.com/Devildonia/HaDeS-MOSS-Suite/blob/6cac38fcb8a51e0e4e7f96d2cf05e04442a7e735/examples/HaDeS%20MOSS%20Suite%20-%20Face%20Detailer.json) | Face Detailer 可选择脸、眼睛或手，工作流仍能用上一版的比较节点检查差异。 | 变更、作者结果文字、示例节点与连线已读。逐图输出未核。 |
| 局部重绘工作流 | [XenoForge Inpaint Canvas 0.4.0 的 SDXL 局部回贴](#n02) | 局部重绘、蒙版控制｜按遮罩外接框保留上下文并把局部结果贴回 | 设计思路：裁切上下文、软边融合｜把重绘范围和采样上下文分开，再控制接缝位置 | Xeno443 · [固定说明](https://github.com/Xeno443/ComfyUI-XenoForgeInpaintCanvas/blob/2c6a05a5a64a69af958bf1bc1ef07690cd191e9d/README.md) · [SDXL 工作流](https://github.com/Xeno443/ComfyUI-XenoForgeInpaintCanvas/blob/2c6a05a5a64a69af958bf1bc1ef07690cd191e9d/example_workflows/xenoforge-inpaint-sdxl-v2.json) | 节点内画蒙版，局部采样，带软边回贴。结果视图可把本次输出送回画布。 | 固定说明、项目版本、SDXL 子图和结果面板截图已读。实际修图输出未核。 |
| 局修与超分／历史补录 | [FLUX.1 Krea dev 的 Krea_xp Finisher 工作流](#n03) | 采样精修、画风搭配｜用可旁路的局修和分块放大处理已生成图像 | 设计思路：局部重绘、分块细化｜沿用原图描述与已有 LoRA，按需重画小区域 | BloodRaiNxp · [固定作者说明](https://github.com/BloodRaiNxp/krea-xp-finisher-comfyui-workflow/blob/bc52f7598bc9c697b1780c0a85a0c37717119c7a/README.md) · [公开 JSON](https://github.com/BloodRaiNxp/krea-xp-finisher-comfyui-workflow/blob/bc52f7598bc9c697b1780c0a85a0c37717119c7a/Krea_xp_Finisher.json) · [Civitai v1.0 入口](https://civitai.com/models/3078442?modelVersionId=3509125) | FLUX.1 Krea dev 的成图后处理，局修与 2× 分块超分均可独立旁路。 | GitHub 说明、JSON、作者流程图已读。Civitai 版本入口来自上轮记录。 |
| 提示词自动化／发布 | [Wildcard Pipeline 2.24.0 的逐帧变量与提示运算](#n04) | 提示词组织、批量变体｜跨循环帧保留所需变量并按帧改写提示 | 设计思路：固定基础条件、逐帧变化｜把贯穿序列的设定留在基线，给单帧写独立例外 | DumiFlex · [2.24.0 发布说明](https://github.com/DumiFlex/ComfyUI-Wildcard-Pipeline/releases/tag/v2.24.0) · [合入 #570](https://github.com/DumiFlex/ComfyUI-Wildcard-Pipeline/pull/570) | Context Loop 可取上一帧值，Slider 和 Toggles 可为单帧保存覆盖。 | 发布说明与合入文件已查。未运行或生成示范。 |
| 视频分镜与提示／发布 | [Storyboard Generator v0.1.11-beta 的片段提示](#n05) | 多主体关系、提示词组织｜从审过的分镜中选片段并固定角色引用 | 设计思路：先审分镜、再写片段｜保留原始镜头和角色引用，按视频模型拆分时长 | impacifist · [v0.1.11-beta Release](https://github.com/impacifist/ComfyUI-Storyboard-Generator/releases/tag/v0.1.11-beta) · [固定使用说明](https://github.com/impacifist/ComfyUI-Storyboard-Generator/blob/0a9e30737353273da4c7016fc7016f340cc680af/README.md) | 空白分镜默认使用中性角色 ID，接续已有的转换、选片和提示节点流程。 | 发布说明、固定使用文档、英语转换面板截图已读。截图的转换结果为示例模拟。 |
| 官方视频模板 | [ComfyUI FLUX 3.1 Video 三种输入模板 0.11.132](#n06) | 视频工作流、多参考控制｜按角色、场景或首帧组织短镜头输入 | 设计思路：参考图分工、单镜头动作｜多图分别写引用职责，首帧分支重在动作推进 | Comfy-Org／Black Forest Labs · [模板入库 #1568](https://github.com/Comfy-Org/workflow_templates/pull/1568) · [多参考 JSON](https://github.com/Comfy-Org/workflow_templates/blob/4c11a13120e354e70ebcd20f197e3886b961a084/templates/api_bfl_flux3_1_r2v.json) | 文生、首帧和多参考三套模板，对照不同参考角色和输出预设。 | 模板入库提交、Partner Node 接口和三份 JSON 已读。示范视频未看。 |
| 配方导入／更新 | [LoRA Manager 的旧视频配方重新导入](#n07) | 配方整理、兼容排错｜从源作品重新导入缺失的旧视频工作流 | — | willmiao · [修复提交 #1256](https://github.com/willmiao/ComfyUI-Lora-Manager/commit/afcc1f67217c03e506a03800a309134393fe5ef1) | 旧视频工作流恢复统一走配方重新导入入口。 | 提交、前后端入口与随附测试代码的角色已读。未运行。 |
| 模型预设／节点版本 | [TA Model Preset v2.2.8 的独立无条件模型槽](#n08) | 资源选型、兼容排错｜给需要双模型 CFG 的流程准备单独无条件模型 | — | tmode-1960 · [v2.2.8 固定说明](https://github.com/tmode-1960/TA-ComfyUI-Nodes-Pack/blob/0f9e17bb0273d4273d94ad4d62f57d394b4e0db7/README.md) · [功能提交](https://github.com/tmode-1960/TA-ComfyUI-Nodes-Pack/commit/2e5041d54d3506f9c6770d56801ccce2c56bf4f5) | 模型预设可选配另一个模型并输出双模型标识，供下游使用。 | 版本说明与加载器代码差异已读。下游组合未试。 |

## 当日分享

<a id="n01"></a>

### N01 HaDeS MOSS Suite 1.0.7 的眼睛与手部精修

**适用方向：采样精修、局部重绘｜在 MOSS 流程内按脸、眼睛和手选择重绘范围**

**设计思路：局部取样、羽化回贴｜先从脸部裁图定位眼睛，再只对目标区域补细节**

- DeVilDoNia 于 12 月 10 日 17:52 提交 1.0.7。此前库内 [1.0.6 记录](../2026-12-09/README.md#n03) 关注蒙版内外对照，此版新增 Face Detailer 的 face／eyes／hands 目标。作者在脸部裁图内再找眼睛，手部框裁切则额外加宽，采用椭圆蒙版回贴。作者报告眼睛在脸部裁图的检出率为 91%，全图为 46%。这是作者测试中的检出结果。 [1.0.7 变更](https://github.com/Devildonia/HaDeS-MOSS-Suite/blob/6cac38fcb8a51e0e4e7f96d2cf05e04442a7e735/CHANGELOG.md)
- 固定 Face Detailer 图用 MOSS Image Base BF16、Qwen3.5 9B INT8、Flux2 VAE。目标仍是 face，细化节点种子固定为 1，降噪 0.5、8 步、CFG 1、裁切系数 1.6、裁图 1024。上游接了 HaDeS MOSS Turbo 8steps v2.0。数值属于该范例预设。作者在 12 月 11 日 02:23 另补 Turbo Faithful v0.1 在 Base、MossYume 等底模上的对照，有独立的条件与 MAE 统计。 [示例 JSON](https://github.com/Devildonia/HaDeS-MOSS-Suite/blob/6cac38fcb8a51e0e4e7f96d2cf05e04442a7e735/examples/HaDeS%20MOSS%20Suite%20-%20Face%20Detailer.json) · [作者实验记录](https://github.com/Devildonia/HaDeS-MOSS-Suite/blob/a667ee2c1972539ba7631b831fc8803e5d0ce794/tools/RESULTS.md#turbo-faithful-v01-on-other-models-and-on-anime-prompts-2026-12-10)

<a id="n02"></a>

### N02 XenoForge Inpaint Canvas 0.4.0 的 SDXL 局部回贴

**适用方向：局部重绘、蒙版控制｜按遮罩外接框保留上下文并把局部结果贴回**

**设计思路：裁切上下文、软边融合｜把重绘范围和采样上下文分开，再控制接缝位置**

- Xeno443 于 12 月 11 日 03:50 补写功能清单，固定提交的项目版本为 0.4.0。作者用 Forge 风格的 Only masked 路径解释工作流。先取蒙版外接框和像素 padding，按目标面积裁切采样，再回贴原图。融合带可放在遮罩边缘中间、外侧或内侧。本库实看结果面板截图，显示 original／result 输入和回送按钮，画面为待运行状态。 [固定说明](https://github.com/Xeno443/ComfyUI-XenoForgeInpaintCanvas/blob/2c6a05a5a64a69af958bf1bc1ef07690cd191e9d/README.md) · [结果节点截图](https://github.com/Xeno443/ComfyUI-XenoForgeInpaintCanvas/blob/2c6a05a5a64a69af958bf1bc1ef07690cd191e9d/images/thumbs/Inpaint_Result.jpg)
- SDXL 示例的 checkpoint 是占位，蒙版尺寸节点保存 1.1MP、32 px padding、最大宽高比 2.5。Inpaint Steps 连到子图的步数与降噪输入，节点预设 30 步、0.35 且关闭 exact_steps，按作者文档走 Forge 的 steps × denoise 模式。子图里另存的 28 步／0.60 被连线覆盖。外露采样器为 Euler ancestral、sgm_uniform、CFG 4，居中融合宽度 16 px。没有实跑有效步数或成图。 [SDXL 工作流](https://github.com/Xeno443/ComfyUI-XenoForgeInpaintCanvas/blob/2c6a05a5a64a69af958bf1bc1ef07690cd191e9d/example_workflows/xenoforge-inpaint-sdxl-v2.json)

<a id="n03"></a>

### N03 FLUX.1 Krea dev 的 Krea_xp Finisher 工作流

**适用方向：采样精修、画风搭配｜用可旁路的局修和分块放大处理已生成图像**

**设计思路：局部重绘、分块细化｜沿用原图描述与已有 LoRA，按需重画小区域**

- BloodRaiNxp 的 Finisher 首次在本库补录。12 月 10 日 19:47 的 GitHub 提交只同步标题；Civitai v1.0 已见于 12 月 10 日扫描，标记发布时间为北京时间 12 月 9 日 14:54。作者分享用 FLUX.1 Krea dev 处理已有图片，蒙版修复与分块放大各自可旁路。三个 LoRA 槽均默认旁路，选定文件后再启用。作者建议描述图中应该有的内容，因为放大阶段会用提示再采样。 [固定作者说明](https://github.com/BloodRaiNxp/krea-xp-finisher-comfyui-workflow/blob/bc52f7598bc9c697b1780c0a85a0c37717119c7a/README.md) · [版本入口](https://civitai.com/models/3078442?modelVersionId=3509125)
- 固定 JSON 预设 FP8 scaled、Flux Guidance 3、蒙版扩张 8 px，局修 Euler／simple、28 步、CFG 1、denoise 0.75。Ultimate SD Upscale 段用 4x-UltraSharp 作为放大模型，输出倍率 2×、1024² 分块、20 步与 denoise 0.30。局修有回贴原图连线。作者流程图是流程说明，逐图生成配方未取得。作者注明工作流 CC BY 4.0，权重适用独立许可。 [公开 JSON](https://github.com/BloodRaiNxp/krea-xp-finisher-comfyui-workflow/blob/bc52f7598bc9c697b1780c0a85a0c37717119c7a/Krea_xp_Finisher.json) · [作者流程图](https://github.com/BloodRaiNxp/krea-xp-finisher-comfyui-workflow/blob/bc52f7598bc9c697b1780c0a85a0c37717119c7a/krea_xp_finisher_graph.png)

<a id="n04"></a>

### N04 Wildcard Pipeline 2.24.0 的逐帧变量与提示运算

**适用方向：提示词组织、批量变体｜跨循环帧保留所需变量并按帧改写提示**

**设计思路：固定基础条件、逐帧变化｜把贯穿序列的设定留在基线，给单帧写独立例外**

- DumiFlex 于 12 月 10 日 09:08 发布 2.24.0。作者给出的例子是让循环帧从前一帧继承变量，用 prev 在动作、条件或拼接模板中引用旧值。源规则须在需要它的链路位置生效，跳过的帧仍参与变量传递；在第一帧，prev 为空。相应模块使用 schema 15。
- 作者还给出在提示中通过数值变量计算权重的例子，数学表达式功能对应 schema 14。可把 Slider 或 Toggles 的默认状态保留在 Base，仅为所选帧覆盖；会改变节点模式的 mute／bypass 行仍用全帧同一设置。以上是作者说明，本库未生成提示或图片。 [2.24.0 Release](https://github.com/DumiFlex/ComfyUI-Wildcard-Pipeline/releases/tag/v2.24.0)

<a id="n05"></a>

### N05 Storyboard Generator v0.1.11-beta 的片段提示

**适用方向：多主体关系、提示词组织｜从审过的分镜中选片段并固定角色引用**

**设计思路：先审分镜、再写片段｜保留原始镜头和角色引用，按视频模型拆分时长**

- impacifist 于 12 月 10 日 14:13 发布 v0.1.11-beta。新增空白分镜默认以 character_1、character_2 起始，已有工程沿用其原 ID；发布说明将减少预设性别暗示列为设计动机。作者流程是先编辑／锁定原分镜，再选择 MiniMax H3、Seedance 或 LTX 2.5 指南转换，将所选片段的 prompt 与 duration_seconds 接给相应工作流。更新已有节点需显式操作，工作流保存的是选择时的提示快照。 [Release](https://github.com/impacifist/ComfyUI-Storyboard-Generator/releases/tag/v0.1.11-beta) · [固定使用说明](https://github.com/impacifist/ComfyUI-Storyboard-Generator/blob/0a9e30737353273da4c7016fc7016f340cc680af/README.md)
- 本库实看作者的英语转换界面，能看到同一条提示把镜头大小、机位、左右站位、台词和反应分别写出。作者说明展示用模拟转换结果。H3／Seedance 参考模式可区分角色、背景、道具与其他，参考图需按清单另接给生成节点。实际成片及引用一致性的效果未知。 [转换界面截图](https://github.com/impacifist/ComfyUI-Storyboard-Generator/blob/0a9e30737353273da4c7016fc7016f340cc680af/docs/images/convert-en.png)

<a id="n06"></a>

### N06 ComfyUI FLUX 3.1 Video 三种输入模板 0.11.132

**适用方向：视频工作流、多参考控制｜按角色、场景或首帧组织短镜头输入**

**设计思路：参考图分工、单镜头动作｜多图分别写引用职责，首帧分支重在动作推进**

- Comfy-Org 于 12 月 11 日 00:56 把 FLUX 3.1 Video 三套模板加入 0.11.132，上游 ComfyUI Partner Node 于 12 月 10 日 20:19 合入。接口用远程 API，代码限制多参考分支合计 1–8 份图、视频和音频引用，首帧入口独立。作者示例把两个主体和一张场景分接三个图槽，提示用 @Image1／2／3 分工；首帧版只接一张图，把起身、机位移动和最后构图写成一个镜头。 [模板入库 #1568](https://github.com/Comfy-Org/workflow_templates/pull/1568) · [Partner Node #18352](https://github.com/Comfy-Org/ComfyUI/pull/18352)
- 三图参考示例预设 quality、3:4、6 秒、720p。首帧版为 quality、1:1、5 秒、720p，文生版为 quality、16:9、8 秒、720p。三者 JSON 初始种子字段是 42，提交后控件标为 randomize。视频产物、实际服务端种子和画质未读。 [多参考 JSON](https://github.com/Comfy-Org/workflow_templates/blob/4c11a13120e354e70ebcd20f197e3886b961a084/templates/api_bfl_flux3_1_r2v.json) · [首帧 JSON](https://github.com/Comfy-Org/workflow_templates/blob/4c11a13120e354e70ebcd20f197e3886b961a084/templates/api_bfl_flux3_1_i2v.json) · [文生 JSON](https://github.com/Comfy-Org/workflow_templates/blob/4c11a13120e354e70ebcd20f197e3886b961a084/templates/api_bfl_flux3_1_t2v.json)

<a id="n07"></a>

### N07 LoRA Manager 的旧视频配方重新导入

**适用方向：配方整理、兼容排错｜从源作品重新导入缺失的旧视频工作流**

- willmiao 于 12 月 10 日 14:26 合入 #1256。此处接续库内 [Civitai 权限筛选](../2026-12-09/README.md#n07) 的同项目新变化。补丁去掉独立 Fetch Workflow from Source 按钮和后端路由，统一走已有重新导入入口。提交中的用例展示旧视频配方可从源作品 API 的 comfy 元数据恢复 workflow／prompt，并保留已有用户编辑。依赖源作品仍能提供相关内容。此次按提交记录，发行包包含情况待核。 [修复提交](https://github.com/willmiao/ComfyUI-Lora-Manager/commit/afcc1f67217c03e506a03800a309134393fe5ef1)

<a id="n08"></a>

### N08 TA Model Preset v2.2.8 的独立无条件模型槽

**适用方向：资源选型、兼容排错｜给需要双模型 CFG 的流程准备单独无条件模型**

- tmode-1960 于 12 月 10 日 13:26 提交 v2.2.8 的模型预设改动。已核到配置新增可选 unconditional_model 字段，启用时用对应 weight_dtype 装载另一个模型并输出 model_uncond，同时给出 is_dual_model。作者以 Ideogram 4 的双模型结构为用法提示。实际接入仍依赖能消费这一路输出的下游；该功能提交记录的是预设和装载。 [固定说明](https://github.com/tmode-1960/TA-ComfyUI-Nodes-Pack/blob/0f9e17bb0273d4273d94ad4d62f57d394b4e0db7/README.md) · [功能提交](https://github.com/tmode-1960/TA-ComfyUI-Nodes-Pack/commit/2e5041d54d3506f9c6770d56801ccce2c56bf4f5)

## 来源覆盖与检索记录

| 来源 | 实际覆盖与限制 |
|---|---|
| 百度贴吧 stablediffusion | 尝试启动用于 aiotieba 4.8.2 的执行环境，能力查询失败，脚本未执行。CREATE 分页、带空格别名和全站补充搜索本轮未核。上次成功范围见[12 月 10 日记录](../2026-12-10/README.md#来源覆盖与检索记录)。 |
| 百度贴吧 comfyui | 同一执行器不可用，CREATE 与全站补查未执行。沿用上次的普通帖时间范围，未取得本轮原帖。Astron 备用也依赖进程环境，本轮未启动。 |
| bilibili | SDK 17.4.2 的广泛搜索、UID 341674866 最新投稿、简介、字幕及媒体本轮均未执行。系列索引最后核到投稿第 38、39 期已定位，第 36–39 期正文画面与标签待核，已核投稿第 35 期／片内第 45 期。来自[既有系列记录](../2026-11-09/notes/Sena404画师串与相关分享.md)，当日水位未推进。 |
| Reddit | 终端和网页读取入口不可用，本轮原生列表、关键词搜索和帖子正文未检查。12 月 10 日访问缺口仍在。 |
| Hugging Face | 本轮未查原生列表、模型卡或讨论。GitHub 作者资料中的模型卡入口仅作关联链接。 |
| GitHub | 已查 ComfyUI workflow、LoRA、ControlNet、prompt、image node、model、inpaint、upscale 八组近期仓库搜索，再读入选项目的发布说明、提交、固定文件、JSON 或截图。补查 [Ideogram 模板更名 #1569](https://github.com/Comfy-Org/workflow_templates/pull/1569)，本次为模板显示名变动，相关配置已见[上轮 N01](../2026-12-10/README.md#n01)，未重复收录。 |
| Civitai 社区／论坛 | 原生文章／教程、模型与版本讨论、工作流、带配方作品和经验帖本轮均未查。Krea_xp Finisher 读的是作者 GitHub 原始工作流，Civitai 版本入口来自上轮扫描。本轮未重新读取其 Civitai 页。 |
| 补充来源 | 通过 Comfy-Org 公开模板与上游 Partner Node 核对 FLUX 3.1 Video 条件。其他独立论坛未检索。 |

## 后续关注

- 两吧和 B 站从 12 月 10 日脚本水位续查，核实 Sena404 后续投稿并补读第 36–39 期片内标签。Reddit、Hugging Face 与 Civitai 需补查本轮原生列表及原文。
- HaDeS 眼睛／手部精修有待补齐逐图输出，FLUX 3.1 Video 有待查看示范成片。各工作流的作者预设先以固定版本保留。
