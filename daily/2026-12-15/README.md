# 2026-12-15 每日生图社区发现

- **日期与时间**　北京时间 2026 年 12 月 15 日 04:04–04:14 检索与核读，下文均为北京时间。
- **检索类型**　每日广泛发现，无指定差距或主动专题。
- **执行状态**　部分受限，收录 12 项。两贴吧、bilibili、Hugging Face、GitHub、Civitai 和 note 取得原始资料。Reddit 原帖、B 站字幕与媒体、部分版本讨论仍受限。
- **覆盖时间窗**　从[上次归档](../2026-12-13/README.md)的 12 月 13 日 04:04 起重叠补查，包含 14 日的分享。各站列表取样范围不同，未为 14 日另建日报。Reddit 继续从[12 月 7 日实际可读范围](../2026-12-07/README.md#来源覆盖与检索记录)补查。

感谢各位作者公开示范、配置与经验。请从署名链接回原文阅读完整教程、核对许可并支持作者。下列短标注、中文转述及学习备注由本库整理。除注明的短引与实际字段，不转载原作。未列明的图级设置均未知，本库未拟补参数。仅阅读，未安装节点、编译或加载模型、原样复跑、偏离复现、实际成图或验证收益，未记录用户认可。

## 今日值得阅读

- [Bravikron Labs 的两套胶片流程](https://civitai.com/models/3082007?modelVersionId=3514667)把纸框、颗粒和闪光分开处理。看 [N01](#n01) 可以直接对照两张原图最终接到保存节点的设置。
- [HimeSloppyGenXd 的港口人物设定稿](https://civitai.com/models/3082975?modelVersionId=3516083)把身份和服装拆成文字块，背领与肩片让正背视图有了具体的核对位置。
- [三文鱼豆腐的 MOSS 三段雨景词](https://tieba.baidu.com/p/11291442631)展示同一人物从回头、侧身到背影时，远处灯光如何跟着构图换位置。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 画风与工作流 | [Illustrious 胶片双流程 v1.0](#n01) | 画风搭配、后处理｜区分 IL XL v1.1 的胶片 LoRA 和成片节点 | 美术风格方向：动漫快照、复古胶片｜白边相纸色调柔淡，夜景人像以暖亮边衬深色背景 | Bravikron Labs（BravikronLabs） · [双流程](https://civitai.com/models/3082007?modelVersionId=3514667) · [Instant](https://huggingface.co/bravikron/instant-film-anime-illustrious-lora/blob/0e1a47a973eecb30cfa6eacd8cf73e645a09925e/README.md) · [Retro](https://huggingface.co/bravikron/retro-film-anime-illustrious-lora/blob/d864c06e8fffb66ea8883d195becc10f8399ccd7/README.md) | 白框、褪色和闪光衰减分别来自哪里 | 两卡、节点说明、六例及两张原图配置 |
| 设定稿 | [Harbor Roster v1.0 正背设定稿](#n02) | 角色设定、多视图｜用 Anima v1.0 分开写人物身份和服装背面 | 美术风格方向：动画设定稿、白底全身｜深色细线压住大色块，以衣领和肩片串起正背两视图 | HimeSloppyGenXd · [Harbor Roster](https://civitai.com/models/3082975?modelVersionId=3516083) | 用可从背面辨认的服装结构核对角色 | 版本说明、两张 PNG 与内嵌图 |
| 提示词 | [MOSS 雨景里如何保留手绘人物](#n03) | 混合画风、构图｜用三种雨景练习分别指定人物和环境的媒介 | 设计思路：分层、虚实、点色｜雨滴与人物保持清晰，远景虚化后用暖色灯光引导视线 | 三文鱼豆腐 · [MOSS好像很适合出这种局部画风不一样的图？](https://tieba.baidu.com/p/11291442631) | 拆开写角色、玻璃和远景的清晰程度 | 首楼及 2–11 楼，未看图 |
| 光影教程 | [Krea 2 屋顶十种光线](#n04) | 人像布光、提示词组织｜把黄金时刻改写成光源位置和投影方向 | 设计思路：逆光、投影｜从发缘、地面和天际线分别描述光源留下的痕迹 | archiprompts · [“Golden Hour” Is Two Words. The Light Needs a Sentence.](https://civitai.com/articles/40916) | 固定屋顶文字，替换末段光线描述 | Civitai 正文，未核图或付费包 |
| 姿态 LoRA | [Ideogram 4.6 Pose Studio v1](#n05) | 姿态控制、参考图｜用面部与服装清晰的单人图配合三维人偶 | 设计思路：角色与姿态分开｜固定参考图，单独改变关节、相机和表情 | MIUProject · [Pose Studio LoRA for Ideogram 4.6](https://huggingface.co/MIUProject/VNCCS_PoseStudio_Ideogram4.6/blob/0ec9b011fc5415ce4b253532483557914a24b59d/README.md) | 对照说明与 JSON，辨认真正的加载项 | 模型卡与 27 节点图 |
| 采样蒸馏 | [Ideogram 4.6 dev 两步 DMD2](#n06) | 采样选型、图像编辑｜区分两步 LoRA 的训练改写与推理输入 | — | linoyts · [Ideogram 4.6 dev 2-step DMD2 LoRA](https://huggingface.co/linoyts/Ideogram-4.6-dev-DMD2-2steps/blob/181e005037a8507838b4010641258a8ae43c94bc/README.md) | 比较图使用原始提示，训练用结构化改写 | 模型卡、示例代码和许可标记 |
| 多人控制 | [FootAnchoredPoseScale v1.2.1](#n07) | 多人关系、姿态控制｜沿连续帧选定人物并同步缩放骨架与蒙版 | 设计思路：落脚点、前后遮挡｜围绕着地脚缩放人物，留出挡在身前的手臂 | dhhs05 · [ComfyUI-FootAnchoredPoseScale](https://github.com/dhhs05/ComfyUI-FootAnchoredPoseScale/blob/1d09549fe9285f437e3648cf6bff464fd634fe49/README.md) | 先预览跨帧编号，再确定遮挡蒙版 | 文档与版本提交 |
| 词库与工作流 | [MOSS／Anima 中英检索与起手工作流](#n08) | 提示词组织、兼容排错｜区分分类浏览、画师全库检索与上游面板 | — | anne121380 · [GitHub 说明](https://github.com/anne121380/ComfyUI-MOSS-Anima-Vocab-Adapter/blob/aa869ae69d363620954381ef219c7f64b7892ced/README.md) · mcll · [Civitai v1.1](https://civitai.com/models/3083652?modelVersionId=3517100) | 查画师与角色时切到 All，核对词库版本 | 两端文档及变更说明 |
| 参考图 | [漫剧人物资产图的三步减法](#n09) | 角色一致性、参考图｜把脸部识别与服装体态分配给不同区域 | 设计思路：信息取舍｜放大正脸，删去重复人脸、细碎小图和复杂背景 | AI视频小星喵 · [一段提示词，搞定AI漫剧人物资产图！ AI人物资产图，真的不是信息越多越好！](https://www.bilibili.com/video/BV1HYCCzQEAQ/) | 按用途安排面部和全身参考 | 完整简介，画面模板未取 |
| 动态提示 | [MiniMax H3 的四组改写 EP73](#n10) | 表情设计、镜头组织｜把情绪和镜头动机写成可见动作与时间段 | 设计思路：动作、光向、节拍｜用微动作传达情绪，用视线目标决定相机转向 | 三六条666 · [AI视频为什么一眼假？情绪、情境、运镜、节奏四组提示词改前改后｜ComfyUI MiniMax H3 本机实测 EP73](https://www.bilibili.com/video/BV1JxyFzhEzK/) | 从笼统情绪写到憋笑、点头和视线 | 完整简介，未核成片 |
| 社区问答 | [先写四个要素，再让 AI 扩写](#n11) | 自动提示、提示词组织｜从简短意图起草，再校订扩写和译文 | 设计思路：信息顺序｜先确定谁、动作、场景和画风，再让工具润色 | 好吧，好吧不打了 · [求助，用什么写提示词好啊](https://tieba.baidu.com/p/11287761779) · FantasyStrike、造图 | 给扩写工具一份能核对的简短底稿 | 列表标题、首楼与两条回复 |
| 训练实践 | [20 张角色 LoRA 样本如何写标注](#n12) | LoRA 训练、数据标注｜用是否需要换装来决定衣服要不要逐图写 | — | u4工房 · [キャラLoRAのキャプション付けのコツ｜20枚に何を書いて何を書かないか](https://note.com/u4_koubou/n/n5839953edb01) | 把需要变化的服装从触发词里分离 | 日文公开段落，付费部分未读 |
| 系列跟进（不计数） | [Sena404 投稿第 42 期](#sena404) | 画师组合｜跟进 Anima 系列新投稿，保留待核的片内信息 | 美术风格方向：画风资源分享｜按投稿标题归入 Anima 画师串系列 | Sena404 · [anima画师串第四十二期](https://www.bilibili.com/video/BV1aRCRzKE1d/) | 仅登记投稿 | 简介无配方，画面待核 |

## 当日分享

<a id="n01"></a>

### N01 Illustrious 胶片双流程 v1.0

适用方向：画风搭配、后处理｜区分 IL XL v1.1 的胶片 LoRA 和成片节点

美术风格方向：动漫快照、复古胶片｜白边相纸色调柔淡，夜景人像以暖亮边衬深色背景

**原作者与原文**　Bravikron Labs（BravikronLabs） · [双流程](https://civitai.com/models/3082007?modelVersionId=3514667) · [Instant](https://huggingface.co/bravikron/instant-film-anime-illustrious-lora/blob/0e1a47a973eecb30cfa6eacd8cf73e645a09925e/README.md) · [Retro](https://huggingface.co/bravikron/retro-film-anime-illustrious-lora/blob/d864c06e8fffb66ea8883d195becc10f8399ccd7/README.md)。Civitai《Bravikron Film Pack for Illustrious ｜ Retro + Instant Film workflows (ComfyUI)》v1.0 于 12 月 13 日 06:01 发布。Hugging Face 两份 Anime 模型卡同日 06:03 更新，配套 [Bravikron Nodes 1.1.0](https://github.com/Bravikron/ComfyUI-Bravikron-Nodes/blob/58f2ddb2c59d71a2dcb0bd23849e2f00442b52a2/README.md)。

**作者分享**　两款 LoRA 各用 30 张经过胶片处理的 Illustrious XL v1.1 生成图训练。作者把色彩和反差交给 LoRA，再在解码后加 Film Finish。想做白边相片，先留足方形构图。想做近距离闪光，要给节点深度图来控制远近明暗。

| 作者建议 | Instant Film Anime | Retro Film Anime |
|---|---|---|
| 文件与触发词 | `instantfilm_anime_v2.safetensors` · `instantfilm_anime` | `retrofilm_anime_v3.safetensors` · `retrofilm_anime` |
| Film Finish | 0.7，开启白框，1024 方图避免裁切，纸纹和大部分褪色由节点添加 | 0.5，按场景选 day、night、flash。flash 需深度，强度太高会冲淡脸和浅衣细节 |

共同建议为 LoRA 1.0、1024 级、28 步、CFG 6、`euler_ancestral / normal`。作者称长负面词会削弱颗粒，给出的短版为 `worst quality, low quality, nsfw, watermark, signature, text`。工作流要求 Bravikron Nodes 1.1.0 以上（含），模型卡列 CreativeML Open RAIL++-M。

**原图实值**　[Civitai 毛衣室内照](https://civitai.com/images/152012318) seed 641，[灯笼夜市](https://civitai.com/images/152012320) seed 653。两张 PNG 内嵌图都从 IL XL v1.1 加载 Retro v3，模型和 CLIP 权重均为 1.0，1024×1024，28 步，CFG 6，`euler_ancestral / normal`。解码图经 Depth Anything 3 Mono Large 生成深度，接 Retro Film 的 flash，强度 0.5、开颗粒、关边框。没有把 Instant 的建议值填进样图。

**本库看图**　浏览两卡各三例，并核看上述两张重复示范的原图。Instant 的雪景、秋林和樱花树下都留了更宽的下白边，灰黑轮廓和低饱和块面隔着细颗粒。雪景短发人物脸小而下颌收窄，围巾遮住颈部，目光平静。秋林男子肩宽、眉粗平，视线偏向一侧。银发人物闭眼笑，眼尾和颊侧短线随笑容弯起。Retro 三例都用亮发缘从暗景中分出头部，毛衣与夜市两例的女性肩线内收、眼大、嘴小，头略偏向一侧，双臂向后。高领男子为正面近景，长脸、方下颌、半垂眼与短须区别鲜明。这些是各角色的差异，半身取景不足以归纳全身比例。

<a id="n02"></a>

### N02 Harbor Roster v1.0 正背设定稿

适用方向：角色设定、多视图｜用 Anima v1.0 分开写人物身份和服装背面

美术风格方向：动画设定稿、白底全身｜深色细线压住大色块，以衣领和肩片串起正背两视图

**原作者与原文**　HimeSloppyGenXd · [Harbor Roster](https://civitai.com/models/3082975?modelVersionId=3516083)，Civitai《Harbor Roster ｜ Anima front & back concept sheets (8 GB tested)》v1.0，12 月 14 日 03:36。

**作者分享**　三套 ComfyUI 原生节点流程。作者在同一台 RTX 3070 Ti 8 GB 上无缓存重跑三颗选定种子，报告结果逐字节一致。这个结果限于作者环境，人物转身后的几何精度仍要另看。

**原图实值**　[Sena](https://civitai.com/images/152105058) seed 93850497，[Bram](https://civitai.com/images/152105057) seed 64026712。两张 PNG 的正向按「版式与绘法 → 身份 → 服装」用空格拼接，再整体编码。版式包含 `front view, (from behind:1.23), white background`，负向排除裁脚、重叠身体、标签及场景等。两图均为 `anima-base-v1.0.safetensors`、CPU 上的 `qwen_3_06b_base.safetensors`、`qwen_image_vae.safetensors`，1152×896，`er_sde / simple`，30 步、CFG 4、denoise 1。未取工作流压缩包。

**本库看图与学习备注**　两例约七至八头身，全身平视、双臂自然垂下，衣褶集中在肘膝和裤脚。Sena 的窄肩、短外套与高腰阔腿裤拉长下身，圆眼镜下是收尖的小脸，背面深蓝水手领与红马尾清楚。Bram 肩背更宽、四肢厚实，短卷发、浓眉和深色短须围出方脸，橙色肩片随视角换边。两人神情都较克制。值得借鉴的是在服装段明确写出背领滚边或单侧色块，让正背两图有可核对的细节。

<a id="n03"></a>

### N03 MOSS 雨景里如何保留手绘人物

适用方向：混合画风、构图｜用三种雨景练习分别指定人物和环境的媒介

设计思路：分层、虚实、点色｜雨滴与人物保持清晰，远景虚化后用暖色灯光引导视线

**原作者与原文**　三文鱼豆腐 · [MOSS好像很适合出这种局部画风不一样的图？](https://tieba.baidu.com/p/11291442631)，百度贴吧 stablediffusion 吧，12 月 14 日 12:36。

**作者分享**　楼主在 4–6 楼贴出三段提示词。开头用 `A finely sketched 2D anime character` 定人物，再把强烈失焦的写实照片指定为背景。玻璃水滴清晰，银发和炭灰连帽外套保留线稿感。铁路口让人物回头、微张嘴睁大眼，红灯落在极左。海边改为左三分之一侧身倚栏，右方灯塔透出琥珀光。十字路口改为居中背影和透明伞，红灯升到左上。

**本库学习备注**　后两段还在英文中插入「她占了整幅画面的三分之一大小」，把占幅与站位分开写。以上按原文概括设计，未核示范图。**社区反馈**　8 楼乐数通起飞说自己复刻未挂 LoRA。楼主所用 MOSS 精确版本、LoRA、采样和种子未知。

<a id="n04"></a>

### N04 Krea 2 屋顶十种光线

适用方向：人像布光、提示词组织｜把黄金时刻改写成光源位置和投影方向

设计思路：逆光、投影｜从发缘、地面和天际线分别描述光源留下的痕迹

**原作者与原文**　archiprompts · [“Golden Hour” Is Two Words. The Light Needs a Sentence.](https://civitai.com/articles/40916)，Civitai，12 月 13 日 23:00 发布，14 日 21:23 更新。

**作者分享**　用 Nana for Krea 2 做屋顶人像，栏杆、盆栽橄榄树、白亚麻衬衣、米色阔腿裤、50 mm 和四分之三身构图保持同一份文字，只替换末段光线。把 `golden hour` 展开为太阳低悬在人物左肩后、发肩镶暖边、地面有长影、近地平线发光。十个时段还包括日出正面光、正午顶光和暮色台灯。

**本库学习备注**　作者说天空和地面变化尤其明显，面部仍偏柔和，树的位置也会变。核对布光时可先找投影与轮廓，再看人物。相同的场景文字不能保证同一场景。已读正文及批处理说明，文中推广的付费工作流和角色 LoRA 未取，具体图种子、权重和采样未知。

<a id="n05"></a>

### N05 Ideogram 4.6 Pose Studio v1

适用方向：姿态控制、参考图｜用面部与服装清晰的单人图配合三维人偶

设计思路：角色与姿态分开｜固定参考图，单独改变关节、相机和表情

**原作者与原文**　MIUProject · [Pose Studio LoRA for Ideogram 4.6](https://huggingface.co/MIUProject/VNCCS_PoseStudio_Ideogram4.6/blob/0ec9b011fc5415ce4b253532483557914a24b59d/README.md)，Hugging Face，12 月 14 日 23:34 建库、23:56 更新。与 [12 月 8 日 VNCCS Utils 0.7.11](../2026-12-08/README.md#n05) 的相机功能相关，本次增加专用 LoRA 和[配套 JSON](https://huggingface.co/MIUProject/VNCCS_PoseStudio_Ideogram4.6/blob/0ec9b011fc5415ce4b253532483557914a24b59d/VNCCS_Utils%20PoseStudio%20Ideogram4.6.json)。

**作者分享**　选一张脸和服装都清楚的角色图，用 VNCCS Pose Studio 拖动人偶关节，环绕相机确定景别。示例先抬一只手、微转头，再在 Prompt 里写 `a playful wink and a crooked smile`。底模需接受 Ideogram 4.6 dev Comfy 的访问条款。

**本库核对工作流**　图中为 `ideogram_4.6_int8_convrot.safetensors`、`qwen3vl_8b_int8_convrot.safetensors`、`flux2-vae.safetensors`，Euler 配 Ideogram4Scheduler 12 步，Magic Prompt 加载器模型／CLIP 权重 0／1。说明提到旧尾缀 `_000001300` 与可旁路的 RGBA 加载器，但本次 JSON 的 93 号节点已指向 `IG4\VNCCS_IG4_PoseStudioV1.safetensors`，模型权重 1，未见独立 RGBA 加载器。未核成图，未把 RGBA 列为必需。

<a id="n06"></a>

### N06 Ideogram 4.6 dev 两步 DMD2

适用方向：采样选型、图像编辑｜区分两步 LoRA 的训练改写与推理输入

**原作者与原文**　linoyts · [Ideogram 4.6 dev 2-step DMD2 LoRA](https://huggingface.co/linoyts/Ideogram-4.6-dev-DMD2-2steps/blob/181e005037a8507838b4010641258a8ae43c94bc/README.md)，Hugging Face，12 月 14 日 20:59 建库、21:06 更新。沿用 Ideogram 4.6 非商用许可。

**作者分享**　用同底模的 12 步结果作教师，LoRA 只调注意力层，rank 32，训练 2,000 步。2,000 条训练提示先由官方 Magic Prompt 改写成结构化 JSON。作者对比图按列固定种子，用未经改写的 Parti 提示，分别展示教师和两步版本。

**公开用法与本库备注**　示例要求 diffusers 的 main 分支，`Ideogram46Pipeline`、CUDA、BF16，沿用管线调度，`num_inference_steps=2`，无引导。猫头鹰一家示例为 1024 方图、seed 0。编辑时增加 `reference_images=[[image]]`。未看比较图，未测画质和速度。没有证据表明能把上一条的 12 步流程直接改为两步。

<a id="n07"></a>

### N07 FootAnchoredPoseScale v1.2.1

适用方向：多人关系、姿态控制｜沿连续帧选定人物并同步缩放骨架与蒙版

设计思路：落脚点、前后遮挡｜围绕着地脚缩放人物，留出挡在身前的手臂

**原作者与原文**　dhhs05 · [ComfyUI-FootAnchoredPoseScale](https://github.com/dhhs05/ComfyUI-FootAnchoredPoseScale/blob/1d09549fe9285f437e3648cf6bff464fd634fe49/README.md)，GitHub，[v1.2.1 提交](https://github.com/dhhs05/ComfyUI-FootAnchoredPoseScale/commit/1d09549fe9285f437e3648cf6bff464fd634fe49)，12 月 14 日 14:56。

**作者分享**　六个节点从 DWPreprocessor 的 `POSE_KEYPOINT` 开始，结合关节、包围框与尺寸给人物分配跨帧 ID。先看彩色骨架和编号，再用 `person_indices` 或整段蒙版投票选人。以较低的踝点经时间平滑后作为落脚点，蒙版可选底边、中心或姿态锚点，膨胀后再减去遮挡物。

**本库学习备注**　当手臂横过另一人的胸前时，值得看 14 区分割中的 `occluding_limb_guard`。此版提交更新遮挡保护、表面筛选和 SeC-4B 自动负点预览相关界面。以上功能按作者文档整理，未读实际视频或测遮挡后跟踪稳定性。

<a id="n08"></a>

### N08 MOSS／Anima 中英检索与起手工作流

适用方向：提示词组织、兼容排错｜区分分类浏览、画师全库检索与上游面板

**原作者与原文**　anne121380 · [GitHub 说明](https://github.com/anne121380/ComfyUI-MOSS-Anima-Vocab-Adapter/blob/aa869ae69d363620954381ef219c7f64b7892ced/README.md) · mcll · [Civitai v1.1](https://civitai.com/models/3083652?modelVersionId=3517100)。12 月 14 日 20:38 更新《ComfyUI MOSS Vocab Adapter》，22:15 发布《MOSS-Anima-Vocab-Adapter v1.1.0 — 335K Danbooru CN/EN Tag Picker & Starter Workflow》，Civitai 版本栏写 v1.1。两端分别署名。

**作者分享**　GitHub 版接管 [Zove-try 的提示面板](https://github.com/Zove-try/ComfyUI-Danbooru-Anima-Prompt)后端，界面由上游提供，另取 `vocab_data.zip`。分类默认看通用词，帖子数门槛 500。角色、画师与系列名走全库检索，中文命中后可插入英文词块。[该次提交](https://github.com/anne121380/ComfyUI-MOSS-Anima-Vocab-Adapter/commit/aa869ae69d363620954381ef219c7f64b7892ced)统一分类名、大类空查询和随机抽词的筛选范围。Civitai 版另列 161 个起手词及关闭 LLM 改写的单图流程。

**本库核对**　GitHub 说明列全库 335,756、可浏览 53,591、默认树展示 13,708。Civitai 版本说明列 All 335,767、通用词 53,604。没有解包核对数据，不能把两份计数或分发包视为相同。

<a id="n09"></a>

### N09 漫剧人物资产图的三步减法

适用方向：角色一致性、参考图｜把脸部识别与服装体态分配给不同区域

设计思路：信息取舍｜放大正脸，删去重复人脸、细碎小图和复杂背景

**原作者与原文**　AI视频小星喵 · [一段提示词，搞定AI漫剧人物资产图！ AI人物资产图，真的不是信息越多越好！](https://www.bilibili.com/video/BV1HYCCzQEAQ/)，bilibili，12 月 14 日 09:00，P1 52 秒。

**作者分享**　把正脸放大到足以辨认脸型、五官和肤质，身体参考另留区域，减少同一张参考中重复出现的人脸，再去掉无用标注、局部小图和复杂背景。

**本库学习备注**　这适合整理要交给模型读取的人物资产。和 N02 的多视图设定稿连着读，可以比较「提供脸部身份」与「展示衣服背面」对版面的不同需求。已读完整简介。字幕需登录，媒体主备 567／403，片中通用提示词、模型和实际输入图未知。

<a id="n10"></a>

### N10 MiniMax H3 的四组改写 EP73

适用方向：表情设计、镜头组织｜把情绪和镜头动机写成可见动作与时间段

设计思路：动作、光向、节拍｜用微动作传达情绪，用视线目标决定相机转向

**原作者与原文**　三六条666 · [AI视频为什么一眼假？情绪、情境、运镜、节奏四组提示词改前改后｜ComfyUI MiniMax H3 本机实测 EP73](https://www.bilibili.com/video/BV1JxyFzhEzK/)，bilibili，12 月 13 日 12:00，P1 149 秒。

**作者分享**　作者自述沿用同一模型与参考人物，用两颗种子比较四组写法。把「非常开心」拆成呼气、眼睛一亮、抿嘴憋笑、略点头。电梯厅写头顶暖灯和玻璃门外的冷蓝光，再加按键看手机。第一人称镜头里，增加步频描述变化不大，改写成抬头向左上找爷爷的脸，才有明确的转向。七镜头先慢推四秒不切，逐渐加快，最后两秒拉远。

**本库学习备注**　前三组可借来写分镜的表情、光位和视线。电梯段同时改了动作和布光，只能把作者描述的差异归于整组。完整简介已读，字幕需登录，媒体主备 403／567。种子数值、完整流程和成片未知。

<a id="n11"></a>

### N11 先写四个要素，再让 AI 扩写

适用方向：自动提示、提示词组织｜从简短意图起草，再校订扩写和译文

设计思路：信息顺序｜先确定谁、动作、场景和画风，再让工具润色

**原帖**　好吧，好吧不打了 · [求助，用什么写提示词好啊](https://tieba.baidu.com/p/11287761779) · FantasyStrike、造图，百度贴吧 comfyui 吧，12 月 13 日 11:35。主帖首楼未取到文字，问题见列表标题。

**社区反馈**　13 日 12:23，2 楼 FantasyStrike 建议自行起草，再交给 AI 扩写，人工补充后校正，最后需要时转英文。14 日 12:41，3 楼造图先问所用模型，再建议说清画谁、动作、场景、画风，并把目标图和当前词放在一起讨论。

**本库学习备注**　保留最短的四项原意，回看扩写有没有擅自改变场景或动作。两条是不同回帖人的经验，楼主使用的模型、具体提示和结果未知。

<a id="n12"></a>

### N12 20 张角色 LoRA 样本如何写标注

适用方向：LoRA 训练、数据标注｜用是否需要换装来决定衣服要不要逐图写

**原作者与原文**　u4工房 · [キャラLoRAのキャプション付けのコツ｜20枚に何を書いて何を書かないか](https://note.com/u4_koubou/n/n5839953edb01)，note，12 月 15 日 03:43（日本时间 04:43）。

**作者分享**　作者以自己的 20 张训练图为例，每张写一段短说明。希望能换装，就在各图里标出衣服。作者担心省去服装描述会让触发词把训练时的衣服一起带出来，主张要变化的写出来、要固定的留给角色。

**本库学习备注**　这是一个便于整理训练集的判断问题。公开段落没有逐图标注、基础模型、训练参数或对照结果，付费后文未读，不据此推断所有训练器都适用。

## 来源覆盖与检索记录

终端就绪后实测 `pwd` 返回 `/workspace`。读取 main 的 `601424a0` 版本资料、近期目录和系列记录，复用已有工具环境。以下按实取列表、正文和媒体分开记录。页末时间用来说明翻页范围，不能证明列表没有漏项。

| 平台／吧名 | 实际入口或查询 | 检查时间与读取范围 | 结果／限制 |
|---|---|---|---|
| 百度贴吧 · stablediffusion | aiotieba 4.8.2，CREATE 第 1、2 页 | 04:05 起，30＋30 条，页末分别为 12 月 11 日 22:29、8 日 18:07 | 有效吧为 stablediffusion。带空格的 stable diffusion 返回 stable 吧 26 条，全部排除。N03 已读楼主原词 |
| 百度贴吧 · comfyui | 同一主工具，独立查 CREATE 第 1、2 页 | 04:05 起，26＋30 条，页末分别为 11 日 06:11、6 日 13:00 | 返回吧名 comfyui。N11 依据列表标题、首楼时间及两位回帖者 |
| 贴吧全站补查 | 工作流 分享、LoRA 画师、提示词 教程、Krea2、Anima、模型 经验、构图 控制 | 04:05 起，最新结果依次 18、29、28、26、4、12、28 条 | 合并两吧列表按 tid 去重，回读 11 帖核吧名和首楼。未调用备用工具 |
| bilibili | SDK 17.4.2 按 pubdate 查 ComfyUI 教程 1–9 页、AI生图 提示词 1–5 页。另查生图模型、Anima、LoRA 画风、姿态深度、工作流分享、LoKr 训练、多人构图、采样精修、MOSS Image、画师串各首屏 | 04:05 起，两项主查询分别第 6、2 页越过起点。去重 438 BV，其中 155 条在窗内。连作者跟进共查 10 条 info 完整简介和分 P | N09、N10。8 条字幕均需登录，未取人工或 AI 轨。7 条媒体主地址及同一响应一个备用均遇 403／567，另 1 条 ValueError。无抽帧、OCR、ASR 或片中配置 |
| Hugging Face | 文生图新建／修改、图生图修改。Anima、Illustrious、NoobAI、ControlNet、LoKr、Krea2、MOSS-Image、Ideogram 按更新查 | 04:05 起，80／90／50 条及各词 20 条，取 12 份模型卡（其中一份只有许可头）与两份 JSON，择读正文 | N01、N05、N06。检索列表有交叉，未下载权重 |
| GitHub | ComfyUI 搭配 workflow、LoRA、prompt、upscale、pose、sampling、depth、VAE，pushed ≥ 12 月 12 日 | 04:05 起，依次取 25、25、25、25、12、9、5、6 条，核版本文档与提交，补查 Reddit 转引 | N01、N07、N08，按实质变化和版本去重 |
| Civitai | 新文章、综合模型、LoRA、工作流、Checkpoint、帖子页、作品与版本讨论 | 04:05 起，文章 40 条中取 11 篇详情，四类资源列表 50／40／40／30 条，查 12 个版本、30 条作品及 4 组版本作品 | N01、N02、N04、N08。核读 4 张 PNG 的图和配置。帖子页未解析到独立帖链，4 组评论接口返回 404，未取得原讨论，不能推断没有评论 |
| Reddit · r/StableDiffusion | new、workflow 站内搜索、RSS、新旧网页及原帖 | 04:04–04:10，列表与搜索 JSON 403，RSS 返回 Not Found，新旧页面均为通用框架 | 个帖亦无可读正文，转引见下，不推进时间窗 |
| Reddit · r/comfyui | 独立查同类入口和前次两条具体引用 | 04:04–04:10，JSON 403、RSS 返回 Not Found，新旧页面与个帖无正文 | 原站受限，未把摘要或转引算作覆盖 |
| 补充来源 | [note 新着](https://note.com/search?q=ComfyUI&sort=new)、[Latent Space](https://latent.space/news/) 与 GitHub 引用 | 04:04–04:10，日文文章 5 页的公开部分、英文索引与 5 篇摘要 | N12 仅公开段落。其余日文页本轮未选，英文索引仅作定位 |

<a id="sena404"></a>

### Sena404 投稿跟进

适用方向：画师组合｜跟进 Anima 系列新投稿，保留待核的片内信息

美术风格方向：画风资源分享｜按投稿标题归入 Anima 画师串系列

[Sena404 · anima画师串第四十二期](https://www.bilibili.com/video/BV1aRCRzKE1d/) 发布于 12 月 14 日 18:20:08，P1 54 秒。UID 341674866 最新页 30 条覆盖 10 月 28 日至 12 月 14 日，对照[系列记录](../2026-11-09/notes/Sena404画师串与相关分享.md)新增这条投稿。完整简介只有一个连字符，zh-CN 轨要求登录，媒体主地址 403、备用 567。片内号、转义标签、顺序、权重、例图和配置均未核。第 36–41 期本次未重复请求，已核仍至投稿 35／片内 45。此处只登记进度，未计入 12 项。

### Reddit 转引待核

复查[上期五条原帖与各自出处](../2026-12-13/README.md#reddit-转引待核)仍未读到正文。另打开以下原帖，也只取得页面框架。标题据转引简记，作者、时间、正文和讨论均待核。

- [flyryan 的 GitHub 订阅记录](https://github.com/flyryan/ai-news-aggregator/blob/227f318d2b4c896ef635f32b13b1d687aca7e399/web/data/feeds/reddit-100.xml)指向 [LiteCA](https://reddit.com/r/StableDiffusion/comments/1yjrltm/liteca_made_diffusion_faster_while_reducing/)、[Casual Exo2Ego](https://reddit.com/r/StableDiffusion/comments/1yikyur/we_built_casual_exo2ego_to_generate_firstperson/)、[MPEG-Diffusion](https://reddit.com/r/StableDiffusion/comments/1yib3nr/mpegdiffusion_mixedresolution_video_generation/)。
- [Latent Space 关于 Nano Banana 3 的汇编](https://latent.space/p/ainews-nano-banana-3-editability-is-all-you-need/)引用 [SANA-Video 2.5](https://www.reddit.com/r/StableDiffusion/comments/1yftf1h/nvidia_releases_weights_of_sanavideo25_model_16b/)，[另一篇汇编](https://latent.space/p/ainews-top-100-papers-of-2026-and-neurips-2026-field-report/)引用 [nFlashKV](https://www.reddit.com/r/StableDiffusion/comments/1yf3g0e/minimax_just_open_source_nflashkv_using_ssd_as/)。

## 后续关注与更正

1. 补查两版 Reddit 原帖和 Civitai 版本讨论。此次受限的站点或栏目保留此前可读起点。
2. B 站媒体可读时，优先补 Sena404 投稿 36–42 和 AI小辣姬于 12 月 14 日 11:46 发布的[【画风分享】lora组合秘方第二期](https://www.bilibili.com/video/BV18UCDz9Ek7/)。后者简介未给配方，P1 媒体步骤报 ValueError。
3. 跟进 N05 的文件名说明和 N08 的词库数字。若作者更正或替换链接，保留原版本、日期与来源，并从新记录回链。

[返回总索引](../../每日检索可速查总结.md)
