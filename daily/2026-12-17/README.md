# 2026-12-17 每日生图社区发现

- **日期与时间窗**　北京时间 12 月 17 日 03:58–04:09 检索与核对。从[上期](../2026-12-16/README.md)12 月 16 日 04:00 起重叠查新。下文时间均为北京时间。未读通的来源单独保留原起点。
- **类型与状态**　每日广泛发现，部分受限，归档 13 项。含 12 月 16 日的分享、17 日凌晨更新和 1 项前期资源的实质更新。Reddit 两版未取得正文，bilibili 仅取得投稿资料与简介，Civitai 部分讨论、附件需补读。
- **整理范围**　感谢作者公开经验和配置。以下为本库中文概述、短标注及局部译述，保留署名与原文入口。请回原帖阅读完整教程、核对更新与许可并支持作者。图像观察限所列样例。未安装节点、下载权重、编译加载、复跑或成图，未验证收益或取得用户评价。

## 今日值得阅读

- 画一组人时，可以先看 [Form First](https://civitai.com/articles/41514) 的剪影法，再读 [Anima 换装](https://civitai.com/models/3083563?modelVersionId=3520175)。前者靠裤脚和袖量区分角色，后者说明为什么换发型要在第一遍就留出轮廓。
- [雪城的两张原图](#n03)用了相同的场景词。把目光从画面下沿移向塔尖，可以看到直路、弯道和天空轨迹各自怎样引导视线。
- [Bonsai 转换笔记](https://civitai.com/articles/41516)公开了作者早期把调度写错的经过。对照新版 JSON，最值得看的地方是宽高同时接到了哪里。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 角色设计 | [FORM RIOT 的剪影与衣装](#n01) | 角色设计、系列插画｜用肩线、裤脚和重心区分同组角色 | 设计思路：剪影、比例｜先让黑色外轮廓可辨，再补表情和材质 | yukaisense0911629 · [Form First: A Character Design Workflow Built on Silhouette and Wardrobe Shape](https://civitai.com/articles/41514) | 同一服装体系内逐次改变一项比例 | 文章正文 |
| 画风 LoRA | [Frikity Anima Custom Style v1](#n02) | 人物插画、画风搭配｜观察 Anima 中撞色阴影和表情怎样呼应 | 美术风格方向：糖果色、网点、夸张笑容｜本库看两例，蓝粉切面衬出窄眼与尖齿笑 | MrLoreTaker · [Frikity Anima Custom Style](https://civitai.com/models/3085719?modelVersionId=3520321) | 亮色和硬边色块如何组织脸部焦点 | 版本、两张原图与嵌入配置 |
| 场景 LoRA | [Fantasy Capital Christmas Night v1](#n03) | 背景插画、光影构图｜用 Illustrious 雪城对照两种灯火引导线 | 美术风格方向：雪夜奇幻、冷暖对照｜本库看两例，琥珀色灯带穿过蓝灰色山城 | aytaafhhh · [Fantasy Capital Christmas Night – All in One – ill](https://civitai.com/models/3085707?modelVersionId=3520304) | 同词相邻种子，比较斜线和回旋线 | 版本、两张原图与 parameters |
| 角色 LoRA | [Rupa 的 Krea 2 Turbo 跨画风示范](#n04) | 角色插画、LoRA 搭配｜对照同一角色在酒吧和雨廊中的用光 | 美术风格方向：动漫线稿、电影光影｜本库看两例，暖光分别照亮面部和勾出暗部轮廓 | 苯烷office · [【Krea2】卢帕的百变画风](https://www.bilibili.com/video/BV1KxmmzmErH/) · hch666 · [Rupa v1.0](https://civitai.com/models/3085131?modelVersionId=3519444) | 分清作者推荐值和两份实际 LoRA 栈 | 完整简介、版本与两张作品，文件名待核 |
| 工作流 | [Anima Advanced V11 换装与头发蒙版 v2.0](#n05) | 人物换装、局部重绘｜在 Anima 中分开控制服装与头发轮廓 | 设计思路：分区重绘、轮廓预留｜先预留目标发型，再把面部与头发一起换掉 | crystaler · [AnimaAdvancedV10_FaceCharSwap-SAM3_Public · v2.0](https://civitai.com/models/3083563?modelVersionId=3520175) | 短发改长发与衣领串入要向相反方向调蒙版 | 版本说明、流程缩略图，JSON 需登录 |
| 自动提示 | [Anima Translator v1.3.1 的双人提示](#n06) | 提示词组织、多主体关系｜核对中文双人描述的正负标签是否冲突 | 设计思路：人数、互动｜先清掉单人限定，再写同框关系与动作 | jianghubujian · [ComfyUI-Anima-Translator](https://github.com/jianghubujian/ComfyUI-Anima-Translator/blob/714d7baa13ed115e639711edeb1e280b8e6d8040/README.md#双人画面) | 双人规则与单人示例分读 | 提交、README、示例 JSON |
| 构图教程 | [同一跑姿的仰拍与俯拍 · 全能生图工作台 V7.8](#n07) | 构图、姿态控制｜按章节比较 MOSS 与 Anima 的跑姿控制图 | 设计思路：固定动作、移动机位｜用同一跑姿比较关键点和深度提供的信息 | lyf的3号小笨蛋 · [【moss/anima】想要什么动作自己摆！连手指和脚尖都能调](https://www.bilibili.com/video/BV1WgmUz2EY6/) | 先看手脚，再找同动作不同机位 | 完整简介和章节，媒体受限 |
| 姿态节点 | [ComfyUI-PoseDepth v0.2.0](#n08) | 姿态控制、深度图｜从单人照片编辑人偶并输出同机位控制图 | 设计思路：形体、空间｜骨架读关节走向，深度图区分身体前后层次 | salttaro-salttaro · [ComfyUI-PoseDepth](https://github.com/salttaro-salttaro/ComfyUI-PoseDepth/blob/dd65cd49076cdd007c991213b5d81719c854e83c/README.md) | 默认站姿与照片估姿的依赖不同 | README、提交和演示 JSON |
| 提示词经验 | [WAI Illustrious SDXL v17.0 的肤色与高光](#n09) | 人物上色、LoRA 搭配｜把皮肤偏白、蜡感和发色偏移分开检查 | 设计思路：固有色、反光｜分别处理肤色词、镜面高光和环境光染色 | waifuheat · [Illustrious/WAI skin & multi-character recipes: 3 bugs we fixed](https://civitai.com/articles/41507) | 从肤色词和材质词两个方向看叠加效果 | 文章三段经验，未核对照图 |
| 特化模型 | [MOSS-Image-360 epoch 5 · step 22519](#n10) | 全景环境、场景构图｜把等距柱状全景的左右接缝移到中央检查 | 设计思路：环形构图、接缝｜把画面左右相邻处当作同一段景物来读 | jimmycarter · [moss-image-360](https://huggingface.co/jimmycarter/moss-image-360/blob/6d666a5b379e02c3522c0656b0206d5550ee7346/README.md) | 同词同种下，分辨两档分辨率的接缝误差 | 模型卡、提交和表格 |
| 采样与兼容 | [Bonsai Image 4B 的四步调度更正](#n11) | 采样排错、模型选型｜辨认 FLUX.2 klein 4B 转换版的尺寸接线 | — | Addictedd · [Bonsai Image 4B runs in stock ComfyUI now](https://civitai.com/articles/41516) · aksugator · [模型卡](https://huggingface.co/aksugator/bonsai-image-ternary-4B-comfyui/blob/ec92ddd102154c110a00890545c55037034db861/README.md) | 修正固定 shift，辨别重打包后的占用 | 全文、模型卡及 int8 示例 |
| 编码器实践 | [MOSS 的文本编码器选择与 0.8B 适配器](#n12) | 资源选型、兼容排错｜分辨 MOSS 编码器版本、显存与布局取舍 | — | 过去影无痕 · [moss生图效果原来还要看text encode模型](https://tieba.baidu.com/p/11300792009) · zxcAsD01 · [MossImage Qwen0.8b Adapter](https://huggingface.co/zxcAsD01/MossImage-Qwen0.8b-Adapter/blob/1897984b4d284f59ff9b92ac58923202c96e5890/README.md) | 编码耗时缩短不等于整次采样同比提速 | 主楼与两条回复、独立模型卡和配置 |
| 解码更新 | [Qwen2D PiD 双版本与 real2x V2](#n13) | 解码、采样精修｜按单帧潜空间和输出倍率区分新版解码头 | — | NekoPatsu · [Qwen2D PiD — Universal 2D Single-Frame Pixel Decoder Suite](https://huggingface.co/NekoPatsu/Anima-NoVAE-PixelDecoder/blob/b793d5a6f33caefec657714e4411e3e590c18966/README.md) | 新版直接读采样结果，旧版需要末步特征 | 模型卡、版本历史和旧记录 |

## 当日分享

<a id="n01"></a>

### N01 FORM RIOT 的剪影与衣装

适用方向：角色设计、系列插画｜用肩线、裤脚和重心区分同组角色

设计思路：剪影、比例｜先让黑色外轮廓可辨，再补表情和材质

**作者分享**　把一排角色想成涂黑的剪影。肩线落在哪里，裤腿在脚边张开多少，下摆是截短、叠穿还是拖地？作者先定下这三处，再让同一组人共享一种衣装语言。Y2K 把体积放在腿部，朋克用格纹叠层和不对称下摆打断轮廓，机能装靠模块化外壳塑形。

**本库摘记**　最容易借用的是排队列的方法。保留服饰体系，依次只改腰线、袖量、靴子厚重感或站姿，最后再画肖像、表情、转面与材质特写。这样可以在看清脸以前就判断角色是否好分辨。

**原文与范围**　yukaisense0911629 · [Form First: A Character Design Workflow Built on Silhouette and Wardrobe Shape](https://civitai.com/articles/41514)，Civitai，12 月 16 日 16:08 发布、16:35 更新。读到四步正文，未查看套装及付费内容。方法不限于某套工作流，文中未交代具体模型及参数。

<a id="n02"></a>

### N02 Frikity Anima Custom Style v1

适用方向：人物插画、画风搭配｜观察 Anima 中撞色阴影和表情怎样呼应

美术风格方向：糖果色、网点、夸张笑容｜本库看两例，蓝粉切面衬出窄眼与尖齿笑

**作者分享**　按作者描述，这款 Anima 风格 LoRA 强调鲜亮粉彩、柔光和有表现力的面部，触发词为 `Frikity`。MrLoreTaker · [Frikity Anima Custom Style](https://civitai.com/models/3085719?modelVersionId=3520321)，Civitai，12 月 17 日 03:49 发布。

**本库看图**　[跪坐例](https://civitai.com/images/152417605)中，头部相对肩宽较大，躯干前倾收短，两臂向中间撑住，前景双膝拉宽了下部轮廓。[双髻例](https://civitai.com/images/152417602)用歪头、耸肩和两臂斜线把视线引回脸。两张都把下颌收得很短，鼻子近乎省略，斜挑的窄眼看向观者，嘴角上提，三角齿在深色口腔里尤其醒目。深紫发块上只留几笔亮色，青蓝和玫红分出背光面，阴影里夹着网点。耳、翅和发髻属各自设定，画面都不足以估算站立头身。

**同图配置**　两张 PNG 的 `generation_data` 模型 hash 与发布文件 SHA-256 全串一致（前缀 `71796E4AD134`，未下载重算）。嵌入图均为 LoRA 1、768×1152、Euler／normal、25 步、CFG 7、denoise 1，按上列顺序种子为 1845713146、617403274。编码器为 `qwen_3_06b_base`，VAE 为 `qwen_image_vae`。底模只取得 EMS 文件标识。已核采样节点与部分正负文本，未把两个例子的共同特征归因于单一权重。

<a id="n03"></a>

### N03 Fantasy Capital Christmas Night v1

适用方向：背景插画、光影构图｜用 Illustrious 雪城对照两种灯火引导线

美术风格方向：雪夜奇幻、冷暖对照｜本库看两例，琥珀色灯带穿过蓝灰色山城

**作者分享**　用一套冬夜背景 LoRA 组织王城、集市、桥和喷泉。按作者描述，目标是让午夜蓝雪景与暖色节庆照明同框。aytaafhhh · [Fantasy Capital Christmas Night – All in One – ill](https://civitai.com/models/3085707?modelVersionId=3520304)，Civitai，12 月 17 日 03:24 发布。版本列出 `Christmas_night`、`xmas_market`、`frozen_fountain` 等场景词。

**本库看图**　[4007965189](https://civitai.com/images/152415623) 把灯带从右下角铺向偏左的高塔，右侧山谷留出大块冷色空间。[4007965190](https://civitai.com/images/152415621) 把城堡放到中央，近景弯路绕进城门，天上的金色轨迹又转回塔尖。两图都让雪面保留蓝灰色，最暖最亮的区域沿着城门、街道和窗户分布。

**同图配置**　两张原图均记 `masterpiece, best quality, sharp lineart, ultra detailed, christmas_night, castle,` 后换行接 `<lora:xams_all_in_one:0.8>`。未见独立负词行。底模 `waiIll2dnponyMix_v20`，模块 `sdxl_vae`，1024²、Euler a、Automatic、24 步、CFG 4.5、neo-2.33。图内 LoRA 短值 `5092537e3ae1` 对应版本文件的 AutoV3 字段，文件别名不同，未重算。两例可读构图变化，不能据此预测其他种子的画面。

<a id="n04"></a>

### N04 Rupa 的 Krea 2 Turbo 跨画风示范

适用方向：角色插画、LoRA 搭配｜对照同一角色在酒吧和雨廊中的用光

美术风格方向：动漫线稿、电影光影｜本库看两例，暖光分别照亮面部和勾出暗部轮廓

**作者分享**　苯烷office · [【Krea2】卢帕的百变画风](https://www.bilibili.com/video/BV1KxmmzmErH/) · hch666 · [Rupa v1.0](https://civitai.com/models/3085131?modelVersionId=3519444)。12 月 16 日 21:00 的 bilibili《【Krea2】卢帕的百变画风（角色AI模型Lora展示与分享）》提到用本地 Qwen 工作流清洗剧场版截图。简介指向 13:29 发布的 Civitai 版本。两站分别署名。资源页称 Rank 32、取 1500 步，触发词 `rupa_gbc`，一般建议权重 0.85–1.0、8–10 步、CFG 1。作者把不对称短发、肤色和眼色列作角色特征。

**本库看图与节点**　两张 Civitai 原图都用 `krea2_turbo_fp8_scaled`，1920×1080、er_sde／simple、10 步、CFG 1、负向文本为空。以下是 PNG 中从底模到采样器的 ModelOnly 顺序，文件省略目录与扩展名。

- [酒吧，63702](https://civitai.com/images/152358630) 中人物侧身托腮，肩线下倾，碎发遮住半张脸，露出的绿眼平静望向观者，窄下巴和微弯嘴角用细线收住。玻璃反光清晰，远处灯点虚化。依次为 `Amionstyle_Krea2` 1 → `rupa_gbc_krea2_v2` 0.85。
- [雨廊，72201](https://civitai.com/images/152358627) 中人物倚柱、双手收在腰前，深色衣袖和躯干连成暗形，脸部几乎隐去，橙色边光沿发梢和手臂落下，蓝雨与地板反光交代纵深。依次为 `wlop_c1-st4000` 0.4 → `si_(wooupp)_000001000` 0.5 → `krea2_light_v2_st7000` 0.33 → `Krea2Rella_c1-st8000` 0.3 → `z3zz4-k2-5_c1-st6000` 0.5 → `Krea_2_in_real_krea2_3320272_epoch_20` 0.65 → `zy_Cinematic_Shot_K2` 1 → `rupa_gbc_krea2_v2` 0.95。

**版本疑点**　发布文件名为 `rupa_gbc_krea2_v1.safetensors`，两图都写 v2，未取得同一权重的哈希依据。两例提示、场景、种子和组合都改变了，只能比较整套呈现。B 站未取得字幕与画面，不将站外图当视频帧。

<a id="n05"></a>

### N05 Anima Advanced V11 换装与头发蒙版 v2.0

适用方向：人物换装、局部重绘｜在 Anima 中分开控制服装与头发轮廓

设计思路：分区重绘、轮廓预留｜先预留目标发型，再把面部与头发一起换掉

**作者分享**　crystaler · [AnimaAdvancedV10_FaceCharSwap-SAM3_Public · v2.0](https://civitai.com/models/3083563?modelVersionId=3520175)，Civitai，12 月 17 日 01:25。资源总标题仍写 V10，v2.0 说明和附件 `AnimaAdvancedV11_FaceCharSwap-SAM3_Public.json` 已改用 [Legendaer](https://civitai.com/user/Legendaer) 的 V11。仅适用 Anima。第一遍用衣装 LoRA 定全身与背景，同时写入新角色的发长、发色、马尾等，让 SAM 3.1 能圈到所需轮廓。第二遍让人物 LoRA 单独接管脸和头发，两遍沿用同一视线和机位。

**本库摘记**　看 SEGSPreview 时先辨错误方向。旧发梢露在外面，作者建议略增 Mask Fix #96 的 expand／feather 或降低 #80 阈值。若新角色的衣领侵入原服饰，就缩小 expand、提高阈值或补对应负词。v2.0 还分开了脸发、手臂及最后修脸路径，并加空蒙版判断。读日文说明及[流程总览](https://civitai.com/images/152406396)，附件返回登录页。编号来自说明，未从缩略图推算数值。

<a id="n06"></a>

### N06 Anima Translator v1.3.1 的双人提示

适用方向：提示词组织、多主体关系｜核对中文双人描述的正负标签是否冲突

设计思路：人数、互动｜先清掉单人限定，再写同框关系与动作

**作者分享**　jianghubujian · [ComfyUI-Anima-Translator](https://github.com/jianghubujian/ComfyUI-Anima-Translator/blob/714d7baa13ed115e639711edeb1e280b8e6d8040/README.md#双人画面)，GitHub，12 月 16 日 19:20 的 v1.3.0 加入双人识别，23:17 的 v1.3.1 调整示例采样。图书馆双人例用“面对面”等词触发，清掉正向 `solo` 等限制，补 `shared frame` 和互动词，负向也会移除排斥多人的词。示例输出仍同时出现 `2girls, 1girl`。能识别人数并不保证把阅读和托腮准确分给两个人。

**文件实值**　[示例 JSON](https://github.com/jianghubujian/ComfyUI-Anima-Translator/blob/714d7baa13ed115e639711edeb1e280b8e6d8040/examples/anima翻译器-示例工作流.json) 用单人图书馆描述，#4 分发正负文本给 #5、#6，两轮共用条件。Anima Base v1.0，832×1216，Euler／simple、40 步、CFG 4，bislerp 放大 1.5 倍，第二轮从第 20 步接。图中未接加速 LoRA。作者提示整句补译可能增添原句没有的标签。

<a id="n07"></a>

### N07 同一跑姿的仰拍与俯拍 · 全能生图工作台 V7.8

适用方向：构图、姿态控制｜按章节比较 MOSS 与 Anima 的跑姿控制图

设计思路：固定动作、移动机位｜用同一跑姿比较关键点和深度提供的信息

**作者分享**　lyf的3号小笨蛋 · [【moss/anima】想要什么动作自己摆！连手指和脚尖都能调](https://www.bilibili.com/video/BV1WgmUz2EY6/)，bilibili，12 月 16 日 16:55，单 P 3 分 19 秒。作者从站姿切到跑步预设，分开讲骨长、关节与摄影机。想看透视可从 [01:03 转镜头](https://www.bilibili.com/video/BV1WgmUz2EY6/?t=63) 开始，再到 01:26 手腕手指、01:58 脚踝脚趾，最后对照 [02:19 两张控制图](https://www.bilibili.com/video/BV1WgmUz2EY6/?t=139) 与 03:06 机位。

**范围**　简介标明 AI 合成旁白。02:42 标有 ANIMA 和 MOSS 的选择，未取得讲解和画面，具体取舍、节点与权重未知。下条是独立项目，未证实视频使用它。

<a id="n08"></a>

### N08 ComfyUI-PoseDepth v0.2.0

适用方向：姿态控制、深度图｜从单人照片编辑人偶并输出同机位控制图

设计思路：形体、空间｜骨架读关节走向，深度图区分身体前后层次

**作者分享**　salttaro-salttaro · [ComfyUI-PoseDepth](https://github.com/salttaro-salttaro/ComfyUI-PoseDepth/blob/dd65cd49076cdd007c991213b5d81719c854e83c/README.md)，GitHub，12 月 16 日 10:14 初版，13:52 更新安装说明。通用人偶用于编辑姿势和相机，原照片的服装、身份、背景另处理。深度图近亮远暗、背景黑，彩色骨架不含眼睛和手指。项目快照能保留骨架与相机。

**文件实值**　[演示工作流](https://github.com/salttaro-salttaro/ComfyUI-PoseDepth/blob/dd65cd49076cdd007c991213b5d81719c854e83c/example_workflows/PoseDepth.json) 是 demo 站姿，#1 两个 IMAGE 分别接 #2、#3 预览，没有生成支路。默认姿势不需估姿权重。从照片提取则要求 ComfyUI 的 SAM3D Body 加载和预测节点及 DINOv3 INT8 权重。作者提醒交叉的手、被遮住的肢体和特殊视角可能需手调。

<a id="n09"></a>

### N09 WAI Illustrious SDXL v17.0 的肤色与高光

适用方向：人物上色、LoRA 搭配｜把皮肤偏白、蜡感和发色偏移分开检查

设计思路：固有色、反光｜分别处理肤色词、镜面高光和环境光染色

**作者分享**　waifuheat · [Illustrious/WAI skin & multi-character recipes: 3 bugs we fixed](https://civitai.com/articles/41507)，Civitai，12 月 16 日 14:03 发布、14:04 更新。出现冷白偏色，作者会把 `pale skin` 降到 1 以下或改成 `fair skin`。若问题是瓷面般的高光，则用负词 `glossy skin, plastic skin, waxy skin, shiny skin`。银发被暖光带成金色时，作者建议改写中性光或加强发色词。

**证据范围**　作者自述同种同词叠三款风格 LoRA，各 0.5 时细节增加、高光也更亮，提出降至 0.3–0.4 的建议。文中未列齐三款文件和同图配置。三段主要讨论颜色与材质，不能从标题推导出双人分区配方。

<a id="n10"></a>

### N10 MOSS-Image-360 epoch 5 · step 22519

适用方向：全景环境、场景构图｜把等距柱状全景的左右接缝移到中央检查

设计思路：环形构图、接缝｜把画面左右相邻处当作同一段景物来读

**作者分享**　jimmycarter · [moss-image-360](https://huggingface.co/jimmycarter/moss-image-360/blob/6d666a5b379e02c3522c0656b0206d5550ee7346/README.md)，Hugging Face，11 月 23 日建库，12 月 17 日 02:29–02:32 增补第五轮图库和原始 transformer。以 MOSS-Image-Base 全量微调 2:1 全景，普通自然语言描述场景。水平滚动半幅，把本来分散在左右边界的门框、地平线等放到中央看是否断开。

**作者测量**　对照只换 transformer，50 步、CFG 3、shift 5、负分支跳层 22。首尾列差相对普通相邻列差的比值越大，边界越异常。16 个提示中，4096×2048 的中位数由 5.89 降到 2.78，13 例较低，仍高于真实全景约 0.77。2048×1024 由 10.67 降到 1.74。作者提醒分块 VAE 也可能留边。读到提示、测量定义和结果，未自行检查全尺寸接缝。

<a id="n11"></a>

### N11 Bonsai Image 4B 的四步调度更正

适用方向：采样排错、模型选型｜辨认 FLUX.2 klein 4B 转换版的尺寸接线

**作者分享**　Addictedd · [Bonsai Image 4B runs in stock ComfyUI now](https://civitai.com/articles/41516) · aksugator · [模型卡](https://huggingface.co/aksugator/bonsai-image-ternary-4B-comfyui/blob/ec92ddd102154c110a00890545c55037034db861/README.md)。12 月 16 日 15:16 更新 Hugging Face 资源，17:01 发布 Civitai 经验文。作者把 Prism ML 的 FLUX.2 [klein] 4B 三值模型转换为原生 ComfyUI 加载布局，记录了自己早期误用固定 shift 3.0 的经过。在 1024²、4 步时，应取动态 μ 约 2.2912，作者给出的 sigma 序列为 1、0.9674、0.9082、0.7673、0。早期图若仍是 ModelSamplingFlux，需核对新版。

**文件实值**　[int8 示例 JSON](https://huggingface.co/aksugator/bonsai-image-ternary-4B-comfyui/blob/ec92ddd102154c110a00890545c55037034db861/workflows/bonsai_4b_int8_workflow.json) 的 ResolutionSelector 同时接 EmptyFlux2LatentImage 与 Flux2Scheduler。使用 `bonsai_4b-int8_convrot`、`qwen_3_4b`（flux2）、`bonsai_vae`，Euler、4 步、BasicGuider、固定种子 42。作者环境为 ComfyUI 0.49.0、Windows／ROCm、RX 7800 XT 16 GB。bf16 约 7.75 GB，int8_convrot 约 4.26 GB，不能按原始三值包大小估计占用。

<a id="n12"></a>

### N12 MOSS 的文本编码器选择与 0.8B 适配器

适用方向：资源选型、兼容排错｜分辨 MOSS 编码器版本、显存与布局取舍

**两份独立分享**　过去影无痕 · [moss生图效果原来还要看text encode模型](https://tieba.baidu.com/p/11300792009) · zxcAsD01 · [MossImage Qwen0.8b Adapter](https://huggingface.co/zxcAsD01/MossImage-Qwen0.8b-Adapter/blob/1897984b4d284f59ff9b92ac58923202c96e5890/README.md)。12 月 16 日 22:14，stablediffusion 吧楼主说自己用 MOSS Turbo SFT 时，从 huihui 9B 换到适配 MOSS 的文本编码器，动作遵循有改善。二楼问及官方指定版本。未给替换文件、同图配方或可比样张，无法锁定原因，也没有证据表明楼主使用了下述适配器。

**作者数据**　Hugging Face 项目 20:08 创建、22:53 更新。[config.json](https://huggingface.co/zxcAsD01/MossImage-Qwen0.8b-Adapter/blob/1897984b4d284f59ff9b92ac58923202c96e5890/config.json) 指向 MOSS-Image-SFT，模型卡也列 Base。要求 Qwen3.5-0.8B Chat／Instruct，排除 -Base，八层拼成 8192 维，再按文本和图像映射至 4096 维。发布的是适配权重，不能直接把任意 0.8B 编码器接入。

**本库摘记**　作者在 RTX PRO 6000、bf16、1152×864、50 步的单参考重绘 T3 中，编码从 364.8 降到 79.9 毫秒，整次生成却从 31.3 到 31.6 秒。作者认为多参考布局和严格保几何的编辑仍有 9B 优势。读到六例表格，未自行复测。

<a id="n13"></a>

### N13 Qwen2D PiD 双版本与 real2x V2

适用方向：解码、采样精修｜按单帧潜空间和输出倍率区分新版解码头

**作者更新**　NekoPatsu · [Qwen2D PiD — Universal 2D Single-Frame Pixel Decoder Suite](https://huggingface.co/NekoPatsu/Anima-NoVAE-PixelDecoder/blob/b793d5a6f33caefec657714e4411e3e590c18966/README.md)，Hugging Face，12 月 16 日 15:52 发布 Full BF16 与 Lite INT8-G64 双系列，20:38 更新 real2x V2。与[上期 V1](../2026-12-16/README.md#n11)相比，关键变化是输入接口。原先的 `anima_pid_basic` 用 DiT 末步特征，新 `qwen2d_*` 面向 16 通道 Wan2.1／Qwen-Image 单帧潜空间，作者的 ComfyUI Beta 接法是 KSampler → Qwen2D PiD / Anima Pixel Decode → SaveImage，可省去 Pixel Tap。

**本库摘记**　先选原尺寸、1× 锐化、动漫 2× 或写实 2×，再区分精度。作者列出的 Lite 基础头约 25.46 MiB，Full 约 48.29 MiB。文件大小、峰值显存和输出质量是三件事。未核对原尺寸像素图、插件执行及各模型兼容性，解码说明也未给出取消图生图输入编码的依据。

## 来源覆盖与检索记录

本次绑定云端环境就绪后，终端实测 `pwd` 返回 `/workspace`。按 main 的 `fc3097f` 读取规范及近期日报，用现有环境运行仓库脚本。下表为各入口实际样本，查询间有重复，页末时间不表示中间每条都可见。

| 平台／吧名 | 实际入口或查询 | 检查时间与读取范围 | 结果／限制 |
|---|---|---|---|
| stable diffusion／stablediffusion 吧 | aiotieba 4.8.2，CREATE 第 1–2 页 | 03:59，30+30 条，第二页末 12 月 10 日 17:12。按列表创建时间窗内 12 条，打开 8 帖 | 正式入口返回 stablediffusion。带空格入口返回 stable，剔除 26 条。N12 读至三楼 |
| comfyui 吧 | 同工具独立查 CREATE 第 1–2 页 | 03:59，26+29 条，第二页末 12 月 7 日 22:40。窗内 6 条，打开 2 帖 | 确认吧名。[QWEN 角色三合一](https://tieba.baidu.com/p/11299847927)主要给整合包入口，[模型选择](https://tieba.baidu.com/p/11299051607)为提问。本次样本未选出可独立展开的新增分享 |
| 贴吧全站 | 工作流分享、LoRA 画师、提示词教程、MOSS、Anima、模型经验、构图控制、LoKr、MOSS 编码器、Krea2、Qwen 角色 | 03:59，最新搜索 11 组，跨词去重 170 个 tid，结合两吧列表筛选 | 上述 10 帖按 tid 去重核了吧名、首楼真实日期及文字。未读图片、楼中楼，未启用备用工具 |
| bilibili | 17.4.2 按 pubdate 查 ComfyUI 教程 6 页、AI生图 提示词 3 页，另查模型、工作流分享、LoRA 画风、姿态深度、LoKr 训练、多人物、采样精修、画师串及各家族等 15 组各 1 页 | 03:59–04:02，按 BV 去重 436 条，其中 115 条在窗内。读 8 条完整简介和分 P，另查指定作者 | N04、N07。8 条 P1 的 zh-CN 均需登录。7 条短片各取主地址及同响应一个备用，均遇 403 和 567。无可用媒体，未抽帧、OCR、ASR 或读评论，长片未全量获取 |
| Reddit · r/StableDiffusion | new、new.json、workflow 周内搜索、RSS 和原帖 | 03:59–04:05，列表网页空壳，两个 JSON 均 403，RSS 404，个帖有验证页 | 原站受限，仅保留下方引用 |
| Reddit · r/comfyui | 独立查同类入口和帖子 | 03:59–04:05，列表网页空壳，两个 JSON 均 403，RSS 429，个帖无正文 | 原站受限，不能判断有无新增 |
| Hugging Face | 文生图按创建及修改排序，图生图按修改排序。交叉 Anima、Illustrious、NoobAI、ControlNet、LoKr、Krea2、MOSS-Image、Ideogram、Qwen-Image、image-edit | 03:59–04:05，主列表 80／90／50，另 10 组各取至多 20。按 23 个 revision 查 README，22 份有内容，选读模型卡、历史和配置 | N10–N13。单个 revision 缺 README 不作平台故障 |
| GitHub | 查 12 月 15 日以来推送的 ComfyUI workflow、LoRA、prompt、upscale、pose、sampling、depth、VAE，另用连接器查外站引用 | 03:59–04:05，八组分别返回 25、25、25、23、10、9、5、7 项。追 13 组提交、5 份 README 及两份固定版本示例 | N06、N08。按提交内容辨别版本和纯文档更新 |
| Civitai 社区／论坛 | Newest 文章、模型、LoRA、工作流、Checkpoint、作品、posts、版本页和讨论 | 03:59–04:06，文章 40 条取 12 份详情，模型与 LoRA 各两页共 100／80，工作流 40、Checkpoint 30、作品两页 60。另查 16 份版本详情、8 个版本网页及关联作品 | N01–N05、N09、N11。核对版本 meta 和原图嵌入字段。讨论请求返回 404，网页统计不能代替评论。N05 附件要求登录。[上期旋转扩图](../2026-12-16/README.md#n03)未重复列入 |
| 补充来源 | note 日文 ComfyUI 新着、Latent Space AI News 及 GitHub 转引 | 03:59–04:05，筛 6 个 note 页面标题与日期、查 5 期 AI News 的原帖链接 | note 样本以视频、环境与制作记录为主，未单列。外部引用只用于定位 |

<a id="sena404"></a>

### Sena404 与受限视频

UID 341674866 最新页 30 条覆盖 10 月 28 日至 12 月 14 日 18:20:08，页首仍为[《anima画师串第四十二期》](https://www.bilibili.com/video/BV1aRCRzKE1d/)。[系列索引](../2026-11-09/notes/Sena404画师串与相关分享.md)已记至投稿 42，画面核至投稿 35／片内 45，本页没有更晚投稿。另有 NicknickAI 的[幻想映画](https://www.bilibili.com/video/BV1wnmDzUEGn/)，简介没有展开标题所说的双采流程，暂不转述参数。

### Reddit 转引待核

从[12 月 7 日实际可读范围](../2026-12-07/README.md#来源覆盖与检索记录)继续。复查[13 日](../2026-12-13/README.md#reddit-转引待核)、[15 日](../2026-12-15/README.md#reddit-转引待核)、[16 日](../2026-12-16/README.md#reddit-转引待核)共 12 个原帖入口，并对照公开索引。未取得原帖正文、原作者和可靠发帖时间，不计入两版覆盖或分享数。

- [flyryan 的订阅索引](https://github.com/flyryan/ai-news-aggregator/blob/cd66dce8c383039f2b64e0dd549663c46e6997bb/web/data/feeds/reddit-100.xml)指向 [DUST 图生 3D](https://reddit.com/r/StableDiffusion/comments/1ylk7ou/dust_small_openweights_models_2b_4b_9b_imageto3d/) 和 [LiteCA 讨论](https://reddit.com/r/StableDiffusion/comments/1yjrltm/liteca_made_diffusion_faster_while_reducing/)。
- [Emperiusm 的笔记](https://github.com/Emperiusm/skill_library/blob/50d7a9e1c4b73ead1213c675da917412e067e9c0/docs/scout-reports/have-vs-need-2026-12-10.md)所列 r/comfyui [1yh3o22](https://www.reddit.com/r/comfyui/comments/1yh3o22/) 和 [1yfx9t2](https://www.reddit.com/r/comfyui/comments/1yfx9t2/) 仍待核。均延续此前线索。

## 后续关注与更正

- 优先看 N04 发布者是否说明 v1／v2 文件关系、N05 是否放出可读配置。N11 的旧调度更正来自作者，N13 保留旧版接法及原始记录。
- 从各站已读边界继续。Reddit 两版、Civitai 版本讨论及 B 站媒体均不因本日归档推进。视频优先补跑姿控制的 02:19–03:06、幻想映画双采和 Sena404 投稿 36–42 的画师名与转义权重。
- 登录页、空壳与临时拒绝访问均未判作永久失效。若作者补充或更正，按原链接、版本和核对日期合并更新。
