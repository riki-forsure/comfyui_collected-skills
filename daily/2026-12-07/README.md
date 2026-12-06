# 2026-12-07 每日生图社区发现

- **北京时间与时间窗**：广泛发现承接 12 月 6 日约 04:00 的网页检索水位，截至 12 月 7 日约 04:02。两贴吧及 bilibili 的指定脚本水位仍是 12 月 5 日约 04:05。归档时区为北京时间，来源未标时区的日期按原页面记录。
- **检索类型**：无具体差距要求的每日广泛发现。
- **执行状态**：部分受限，精选 10 项。云端执行器不可用，两贴吧及 B 站指定脚本未运行。Civitai 原生正文及作品配置受限，部分 Civitai 来源经公开档案读取。编译／加载、原样复跑／偏离复现、实际成图和收益验证未执行，用户认可未记录。
- 感谢原作者与维护者。本页为中文概述和本库学习备注，完整教程与更新请回原文。

## 今日值得阅读

- Tekvorian 用发光球与覆布解释透明、散射透光和薄纱，可用来组织材质提示。
- 同指令的 MOSS／Qwen 对照提供了改色范围与保留原光线的观察方法。另一篇 H3 排错记下了连续编辑时的纹理漂移。
- 分段视频的 H3 Motion Context 为后续精修保存每段条件。另收录 Anima／Illustrious 工作流、Krea2 通配词、Z-Image 姿态数据和 MOSS 漫画检查。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 工作流／提示更新 | [Krea2 Wildcard Workflow v2](#n01) | 提示词组织、自动化工作流｜集中维护角色描述、姿态词和采样种子 | 设计思路：固定身份、抽换姿态与服装｜角色描述独立维护，随机词填动作与服饰 | Axador · [Civitai v2](https://civitai.com/models/3072680?modelVersionId=3503841) · [版本档案](https://civarchive.com/models/3072680?modelVersionId=3503841) | 把共用扩写指令移出 21 个角色子图，保留可关闭的扩写路径。 | 版本正文的档案副本与附件名已读。 |
| 风格模型实践 | [BF95 Krea2 Dark Realism v4 FP8 写实试拍](#n02) | 写实人像、材质表现｜用同一套采样配置比较人像与物件的光质 | 美术风格方向：电影写实、暖色低调光｜按试拍者描述，暖光衬出暗处衣褶与木面反光 | ふれいむ／FLAME LOCAL AI LAB，模型 blackfish95 · [note 原文](https://note.com/open_rue2443/n/nc05ff0b6496c) · [v4 资源页](https://tungsten.run/model/4jbbu42QEz) | 试拍覆盖暖光人物、自然光肖像、静物、微距和街景，保留招牌文字的失误。 | 作者正文与 v4 资源标题已读；画风来自试拍者文字。 |
| 材质提示教程 | [透明、散射透光与薄纱的材质提示](#n03) | 提示词组织、材质表现｜用轮廓清晰度和散射描述区分透光材质 | 设计思路：透光与散射、叠层厚度｜先写能否看清内层细节，再描述纤维、褶皱与重叠 | Tekvorian · [Civitai 原文](https://civitai.com/articles/40676) · [正文档案](https://civarchive.com/articles/40676/transparency-translucency-sheer-fabric-materials-physics-101-tutorial) | 用覆盖发光球体的布料比较透视清晰度与散射程度，再把区别写成提示。 | 档案正文、术语表和示例提示已读。 |
| 图生图实践 | [MOSS-Image Edit 与 Qwen-Image-Edit 2509 的三例对照](#n04) | 商品图编辑、图生图｜用同指令对照改色范围和原图光线保留 | 设计思路：编辑范围、光色保留｜将主物改色与鞋底、环境光分别观察 | llama-of-death · [Reddit 原帖](https://www.reddit.com/r/StableDiffusion/comments/1ye6w7w/mossimage_edit_vs_qwenimageedit_2509_same_photo/) | 同源图、同指令和同种子比较鞋款改色、雨夜与车身换色。 | 主帖与部分评论已读；图片只取得替代文字。 |
| 长视频工作流更新 | [H3 Motion Context v0.9.0–0.9.2](#n05) | 视频续接、自动化工作流｜让各段保存条件供精修与桥接流程读取 | 设计思路：分段条件、剪辑节奏｜每段沿用自身提示和 LoRA，硬切处保留跳切 | Sad_Berry_4621／NikoDemon80 · [Reddit 原帖](https://www.reddit.com/r/StableDiffusion/comments/1ydv04x/h3_motion_context_v09_is_live/) · [v0.9.2 固定说明](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context/blob/a2bc9596aa5f1783c8cb0a3b856fb941261aff89/README.md) | v0.9.0 保存分段提示条件与 LoRA，v0.9.2 修正范例的加载设置。 | 主帖、固定 README 和发布提交记录已读。 |
| 编辑反例 | [H3-Image Edit 连续编辑的颗粒与光晕讨论](#n06) | 图生图、兼容排错｜检查多次编辑后的背景颗粒与局部重绘 | 设计思路：局部约束、基准检查｜从同一干净源图出发检查未编辑区域 | arlechinu · [Reddit 原帖](https://www.reddit.com/r/StableDiffusion/comments/1yefj1e/h3image_edit_adds_grain_halos_and_repaints_areas/) | 作者比较了连续编辑、输出尺寸及 LoRA 开关对瑕疵的影响。 | 正文及部分回复已读；图像与完整图配置未取。 |
| 姿态数据工作流 | [Z-Image-Turbo Dataset Workstation v2.0.0](#n07) | 姿态控制、LoRA 数据准备｜按景别平衡姿态样本并清理裁切外标签 | 设计思路：景别分层、图文对应｜按姿态与取景编排，删除镜头外的训练标签 | Echo5November／Pipe5linger · [Reddit 原帖](https://www.reddit.com/r/comfyui/comments/1ydwifs/i_opensourced_my_zimageturbo_lora_dataset/) · [GitHub v2.0.0](https://github.com/Pipe5linger/ComfyUI-ZIT-Dataset-Workstation/releases/tag/v2.0.0) | 为 Z-Image-Turbo 角色数据编排姿态和取景，分开生成提示、训练标签。 | 主帖、发布时间元数据与固定版本入口已读。 |
| 节点版本／排错 | [ComfyUI-QwenImageLoraLoader v2.7.3](#n08) | 兼容排错、资源选型｜核对 Nunchaku 补丁扫描被中断的版本情况 | — | ussoewwin · [GitHub v2.7.3 原发布](https://github.com/ussoewwin/ComfyUI-QwenImageLoraLoader/releases/tag/v2.7.3) | 修正遇到其他包的占位模块时提早停止兼容补丁扫描的问题。 | 发布正文、标签入口和提交记录已读。 |
| 漫画制作实践 | [MOSS-Image 漫画 51 格的分项检查与排版](#n09) | 漫画构图、批量检查｜按格写脚本并拆开人物与文字检查后排版 | 设计思路：逐格脚本、文字后置｜先定分格及台词位置，筛好画面后再排字 | 幻映工房｜ローカル生成AIの検証と制作 · [note 原文](https://note.com/humble_hornet125/n/n195d589a82d8) | 按格保留脚本，先检查人物与日文，再单查自生成字母和气泡。 | 公开正文的制作、筛选与人工复核段落已读。 |
| 双底模工作流 | [Smiker12 的 Anima／Illustrious 工作流包 v1.0](#n10) | 人物插画、采样精修｜按底模选择加载方式并单独调用细节放大 | — | Smiker12 · [Civitai Anima v1.0](https://civitai.com/models/3075810?modelVersionId=3505253) · [Illustrious v1.0 档案](https://civarchive.com/models/3075810?modelVersionId=3505263) | 在不同底模的工作流里解释加载器、LoRA 预设、细化器与超分。 | 两版本的档案副本已读，JSON 未取得。 |

## 当日分享

<a id="n01"></a>

### N01 Krea2 Wildcard Workflow v2

**适用方向：提示词组织、自动化工作流｜集中维护角色描述、姿态词和采样种子**

**设计思路：固定身份、抽换姿态与服装｜角色描述独立维护，随机词填动作与服饰**

- **原作者与原文**：Axador · [Civitai v2](https://civitai.com/models/3072680?modelVersionId=3503841) · [版本档案](https://civarchive.com/models/3072680?modelVersionId=3503841)
- **时间与原作者分享**：版本档案显示 12 月 5 日创建、12 月 6 日更新，时区未标。作者原题 *Wildcard Workflow – Characters + Prompt Enhancer*。v2 把 LLM 扩写指令移到主画布，由各角色槽共享。关掉扩写时拼接角色文本与通配词，打开时再重写完整描述。
- **公开条件**：作者标 Krea2 Base＋Turbo，明确预览使用 [CatPony Krea2](https://civitai.com/models/594973?modelVersionId=3452437)。作者将图像采样种子集中管理，姿势／服装通配词仍每次抽取。档案显示附件 `Krea2_t2i_LoRA_Wildcard_v2.json`。
- **本库备注与证据**：集中维护规则可以减少逐子图修改。原生版本页与附件未取得，实际扩写后的编码文本、通配词和画面实值待核。

<a id="n02"></a>

### N02 BF95 Krea2 Dark Realism v4 FP8 写实试拍

**适用方向：写实人像、材质表现｜用同一套采样配置比较人像与物件的光质**

**美术风格方向：电影写实、暖色低调光｜按试拍者描述，暖光衬出暗处衣褶与木面反光**

- **原作者与原文**：ふれいむ／FLAME LOCAL AI LAB，模型 blackfish95 · [note 原文](https://note.com/open_rue2443/n/nc05ff0b6496c) · [v4 资源页](https://tungsten.run/model/4jbbu42QEz)
- **时间与原作者分享**：北京时间 12 月 6 日 08:38。原题《画像生成モデル検証｜BF95 Krea2 Dark Realism v4》。这是一次旧模型的当日实践。作者介绍 blackfish95 的 Krea2 Turbo 合并模型，选用黑衣爵士吧人物、自然光人像、皮革和黄铜静物等题材。
- **试拍者描述**：该酒吧示范被作者描述为中年男性坐在吧台，暖琥珀灯光落在木质台面，黑衬衫保留阴影层次。自然光肖像侧重随风的头发和亚麻衣料。范围限于文章给出的各张示范描述。
- **公开设置与证据**：RTX 4070 Ti SUPER 16GB，v4 FP8，Huihui-Qwen3-VL-4B FP8 Scaled、`qwen_image_vae`、1672×1256、Euler／simple、8 步、CFG 1，作者报告无 LoRA 和 LLM 改词。正文给出爵士吧示范正提示，seed 与完整逐图配方未取。[Civitai 原资源](https://civitai.com/models/2750144/bf95-krea2-dark-realism)未加载，精确版本 ID 未核。

<a id="n03"></a>

### N03 透明、散射透光与薄纱的材质提示

**适用方向：提示词组织、材质表现｜用轮廓清晰度和散射描述区分透光材质**

**设计思路：透光与散射、叠层厚度｜先写能否看清内层细节，再描述纤维、褶皱与重叠**

- **原作者与原文**：Tekvorian · [Civitai 原文](https://civitai.com/articles/40676) · [正文档案](https://civarchive.com/articles/40676/transparency-translucency-sheer-fabric-materials-physics-101-tutorial)
- **时间与原作者分享**：档案标 12 月 5 日发布，具体时刻和时区未标，作为近两日首次收录。原题 *Transparency, Translucency, Sheer Fabric, Materials Physics 101 Tutorial*。作者以同一类发光球和覆布示例，讨论透明材质下的清楚轮廓、散射材质下的模糊轮廓，以及薄纱纤维、褶皱和层叠的明度变化。
- **公开条件**：作者注明示例为 GPT model 2.6、1K。示例词分别写直透、强散射和叠层，更换本地基座的表现待核。作者区分薄纱作为织物描述与半透明作为光学性质。
- **本库备注与读取范围**：可先写希望保留多少层下细节，再指定散射或背光。读取档案正文及作者完整示例提示，摘要按中文概述，未看示例原图、原生评论及逐图元数据。

<a id="n04"></a>

### N04 MOSS-Image Edit 与 Qwen-Image-Edit 2509 的三例对照

**适用方向：商品图编辑、图生图｜用同指令对照改色范围和原图光线保留**

**设计思路：编辑范围、光色保留｜将主物改色与鞋底、环境光分别观察**

- **原作者与原文**：llama-of-death · [Reddit 原帖](https://www.reddit.com/r/StableDiffusion/comments/1ye6w7w/mossimage_edit_vs_qwenimageedit_2509_same_photo/)
- **时间与原作者分享**：本轮在 12 月 7 日清晨读到，网页标近日新帖，精确首发时刻未核。作者用 Z-Image Turbo 生成三张源图，以同指令、seed 20261205 和 28 步比较 Comfy-Org 的 MOSS Edit rank 64 LoRA 与 Qwen-Image-Edit 2509 FP8。作者称同一张 16 GB 显卡跑完。
- **作者观察**：鞋款示范中 MOSS 进一步改了蓝色鞋口，Qwen 保留鞋口并保持鞋底边缘。作者描述雨夜案例里的 MOSS 霓虹更亮，Qwen 较暗。车身示范两者都改为深蓝白条，作者认为 Qwen 更接近原图照明。
- **证据范围**：读取对照文字与少量评论，未取得原始像素、两边精确采样器、完整提示词或公开图内配置。原作者公布的是各模型预算值，未记录为本库实测峰值。

<a id="n05"></a>

### N05 H3 Motion Context v0.9.0–0.9.2

**适用方向：视频续接、自动化工作流｜让各段保存条件供精修与桥接流程读取**

**设计思路：分段条件、剪辑节奏｜每段沿用自身提示和 LoRA，硬切处保留跳切**

- **原作者与原文**：Sad_Berry_4621／NikoDemon80 · [Reddit 原帖](https://www.reddit.com/r/StableDiffusion/comments/1ydv04x/h3_motion_context_v09_is_live/) · [v0.9.2 固定说明](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context/blob/a2bc9596aa5f1783c8cb0a3b856fb941261aff89/README.md)
- **时间与原作者分享**：北京时间 12 月 6 日 06:45 的 [v0.9.0 提交](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context/commit/3b5c6c80ead7376aedf180c67d1ed40389a1265a)加入逐段条件保存、按需放大与 48 fps 插帧。18:11 的 [v0.9.2 提交](https://github.com/NikoDemon80/ComfyUI-H3-Motion-Context/commit/a2bc9596aa5f1783c8cb0a3b856fb941261aff89)重新设置范例的 FL2VA／Ref2VA 检查点。
- **公开用法**：作者说明保存每段的编码条件和 LoRA，后续放大时可读取该段的顺序和强度，仍可用线上的 LoRA。48 fps 路线以 RIFE 或 FILM 在两帧间插帧，硬切处保留剪切。1× 路径保尺寸，可单做精修或插帧。
- **兼容与读取范围**：作者提醒旧图的控件顺序可能触发 NaN，建议使用新范例。已读文档和提交，未检查本地加载或时间线衔接效果。Masked hold 与硬切插帧贡献见原帖对 Roycho 等的致谢。

<a id="n06"></a>

### N06 H3-Image Edit 连续编辑的颗粒与光晕讨论

**适用方向：图生图、兼容排错｜检查多次编辑后的背景颗粒与局部重绘**

**设计思路：局部约束、基准检查｜从同一干净源图出发检查未编辑区域**

- **原作者与原文**：arlechinu · [Reddit 原帖](https://www.reddit.com/r/StableDiffusion/comments/1yefj1e/h3image_edit_adds_grain_halos_and_repaints_areas/)
- **时间与作者观察**：北京时间 12 月 7 日清晨查到的近帖，原帖精确时刻未核。作者称同组插画连改三次时，12 个种子里干净结果从首轮 11 个降至第二轮 1 个、第三轮 0 个。另报部分大尺寸出现颗粒或轮廓光晕。
- **公开条件**：作者用 ComfyUI 0.45.0、RTX 3090 Ti、`minimax_h3_image_pruned_int8_convrot`、`minimax_h3_image_vae_fp16`，Euler／simple、6 步、CFG 1、denoise 1，通过 API 使用与官方编辑模板相近的工作流，关闭提示扩写。大部分插画使用自训画风 LoRA 0.75。
- **社区建议与证据范围**：作者建议对干净源图一次完成局部编辑，再贴回不变区原像素。多段测试数字是同帖作者报告，根因仍未确定。图像只有替代文字，未检查裁切、种子表或边缘差异。

<a id="n07"></a>

### N07 Z-Image-Turbo Dataset Workstation v2.0.0

**适用方向：姿态控制、LoRA 数据准备｜按景别平衡姿态样本并清理裁切外标签**

**设计思路：景别分层、图文对应｜按姿态与取景编排，删除镜头外的训练标签**

- **原作者与原文**：Echo5November／Pipe5linger · [Reddit 原帖](https://www.reddit.com/r/comfyui/comments/1ydwifs/i_opensourced_my_zimageturbo_lora_dataset/) · [GitHub v2.0.0](https://github.com/Pipe5linger/ComfyUI-ZIT-Dataset-Workstation/releases/tag/v2.0.0)
- **时间与原作者分享**：原帖北京时间 12 月 6 日 08:27:45。作者 v2.0.0 将 Z-Image-Turbo 的角色资料、姿态矩阵、生成提示与训练 caption 分开。姿态矩阵有 65 个作者预设，覆盖特写、全身、中景、生活和电影类取景。
- **公开做法**：作者说明在特写或中近景移走脚部及下身标签，身份 LoRA 与各景别栈可独立调。仓库包含样本生成与对照图，作者还提供筛片界面；未启动该界面。
- **本库备注**：题材平衡和图文对应可分别检查。当前只读作者说明和 Release，未核全量工作流 JSON、筛选误差或训练收益。

<a id="n08"></a>

### N08 ComfyUI-QwenImageLoraLoader v2.7.3

**适用方向：兼容排错、资源选型｜核对 Nunchaku 补丁扫描被中断的版本情况**

- **原作者与原文**：ussoewwin · [GitHub v2.7.3 原发布](https://github.com/ussoewwin/ComfyUI-QwenImageLoraLoader/releases/tag/v2.7.3)
- **时间与变动**：发布页标 12 月 6 日，标签指向 `9f8f879ae5b871ad92083a119fc6fd5aa5071791`，该提交北京时间 12:08。作者说明 v2.7.3 补丁扫描遇到可能抛异常的占位模块时会继续执行，目的是让后续 Nunchaku 补丁能走完。
- **适用边界**：这是特定自定义包组合的启动兼容修正。原发布说明记录了版本影响与读模块属性的防护。未安装、加载或验证对其他工作流的兼容性。

<a id="n09"></a>

### N09 MOSS-Image 漫画 51 格的分项检查与排版

**适用方向：漫画构图、批量检查｜按格写脚本并拆开人物与文字检查后排版**

**设计思路：逐格脚本、文字后置｜先定分格及台词位置，筛好画面后再排字**

- **原作者与原文**：幻映工房｜ローカル生成AIの検証と制作 · [note 原文](https://note.com/humble_hornet125/n/n195d589a82d8)
- **时间与原作者分享**：北京时间 12 月 6 日 11:04。原题《ローカルAIで1巻分の51コマを描かせて、機械検品を2段通した話》。作者用本地 MOSS-Image 做 10 页、51 格，逐格保留镜头、气泡位置和台词。通过检查后再排版并后加对白和音效。
- **作者实例**：首轮检查人物设定、脸手和日文断字，次轮专查额外英文、无意义符号及气泡，曾补捉一张被初检放过的画面。作者还报告无人近景被人物规则误拒，由人工确认。
- **本库备注与缺口**：将不同类型的可见错误拆开检查，按格重做较容易定位问题。文章公开步骤可读，未核成品页面本身、精确模型文件、脚本 JSON 和逐格参数。

<a id="n10"></a>

### N10 Smiker12 的 Anima／Illustrious 工作流包 v1.0

**适用方向：人物插画、采样精修｜按底模选择加载方式并单独调用细节放大**

- **原作者与原文**：Smiker12 · [Civitai Anima v1.0](https://civitai.com/models/3075810?modelVersionId=3505253) · [Illustrious v1.0 档案](https://civarchive.com/models/3075810?modelVersionId=3505263)
- **时间与原作者分享**：两版本档案显示 12 月 6 日创建、更新，时区未标。Anima 版用 Model＋CLIP＋VAE 分文件，含 Turbo LoRA 和提示指南。Illustrious／SDXL 版用 checkpoint，说明 CLIP Skip、采样器与调度器。
- **作者公开条件**：作者另列独立 ESRGAN 4× 后缩至 0.5× 的超分路径，可选脸、头发、眼、手的细化分支。已知问题是 Style／Latent Switch 偶尔不刷新选择，作者建议按图重新连线。
- **读取范围**：读到 [Anima 版本档案](https://civarchive.com/models/3075810?modelVersionId=3505253) 和 Illustrious 版本档案。原生 Civitai 入口未加载，未取得图文件、附件配置或同图示范。

## 来源覆盖与检索记录

| 平台／吧名 | 实际入口或查询 | 读取范围及结果 |
|---|---|---|
| 百度贴吧 stablediffusion | 终端不可用，未能执行指定 aiotieba 4.8.2。网页核 stablediffusion 与带空格的 stable diffusion，补搜 Anima／工作流／模型。 | 两个网页入口均不可读。只见其他吧结果，未取得本窗首楼、CREATE 分页或当前重定向。上次脚本实际确认带空格返回 stable，见[12 月 5 日记录](../2026-12-05/README.md#实际平台覆盖)。 |
| 百度贴吧 comfyui | 单独试 comfyui 入口和工作流／提示词关键词，同一环境故障影响指定脚本。 | 未取得吧内 CREATE 列表、原帖与首楼日期。Astron 备用也需要可用执行环境，本轮未启动。保留访问缺口。 |
| bilibili | 网页补查 ComfyUI 教程、生图模型、工作流、提示词、LoRA，尝试站内 pubdate 入口及 Sena404 UID 视频页。 | 网页主要是旧教程或无关结果，按日期的站内入口与 UID 列表不可读。指定 17.4.2 SDK、FFmpeg、Tesseract 未运行。本轮无可确认的新简介、字幕、画面、OCR、ASR 或逐图配置。 |
| Reddit | 查 r/StableDiffusion、r/comfyui 的网页和 JSON 最新入口，再以图生图、LoRA、姿态、工作流、参考图关键词补查具体原帖。 | 原生列表为旧抓取快照。读到 MOSS／Qwen 三例、H3 连改讨论、H3 Motion Context 与 ZIT 工作站。个帖的网页正文、元数据和评论范围见详情，完整逐图配方未取。 |
| Hugging Face | 查文生图近期更新及图生图列表，补搜 Anima／Illustrious／NoobAI、角色参考和 LoRA。 | 打开 MOSS CharRef、Anima Ref Adapter 和 Qwen 2.1 Outpaint 原卡。MOSS CharRef v2 已见[旧记录](../2026-11-17/README.md#n05)，Anima 适配器已有历史记录，本轮未取得可确认的独立新版本。部分提交历史及 NoobAI 过滤列表不可读。 |
| GitHub | 工作流、LoRA、ControlNet、提示仓库更新搜索分别回传 12／12／4／12 条候选，跨类有重叠。补查近期提交、Release 和固定 README。 | 核对 H3 Motion Context、ZIT Dataset Workstation、QwenImageLoraLoader，并检查 AusBoss、ComfyUI 上游、LC123 和 MaskPlacement 等线索。 |
| Civitai 社区／论坛 | 查原生文章、模型／版本、工作流和作品最新入口。另查 civitai.red 公开入口，并用 CivArchive 访问近期文章、教程、模型和工作流版本。 | 原生直达和最新作品 API 未读到正文，替代域列表只取得页面框架或不可读。CivArchive 文章首屏可见 24 个入口，读了透光材质、双语提示、SD1.5 经验、节点更新等文章档案。另核 Krea 通配词、Prompt Palette 和 Anima／Illustrious 的版本资料。原生评论、画廊和作品配方未取得。 |
| 其他有效来源 | 日文 note 补查写实试拍、加速对照、漫画、姿态和自动化。另跟进 Tungsten v4 资源及 Comfy 发布入口。 | 收录 BF95 v4 FP8 试拍与漫画检查。另读 [MOSS 12 步计时分享](https://note.com/humble_hornet125/n/n1ce7420e17a2)，开头和测量段的显卡型号写法不一致，本轮作为线索留待核。 |

### Sena404 系列跟进

尝试 UID 341674866 投稿页及[第 36 期](https://www.bilibili.com/video/BV1TF1CzwEfq/)、[第 37 期](https://www.bilibili.com/video/BV12CkszME9J/)原链接，网页均未取得正文。第 38 期的关键词未定位可核投稿。仍以第 37 期为上次成功定位的最新投稿，已核收录为投稿 35／片内 45。第 36、37 期尚缺媒体、标签及参数卡，见[系列索引](../2026-11-09/notes/Sena404画师串与相关分享.md)。

## 后续关注

- 贴吧和 B 站可运行指定工具时，从 12 月 5 日约 04:05 水位回补。优先补两吧首楼日期和 Sena404 投稿列表、第 36、37 期画面。
- 继续跟进 H3 Edit 图内配置和 BF95 v4 FP8 的原生版本 ID。阅读 Civitai 原生评论与配置有进展时，补记版本及同图证据。
- H3 Motion Context 的控件兼容说明和 QwenImageLoraLoader 的修订条件按对应发布版本读。
