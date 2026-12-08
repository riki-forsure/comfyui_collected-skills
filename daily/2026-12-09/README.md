# 2026-12-09 每日生图社区发现

- **北京时间与时间窗**：GitHub 承接 12 月 8 日约 04:13 的记录，截至 12 月 9 日约 04:05。两贴吧与 B 站指定工具水位仍为 12 月 5 日约 04:05，其他网页来源沿用 12 月 7 日各平台实际已读范围。
- **检索类型**：无具体差距要求的每日广泛发现。
- **执行状态**：部分完成。通过 GitHub 收录 8 项。终端不可用，网页检索入口本轮不可调用，其余平台检索尚有缺口。编译／加载、原样复跑／偏离复现、实际成图和收益验证均未执行，用户认可未记录。
- 感谢社区原作者与维护者。以下为中文概述及本库学习备注，完整资料请回原文。

## 今日值得阅读

- StyleSelector 的微缩布景与鱼眼预览展示了同类主体在两种空间表达中的差别。UnlimitedSVG 的对照提供了线条和色块简化的例子。
- Anima 五区图生图分别保留 Base 与 Turbo 重绘配置。HaDeS 的新 A/B 对照可观察精修蒙版内外的变化。
- Nano Banana 3 加入编辑与分层模板。另收录按顺序导入提示、主体蒙版转绘和 LoRA 许可筛选。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 画风预设 | [StyleSelector 3.2.6 的微缩布景与鱼眼预览](#n01) | 画风组织、构图控制｜对照预设文字和预览选择布景与镜头 | 美术风格方向：微缩模型、鱼眼摄影｜两张作者示范分别突出微缩景深与圆形广角变形 | DemonAlone · [v3.2.6 合入提交](https://github.com/DemonAlone/DemonAlone-StyleSelector-ComfyUI/pull/41) · [现代库 JSON](https://github.com/DemonAlone/DemonAlone-StyleSelector-ComfyUI/blob/0f599acb83537b4e8cf733367308c093780b2705/style_databases/modern/styles.json) | 改写并移置 Diorama 预设，新增和更新多条画风文字或配图。 | 固定说明、两库差异及两张作者预览已读。 |
| 图生图工作流 | [Anima Local Studio 五区图生图更新](#n02) | 人物插画、精修重绘｜按 Anima 底模分开使用重绘采样预设 | 设计思路：重绘分档、图层处理｜按改动幅度选择降噪，再接分块解码和超分 | pixelpiano0 · [固定项目说明](https://github.com/pixelpiano0/anima-local-studio/blob/8e39c6dea8cec011cf7bf0cb1828f84335cbf3ad/README.md) · [图生图 JSON](https://github.com/pixelpiano0/anima-local-studio/blob/0bcfadb722ebbe506b3c6aea5369e425c6aea095/ComfyUI-Local/Anima-Image2Image-Start.json) | 新版范例把输入规整、提示、重绘、解码与超分组织成五区，并按部署档位选底模和采样配置。 | 已读更新说明、UI JSON 及两档分发配置。 |
| 精修对照／版本更新 | [HaDeS MOSS Suite 1.0.6 的 Image Compare](#n03) | 采样精修、局部对照｜分开检查细化蒙版内外的像素变化 | 设计思路：区域对照、细节保留｜用同一底图对照细化前后并查看蒙版外变化 | DeVilDoNia · [Image Compare 固定说明](https://github.com/Devildonia/HaDeS-MOSS-Suite/blob/7d10ccbefb2f75428363f1acafda1c9b0808b324/README.md) · [Face Detailer JSON](https://github.com/Devildonia/HaDeS-MOSS-Suite/blob/7d10ccbefb2f75428363f1acafda1c9b0808b324/examples/HaDeS%20MOSS%20Suite%20-%20Face%20Detailer.json) | 新增并排、局部放大和差异热图，可分蒙版内外记录变化。 | 固定说明、1.0.6 变更、Face Detailer 图和连线已读。 |
| 分层与编辑模板 | [ComfyUI Nano Banana 3 模板 0.11.129](#n04) | 图像编辑、图层合成｜将局部插入或图层拆分写成独立请求 | 设计思路：局部插入、分层指令｜指定新增物的位置，另按背景和主体拆层 | Comfy-Org · [模板入库 PR #1556](https://github.com/Comfy-Org/workflow_templates/pull/1556) · [分层模板 JSON](https://github.com/Comfy-Org/workflow_templates/blob/3e3621bf0c7753293735cca0337e60607d329e19/templates/api_nano_banana_pro_3_layer_split.json) | 官方新增文生图、改图、分层模板，并把展示名更正为 Nano Banana 3。 | 已读两个模板 JSON、入库及更名提交，实看改图输入及预览。 |
| 提示词自动化 | [Sequential Prompt List 0.3.0 的 TXT 顺序导入](#n05) | 提示词组织、批量生成｜按文件行顺序执行场景提示并复用前后缀 | 设计思路：固定前后缀、场景变体｜把共用角色和风格留在外层，逐行切换场景 | kemmy2302 · [0.3.0 提交](https://github.com/kemmy2302/cn_02_kemmy_ComfyUI-Sequential-Prompt-List/commit/1cf843d5a06f16dc4b94d9c2bce5d5f0d5ceff66) · [固定说明](https://github.com/kemmy2302/cn_02_kemmy_ComfyUI-Sequential-Prompt-List/blob/1cf843d5a06f16dc4b94d9c2bce5d5f0d5ceff66/README.md) | 可按 UTF-8 文件顺序追加有效行，配合 CONDITIONING／STRING 输出批量传递。 | 固定说明和 0.3.0 更新差异已读。 |
| 视频转绘工作流 | [Difforum 模板 29 的主体蒙版转绘](#n06) | 视频转绘、结构控制｜以主体蒙版保留运动并分开处理环境 | 设计思路：主体遮罩、结构引导｜分开标记主体范围和环境，按帧保持形体 | chillithebillis · [模板 29 固定 JSON](https://github.com/chillithebillis/Difforum/blob/97a56d0b7664ca2b3909632ed248c5f137469e07/example_workflows/29_restyle_footage_matte.json) · [作者说明](https://github.com/chillithebillis/Difforum/blob/97a56d0b7664ca2b3909632ed248c5f137469e07/docs/TEMPLATES.md) | 在既有视频转绘上接黑白主体蒙版，另从原视频准备结构引导。 | 固定流程 JSON、说明及发布差异已读。 |
| 资源管理／条件筛选 | [LoRA Manager 的 Civitai 权限细筛](#n07) | 资源选型、许可查询｜按合并、出售与生成服务权限筛模型 | — | willmiao · [功能提交](https://github.com/willmiao/ComfyUI-Lora-Manager/commit/84ce14c4e35179a35ab82c763f5c692db7ca426f) · [本地化提交](https://github.com/willmiao/ComfyUI-Lora-Manager/commit/dd7218eec451950b4920f5aa4d408721ee079f14) | 新增四类权限筛选，并把条件传入 ComfyUI 节点的自动补全。 | 两项固定提交与筛选逻辑已读。 |
| 位图转矢量 | [ComfyUI-UnlimitedSVG 1.0.2 的可编辑输出](#n08) | 插画素材、矢量化｜把线稿与平涂形状转成可编辑路径 | 设计思路：轮廓保留、色块简化｜把线条和局部阴影转换成便于编辑的形状 | jtydhr88，原模型 Baidu · [1.0.2 固定说明](https://github.com/jtydhr88/ComfyUI-UnlimitedSVG/blob/f51ae037e61bd1d48f2bc32b617c9b28bfe78458/README.md) · [示例 JSON](https://github.com/jtydhr88/ComfyUI-UnlimitedSVG/blob/f51ae037e61bd1d48f2bc32b617c9b28bfe78458/example_workflows/image_to_svg.json) | 把位图转成 SVG 元素，1.0.2 增加内嵌 tokenizer 的版本提示。 | 固定文档、示例配置及两张作者对照图已读。 |

## 当日分享

<a id="n01"></a>

### N01 StyleSelector 3.2.6 的微缩布景与鱼眼预览

**适用方向：画风组织、构图控制｜对照预设文字和预览选择布景与镜头**

**美术风格方向：微缩模型、鱼眼摄影｜两张作者示范分别突出微缩景深与圆形广角变形**

- **原作者与原文**：DemonAlone · [v3.2.6 合入提交](https://github.com/DemonAlone/DemonAlone-StyleSelector-ComfyUI/pull/41) · [现代库 JSON](https://github.com/DemonAlone/DemonAlone-StyleSelector-ComfyUI/blob/0f599acb83537b4e8cf733367308c093780b2705/style_databases/modern/styles.json)
- **时间与原作者分享**：北京时间 12 月 8 日 18:55 合入 3.2.6。此次 Diorama 从默认库移到 modern 库，文字改为微缩细节、受控照明与收藏品观感。Fish-Eye Photography 的提交变化为预览文件。作者规定预览文件的基本名与预设名大小写对应。
- **本库看图**：[Diorama](https://github.com/DemonAlone/DemonAlone-StyleSelector-ComfyUI/blob/0f599acb83537b4e8cf733367308c093780b2705/style_databases/modern/previews/Diorama.jpg) 本例靠猫与桌上小屋小人的尺寸差表现微缩感，台灯在近景形成暖光，远处较虚。[Fish-Eye Photography](https://github.com/DemonAlone/DemonAlone-StyleSelector-ComfyUI/blob/0f599acb83537b4e8cf733367308c093780b2705/style_databases/modern/previews/Fish-Eye%20Photography.jpg) 本例将猫脸放近画面中心，室内线条随圆形边缘弯曲。
- **公开配置与限制**：读到预设 JSON 与缩略图。Diorama 条目负面字段为空。预设文本和具体预览属于两层资料，作者未在这些文件中给出示范的底模、种子或完整配方。

<a id="n02"></a>

### N02 Anima Local Studio 五区图生图更新

**适用方向：人物插画、精修重绘｜按 Anima 底模分开使用重绘采样预设**

**设计思路：重绘分档、图层处理｜按改动幅度选择降噪，再接分块解码和超分**

- **原作者与原文**：pixelpiano0 · [固定项目说明](https://github.com/pixelpiano0/anima-local-studio/blob/8e39c6dea8cec011cf7bf0cb1828f84335cbf3ad/README.md) · [图生图 JSON](https://github.com/pixelpiano0/anima-local-studio/blob/0bcfadb722ebbe506b3c6aea5369e425c6aea095/ComfyUI-Local/Anima-Image2Image-Start.json)
- **时间与原作者分享**：北京时间 12 月 9 日 00:24 提交五区工作流。作者用约 1 MP、64 对齐的输入规整，保留分块 VAE 编解码、双 LoRA 槽与可选 2× 超分，便签按改动程度给出降噪区间。
- **范例和分发实际配置**：原图使用 `anima-base-v1.0.safetensors`、`qwen_3_06b_base.safetensors` 和 `qwen_image_vae.safetensors`。Base 图保存 Euler／simple、30 步、CFG 4、denoise 0.35；分发脚本里的 Turbo 配置为同采样器和调度器、8 步、CFG 1、denoise 0.40。Base 图两个 LoRA 加载节点都为旁路。
- **证据范围**：读到作者提供的图和分发配置。便签的适用范围属于作者建议，未加载、出图或评估两档的画质差异。

<a id="n03"></a>

### N03 HaDeS MOSS Suite 1.0.6 的 Image Compare

**适用方向：采样精修、局部对照｜分开检查细化蒙版内外的像素变化**

**设计思路：区域对照、细节保留｜用同一底图对照细化前后并查看蒙版外变化**

- **原作者与原文**：DeVilDoNia · [Image Compare 固定说明](https://github.com/Devildonia/HaDeS-MOSS-Suite/blob/7d10ccbefb2f75428363f1acafda1c9b0808b324/README.md) · [Face Detailer JSON](https://github.com/Devildonia/HaDeS-MOSS-Suite/blob/7d10ccbefb2f75428363f1acafda1c9b0808b324/examples/HaDeS%20MOSS%20Suite%20-%20Face%20Detailer.json)
- **时间与变化**：北京时间 12 月 9 日 03:23 提交新增节点，03:45 更新滑块。承接[12 月 8 日 1.0.5 风格示范](../2026-12-08/README.md#n01)。本次新增 A/B 滑块和差异范围，支持 SSIM、PSNR、像素变化比例和色差等统计。默认阈值 8 对应通道差超过 8／255。
- **范例有效路径**：样图工作流用 `moss_image_base_bf16.safetensors`，1152×1536，latent 给主采样 seed 7。已接通的 Turbo 8-steps v2.0 使用 8 步、CFG 1、Euler／simple。主采样界面另存的 25 步／CFG 2.5 在此路径由 Turbo 配置覆盖。对照节点的 A、B 和 mask 分别接细化前、细化后及细化蒙版。
- **本库备注**：作者以重跑和 VAE 往返观察阈值噪声。差异用于定位改动。未读取像素输出并核对面部细节的增益，未复跑。

<a id="n04"></a>

### N04 ComfyUI Nano Banana 3 模板 0.11.129

**适用方向：图像编辑、图层合成｜将局部插入或图层拆分写成独立请求**

**设计思路：局部插入、分层指令｜指定新增物的位置，另按背景和主体拆层**

- **原作者与原文**：Comfy-Org · [模板入库 PR #1556](https://github.com/Comfy-Org/workflow_templates/pull/1556) · [分层模板 JSON](https://github.com/Comfy-Org/workflow_templates/blob/3e3621bf0c7753293735cca0337e60607d329e19/templates/api_nano_banana_pro_3_layer_split.json)
- **时间与版本**：北京时间 12 月 9 日 01:29 加入三类模板，03:25 [更名提交](https://github.com/Comfy-Org/workflow_templates/commit/3e3621bf0c7753293735cca0337e60607d329e19)将显示名改为 Nano Banana 3，固定提交标明模板包 0.11.129。链接文件名保留旧串，节点类型是 `GeminiNanoBanana3`。
- **公开配置**：两份 JSON 用同一个 API 节点，图像输入已连接、输出模式为 IMAGE、分辨率 1K。改图范例设 `MEDIUM`；分层范例设 `MINIMAL`，请求先返回雨街背景，再返回单主体的全幅透明层。逐层 Alpha 和可编辑性未核。
- **本库看图**：[池畔输入图](https://github.com/Comfy-Org/workflow_templates/blob/3e3621bf0c7753293735cca0337e60607d329e19/input/nano_banana_3_pool_base.jpg)与[改图预览](https://github.com/Comfy-Org/workflow_templates/blob/3e3621bf0c7753293735cca0337e60607d329e19/templates/api_nano_banana_pro_3_image_edit-1.webp)中，预览的红衣人物、屋顶和池水仍清楚可见，粉色圆头图案从烟囱旁探出。两文件画幅不同，未做逐像素保留判断。

<a id="n05"></a>

### N05 Sequential Prompt List 0.3.0 的 TXT 顺序导入

**适用方向：提示词组织、批量生成｜按文件行顺序执行场景提示并复用前后缀**

**设计思路：固定前后缀、场景变体｜把共用角色和风格留在外层，逐行切换场景**

- **原作者与原文**：kemmy2302 · [0.3.0 提交](https://github.com/kemmy2302/cn_02_kemmy_ComfyUI-Sequential-Prompt-List/commit/1cf843d5a06f16dc4b94d9c2bce5d5f0d5ceff66) · [固定说明](https://github.com/kemmy2302/cn_02_kemmy_ComfyUI-Sequential-Prompt-List/blob/1cf843d5a06f16dc4b94d9c2bce5d5f0d5ceff66/README.md)
- **时间与原作者分享**：北京时间 12 月 8 日 19:29。0.3.0 新增双语列表编辑和按序 TXT 导入。跳过空行及以 # 开头的注释，保留行内文本并追加。启用的记录按上到下发出。
- **适用条件**：可用普通列表或带 Dynamic Tail 的变体。后者依赖 ComfyUI Impact Pack。STRING 输出的下游节点需支持列表映射。作者文档说明普通列表的采样种子仍由下游采样器控制。
- **读取范围**：已读用法和导入条件。未用浏览器导入 TXT，也未实际排队验证第三方节点。

<a id="n06"></a>

### N06 Difforum 模板 29 的主体蒙版转绘

**适用方向：视频转绘、结构控制｜以主体蒙版保留运动并分开处理环境**

**设计思路：主体遮罩、结构引导｜分开标记主体范围和环境，按帧保持形体**

- **原作者与原文**：chillithebillis · [模板 29 固定 JSON](https://github.com/chillithebillis/Difforum/blob/97a56d0b7664ca2b3909632ed248c5f137469e07/example_workflows/29_restyle_footage_matte.json) · [作者说明](https://github.com/chillithebillis/Difforum/blob/97a56d0b7664ca2b3909632ed248c5f137469e07/docs/TEMPLATES.md)
- **时间与原作者分享**：北京时间 12 月 8 日 09:09。作者在模板 22 之上增加与输入片段对应的黑白主体视频，可用 SAM 3.1 或作者的 rembg 工具先准备蒙版。作者的用途是环境变化时尽量保住主体形状与运动。
- **公开配置**：模板 29 载入 `input.mp4` 和 `matte.mp4`，后者拆帧取红色通道为 mask，同时接入控制图与转绘分支。JSON 的底模 `z_image_turbo_int8_convrot.safetensors`，辅助 Fun ControlNet Union，保存帧率 24 fps。示例提示用水粉、平涂和纸张纹理。
- **本库备注**：蒙版与源片同步是此设计的前提。资料未给带同图参数的完整视频对照，本库未执行。

<a id="n07"></a>

### N07 LoRA Manager 的 Civitai 权限细筛

**适用方向：资源选型、许可查询｜按合并、出售与生成服务权限筛模型**

- **原作者与原文**：willmiao · [功能提交](https://github.com/willmiao/ComfyUI-Lora-Manager/commit/84ce14c4e35179a35ab82c763f5c692db7ca426f) · [本地化提交](https://github.com/willmiao/ComfyUI-Lora-Manager/commit/dd7218eec451950b4920f5aa4d408721ee079f14)
- **时间与原作者变动**：北京时间 12 月 8 日 21:28 加入细分许可筛选，21:30 更新本地化。四个字段是出售模型、生成服务、允许创建合并、合并的不同权限。作者使用本地模型缓存里的 Civitai 许可标志。
- **适用条件**：公开提交说明筛选项可随保存的筛选预设恢复，并传给节点补全。缓存字段的来源、时效和作者条款需以资源原页为准。
- **证据范围**：仅通过 GitHub 项目读取功能与数据来源，未刷新 Civitai 或确认任何具体模型许可。尚未核到首个包含变更的稳定包。

<a id="n08"></a>

### N08 ComfyUI-UnlimitedSVG 1.0.2 的可编辑输出

**适用方向：插画素材、矢量化｜把线稿与平涂形状转成可编辑路径**

**设计思路：轮廓保留、色块简化｜把线条和局部阴影转换成便于编辑的形状**

- **原作者与原文**：jtydhr88，原模型 Baidu · [1.0.2 固定说明](https://github.com/jtydhr88/ComfyUI-UnlimitedSVG/blob/f51ae037e61bd1d48f2bc32b617c9b28bfe78458/README.md) · [示例 JSON](https://github.com/jtydhr88/ComfyUI-UnlimitedSVG/blob/f51ae037e61bd1d48f2bc32b617c9b28bfe78458/example_workflows/image_to_svg.json)
- **时间与原作者分享**：北京时间 12 月 8 日 12:33 提交 1.0.2。该节点把位图转为可单独编辑的形状、路径和文字，通过 Save SVG 输出。此次兼容提示要求不能读内嵌 tokenizer 时更新到 ComfyUI 0.46.0 或更新版。
- **作者示范和本库看图**：[姿态草图对照](https://github.com/jtydhr88/ComfyUI-UnlimitedSVG/blob/f51ae037e61bd1d48f2bc32b617c9b28bfe78458/docs/compare_1.jpg)中，本例保留了大头、细长肢体、抬手和交叉站姿，躯干及腿部部分阴影变为更独立色块。[小龙对照](https://github.com/jtydhr88/ComfyUI-UnlimitedSVG/blob/f51ae037e61bd1d48f2bc32b617c9b28bfe78458/docs/compare_2.jpg)中，本例保留圆脸大眼和橙色角，立体渐变简化，尾焰分成几块轮廓。
- **公开配置**：UI JSON 载 `unlimited_svg.safetensors`，节点预设 `max_length=30000`、temperature 0，接 Save SVG。未确认两张预览是否用同一配置，未检查生成 SVG 的实际路径结构。

## 来源覆盖与检索记录

| 平台／吧名 | 实际入口或查询 | 结果与限制 |
|---|---|---|
| 百度贴吧 stablediffusion／stable diffusion | 查当前终端状态与仓库 aiotieba 4.8.2 用法。 | 终端不可用，指定脚本未运行。两种拼写的入口、重定向、CREATE 分页、全站补查与首楼均未取得。本次不推进水位，[上次实际记录](../2026-12-05/README.md#实际平台覆盖)。 |
| 百度贴吧 comfyui | 同一终端故障，未能执行指定主脚本。 | 未取得本窗吧内最新列表、候选原帖和首楼日期。Astron 备用未启动。 |
| bilibili | 读工具说明及 UID 341674866 系列索引。 | 终端不可用，17.4.2 SDK 未运行，未取得 pubdate 搜索、UID 最新投稿、新简介、字幕、媒体、OCR、ASR 与配置。 |
| Reddit | 网页检索入口不可调用，终端不可用。 | 本轮未读原生最新列表、原帖或评论。 |
| Hugging Face | 从作者 GitHub 文档发现 UnlimitedSVG 资源地址，并读 GitHub 中的公开权重说明。 | Hugging Face 原生模型卡、文件清单和动态列表未直接读取。 |
| GitHub | 搜索 12 月 8 日 UTC 起推送的 workflow、prompt、LoRA、ControlNet、model、image node 六类项目，分别返回 14／14／14／7／14／14 条候选。另以 12 月 7 日 UTC 补工作流、提示与 LoRA 各 8 条。 | 结果有交叉，以实际提交和版本去重。读所选的原仓库说明、变更、UI JSON，并打开风格、编辑及矢量对照的作者图片。另查 ND-UI-Builder、Image-MetaHub、Civicomfy 和其他候选更新。 |
| Civitai 社区／论坛 | 从 LoRA Manager 提交间接读到项目如何根据 Civitai 缓存字段筛选。 | 未访问 Civitai 原生文章、版本讨论、工作流、作品图库或逐图配方，亦未查询档案站。 |
| 其他论坛与作者资料 | 读取 GitHub 原作者材料。 | 外部论坛与作者站点本轮未查。 |

### Sena404 系列跟进

读取[已归档的系列索引](../2026-11-09/notes/Sena404画师串与相关分享.md)。上次成功定位的最新投稿为 [第 37 期](https://www.bilibili.com/video/BV12CkszME9J/)，已核收录为投稿第 35 期／片内第 45 期。[第 36 期](https://www.bilibili.com/video/BV1TF1CzwEfq/)与第 37 期的画面、标签与参数仍待核。本轮未刷新 UID 列表。

## 后续关注

- 终端可用时按上次成功水位回补两吧和 B 站的指定流程，先核吧名、首楼日期和 Sena404 投稿列表。网页来源按各自上次读取范围补查。
- 跟进 HaDeS 比较范例的实际图像、Nano Banana 3 分层输出的 Alpha、UnlimitedSVG 的原生矢量和 LoRA Manager 的稳定包版本。
