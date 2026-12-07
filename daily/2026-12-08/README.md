# 2026-12-08 每日生图社区发现

- **北京时间与时间窗**：GitHub 承接 12 月 7 日约 04:02 的记录，截至 12 月 8 日约 04:13。已读内容使用发布或提交的实际时间。两贴吧及 B 站的工具水位仍为 12 月 5 日约 04:05，其他网页来源仍按 12 月 7 日各平台已读范围算。
- **检索类型**：无具体差距要求的每日广泛发现。
- **执行状态**：部分完成，GitHub 精选 8 项。终端不可用，本轮也无可调用的网页检索入口，跨平台覆盖未完成。编译／加载、原样复跑／偏离复现、实际成图和收益验证均未执行，用户认可未记录。
- 感谢原作者与维护者。下列为中文概述和本库学习备注，完整内容请回原作者入口。

## 今日值得阅读

- HaDeS 将媒介选择写入提示开头，公开范例可核对实际生效的 seed 和采样连线。
- AlphaAnything 集成到 ComfyUI-RMBG，新增了需要保留半透明细节的 RGBA 素材制作入口。
- Krea2 BBOX、VNCCS 和 MOSS Layout UI 分享了角色框、姿态镜头、海报模板的更新。另收录漫画气泡排版、分段视频和场景队列。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 提示词与画风示范 | [HaDeS MOSS Suite 1.0.5 的风格菜单和短提示范例](#n01) | 画风组织、提示词组织｜将媒介词接到短提示并核对采样入口 | 设计思路：媒介前置、短提示｜先交代视觉媒介，再用简短句子写主体和场景 | DeVilDoNia · [固定版本说明](https://github.com/Devildonia/HaDeS-MOSS-Suite/blob/b26582139e62d9f9822b1a5430e78defb0299c39/CHANGELOG.md) · [Styles UI JSON](https://github.com/Devildonia/HaDeS-MOSS-Suite/blob/a61c187fb1edcbd6cbf1b31b02d840d18247944c/examples/HaDeS%20MOSS%20Suite%20-%20Styles.json) | 风格菜单把媒介前置到提示句，作者补了一份带具体采样值的浮世绘示范。 | 版本说明、固定 UI JSON、有效 seed 连线和作者备注已读。 |
| 透明素材／节点更新 | [ComfyUI-RMBG 3.5.0／3.5.1 的 AlphaAnything](#n02) | 透明素材、图层合成｜保留玻璃半透明区域并导出独立图层 | 设计思路：连续透明度、前景提取｜用 Alpha 层保留杯沿、杯脚和透光差异 | 1038lab，AlphaAnything 上游 Qijie Wang 等 · [变更记录](https://github.com/1038lab/ComfyUI-RMBG/blob/f3141e302dbc30d572c5d8fb46ced7815a99b40d/update.md) · [上游说明](https://github.com/WLuLi/AlphaAnything/blob/259aa577a14a9bd68ea536c869d44cdfde66e37c/README.md) | 把图转 RGBA、文字到透明素材接入 ComfyUI 加载器，后续小版本修正 BEN3 初次加载。 | 固定更新日志、FLUX UI JSON 及上游杯子演示与 Alpha 预览已读。 |
| 构图与姿态工作流 | [Krea2 BBOX Prompter v1.0.5](#n03) | 构图控制、姿态控制｜为 Krea2 指定构图框与角色手势 | 设计思路：地区框、手势分槽｜按角色槽位组织姿势，再用画布检查重叠 | ukr8b3g-cmyk · [v1.0.5 固定说明](https://github.com/ukr8b3g-cmyk/Krea2-BBOX-Prompter/blob/a51d56266a4bd45ba1ca5c284b6d8aa463c2131d/README.md) · [Node Test JSON](https://github.com/ukr8b3g-cmyk/Krea2-BBOX-Prompter/blob/a51d56266a4bd45ba1ca5c284b6d8aa463c2131d/workflow/Krea2-BBOX-Node-Test.json) | 把姿态和手势预设打包进构图流程，新增右键选择被盖住的框。 | 作者 README、范例 JSON 的资源及采样节点、两提交已读。 |
| 海报布局／节点更新 | [MOSS Layout UI v1.4.0 的模板迁移](#n04) | 海报排版、自动化工作流｜跨浏览器复用布局框、文案与样式模板 | 设计思路：布局模板、文字样式｜将位置与文字描述留在可复用海报布局中 | MIKOU306 · [固定 README](https://github.com/MIKOU306/ComfyUI-MOSS-Layout-UI/blob/c85407be96e6f25789aa4002727ea2ae9218df89/README.md) · [模板和文字说明](https://github.com/MIKOU306/ComfyUI-MOSS-Layout-UI/blob/c85407be96e6f25789aa4002727ea2ae9218df89/docs/templates-text.md) | 自定义布局模板迁入 ComfyUI 用户目录，同时保留文字原文与样式描述。 | 固定提交、作者说明和模板格式已读。 |
| 3D 姿态／显存工作流 | [VNCCS Utils 0.7.11 的姿态相机与逐张采样](#n05) | 姿态控制、构图控制｜在切换姿态和批量导出时保留拍摄构图 | 设计思路：骨架拟合、镜头一致｜导入骨架后保留各姿态对应的构图与相机 | AHEKOT · [固定变更日志](https://github.com/AHEKOT/ComfyUI_VNCCS_Utils/blob/748046ed0ec9fe8906b39c69c6e375c6ff6b86f7/CHANGELOG.md) · [v0.7.11 提交](https://github.com/AHEKOT/ComfyUI_VNCCS_Utils/commit/748046ed0ec9fe8906b39c69c6e375c6ff6b86f7) | Pose Studio 可保留相机与角色位置。UniCanvas 逐张采样和解码 Qwen Image 2.1 批次。 | 固定变更日志与合入提交已读。 |
| 漫画排版／工具更新 | [ComfyUI Comic Creator v1.78.0 的气泡属性面板](#n06) | 漫画排版、对白文字｜预览气泡中的竖排换行和边距调整 | 设计思路：后置台词、版面校读｜在页面预览内判断气泡留白和阅读节奏 | ketle-man · [固定 DEVLOG](https://github.com/ketle-man/comfyui-comic-creator/blob/5a350f0835e4ab9c246a211eec7f987722c920b4/DEVLOG.md) · [中文第 7 章](https://github.com/ketle-man/comfyui-comic-creator/blob/5a350f0835e4ab9c246a211eec7f987722c920b4/docs/manual/zh/07_%E7%AC%AC7%E7%AB%A0_%E6%8E%92%E7%89%88%E6%A0%87%E7%AD%BE%E9%A1%B5%E4%B8%8B.md) | 把对白及文字属性从弹窗移入侧栏，让行宽、边距和修改结果随改随看。 | 固定日志、中文手册与项目总览截图已读。 |
| 多轨视频／续接工作流 | [Easy-Media 的 MiniMax H3 上下文窗口](#n07) | 视频续接、镜头设计｜给同一长镜头分段安排提示与参考 | 设计思路：分段提示、镜头连续｜连续片段共用窗口，每段维护独立提示与参考 | yolain · [中文固定说明](https://github.com/yolain/ComfyUI-Easy-Media/blob/03d4d0f9176619c976ce640b14967d8eb37a9bd2/README_CN.md) · [合入 PR #156](https://github.com/yolain/ComfyUI-Easy-Media/pull/156) | 连续片段可组为一个上下文窗口，同批生成并按各段保存。 | 固定中文说明、合入提交的修改范围已读。 |
| 批量提示工作流 | [Scene Prompt Tools 0.12.4 的场景行队列](#n08) | 自动化工作流、提示词组织｜为批量换装和构图维护公用词及执行顺序 | 设计思路：公共描述、逐行变体｜共享主体描述，用场景行切换服装和取景 | norqis · [固定 README](https://github.com/norqis/ComfyUI-Scene-Prompt-Tools/blob/5ec17dc8450041ad947dfbf5eb553f618b460a9a/README.md) · [PR #146](https://github.com/norqis/ComfyUI-Scene-Prompt-Tools/pull/146) | 普通运行从首个场景行开始，预设可用 Gate 控制独立分支。 | 固定文档、版本差异与新分支说明已读。 |

## 当日分享

<a id="n01"></a>

### N01 HaDeS MOSS Suite 1.0.5 的风格菜单和短提示范例

**适用方向：画风组织、提示词组织｜将媒介词接到短提示并核对采样入口**

**设计思路：媒介前置、短提示｜先交代视觉媒介，再用简短句子写主体和场景**

- **原作者与原文**：DeVilDoNia · [固定版本说明](https://github.com/Devildonia/HaDeS-MOSS-Suite/blob/b26582139e62d9f9822b1a5430e78defb0299c39/CHANGELOG.md) · [Styles UI JSON](https://github.com/Devildonia/HaDeS-MOSS-Suite/blob/a61c187fb1edcbd6cbf1b31b02d840d18247944c/examples/HaDeS%20MOSS%20Suite%20-%20Styles.json)
- **时间与原作者分享**：北京时间 12 月 7 日 15:47 提交 1.0.5，12 月 8 日 02:54 补 Styles 范例。作者将风格词置于提示开头，caption、detailed、layout 模式还让文本模型按该风格写描述。作者在三条 MOSS 路线上试过菜单，并记录长而精确的提示在单个 Sakuga8 题材里可能减弱风格变化。
- **范例实际配置**：UI JSON 用 `HaDeS_MOSS_Sakuga8_v1.0.safetensors`、`qwen3.5_9b_int8_convrot.safetensors` 和 `flux2-vae.safetensors`。选 `Ukiyo-e woodblock print` 与 `as written`，画面描述是一名红外套女性在日落街头拿咖啡。有效采样种子从 latent 节点传入，为 1200。1344×1792、8 步、CFG 3.5、Euler／simple、denoise 1、flow shift 9，采样器的 Turbo 插口未接。
- **证据范围**：作者在提交说明里报告复跑，分享附件已读。未独立查看视频及输出像素，未核对该图 PNG 嵌入文本与哈希。

<a id="n02"></a>

### N02 ComfyUI-RMBG 3.5.0／3.5.1 的 AlphaAnything

**适用方向：透明素材、图层合成｜保留玻璃半透明区域并导出独立图层**

**设计思路：连续透明度、前景提取｜用 Alpha 层保留杯沿、杯脚和透光差异**

- **原作者与原文**：1038lab，AlphaAnything 上游 Qijie Wang 等 · [变更记录](https://github.com/1038lab/ComfyUI-RMBG/blob/f3141e302dbc30d572c5d8fb46ced7815a99b40d/update.md) · [上游说明](https://github.com/WLuLi/AlphaAnything/blob/259aa577a14a9bd68ea536c869d44cdfde66e37c/README.md)
- **时间与原作者分享**：RMBG 作者日志标 12 月 7 日，3.5.1 提交为北京时间 12 月 8 日 03:11。3.5.0 接入 AlphaAnything，支持图像提取与文生 RGBA。作者列 FLUX.2 Klein 9B 快速路线、Qwen-Image-Edit 2511 图转图和 Qwen-Image 2512 文生图，需匹配各自适配器。3.5.1 修复 BEN3 首次加载可能失败。
- **公开配置**：[FLUX 示例 JSON](https://github.com/1038lab/ComfyUI-RMBG/blob/f3141e302dbc30d572c5d8fb46ced7815a99b40d/example_workflows/AlphaAnything_FLUX2_Klein_I2RGBA.json)选 `FLUX.2 Klein 9B - Image to RGBA (i2rgba)`，4 步、CFG 1，保存 seed 42 且生成后随机化。上游权重见[作者公布的 Hugging Face 入口](https://huggingface.co/WLuLi/AlphaAnything)，本轮只通过 GitHub 读取作者说明。
- **本库看图**：上游鸡尾酒杯演示中，棋盘底在杯口上方的玻璃和杯脚内可见，橙红液面仍集中着色。Alpha 预览把亮边与较暗的透明区域保留下来。对应[合成预览](https://github.com/WLuLi/AlphaAnything/blob/259aa577a14a9bd68ea536c869d44cdfde66e37c/assets/qualitative/cocktail-checker.png)和 [Alpha 图](https://github.com/WLuLi/AlphaAnything/blob/259aa577a14a9bd68ea536c869d44cdfde66e37c/assets/qualitative/cocktail-alpha.webp)，其逐图参数未知。

<a id="n03"></a>

### N03 Krea2 BBOX Prompter v1.0.5

**适用方向：构图控制、姿态控制｜为 Krea2 指定构图框与角色手势**

**设计思路：地区框、手势分槽｜按角色槽位组织姿势，再用画布检查重叠**

- **原作者与原文**：ukr8b3g-cmyk · [v1.0.5 固定说明](https://github.com/ukr8b3g-cmyk/Krea2-BBOX-Prompter/blob/a51d56266a4bd45ba1ca5c284b6d8aa463c2131d/README.md) · [Node Test JSON](https://github.com/ukr8b3g-cmyk/Krea2-BBOX-Prompter/blob/a51d56266a4bd45ba1ca5c284b6d8aa463c2131d/workflow/Krea2-BBOX-Node-Test.json)
- **时间与原作者分享**：北京时间 12 月 7 日 21:41 合入 Pose Gesture V1 与重整后的示例，22:06 增加画布右键选被覆盖范围框。作者以角色槽组织姿态及手势，并提醒框起软引导作用，位置仍受底模和提示影响。
- **公开配置**：Node Test JSON 的资源为 Krea 2 Turbo FP8、Qwen3-VL 4B FP8（编码器类型 `krea2`）及 Qwen Image VAE，画布设 1024×1024，KSampler 保存 ER-SDE／simple、10 步、CFG 1、denoise 1。以上为范例值。
- **适用条件**：作者提示已有独立 Pose Gesture V1 的环境更新时留意重复节点。未本地加载或检查跨画布尺寸的出图表现。

<a id="n04"></a>

### N04 MOSS Layout UI v1.4.0 的模板迁移

**适用方向：海报排版、自动化工作流｜跨浏览器复用布局框、文案与样式模板**

**设计思路：布局模板、文字样式｜将位置与文字描述留在可复用海报布局中**

- **原作者与原文**：MIKOU306 · [固定 README](https://github.com/MIKOU306/ComfyUI-MOSS-Layout-UI/blob/c85407be96e6f25789aa4002727ea2ae9218df89/README.md) · [模板和文字说明](https://github.com/MIKOU306/ComfyUI-MOSS-Layout-UI/blob/c85407be96e6f25789aa4002727ea2ae9218df89/docs/templates-text.md)
- **时间与原作者分享**：北京时间 12 月 8 日 00:56，v1.4.0。作者将自定义模板从浏览器存储改为 `user/<user>/moss-layout-ui/templates.json`，已有模板会尝试自动迁移。工作流本身另存当前完整布局。
- **原作者用法**：海报模板可带元素、文案与样式。当尺寸接上游时，应用模板仍取上游宽高。字体和颜色等描述写入文字元素的 caption，文字原文在 text 里。作者将字体预览与模型最终画出的字形区分开。
- **本库备注**：换浏览器仍要区分加载的是模板库还是工作流布局。只读文档，未检查实际迁移与出字。

<a id="n05"></a>

### N05 VNCCS Utils 0.7.11 的姿态相机与逐张采样

**适用方向：姿态控制、构图控制｜在切换姿态和批量导出时保留拍摄构图**

**设计思路：骨架拟合、镜头一致｜导入骨架后保留各姿态对应的构图与相机**

- **原作者与原文**：AHEKOT · [固定变更日志](https://github.com/AHEKOT/ComfyUI_VNCCS_Utils/blob/748046ed0ec9fe8906b39c69c6e375c6ff6b86f7/CHANGELOG.md) · [v0.7.11 提交](https://github.com/AHEKOT/ComfyUI_VNCCS_Utils/commit/748046ed0ec9fe8906b39c69c6e375c6ff6b86f7)
- **时间与原作者分享**：北京时间 12 月 7 日 20:18。在最终合入的 0.7.11，Pose Studio 用 SAM 3D Body 的关节位置与方向适配 MakeHuman 骨架，并保存单个姿态的相机投影和人物位置。Capture Image Size 默认关闭，开启后按输入或导入图的精确尺寸导出。
- **另一路变化**：UniCanvas 的 Qwen Image 2.1 批次改为逐张采样及解码，返回独立图像列表，并提供 KV cache 设备和精度选择。降低峰值是作者给出的设计目的，未取得可直接类推的显存数字。
- **读取范围**：核到更新说明与本次实际合入提交。姿态导入后的骨架误差、镜头衔接效果和显存待验证。

<a id="n06"></a>

### N06 ComfyUI Comic Creator v1.78.0 的气泡属性面板

**适用方向：漫画排版、对白文字｜预览气泡中的竖排换行和边距调整**

**设计思路：后置台词、版面校读｜在页面预览内判断气泡留白和阅读节奏**

- **原作者与原文**：ketle-man · [固定 DEVLOG](https://github.com/ketle-man/comfyui-comic-creator/blob/5a350f0835e4ab9c246a211eec7f987722c920b4/DEVLOG.md) · [中文第 7 章](https://github.com/ketle-man/comfyui-comic-creator/blob/5a350f0835e4ab9c246a211eec7f987722c920b4/docs/manual/zh/07_%E7%AC%AC7%E7%AB%A0_%E6%8E%92%E7%89%88%E6%A0%87%E7%AD%BE%E9%A1%B5%E4%B8%8B.md)
- **时间与原作者分享**：北京时间 12 月 7 日 13:30 合入 v1.78.0。作者把气泡台词和文字编辑移到属性侧栏，即时回显。面板提供 50–200% 换行宽度和 0–1.5 em 留白选项。日志说明已有气泡在重新编辑前保留原换行。
- **本库看图**：[项目总览截图](https://github.com/ketle-man/comfyui-comic-creator/blob/5a350f0835e4ab9c246a211eec7f987722c920b4/docs/1_top.png)展示了分格、对话气泡、跨格标题与竖排拟声文字的组合。截图说明页面结构，新版属性控件与行为依据中文手册和日志。
- **与旧条目关系**：[12 月 7 日的漫画制作实践](../2026-12-07/README.md#n09)分享逐格筛选与后排字，本条补的是另一作者的排版编辑工具。本轮未运行。

<a id="n07"></a>

### N07 Easy-Media 的 MiniMax H3 上下文窗口

**适用方向：视频续接、镜头设计｜给同一长镜头分段安排提示与参考**

**设计思路：分段提示、镜头连续｜连续片段共用窗口，每段维护独立提示与参考**

- **原作者与原文**：yolain · [中文固定说明](https://github.com/yolain/ComfyUI-Easy-Media/blob/03d4d0f9176619c976ce640b14967d8eb37a9bd2/README_CN.md) · [合入 PR #156](https://github.com/yolain/ComfyUI-Easy-Media/pull/156)
- **时间与原作者分享**：北京时间 12 月 7 日 19:38 合入 PR #156。上下文窗口把起始片段与后续任务作为一组处理，各任务用自己的提示和参考。作者将它用于同一长镜头内的分段控制。
- **适用条件**：要求含 `MiniMaxH3ContextWindows` 节点的 ComfyUI。作者说明除最后一段外，组内各段等长，支持单次和双次采样。拆开已生成的组后，可能需要按编辑器指出的起点重生成。
- **读取范围**：已读发布说明及流程条件，未核示例视频和实际逐段设置。与[上轮 H3 Motion Context](../2026-12-07/README.md#n05)是分别维护的实现。

<a id="n08"></a>

### N08 Scene Prompt Tools 0.12.4 的场景行队列

**适用方向：自动化工作流、提示词组织｜为批量换装和构图维护公用词及执行顺序**

**设计思路：公共描述、逐行变体｜共享主体描述，用场景行切换服装和取景**

- **原作者与原文**：norqis · [固定 README](https://github.com/norqis/ComfyUI-Scene-Prompt-Tools/blob/5ec17dc8450041ad947dfbf5eb553f618b460a9a/README.md) · [PR #146](https://github.com/norqis/ComfyUI-Scene-Prompt-Tools/pull/146)
- **时间与原作者分享**：北京时间 12 月 8 日 00:58 记录为 0.12.4，将普通 ComfyUI 运行起点设为首个 Scene 行。前序 [PR #145](https://github.com/norqis/ComfyUI-Scene-Prompt-Tools/pull/145)提供 Gate 独立开关预设枝，关闭枝产生 0 项，开启枝由 Queue 按输入顺序合并。
- **公开结构**：作者把提示、尺寸与保存信息放进 Scene，再通过 Scene Prompt Expand 接到常规正负编码和 KSampler。共用人物描述可与服装或构图变体分开。
- **证据范围**：读取作者文档与合入差异，未加载自定义节点或测试批量运行。

## 来源覆盖与检索记录

| 平台／吧名 | 实际入口或查询 | 结果与限制 |
|---|---|---|
| 百度贴吧 stablediffusion／stable diffusion | 检查当前终端，已读取仓库 aiotieba 4.8.2 指南。 | 执行器不可用，脚本未运行，本日未访问两个拼写的入口，重定向、CREATE 列表及首楼待核。上次实际回传吧名见[12 月 5 日记录](../2026-12-05/README.md#实际平台覆盖)。 |
| 百度贴吧 comfyui | 同一执行器不可用。 | 本日未访问入口或取得 CREATE 列表，Astron 备用未启动。上次成功水位仍为 12 月 5 日。 |
| bilibili | 已读工具说明及 Sena404 系列索引。 | bilibili-api-python 17.4.2 脚本未运行，未搜索最新视频、UID 投稿或读取新简介、字幕、媒体、OCR、ASR 与逐图设置。 |
| Reddit | 本轮无可调用的网页检索入口，终端亦不可用。 | 未查站内最新帖、原帖正文及最新评论。 |
| Hugging Face | 从 GitHub 作者资料追到 AlphaAnything、Sakuga8 和 Krea 2 权重入口。 | 取得由原作者引用的资源地址及 GitHub 说明。未直接读取 Hugging Face 模型卡、文件列表或近期列表。 |
| GitHub | 用 ComfyUI 搭配 workflow、prompt、LoRA、ControlNet、model、image node 查 12 月 7 日 UTC 起推送的项目，各组返回 12／12／12／5／12／12 条原始结果，组间有重叠。另补查 12 月 6 日 UTC 的工作流、提示和图像节点三类，各 8 条候选。 | 查提交时间，打开固定 README、修改日志、手册、所选 UI JSON 和两组项目示范图片。按版本与仓库旧索引去重。另查 Workflow Doctor、LoRA Manager、Prompt Palette 与 ComfyUI 上游模板线索。 |
| Civitai 社区／论坛 | 本轮网页检索及终端不可用。 | 未查 Civitai 原生文章、模型／版本讨论、工作流、作品配方或档案站。 |
| 其他论坛与作者资料 | 作者公开文件通过 GitHub 读取。 | 未查其他站点的讨论与文章。 |

### Sena404 系列跟进

复核[系列索引](../2026-11-09/notes/Sena404画师串与相关分享.md)，上次成功定位最新投稿仍是[第 37 期](https://www.bilibili.com/video/BV12CkszME9J/)，已核水位为投稿第 35 期／片内第 45 期。[第 36 期](https://www.bilibili.com/video/BV1TF1CzwEfq/)与第 37 期仍缺画面和参数卡。本轮未刷新投稿列表。

## 后续关注

- 两吧和 bilibili 指定脚本恢复时，从 12 月 5 日约 04:05 的水位回补，先补首楼日期和 Sena404 的第 36、37 期。网页来源按各平台上轮可读范围回补。
- 继续核 HaDeS 范例的最终提示与输出、RMBG 集成示范的底模设置、Krea2 的重叠框取舍，以及 H3 窗口实际逐段衔接。
