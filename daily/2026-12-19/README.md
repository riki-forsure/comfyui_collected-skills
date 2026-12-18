# 2026-12-19 每日生图社区发现

- **日期与时间窗**　北京时间 12 月 19 日 04:02–04:15 检索与核对。按[17 日记录](../2026-12-17/README.md)从 12 月 17 日 03:55 重叠补查，GitHub 接[18 日](../2026-12-18/README.md)04:05 并回看前一天。下文时间均为北京时间，列表按实际页数取样。
- **类型与状态**　每日广泛发现，部分受限。13 项分享与 1 条作者跟进。N03 按更新补录，N13 为上期线索的历史补核。Reddit 两版缺原文，B 站缺字幕与画面，Civitai 讨论未读通。
- **资料归属**　感谢各位作者公开作品、教程与配置。下文是本库中文概述、选段译述与浏览标注。请回原文查阅完整教程、授权条件与后续更新，支持原作者。观察仅限所列示例。未列出的逐图参数未知，未代填。未安装节点、下载模型、编译加载、原样或偏离复跑、成图，也未验证收益或取得用户评价。

## 今日值得阅读

- 想看黑白画面的层次，先看 [MangaInk 的两张原图](#n01)。从头发里的留白看到茶点室的窗框，再对照图内保存的提示词。
- 准备做双人分镜，可以从 [detongz 的 API 图](#n05)追到第二轮采样。左右提示各自写了什么、两只 LoRA 在哪里合流、OpenPose 在哪一步退出，都能沿线找到。
- 想知道为什么蒙版里明明有变化，围巾却没变蓝，可看[真夜中のAI工房的三次记录](#n06)。作者把“改到了哪里”和“改成了什么”分开量。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 特化模型 | [MangaInk v1 的人像与双人全景](#n01) | 人物插画、黑白漫画｜查看 Anima 合并模型的墨线与网点表现 | 美术风格方向：黑白墨线、网点｜近景用黑发衬亮脸，全景以灰阶拉开人物和室内陈设 | YukinoNezumi · [MangaInk — Anima B/W Manga Merge](https://civitai.com/models/3087287?modelVersionId=3522657) | 两张原图可对照提示、构图与实际采样记录 | 版本说明、两张原图及内嵌 prompt |
| 漫画工作流 | [MOSS MangaLayout v1.3.0](#n02) | 漫画排版、角色连续性｜在 MOSS 整页漫画中管理分格、对白和局部重画 | 设计思路：分镜、景别切换｜先用远景交代地点，再用手部特写和反应格讲清动作 | mcll · [MOSS-Image Manga Layout Workflow — Multi-Panel & Text Rendering](https://civitai.com/models/3082370?modelVersionId=3522742) | 处理异形格回读、气泡越界与角色状态错位 | 版本说明、节点 README、两张示例页 |
| 游戏素材 | [Krea 2 Pixel Art LoRAs v5](#n03) | 像素素材、LoRA 搭配｜用 Krea 2 Turbo 制作可按格取色的人物图标 | 美术风格方向：像素角色、粗黑描边｜洋红底托出大色块，用少量阶梯阴影区分布料和盔甲 | ThalisAI／thalismind · [Krea 2 Pixel Art LoRAs](https://huggingface.co/ThalisAI/Krea-2-Pixel-Art-LoRAs/blob/0442f7e2c5ca11747dd2f1fa388748c8d24977be/README.md) | 模型卡给出画布、像素格和透明底之间的关系 | 固定模型卡及 v5 展示图 01–03 |
| 后训练模型 | [Anima-Gem 2.9B v2 与 v1.1](#n04) | 人物插画、底模选型｜区分作者推荐的生成版本和继续训练底座 | 美术风格方向：日系插画、轮廓光｜本组 v2 以明亮发缘和大块暗面分开人物与背景 | zamay · [Anima-Gem-2.9B](https://huggingface.co/zamay/Anima-Gem-2.9B/blob/69772b8d83eabbd87ca5be61390c9bc5ae3b5d8c/README.md) · debil2000 · [Civitai v2](https://civitai.com/models/3086582?modelVersionId=3522679) | 分清两版训练来源和作者对照图条件 | 双站版本、公开哈希、四组并排图 |
| 双人工作流 | [SDXL 双角色 LoRA 与 OpenPose 模板 v0.2.0](#n05) | 多主体关系、采样精修｜检查 SDXL 双人分区与两次采样的控制范围 | 设计思路：左右分区、角色归属｜全局交代对话场景，分区写服装、动作和持物 | detongz · [Dual-Character Dual-LoRA + Regional Mask + ControlNet Template](https://civitai.com/models/3087128?modelVersionId=3522461) · [API 图](https://github.com/detongz/comfy-eval-bench/blob/v0.2.0/workflows/dual_character_lora_controlnet_eval.json) | 核对区域条件、串联权重和第二阶段的输入 | 版本正文、设计文档、28 节点 API 图、示意图 |
| 实践记录 | [SDXL 局部换色三次对照](#n06) | 局部重绘、颜色控制｜分别检查蒙版内目标色和蒙版外保留程度 | 设计思路：局部配色｜固定围巾与花瓶两个对象，分开观察重绘范围和换色结果 | 真夜中のAI工房 · [img2img](https://note.com/mayonaka_ai_kobo/n/nfb543832ce5a) · [蒙版重绘](https://note.com/mayonaka_ai_kobo/n/n39812ffb12cc) · [区域提示](https://note.com/mayonaka_ai_kobo/n/n6a1e353fe6fe) | 围巾蓝色占比上升，作者仍判定换色失败 | note 三篇公开段落，未读付费部分 |
| 编辑笔记 | [五类图像编辑工作流的参考图入口](#n07) | 参考图编辑、兼容排错｜按模型核对参考图进编码器还是潜空间条件 | — | polkitd · [ComfyUI image-edit workflows: the conditioning is model-specific](https://github.com/polkitd/comfyui-edit-workflow-notes/blob/c45678d367cec56df36fc13dc09e9c7c3b067b09/README.md) | 区分参考条件与图生图起始潜变量 | 固定提交 README 全文，未取得同图配置 |
| 提示词教程 | [MOSS-Image 的场景、对象和文字](#n08) | 提示词组织、多人构图｜把 MOSS 场景描述拆成全局与逐对象条目 | 设计思路：场景分层、文字归属｜全局定氛围，分条交代每个人的位置和招牌原文 | DigitalPastel · [How to write great prompts for MOSS-Image: A beginners Guide!](https://civitai.com/articles/41650) | 用相同场景练习人物、道具与店招的分工 | 文章正文及模板选读 |
| 表情词典 | [114 种 emoji 的真人表情写法](#n09) | 表情编辑、提示词组织｜把相似笑脸拆成 Krea 2 可描述的面部动作 | 设计思路：表情设计｜按眉位、睑裂、视线、嘴角与脸颊张力区分情绪强弱 | Tekvorian · [Emoji Face Expressions (114 emojis + prompts)](https://civitai.com/articles/41627) | 同一人物参考图下只改表情与必要手势 | 正文建议和笑脸条目，附件未核 |
| 自动提示 | [Anima Prompt Architect 的多人场景组织](#n10) | 自动提示、多主体关系｜把 Anima 人物识别词和动作归属分开写 | 设计思路：空间关系、动作归属｜先锁定人数、接触点和机位，再写谁碰到什么 | anyangsleep · [Anima Prompt Architect](https://github.com/anyangsleep/anima-prompt-architect/blob/42b3605d3ae17477f78a8765e50856a9dc6f4665/README.md) | 优先保留不可改动的要求，按冲突删改次要元素 | 固定提交中文说明，未调用该技能 |
| 姿态控制 | [MOSS Pose 与 Krea 2 OpenPose 的 8GB 记录](#n11) | 姿态控制、低显存｜区分骨架强度对照与跨模型耗时记录 | 设计思路：动作控制｜固定骨架、提示和种子，观察下肢随控制强度的偏移 | 谁家猫猫Gemini · [【MOSS-image】8G显存精准控姿！MOSS骨骼控制硬刚Krea2，七种控制LoRA详解＋四大避坑指南](https://www.bilibili.com/video/BV1GrmDzPE6v/) | 两档强度对应冷、热启动，速度不宜直接比较 | 完整简介、P1 信息及独立模型卡，未取画面 |
| 贴吧经验 | [H3 视频模型与 Qwen 2.1 的坐姿编辑](#n12) | 参考图编辑、姿态控制｜区分重新安排坐姿和保留原图局部微调 | 设计思路：动作与支点｜把人物坐姿连同承重的箱子写进动作描述 | gcgcgv11 · [MiniMax H3 的图像编辑能力恐怖如斯](https://tieba.baidu.com/p/11309160687) | 楼主在二楼澄清使用的是视频模型 | stablediffusion 吧首楼与作者二楼文字 |
| 历史补核 | [AI-KSK 279 的深度控制与三阶放大](#n13) | 深度控制、采样精修｜对照两份 Anima 系列图的控制分支与放大顺序 | 设计思路：结构与细节｜首轮贴合参考深度，放大后让细节采样脱离深度约束 | AI-KSK · [Anima Aesthetic 1.1 第 279 期](https://huggingface.co/AI-KSK/anima-aesthetic-1-1-workflows-279/blob/9dc5c3cf67785772fc42fbc2178a4a62e6540ddc/README.md) · [视频](https://www.bilibili.com/video/BV1xJKB6vEfp/) | 按保存输出回溯两条采样路线，注意加载器文件名差异 | 模型卡、两份 UI JSON、两版资源页及视频简介 |
| 作者跟进 | [Sena404 投稿第 43 期](#n14) | 画风搭配、人物插画｜跟进 Anima 画师串系列的最新投稿 | 美术风格方向：画风资源分享｜按作者标题，本期延续 Anima 画师串系列 | Sena404 · [anima画师串第四十三期](https://www.bilibili.com/video/BV1KCmdzMEvd/) | 登记新投稿，画师名和组合仍待补读 | 投稿页、完整简介，画面待核 |

## 当日分享

<a id="n01"></a>

### N01 MangaInk v1 的人像与双人全景

适用方向：人物插画、黑白漫画｜查看 Anima 合并模型的墨线与网点表现

美术风格方向：黑白墨线、网点｜近景用黑发衬亮脸，全景以灰阶拉开人物和室内陈设

**作者分享**　YukinoNezumi · [MangaInk — Anima B/W Manga Merge](https://civitai.com/models/3087287?modelVersionId=3522657)，Civitai，12 月 18 日 22:05。作者合并了 Ai_Art_Vision 的 Manga Vision（Anima 版）和 CircleStone Labs 的 Anima base v1.0。作者提醒，繁忙远景容易偏灰，想稳定出黑白可明写墨线和网点。按页面许可限非商业使用。

**本库看图**　[风吹发丝的近景](https://civitai.com/images/152600177)中，脸颊收向小尖下颌，眉心微紧，眼睛向前看，唇微张。发丝向左扬，黑发里的细白亮线与颈下排线拉开明暗，脸侧用短斜线表现红晕。[茶点室全景](https://civitai.com/images/152600186)中，两人隔桌相向，左侧转背、右侧近正面，白围裙从深色衣裙中分离出来，窗框和层叠餐盘交代纵深。两图都用大片黑色稳住主体。

**同图配置**　两份 PNG 的 KSampler 均为 er_sde / simple，30 步、CFG 4、denoise 1。前者 832×1216、seed 7101，正向含 `monochrome, greyscale, black and white, manga ink drawing, screentone, cross-hatching`。后者 1216×832、seed 7108，正向写两位侍者、窗光和室内陈设，未写黑白。构图、提示、尺寸和种子同时改变，不能单独归因。两图都读到正负文本、Qwen 0.6B 编码器文件和 qwen_image_vae，图中 UNet 文件名为 `nezumi_anima_C1_manga.safetensors`，发布名为 `MangaInk_v1.safetensors`，未核文件是否相同。

<a id="n02"></a>

### N02 MOSS MangaLayout v1.3.0

适用方向：漫画排版、角色连续性｜在 MOSS 整页漫画中管理分格、对白和局部重画

设计思路：分镜、景别切换｜先用远景交代地点，再用手部特写和反应格讲清动作

**作者分享**　mcll · [MOSS-Image Manga Layout Workflow — Multi-Panel & Text Rendering](https://civitai.com/models/3082370?modelVersionId=3522742)，Civitai，12 月 18 日 23:03。先定义人物，再逐格覆盖出场、动作和表情。旁白、气泡、拟声词各有位置。单格重画可以先比较候选与原格，再决定是否替换。

**本库看图**　[街头疗伤](https://civitai.com/images/152604757)先给街景，再把手部发光动作和受助者的惊喜并排，末格拉回两人俯身握手的关系。[出发](https://civitai.com/images/152604582)从三连近景过渡到背包与道路远景。两页均可见浅灰底、细轮廓、明亮长发与深色背带，角色识别也依靠服装和道具。

**版本条件**　[anne121380 的节点说明](https://github.com/anne121380/ComfyUI-MOSS-MangaLayout/blob/v1.3.0/README.md)与工作流分发分开。按 Civitai 更新记录，异形格来自 v1.2，v1.3.0 修复导入、斜边或凹角越界检测和重排后服装记录。作者称包内 JSON 与 v1.1.0 相同，已有该版需更新节点。未比对包文件。两图均为 896×1280，未取得对应的完整提示与种子。

<a id="n03"></a>

### N03 Krea 2 Pixel Art LoRAs v5

适用方向：像素素材、LoRA 搭配｜用 Krea 2 Turbo 制作可按格取色的人物图标

美术风格方向：像素角色、粗黑描边｜洋红底托出大色块，用少量阶梯阴影区分布料和盔甲

**作者分享**　ThalisAI／thalismind · [Krea 2 Pixel Art LoRAs](https://huggingface.co/ThalisAI/Krea-2-Pixel-Art-LoRAs/blob/0442f7e2c5ca11747dd2f1fa388748c8d24977be/README.md)，Hugging Face，仓库 12 月 7 日创建，本次查到 12 月 18 日 07:24 更新。按更新补录，v5 首发时间未核。训练底模为 Krea 2 Raw，示范使用 Turbo。作者按每 16 像素取一个格心，512 方图对应 32×32，缩放用最近邻。256 方图的人物偶尔改用 8 像素格，先检查再取色。抠底时主体的洋红色也可能被删掉。

**本库看图**　[尖帽老人](https://huggingface.co/ThalisAI/Krea-2-Pixel-Art-LoRAs/blob/0442f7e2c5ca11747dd2f1fa388748c8d24977be/v5/showcase/01_wizard-old-man.png)与挥手老人的帽檐压低，深色短竖块作眼，白眉白须夹着小嘴，神情克制。本例中的全身战士约三头身，肩甲宽，四肢粗短，双脚分开，灰白亮块和金边勾出金属切面。三例都有黑色阶梯外轮廓。

**公开设置**　常规 v5 文件 `pixel_krea_v5.safetensors`，模板 `pixel art 32x32 game icon, <subject>, dark outline, plain magenta background`，无独立触发词。作者展示组说明为强度 0.7、512²、Euler / simple、8 步、CFG 1，负条件置零。未核逐图种子或 rank 4 变体等效性。作者提示人物需写明衣着，底模另有许可。

<a id="n04"></a>

### N04 Anima-Gem 2.9B v2 与 v1.1

适用方向：人物插画、底模选型｜区分作者推荐的生成版本和继续训练底座

美术风格方向：日系插画、轮廓光｜本组 v2 以明亮发缘和大块暗面分开人物与背景

**作者分享**　zamay · [Anima-Gem-2.9B](https://huggingface.co/zamay/Anima-Gem-2.9B/blob/69772b8d83eabbd87ca5be61390c9bc5ae3b5d8c/README.md) · debil2000 · [Civitai v2](https://civitai.com/models/3086582?modelVersionId=3522679)。Hugging Face 修订于 12 月 18 日 22:02，Civitai 版本发布于 22:37。按作者说明，v1.1 直接基于 Gazingstars123 的 Anima-2.9B，冻结官方 base-v1.0 适配器，保留为微调起点。v2 以 SilvermoonMix-Anima-Evolved V2.3 为底，冻结按 0.75／0.25 混合的语言适配器，等权合并两路 LoRA 后训练结果，作者推荐用于生成。

**本库看图**　[四组对照](https://huggingface.co/zamay/Anima-Gem-2.9B/blob/69772b8d83eabbd87ca5be61390c9bc5ae3b5d8c/assets/v2_vs_v1_1_lizardon.jpg)中，右列黑发头像下颌收尖，眼距舒展，视线略向上，闭口，鼻尖与锁骨各留小块亮光。林间坐姿例双肘靠膝、双手托脸，前伸小腿与蓬起的浅色裙摆形成纵深，发卷和翼缘有窄亮边。与左列相比，两例的饰品或姿势也有变化，无法视作同构图的纯画风差异。

**版本与证据**　图注列 seed 1、896×1152、无画师标签，负向为 `worst quality, low quality, score_1`，仅明确 v2 使用 Diffusers Euler、28 步、CFG 4.5。两站为 `Anima-Gem-2.9B-v2.safetensors` 公布的文件 SHA-256 一致（`14f39e64462df4535e92e09708935e1cc72b0d45e5faba8ef38f0eb75ce64ef6`），未下载复算。评测数字属于作者报告，遵循模型卡非商业许可。

<a id="n05"></a>

### N05 SDXL 双角色 LoRA 与 OpenPose 模板 v0.2.0

适用方向：多主体关系、采样精修｜检查 SDXL 双人分区与两次采样的控制范围

设计思路：左右分区、角色归属｜全局交代对话场景，分区写服装、动作和持物

**作者分享**　detongz · [Dual-Character Dual-LoRA + Regional Mask + ControlNet Template](https://civitai.com/models/3087128?modelVersionId=3522461) · [API 图](https://github.com/detongz/comfy-eval-bench/blob/v0.2.0/workflows/dual_character_lora_controlnet_eval.json)，Civitai，12 月 18 日 18:48。作者把同一间明亮工作室中交谈的两人放在左右两边，短黑发、深蓝外套在左，赤褐发、浅外套和笔记本在右。[设计文档](https://github.com/detongz/comfy-eval-bench/blob/v0.2.0/docs/workflow-design.md)建议分开调模型和文本编码器强度。

**本库读图与连线**　API 模板是 1024²，节点 2、3 串联 A、B，模型／CLIP 权重各为 0.75／0.55 和 0.72／0.50。两条区域文本共用节点 3 的 CLIP，区域起点为 x=0 和 512。两张 SolidMask 都是 512×1024 全白，SetMask 使用 mask bounds。可确认作者的左右分配意图，无法据此保证遮罩在运行时仍左右分离，或 LoRA 只影响各自半边。

**两段采样**　同一 seed 1042，dpmpp_2m_sde / karras。首段 OpenPose 强度 0.72、区间 0–0.82，28 步、CFG 6.5。解码再编码后接全幅 0.85 噪声遮罩，第二段回到节点 15／7 的条件，绕过 OpenPose，14 步、CFG 5.5、denoise 0.34。[展示板](https://civitai.com/images/152587677)标有模拟样本，不能作为角色分离效果证据。模板文件名与人物触发词需替换，角色参考图另有非商业许可。

<a id="n06"></a>

### N06 SDXL 局部换色三次对照

适用方向：局部重绘、颜色控制｜分别检查蒙版内目标色和蒙版外保留程度

设计思路：局部配色｜固定围巾与花瓶两个对象，分开观察重绘范围和换色结果

**作者分享**　真夜中のAI工房 · [img2img](https://note.com/mayonaka_ai_kobo/n/nfb543832ce5a) · [蒙版重绘](https://note.com/mayonaka_ai_kobo/n/n39812ffb12cc) · [区域提示](https://note.com/mayonaka_ai_kobo/n/n6a1e353fe6fe)，note，12 月 19 日 00:41、01:42、02:43。作者用同两张图尝试把红围巾改蓝、蓝花瓶改红。第一篇整图 img2img 使用 denoise 0.3／0.5／0.7，作者称构图保留但六张都未实现换色。第二篇先找颜色最集中的 256 方形区域，再细化蒙版，0.5／0.75／1.0 三档仍未做到目标换色。

**公开条件与结果**　ComfyUI、SDXL Base 1.0、1024²、30 步、CFG 7。第三篇沿用蒙版，在 0.75／1.0 两档比较全局改写和保留原场景、仅对蒙版加目标色条件。按作者统计，0.75 时围巾蒙版内的蓝色像素从 0.42% 到 3.48%，1.0 时从 0 到 1.46%。花瓶红色仍近零。作者目视仍不认可换色成功。

**本库备注**　蒙版内有变化、目标色出现、整件物体看起来已换色，是三个不同问题。只读免费公开的条件与结果概要，未看付费图表、完整提示或逐图种子，未独立计数。

<a id="n07"></a>

### N07 五类图像编辑工作流的参考图入口

适用方向：参考图编辑、兼容排错｜按模型核对参考图进编码器还是潜空间条件

**作者分享**　polkitd · [ComfyUI image-edit workflows: the conditioning is model-specific](https://github.com/polkitd/comfyui-edit-workflow-notes/blob/c45678d367cec56df36fc13dc09e9c7c3b067b09/README.md)，GitHub，12 月 19 日 02:38 更新。作者复盘清理小瑕疵时细部丢失的经历。起初通用接法是把参考图 VAE 编码后送入 denoise 0.75 的采样器。回到各自编辑流程后，作者修正了对几种模型的判断。

**接线速记**　作者在 FLUX.2 用 ReferenceLatent 传递参考，FluxGuidance 4、20 步。FLUX.3 Klein 用 ReferenceMultiLatent 和 `<ref_image_0>`，配完整目标图描述。Qwen Image 2.1 把图接 TextEncodeQwenImage21 的 image_1，正文以 `<image1>` 引用，25 步、CFG 1。Qwen Image Edit 2511 另涉及缩放、多参考方法 index_timestep_zero、CFGNorm，40 步、CFG 4。HiDream E1.1 使用 InstructPixToPixConditioning、RescaleCFG 与 DualCFGGuider。

**本库备注**　Klein 同时补了完整描述和提示增强，不能单独归功于某个节点。清理效果及 HiDream 的异常为作者经验，未核各家官方图、节点版本或示例原图。

<a id="n08"></a>

### N08 MOSS-Image 的场景、对象和文字

适用方向：提示词组织、多人构图｜把 MOSS 场景描述拆成全局与逐对象条目

设计思路：场景分层、文字归属｜全局定氛围，分条交代每个人的位置和招牌原文

**作者分享**　DigitalPastel · [How to write great prompts for MOSS-Image: A beginners Guide!](https://civitai.com/articles/41650)，Civitai，12 月 18 日 11:59 发布、21:37 更新。作者用雨夜咖啡馆和两位朋友说明怎样从整幅图写到单个对象。先用 `summary.meta` 放风格，`summary.caption` 用几句英文交代场景，再在 `items` 中按 character、object、text 和 tags 分条，每条用 caption 说清位置、外观与行为。要写字就同时给出承载文字的物件、位置和确切字样。

**本库备注**　作者为 SmoothMix 单列的 `smoothmixanime, anime style` 与 `smoothmixrealism, realistic style` 建议二选一。该限定属于作者的特定模型，未推广到全部 MOSS 版本。读到结构和例句，未核例图、评论或逐图采样。

<a id="n09"></a>

### N09 114 种 emoji 的真人表情写法

适用方向：表情编辑、提示词组织｜把相似笑脸拆成 Krea 2 可描述的面部动作

设计思路：表情设计｜按眉位、睑裂、视线、嘴角与脸颊张力区分情绪强弱

**作者分享**　Tekvorian · [Emoji Face Expressions (114 emojis + prompts)](https://civitai.com/articles/41627)，Civitai，12 月 18 日 02:11。作者为 Krea 2 图像编辑准备了自然语言词典。以两个张口笑脸为例，普通开心写放松的眉毛、轻抬的面颊和可见上齿，更兴奋的版本把眉毛抬高、眼睛睁圆。这样的差异比只写“更开心”具体。

**本库备注**　建议固定身份、年龄、衣服、机位和光线，必要时另给 emoji 作表情参考。作者说明清单由 AI 生成并对照公开符号资料检查覆盖。114 是作者列出的条目数，未逐条出图或验证所有符号都能用真人面部动作表达。

<a id="n10"></a>

### N10 Anima Prompt Architect 的多人场景组织

适用方向：自动提示、多主体关系｜把 Anima 人物识别词和动作归属分开写

设计思路：空间关系、动作归属｜先锁定人数、接触点和机位，再写谁碰到什么

**作者分享**　anyangsleep · [Anima Prompt Architect](https://github.com/anyangsleep/anima-prompt-architect/blob/42b3605d3ae17477f78a8765e50856a9dc6f4665/README.md)，GitHub，12 月 18 日 23:52 更新。作者把标签留给可识别实体，把归属、遮挡、动作结果和光线作用范围写进英文镜头描述。先核人数、动作接触、画幅和不能改的词，再检查空间是否挤得下、特效有没有落错对象。局部编辑可保持其他区域原有设计。

**本库备注**　README 区分生成、编辑、整理、诊断和修复，也把 Base、Aesthetic、Turbo 和版本未知的策略分开。输出约定为英文标签段与镜头段，必要时附简短负向。未核全套规则文件、跨语言模型一致性或实际 Anima 成图。

<a id="n11"></a>

### N11 MOSS Pose 与 Krea 2 OpenPose 的 8GB 记录

适用方向：姿态控制、低显存｜区分骨架强度对照与跨模型耗时记录

设计思路：动作控制｜固定骨架、提示和种子，观察下肢随控制强度的偏移

**作者分享**　谁家猫猫Gemini · [【MOSS-image】8G显存精准控姿！MOSS骨骼控制硬刚Krea2，七种控制LoRA详解＋四大避坑指南](https://www.bilibili.com/video/BV1GrmDzPE6v/)，bilibili，12 月 17 日 08:00。作者在 RTX 4060 8GB、内存 32GB、ComfyUI 0.43.2、768×1344 下比较骨架控制。DWPose 涵盖身体、手与脸。其余线稿、深度、边缘、法线、涂鸦与分割仅作介绍。

**作者记录**　MOSS Pose 1.0 和 0.75 均为 30 步、CFG 4，前者 6 分 01 秒含首次加载，后者 2 分 08 秒有热缓存。Krea 2 OpenPose 1.0 为 8 步、CFG 1、3 分 10 秒。缓存、模型和采样条件有差异，不能推断降低强度能省多少时间。

**交叉核对**　[thedeoxen 模型卡](https://huggingface.co/thedeoxen/MOSS-Image-pose-control-lora/blob/95021788ef0c22f0baa64c0a95d7c17a3b7c1d0a/README.md)写的是 MOSS-Image-SFT、训练步 4500、黑底彩色骨架作为唯一参考，正负编辑编码均用 ai-toolkit。此为[已收录路线](../2026-11-11/README.md#n03)的作者说明，未证实视频所用精确文件或格式。P1 184 秒，未核具体偏移、提示字面或种子。

<a id="n12"></a>

### N12 H3 视频模型与 Qwen 2.1 的坐姿编辑

适用方向：参考图编辑、姿态控制｜区分重新安排坐姿和保留原图局部微调

设计思路：动作与支点｜把人物坐姿连同承重的箱子写进动作描述

**作者分享**　gcgcgv11 · [MiniMax H3 的图像编辑能力恐怖如斯](https://tieba.baidu.com/p/11309160687)，百度贴吧，12 月 19 日 02:49。楼主用“坐在箱子上”说明动作和物件的关系，称 Qwen 这次更倾向沿用参考图姿态，还漏了一条尾巴。局部微调时楼主偏好 Qwen，重设动作时偏好 H3。

**本库备注**　二楼由同一作者补充，讨论的是 MiniMax H3 视频模型，排除 H3 Image。仅作个人编辑经验。未见对照原图、完整提示、生成界面或精确模型构建，无法判断差异来自提示、设置还是模型。

<a id="n13"></a>

### N13 AI-KSK 279 的深度控制与三阶放大

适用方向：深度控制、采样精修｜对照两份 Anima 系列图的控制分支与放大顺序

设计思路：结构与细节｜首轮贴合参考深度，放大后让细节采样脱离深度约束

**作者分享**　AI-KSK · [Anima Aesthetic 1.1 第 279 期](https://huggingface.co/AI-KSK/anima-aesthetic-1-1-workflows-279/blob/9dc5c3cf67785772fc42fbc2178a4a62e6540ddc/README.md) · [视频](https://www.bilibili.com/video/BV1xJKB6vEfp/)。接续[昨天转引](../2026-12-18/README.md#作者跟进与转引待核)。bilibili 7 月 19 日 13:17，Civitai 的 [ControlNet v1.0](https://civitai.com/models/3040552?modelVersionId=3455937) 与[三阶 v1.0](https://civitai.com/models/3040555?modelVersionId=3455940) 均发布于 11 月 8 日 06:48，HF 仓库 12 月 15 日 00:09 更新。十套流程中选读两套，按旧资料补核。

**本库读配置**　[精准控制图](https://huggingface.co/AI-KSK/anima-aesthetic-1-1-workflows-279/blob/9dc5c3cf67785772fc42fbc2178a4a62e6540ddc/workflows/Anima%2BAesthetic%2B1.1%EF%BD%9CControlNet精准控制.json)里参考图中心裁至 512²，DepthAnythingPreprocessor 接 AnimaLLLiteApply。节点 29 指向 anima-base-202605-v1.0，Turbo LoRA 30 被旁路，经 NAGuidance 和 highres aesthetic boost 后分支。普通 KSampler 37 取 17 的深度约束，30 步、CFG 3。放大 1.5 倍后 39 回接 4，30 步、CFG 2.88、denoise 0.55。另一条 ClownsharK 也有独立保存端。

**版本疑点**　[三阶图](https://huggingface.co/AI-KSK/anima-aesthetic-1-1-workflows-279/blob/9dc5c3cf67785772fc42fbc2178a4a62e6540ddc/workflows/Anima%2BAesthetic%2B1.1%EF%BD%9C三阶高质量渲染.json)的普通分支为 8 → 38 → 10 → 40 → 39，两次放大各 1.25 倍，er_sde / simple，34／18／18 步，denoise 1／0.35／0.35。节点 22 保存的是另一名称的本地文件，23 旁路，无法确认实际底模为标题中的 1.1。未比对跨站文件字节或视频所用图，未复跑。

<a id="n14"></a>

### N14 Sena404 投稿第 43 期

适用方向：画风搭配、人物插画｜跟进 Anima 画师串系列的最新投稿

美术风格方向：画风资源分享｜按作者标题，本期延续 Anima 画师串系列

<a id="sena404"></a>

**原文**　Sena404 · [anima画师串第四十三期](https://www.bilibili.com/video/BV1KCmdzMEvd/)，bilibili，12 月 17 日 18:50:15。UID 341674866 最新 30 条覆盖 10 月 30 日至本期。接续[投稿第 42 期](../2026-12-15/README.md#sena404)，P1 54 秒，简介全文仅 `-`。

**本库读取状态**　zh-CN 字幕要求登录，公开媒体主地址 403、同一响应的一个备用地址 567。只登记投稿，不推算片内编号。[系列索引](../2026-11-09/notes/Sena404画师串与相关分享.md)画面仍核至投稿 35／片内 45，投稿 36–43 的字面标签、转义括号与权重待核。

## 来源覆盖与检索记录

本轮云端终端可运行，已在绑定环境实测 `pwd` 返回 `/workspace`。上期缺站从各自上次可读位置回查。以下页数和数量表示本轮检索范围，热门列表的翻页期间可能重复，未逐条阅读全文。

| 平台／吧名 | 实际入口或查询 | 检查时间与读取范围 | 结果／限制 |
|---|---|---|---|
| 百度贴吧 · stablediffusion | aiotieba 4.8.2，经仓库只读脚本查 CREATE 第 1–2 页 | 04:02–04:03，29＋30 条，窗内 23 条，页尾分别到 16 日 18:11、13 日 22:23。读 12 个近期 tid 的主楼与部分回复，04:08 另核旧帖 | N12。带空格的 stable diffusion 入口返回 27 条，实际吧名均为 stable，排除。按返回吧名核实，未取得网页重定向链 |
| 百度贴吧 · comfyui | 同一工具独立查 CREATE 第 1–2 页 | 04:02–04:03，28＋27 条，窗内 6 条，页尾到 12 日 19:20、9 日 03:44。读 3 个 tid | [Qwen 局部重绘](https://tieba.baidu.com/p/11304626549)、[三视图](https://tieba.baidu.com/p/11303097364)为求助，另有整合包介绍。本次样本未选独立新教程 |
| 贴吧全站 | 最新排序查工作流分享、LoRA 画师、提示词教程、MOSS、Anima、模型经验、构图控制、LoKr、Noob2、Qwen 重绘、H3 编辑、画风分享 | 04:02–04:03，11 组成功，按 tid 去重 184 条，目标两吧 26 个。与 CREATE 合并筛选并核对首楼时间 | Noob2 查询单项 503。由列表找到 Each◆ 的[语法帖](https://tieba.baidu.com/p/11303100668)与[内测转述](https://tieba.baidu.com/p/11308607898)，均引自内测群。缺原测试记录，未采信发布日期预测与上限。未启用备用工具 |
| bilibili | bilibili-api-python 17.4.2，pubdate。ComfyUI 教程 9 页、AI 生图提示词 4 页、ComfyUI 工作流分享 3 页、生图模型 2 页。另查 Anima、LoRA 画风、姿态深度、LoKr、多人物、采样精修、MOSS、画师串、Ideogram、配方、Illustrious、Krea2、绘画经验各 1 页 | 04:02–04:09，31 页按 BV 去重 556 条，窗内 230 条。另查 UID 最新 30 条。12 个 BV 取 info 完整简介与分 P，11 个请求 zh-CN，9 个短视频尝试 P1 媒体 | N11、N13、N14。游客会话字幕全部需登录。9 个片段各用主地址和同响应一个备用，均遇 403／567，无可抽帧视频，未执行 OCR、ASR。长视频未全量下载，未读评论 |
| Reddit · r/StableDiffusion | new 网页、new.json、workflow 周内最新搜索、RSS、个帖 | 04:02–04:09，网页只有通用外壳，列表与搜索 JSON 403，RSS 404 | 原站正文受限，外部转引见下 |
| Reddit · r/comfyui | 独立检查上述四入口及个帖 | 04:02–04:09，网页空壳，两种 JSON 403，RSS 429 | 原站正文受限，不能判断有无高质量新增 |
| Hugging Face | 文生图新建、更新与图生图更新，另查 Anima、Illustrious、NoobAI、ControlNet、LoKr、Krea2、MOSS-Image、Ideogram、Qwen-Image、image-edit | 04:02–04:10，主列表 80／90／50 条，十组各取至多 20。追加 19 个候选的版本资料和 README 请求，另查 AI-KSK 及姿态控制 | N03、N04、N11、N13。个别卡片 401／404，控制资源按作者独立仓库补读 |
| GitHub | ComfyUI 搭配 workflow、LoRA、prompt、upscale、pose、sampling、depth、VAE，按 17 日以来推送筛选 | 04:02–04:09，八组返回 25／25／25／25／11／10／6／4 条，查 14 组提交、6 份固定提交 README，另追节点版本、设计文档及 API 图 | N02、N05、N07、N10。跨站相同项目合并，外站引用另列 |
| Civitai 社区／论坛 | Newest 文章、模型、工作流、Checkpoint、LoRA、作品及 Community Posts，追加 LoKr、artist、Anima、Illustrious、NoobAI、MOSS、pose、depth、sampler、upscale | 04:02–04:10，文章 2 页 120 条、16 篇取详情。模型／LoRA／作品各 3 页 150／180／150 条，工作流和 Checkpoint 各 2 页 120／100 条。查 20 份版本资料、9 个版本网页及关联作品列表 | N01、N02、N04、N05、N08、N09、N13。帖子入口可开，讨论请求 404，未获得版本评论。高频作品与模型列表只覆盖窗口较新部分，未翻完中断时段 |
| 其他公开来源 | note 日文 ComfyUI 新着、Latent Space AI News、GitHub 公开订阅和文档 | 04:03–04:09，筛 8 个 note 页面，读 3 篇公开部分。查 6 期 AI News 与两版原帖引用 | N06。转引只用于定位，未将付费段或转述当作已读正文 |

### Reddit 转引待核

保留[12 月 7 日可读记录](../2026-12-07/README.md#来源覆盖与检索记录)。复查 13、15、16、17、18 日记录里的 14 个去重帖号，并打开下列新增入口。均未取得足以核实作者、日期及内容的原帖正文，不计入分享数或两版原站覆盖。

- [flyryan 的公开订阅](https://github.com/flyryan/ai-news-aggregator/blob/36f61ce918cbf6373d576ff387fa13d06748ec7a/web/data/feeds/reddit-100.xml)列出[下载量居前的十万份 LoRA 数据分析](https://www.reddit.com/r/StableDiffusion/comments/1ymxvdn/i_downloaded_the_api_data_for_the_100k/)。[Latent Space](https://latent.space/p/ainews-gemini-titanium-frontier-blue-red-team-cybersecurity/)引到 [Juggernaut MOSS Turbo 微调展示](https://www.reddit.com/r/StableDiffusion/comments/1yltyhf/juggernaut_moss_turbo_finetune_showcase_a_simple/)。
- [smileynet 的研究笔记](https://github.com/smileynet/video-buddy/blob/5c85d0d466c00df3b20b71e82ede9c792f106ae3/docs/agents/research/unlimited-svg-related-videos-2026-12.md)引到 [UnlimitedSVG 的 ComfyUI 试用](https://www.reddit.com/r/StableDiffusion/comments/1yd6tph/unlimitedsvg_tested_in_comfyui_pros_and_cons/)。[Emperiusm 的文档](https://github.com/Emperiusm/skill_library/blob/50d7a9e1c4b73ead1213c675da917412e067e9c0/docs/scout-reports/have-vs-need-2026-12-10.md)所引 r/comfyui [1yfx9t2](https://www.reddit.com/r/comfyui/comments/1yfx9t2/) 与 [1yh3o22](https://www.reddit.com/r/comfyui/comments/1yh3o22/) 仍待核。

## 后续关注与更正

- [18 日的转引](../2026-12-18/README.md#作者跟进与转引待核)已部分补核。[《话说Comfy和Forge哪个更好一些？》](https://tieba.baidu.com/p/9548827636)为 stablediffusion 吧 suuuhusky 在 2025 年 3 月 5 日 21:21 的旧帖。AI-KSK 资料见 N13。
- 已从原站确认 Cyberdelia 的[两种模型提示差异](https://civitai.com/articles/33736)发表于 8 月 10 日，选读开头。[tifavan 的作品](https://civitai.com/images/143213616)为 9 月 19 日，按编号核对到 meta 内嵌 comfy 和 seed 字段，未逐节点审阅。两条均保留为历史来源。
- 后续优先补读 Sena404 投稿 36–43、N11 控制画面、Civitai 评论与未翻完的高频列表、Reddit 两版。缺失部分保留原起点。N01 文件对应关系与 N13 底模待作者说明。临时拒访未判作永久失效，后续更正按日期与原链接追加。

[返回总索引](../../每日检索可速查总结.md)
