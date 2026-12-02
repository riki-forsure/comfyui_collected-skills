# 2026-12-03 每日生图社区发现

- **北京时间与时间窗**：12 月 3 日约 03:55 起查。承接 12 月 1 日约 04:03 的上次广泛检索水位，覆盖期间的新增和实质更新。12 月 2 日指定作者资料已另存，未重复计为今日发现。日期除另注均为北京时间。
- **检索类型**：无具体差距要求的每日广泛发现。
- **执行状态**：精选 9 项。两贴吧及 Sena404 投稿列表可读。Reddit 原生最新列表、B 站指定字幕和本轮尝试的视频媒体、部分 Civitai 评论与逐图配方受限。编译、加载、原样复跑、偏离复现、实际成图及收益验证均未执行，用户认可未记录。
- 感谢社区作者和上游维护者。以下为本库中文整理及学习备注，请回原文查阅完整教程、例图、版本与使用条件。

## 今日值得阅读

Anima Turbo 新增两个官方权重，并有社区双人提示对照可看。GCMP 新增 ComfyUI 合并与训练入口。MOSS 区域工作流将全景构图、轮廓蒙版和角色 LoRA 分开，Anima 与 MOSS 的角色表也更新了图像参考。另收录白模地图转绘、角色局部标注、旧卡耗时与灰模镜头实践。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 模型更新 | [Anima Turbo v1.2 与 v1.2b 官方权重](#n01) | 资源选型、人物插画｜查阅两版蒸馏权重和官方采样起点 | 美术风格方向：动画插画｜按官方描述，蒸馏版有较强的默认插画风格 | CircleStone Labs／Comfy Org · [v1.2 提交](https://huggingface.co/circlestone-labs/Anima/commit/31a2741c28d47202d98c3a5618f4532d5589ebc5) · [v1.2b 提交](https://huggingface.co/circlestone-labs/Anima/commit/1bb9a04f43992ebb2ad28bcdb79bf14fc6ddf101) | 上游分两次上传两个 Turbo 权重，模型卡给出该路线的起点。 | 固定模型卡和两个提交已读，未做版本间配对看图。 |
| 提示词教程 | [anima-prompting v1.0.1：给多人角色分别写位置和特征](#n02) | 提示词组织、多主体关系｜把发色服饰与位置绑定到各自角色 | 设计思路：属性归属、阅读顺序｜人数用标签，每个角色用一句话定位置与外观 | rakshazi · [v1.0.1 多人说明](https://github.com/rakshazi/anima-prompting/blob/520c18a89d9138984d021f5a44fa11aa67d57264/references/multi-character.md) · [成对示例](https://github.com/rakshazi/anima-prompting/blob/520c18a89d9138984d021f5a44fa11aa67d57264/examples/README.md) · [Reddit 作者帖](https://www.reddit.com/r/StableDiffusion/comments/1yb39j0/anima_prompting_agent_skill_workflows_and_scripts/) | 用相同种子的两张图展示标签列表与逐人句子的属性绑定差别。 | 固定说明、双人例提示和两张图已读；其余示例未逐张复核。 |
| 训练与加载／实质更新 | [GCMP 接入 ComfyUI 加载和训练节点](#n03) | 训练实践、兼容排错｜核对小适配器的加载模式与运行条件 | — | textclf／thousandml · [Reddit 原帖](https://www.reddit.com/r/comfyui/comments/1yamw8w/gcmp_a_lora_alternative_for_comfyui_with_30x/) · [固定 ComfyUI 说明](https://github.com/thousandml/training-factory/blob/66243810d113ce118deb3f72b359f56265f853c6/comfyui/README.md) | 从先前缺少节点的试验，推进到支持合并加载、旁路和内置训练入口。 | 主帖、版本说明和公开条件已读；未加载二进制或重跑训练。 |
| 图生图 LoRA／制图 | [Isometric Anime Map LoRA：语义白模转等距插画地图](#n04) | 场景插画、构图控制｜从正交白模转绘并保留道路与瓦片边界 | 美术风格方向：等距地图、水粉插画｜彩色屋顶、深色细线与分层山林组成俯瞰画面 | sandeepramgolam · [Hugging Face 固定模型卡](https://huggingface.co/sandeepramgolam/isometric-anime-map-flux2-klein-4b/blob/7026de7ea17968d6cb185cf495ed035fa3add130/README.md) · [作者地图](https://moris3d.ramgolam.com/anime) | FLUX.2 Klein Base 4B 白模转绘，作者以羽化邻块作为接缝参考。 | 固定模型卡、地图示例和四组瓦片对照已读；逐图配方与拼接误差未复核。 |
| 多主体／节点工作流 | [Layout Studio for MOSS-Image：Regional LoRAs v1.2.0](#n05) | 多主体关系、蒙版精修｜先铺场景，再对最多五个角色分别重绘 | 设计思路：区域绑定、共用光线｜先定全景构图和光向，再用轮廓蒙版绑定角色 | Rexoplanets，参考 u/collectedtooth404 · [固定项目说明](https://github.com/Rexoplanets/layout-studio-moss-image-regional-loras-adapter/blob/788366355ad1519807b044b6697079cffe7e1c94/README.md) · [工作流 JSON](https://github.com/Rexoplanets/layout-studio-moss-image-regional-loras-adapter/blob/788366355ad1519807b044b6697079cffe7e1c94/workflow/Layout-Studio-MOSS-Regional-Character-LoRAs-v1.2.0.json) | 从布局 JSON 拿角色框，SAM 3 分出轮廓后分别用角色 LoRA 局部采样。 | README、节点截图和完整 UI JSON 已读；实际生效历史及逐图配方未知。 |
| 工作流更新／角色表 | [Anima 与 MOSS Character Sheet Designer v2.0 的 SnapRef 输入](#n06) | 角色设定、参考图控制｜用同一参考图联排转面和局部造型 | 设计思路：角色转面、局部分镜｜分开设置整体角度与手、鞋、服装视图 | ukr8b3g201 · [Anima v2.0](https://civitai.com/models/3034691?modelVersionId=3498895) · [MOSS v2.0](https://civitai.com/models/3031127?modelVersionId=3499167) | 两套设计器均加入图像参考，基座和配套适配器各自独立。 | 两版说明和 MOSS 两张展示图已读；逐图参数和 ZIP 内容未取得。 |
| 标签教程 | [Tag of the Day：角色表的头颈、肩、躯干和腿部裁切](#n07) | 角色设定、提示词组织｜区分局部视图截断的身体范围并标注 | 设计思路：局部视图、训练标注｜用不同标签说明绘制在身体哪个部位截止 | NanashiAnon · [Civitai 原文](https://civitai.com/articles/40334) | 给角色表不齐边的局部绘制补更具体的标注。 | 文章正文、字面标签与更新时间已读；封面及逐图参数未核。 |
| 设备使用实践 | [6G 老卡跑 Krea 2 INT8 的两组耗时记录](#n08) | 资源选型、性能实践｜查阅旧卡生成人像和中文海报的耗时 | — | 浩奇工具库 · [B 站原视频](https://www.bilibili.com/video/BV1xmkizNE3f/) | 作者简介列出 1660 Ti 的两个任务用时，可用于了解单机条件。 | 完整简介和元数据已读，指定字幕需登录，媒体 567／403。 |
| 镜头工作流／跨工具 | [Blender 灰模到 LTX-2.5 Layout-To-Render 的镜头实践](#n09) | 构图控制、镜头设计｜用灰模确定运动，用参考帧指定画面观感 | 设计思路：镜头预演、参考帧｜将机位与走位交给灰模，将光色交给同机位帧 | Hallo_02／Brennglas · [Reddit 原帖](https://www.reddit.com/r/comfyui/comments/1ya6ld6/claude_made_this_shot_through_mcp_a_grey_blender/) · [固定 API JSON](https://github.com/m-w-marker/brennglas/blob/660c3e61603cc077d5b6f3a95899a310627b18c1/app/workflows/ltx25layout-l2v.api.json) | 用灰模视频提供运动，用同机位参考图提供风格，并记录帧率反例。 | 主帖和作者所链 API 工作流已读；示范视频及运行日志未读。 |

## 当日分享

<a id="n01"></a>

### Anima Turbo v1.2 与 v1.2b 官方权重

**适用方向：资源选型、人物插画｜查阅两版蒸馏权重和官方采样起点**

**美术风格方向：动画插画｜按官方描述，蒸馏版有较强的默认插画风格**

- 原作者与原文：CircleStone Labs／Comfy Org · [v1.2 提交](https://huggingface.co/circlestone-labs/Anima/commit/31a2741c28d47202d98c3a5618f4532d5589ebc5) · [v1.2b 提交](https://huggingface.co/circlestone-labs/Anima/commit/1bb9a04f43992ebb2ad28bcdb79bf14fc6ddf101)
- 原作者发布的文件为 `anima-turbo-v1.2.safetensors`（12 月 2 日 01:01）和 `anima-turbo-v1.2b.safetensors`（12 月 2 日 23:24）。官方卡说明 Turbo 为蒸馏路线，强调低步数迭代、稳定性和较强默认插画风格，也提到多样性会收窄。最新版文件入口可从提交直达。
- 官方通用起点为 CFG 1、8–12 步。本轮未取得上游针对 v1.2 与 v1.2b 的逐项差异对照、同种子结果或显存实测。此前收录的 [v1.1 四步 INT8 社区方案](../2026-12-01/README.md#n08) 是另一个资源版本。
- 社区线索来自 [stablediffusion 吧首楼](https://tieba.baidu.com/p/11252114667)，文件详情按上游提交核定。[固定模型卡](https://huggingface.co/circlestone-labs/Anima/blob/1bb9a04f43992ebb2ad28bcdb79bf14fc6ddf101/README.md)

<a id="n02"></a>

### anima-prompting v1.0.1：给多人角色分别写位置和特征

**适用方向：提示词组织、多主体关系｜把发色服饰与位置绑定到各自角色**

**设计思路：属性归属、阅读顺序｜人数用标签，每个角色用一句话定位置与外观**

- 原作者与原文：rakshazi · [v1.0.1 多人说明](https://github.com/rakshazi/anima-prompting/blob/520c18a89d9138984d021f5a44fa11aa67d57264/references/multi-character.md) · [成对示例](https://github.com/rakshazi/anima-prompting/blob/520c18a89d9138984d021f5a44fa11aa67d57264/examples/README.md) · [Reddit 作者帖](https://www.reddit.com/r/StableDiffusion/comments/1yb39j0/anima_prompting_agent_skill_workflows_and_scripts/)
- 12 月 3 日 02:23 固定提交。作者把人数交给 Anima 标签，并用含位置、发型和服装的短句分别指定每个人，按左到右叙述。公开示例设置为 Anima Turbo v1.2、1024²、seed 424242、10 步、CFG 1、er_sde／simple，完整两组文本见原仓库。
- 本库实看双人并排例。标签版左侧为黑发红裙、右侧为银发白裙。分句版左侧为短银发白裙、右侧为长黑发红裙，与其逐人描述相符。两图的表情和站姿也变了，属于这两张例图的变化。作者另报告三人例和四人时遗漏与重复的问题，本库未抽核该组。
- 本库学习备注：两条提示也改变了发长等内容，结果适合用于理解属性归属，无法据此单独量化句式收益。作者项目报告的运行器为 ComfyUI 0.47.0，本库仅读。

<a id="n03"></a>

### GCMP 接入 ComfyUI 加载和训练节点

**适用方向：训练实践、兼容排错｜核对小适配器的加载模式与运行条件**

- 原作者与原文：textclf／thousandml · [Reddit 原帖](https://www.reddit.com/r/comfyui/comments/1yamw8w/gcmp_a_lora_alternative_for_comfyui_with_30x/) · [固定 ComfyUI 说明](https://github.com/thousandml/training-factory/blob/66243810d113ce118deb3f72b359f56265f853c6/comfyui/README.md)
- 原帖显示当日相对时间，项目提交为 12 月 3 日 02:55。[11 月 30 日的首次试验](../2026-11-30/README.md#n03) 尚无 ComfyUI 加载器，生成时逐步应用。现在作者提供普通 Load LoRA 路径与专用 Load GCMP Adapter，支持加载时合并，并说明量化或卸载场景的旁路模式。Train LoRA 节点可选 GCMP 算法，当前官方构建条件为 Linux x86-64、Python 3.12，核心为有单独许可的编译组件。
- 作者缩短训练至 400 步，在同一柯基组上报告适配器体积。SDXL 为 6／204／402 MB，Krea 2 为 7.3／235／470 MB，MOSS 为 2.9／78／155 MB，顺序为 GCMP、LoRA r16、LoRA r32。作者另报训练每步慢约 2.2–2.5 倍。加载时合并路径的速度、兼容家族和许可均以该版本作者证据为限。
- 本库概述：此条增量为节点接口、合并方式及小样本新结果。已读作者给出的启动条件和使用条款摘要，未视读案例图、训练配方未逐项还原。

<a id="n04"></a>

### Isometric Anime Map LoRA：语义白模转等距插画地图

**适用方向：场景插画、构图控制｜从正交白模转绘并保留道路与瓦片边界**

**美术风格方向：等距地图、水粉插画｜彩色屋顶、深色细线与分层山林组成俯瞰画面**

- 原作者与原文：sandeepramgolam · [Hugging Face 固定模型卡](https://huggingface.co/sandeepramgolam/isometric-anime-map-flux2-klein-4b/blob/7026de7ea17968d6cb185cf495ed035fa3add130/README.md) · [作者地图](https://moris3d.ramgolam.com/anime)
- 12 月 3 日 03:23 上传权重，03:52 模型卡补训练集链接。原作者用配对的语义白模与目标图训练等距地图 LoRA，底模为 FLUX.2 Klein Base 4B。模型卡建议 1024²、16–20 步、guidance 4.0，LoRA 1.0、负向留空。输入为正交视角的地形与楼体，分别给地形、水面、道路和屋顶语义色。作者称部分瓦片把已绘邻边 25% 条带羽化后作为输入。
- 本库实看[港口城市图](https://huggingface.co/sandeepramgolam/isometric-anime-map-flux2-klein-4b/blob/7026de7ea17968d6cb185cf495ed035fa3add130/images/anime-1.jpg)及[四行前后对照](https://huggingface.co/sandeepramgolam/isometric-anime-map-flux2-klein-4b/blob/7026de7ea17968d6cb185cf495ed035fa3add130/images/eval-grid.jpg)。对照图保留道路和地貌的大体摆位，添加细描边、植被层和屋顶明暗。主图的亮屋顶与较深绿林使城镇边界易辨。原作者称全岛成图由 1,320 块拼合。本库未测像素级几何一致性或完整地图接缝。
- 读取模型卡、配置说明与例图，权重许可在卡上标为 `other`，未取得可据此判断再发布范围的明确条款。

<a id="n05"></a>

### Layout Studio for MOSS-Image：Regional LoRAs v1.2.0

**适用方向：多主体关系、蒙版精修｜先铺场景，再对最多五个角色分别重绘**

**设计思路：区域绑定、共用光线｜先定全景构图和光向，再用轮廓蒙版绑定角色**

- 原作者与原文：Rexoplanets，参考 u/collectedtooth404 · [固定项目说明](https://github.com/Rexoplanets/layout-studio-moss-image-regional-loras-adapter/blob/788366355ad1519807b044b6697079cffe7e1c94/README.md) · [工作流 JSON](https://github.com/Rexoplanets/layout-studio-moss-image-regional-loras-adapter/blob/788366355ad1519807b044b6697079cffe7e1c94/workflow/Layout-Studio-MOSS-Regional-Character-LoRAs-v1.2.0.json)
- 12 月 2 日发布，作者初版用 v1.2.0 对齐网页工具版本。流程先用 MOSS-Image 根据全局 JSON 生成全景潜变量，再从预览解码按框分割角色，扩展并羽化遮罩。各区域走自己的提示、角色 LoRA 与潜变量噪声遮罩，最终再解码成图。紧邻或重叠角色仍可能属性串扰，作者在文档中描述该局限。
- 已读 `Layout-Studio-MOSS-Regional-Character-LoRAs-v1.2.0.json`（98,568 字节）UI 快照。从节点模式可见该文件含全局采样及两条处于普通模式的区域采样，另三条区域采样处于旁路模式。设计允许最多五槽。这是保存时的图状态，尚未从运行日志证实例图实际用了哪些路径。
- 本库实看[作者的节点与输出截图](https://github.com/Rexoplanets/layout-studio-moss-image-regional-loras-adapter/blob/788366355ad1519807b044b6697079cffe7e1c94/images/screenshots/layout-studio-moss-image-regional-loras-workflow.webp)，末端可见两个有不同头发、服色和轮廓的角色。未据单例推断其它姿态的身份保真。

<a id="n06"></a>

### Anima 与 MOSS Character Sheet Designer v2.0 的 SnapRef 输入

**适用方向：角色设定、参考图控制｜用同一参考图联排转面和局部造型**

**设计思路：角色转面、局部分镜｜分开设置整体角度与手、鞋、服装视图**

- 原作者与原文：ukr8b3g201 · [Anima v2.0](https://civitai.com/models/3034691?modelVersionId=3498895) · [MOSS v2.0](https://civitai.com/models/3031127?modelVersionId=3499167)
- 12 月 2 日 20:20／23:51 分别发布。Anima 资源 v2.0 的归档文件名含 Designer v2.0.1。作者为其加入 `WAI-Anima-Turbo-SnapRef-3View.json`、PRE1 与默认 cs 模式，并说明图像参考可独立启用，按需再打开标签器。MOSS v2.0 单独使用 SnapRef Moss PRE1 和 8 步 DMD2 LoRA，纯图参考走关闭 Prompt Enhancer 并清空角色文字路径。
- 两套设计器都可选局部和整体视图，分别生成后再合并角色表。作者说明视角、衣服分离和小特征仍可因独立采样而变。较早 Anima v1.0.2 和 MOSS v1.0 均有文本或图转文本路径，当前实质更新为图像参考分支。
- 本库实看 MOSS 的[展板](https://civitai.com/images/150927322)及[界面图](https://civitai.com/images/150927355)。这两个展示入口显示了转面角度、头像与部件的组织，服装也有不同展示，无法建立同图同参关系。独立贴吧帖子另比较 [SnapRef 与 Anima Role Ref KV](https://tieba.baidu.com/p/11251909927)，作者区分风格、人物及联合迁移，联合例未展示。该帖只取得首楼文字，未核插件细版及图。

<a id="n07"></a>

### Tag of the Day：角色表的头颈、肩、躯干和腿部裁切

**适用方向：角色设定、提示词组织｜区分局部视图截断的身体范围并标注**

**设计思路：局部视图、训练标注｜用不同标签说明绘制在身体哪个部位截止**

- 原作者与原文：NanashiAnon · [Civitai 原文](https://civitai.com/articles/40334)
- 12 月 2 日 08:00 发布、08:10 更新。作者分享训练标注与局部构图用法，将 `cropped head` 用于含颈部的头部裁切，`head only` 用于仅头，另按肩、腰或腿中部边界分别使用 `cropped shoulders`、`cropped torso`、`cropped legs`。局部袖臂或尾部中断另有相关标签。
- 本库学习备注：适合回读角色表的部件视图，核对画面实际画到哪里，再决定文字。作者提到可按聚焦区域叠加标签，文章没有给具体底模、训练样本数量、权重或同图设置。

<a id="n08"></a>

### 6G 老卡跑 Krea 2 INT8 的两组耗时记录

**适用方向：资源选型、性能实践｜查阅旧卡生成人像和中文海报的耗时**

- 原作者与原文：浩奇工具库 · [B 站原视频](https://www.bilibili.com/video/BV1xmkizNE3f/)
- 12 月 3 日 02:18 发布。原作者写 GTX 1660 Ti 6 GB 显存与 32 GB 系统内存，使用 ComfyUI 跑 Krea 2 INT8，夜景人像 5 分 31 秒、红底中文海报 5 分 15 秒。用时均是作者在简介报告，计时口径未知。
- P1 106 秒，按 SDK 仅尝试主媒体和一个备用，分别 567 和 403。指定中文轨提示登录，画面、OCR、口播、模型文件、尺寸、步数和实峰值均未取得。作为单机案例阅读，测试条件有限。

<a id="n09"></a>

### Blender 灰模到 LTX-2.5 Layout-To-Render 的镜头实践

**适用方向：构图控制、镜头设计｜用灰模确定运动，用参考帧指定画面观感**

**设计思路：镜头预演、参考帧｜将机位与走位交给灰模，将光色交给同机位帧**

- 原作者与原文：Hallo_02／Brennglas · [Reddit 原帖](https://www.reddit.com/r/comfyui/comments/1ya6ld6/claude_made_this_shot_through_mcp_a_grey_blender/) · [固定 API JSON](https://github.com/m-w-marker/brennglas/blob/660c3e61603cc077d5b6f3a95899a310627b18c1/app/workflows/ltx25layout-l2v.api.json)
- Reddit 主帖本轮显示近期相对时间，所链工作流最后修改提交为 11 月 24 日 01:21。作者实践需要三项输入：24 fps 灰模视口视频、同机位单帧参考和一句镜头描述。原帖称 RTX 3090 24 GB 上生成 5 秒 720p 约需 100 秒，25 fps 输入出现过重帧。他也建议给将要入画的物体留出灰模占位。
- 已读 API JSON，文件显示模型专用权重 `ltx-2.5-22b-ic-lora-layout-to-render-1.0.safetensors` 走模型 LoRA 加载器。文件与主帖示范的实际模型键、种子及完整运行条件未绑定，本库不把表单初值当示范参数。

## 来源覆盖与检索记录

| 平台 | 实际覆盖 | 结果与边界 |
|---|---|---|
| 百度贴吧 stablediffusion | aiotieba 4.8.2 CREATE 第 1 页 30 条，去置顶后最新 12 月 3 日 01:35，页末 11 月 30 日 17:18，跨过上次水位。带空格 stable diffusion 实际返回 stable，26 条，首个非置顶条目为 2 月 9 日。 | 全站最新“工作流 提示词”“模型 LoRA”“教程 分享”各查一页，28／30／26 条，含其他吧及较旧命中。按 tid 与首楼发帖时间去重后读 [Turbo 更新](https://tieba.baidu.com/p/11252114667)、[参考迁移](https://tieba.baidu.com/p/11251909927)、[Anima 直出](https://tieba.baidu.com/p/11251587642)各首楼及 [Krea 面修](https://tieba.baidu.com/p/11250837579)4 楼。前两帖的有效线索回链 N01、N06，贴吧图和楼中楼未读。 |
| 百度贴吧 comfyui | CREATE 第 1 页 30 条，去置顶后最新 12 月 2 日 13:12，页末 11 月 28 日 18:11，跨过上次水位，实际吧名 comfyui。 | 读 [侧马尾两鬓](https://tieba.baidu.com/p/11249142890)及[分享贴](https://tieba.baidu.com/p/11249514812)各首楼，另查 [12 月 1 日踩坑帖](https://tieba.baidu.com/p/11247633139)首楼和可见回复。侧马尾帖列 Anima Base v1 和局部重绘困扰，当前无可复核解决结果。本范围无独立入选，未启动备用工具。 |
| bilibili 广泛发现 | SDK 17.4.2 pubdate，“ComfyUI 教程”第 1–12 页共 240 个原始结果，11 月 29 日 14:16 至 12 月 3 日 00:57，跨过水位。“生图 模型”“Anima 生图”“LoRA 画风”“AI生图 提示词”“ComfyUI 姿态 深度”各查第 1 页 20 条，姿态深度该页无窗口内命中。 | 按 BV 去重，读 [6GB Krea](https://www.bilibili.com/video/BV1xmkizNE3f/)、[Krea 风格叠加](https://www.bilibili.com/video/BV1PbkqzTEEQ/)、[MOSS 提示分享](https://www.bilibili.com/video/BV1pmkez4EvU/)、[Anima 训练重制](https://www.bilibili.com/video/BV1sr1rzxEZz/)、[VAE 详解](https://www.bilibili.com/video/BV1fikvzXEaS/)、[RelayVSR 译介](https://www.bilibili.com/video/BV1AtkvzFECz/)、[BEN3 抠图](https://www.bilibili.com/video/BV1yy1CzcEdA/)和 [Kandinsky 放大](https://www.bilibili.com/video/BV1zQkez9E9q/)完整简介或元数据。Krea 风格叠加简介为空，MOSS 一条简介仅称九张图。Krea 两条及 MOSS 提示的首媒体和唯一备用分别 567／403，指定字幕需登录。Anima P1 人物篇 723 秒，仅读简介与分 P，P2 画风篇指定字幕需登录。VAE 与 RelayVSR 指定字幕也需登录。未取得本轮视频画面或 ASR。 |
| bilibili Sena404 | UID 341674866 投稿第 1 页可读，30 条，10 月 20 日至 12 月 2 日。首条为[投稿第 36 期](https://www.bilibili.com/video/BV1TF1CzwEfq/)，12 月 2 日 17:53:13。 | 已单独读完整简介（短横）及 P1 元数据（54 秒）。指定 zh-CN 需登录，媒体主地址 403、备用 567，未获得画面或 OCR。已定位水位至投稿 36，已核标签的收录水位仍为投稿 35／片内 45。第 36 期标签和片内号待核。 |
| Reddit | r/StableDiffusion 及 r/comfyui 的原生最新 JSON 均 403。以日期、提示词、LoRA、模型、图生图、参考及工作流类别交叉发现。 | 打开 GCMP、Anima Prompting、Blender 灰模、[MOSS 创意超分讨论](https://www.reddit.com/r/comfyui/comments/1yaubre/update_moss_ready_creative_upscaler/)等主帖。Anima 两个板块的同源分享合并。另查 r/StableDiffusion 的 20MP 与写实背景讨论，属更早线索，本轮未入选。未取得完整最新评论。 |
| Hugging Face | 文生图按更新取 70、按创建取 35，图生图按更新取 35。Anima／Illustrious／NoobAI 各 15。 | 核 Anima 上传提交和地图 LoRA 卡，另读 [NAFNet 降噪](https://huggingface.co/GavGuile/smolanything-nafnet-denoise/blob/c1f4fade41064c44b607414f9e18987e7d72d6df/README.md)、[Kandinsky ONNX](https://huggingface.co/Platorius/kandinsky-image-sr_onnx/blob/144cae9ea520ef67e9608309321d0de5537dbe42/README.md)及 Boogu 编辑卡。列表含镜像、研究卡及误命中。 |
| GitHub | 工作流更新查 25 项，提示词及节点返回 12 项，LoRA 更新取 20 项。 | 核定多人提示、区域 LoRA、GCMP 和 LTX 配置的固定提交，另读 [PromptBook 说明](https://github.com/gangrelyang/ComfyUI-PromptBook/blob/7ceb2b1451004aff5babe327815b2d79b8c285b3/README.md)和 [布局编辑器](https://github.com/Citru-Gan/comfyui-layout-editor)说明。任何项目均未安装。 |
| Civitai 文章／讨论 | Newest 30 篇。读局部标签、[商品白底工作流](https://civitai.com/articles/40365)、[从设定到画廊](https://civitai.com/articles/40390)、[Minimax 写实示范](https://civitai.com/articles/40383)及[社区活动反馈](https://civitai.com/articles/40259)的正文。 | 白底分享只列去背、Canny＋SDXL、低 denoise 与输出尺寸，完整设置未取得。未把文章中的示范或活动反馈当独立质量验证。部分文章可见计数，评论正文未读。 |
| Civitai 模型、工作流、作品 | 最新模型 40、工作流 20。核两个角色表、[Anima Advanced V11](https://civitai.com/models/2426853?modelVersionId=3499283)、[H3 参考](https://civitai.com/models/3071765?modelVersionId=3499171)、[H3 修复放大](https://civitai.com/models/3071097?modelVersionId=3498194)及 [ZiB 构图适配器](https://civitai.com/models/3067529?modelVersionId=3499434)版本。 | 两个角色表、Advanced V11、H3 参考、H3 修复、ZiB 与动漫转写实查询分别返回 4／2／4／1／2／4／2 个作品记录，逐图生成 meta 均为空。读 MOSS 角色表两个作品入口的实际图，Anima 原图取样文件超读入上限，未视读。未取角色表 ZIP。 |
| 补充论坛 | ComfyUI 官方论坛 latest.json 返回 200，列表仍以[安装求助](https://forum.comfy.org/t/cant-install-comfy/4933)开头。note.com 日文检索返回 15 项。 | 读 cocoat 的 [CCA Generator v2.0 正文](https://note.com/cocoat/n/n15057841204d)，12 月 3 日 03:51，列出文字编辑、查看器和 SVG 支持。已作为工具线索留档，未读节点或运行。 |

## 后续关注与更正

- Sena404 已定位投稿第 36 期，继续核画面标签及片内号。第 35 期的完整读取水位保留。
- Anima Turbo 两个官方版等待上游差异说明和配对案例。旧四步 INT8 的建议仍按原版本阅读。
- GCMP 留意新平台构建和加载模式实测。区域角色重绘和角色表的下一批证据优先补逐图绑定配置。
