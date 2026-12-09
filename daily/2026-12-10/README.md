# 2026-12-10 每日生图社区发现

- **北京时间与时间窗**：检索 04:05–04:13。两贴吧和 B 站从上次指定脚本水位 12 月 5 日约 04:05 补查，GitHub 优先看 12 月 9 日约 04:05 以来的变动。Hugging Face、Civitai 从 12 月 7 日的实际已读范围向后查，按返回页、发布日期及版本去重。Reddit 本轮未取得可推进的水位。
- **检索类型**：无具体差距要求的每日广泛发现。
- **执行状态**：精选 10 项，跨平台检索部分完成。两贴吧与 B 站列表恢复。Reddit、B 站指定字幕和媒体、个别 Civitai 配置受限。未编译／加载、原样复跑／偏离复现、成图或验证收益。用户认可未记录。
- 感谢原作者与维护者。以下中文说明和短标注为本库整理。请回原文查看完整教程、示范与更新。

## 今日值得阅读

- Ideogram 4.6 官方编辑范例把参考图分别接到生成条件、提示改写和像素回贴三个位置。旧照修复流程提供修复前后的人脸并排检查。
- Astrae Oratio 补录 MOSS 版，同一套画风数据在 MOSS 和 Anima 上采用了不同提示和生成流程。Sakuga8 的三个公开示例可结合逐图元数据阅读。
- 贴吧与 Civitai 分别记录了重绘噪斑、底色彩点和皮肤颗粒，涉及不同底模与采样条件。另收录双人走位的分镜提示和尘粉粒子的画面组织方法。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 本地编辑／模板 | [Ideogram 4.6 dev 与 ComfyUI 编辑模板](#n01) | 图像编辑、版式保留｜把每轮编辑集中在一个要求并保留其余画面 | 设计思路：逐轮修改、像素回贴｜参考图同时引导生成、改写与未改区域回贴 | Ideogram、Comfy-Org · [固定模型卡](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev/blob/3293483fef40536b15b2edbb9696ecb870432493/README.md) · [模板 PR #1562](https://github.com/Comfy-Org/workflow_templates/pull/1562) | 文生图与编辑共用模型，模板有原文／改写开关。 | 模型卡、两模板和三组作者示范首尾帧已读。 |
| 特化模型与作品配方 | [HaDeS MOSS Sakuga8 v1.0 INT8](#n02) | 人物插画、媒介探索｜在同一模型下参考漫画封面与版画式示例 | 美术风格方向：动画插画、版画式装饰｜作者样图从金属排线到强对比平涂，常用利落轮廓 | _HaDeS_ · [v1.0 INT8](https://civitai.com/models/3076577?modelVersionId=3509692) · [小提琴示范配方](https://civitai.com/images/151665504) | 合入加速和色彩 LoRA，公开不同媒介样图的设置。 | 版本说明、三图及元数据已读。 |
| 画风 LoRA 实质更新 | [Astrae Oratio 新增 MOSS Image 版](#n03) | 画风搭配、人物插画｜对照同一题材下的自然语言与标签写法 | 美术风格方向：赛璐珞人物、清透点光｜节庆与雪山例以清晰发束、成块阴影和点光组织人物 | 贝果Official／bag3l · [演示视频](https://www.bilibili.com/video/BV1phkZzxEhK/) · [MOSS v1.0](https://civitai.com/models/3057111?modelVersionId=3507617) · [Anima v1.0](https://civitai.com/models/3057111?modelVersionId=3477942) | 沿用原 78 张图，新增 MOSS 训练，给出触发词接自然语言的写法。 | 完整简介、两版本说明、样图与部分元数据已读，视频画面受限。 |
| 旧照修复工作流 | [Restore Old Photos v1.0 的人脸检查](#n04) | 老照片修复、局部对照｜修补划痕后对照原照检查小脸是否改变 | 设计思路：损伤识别、人脸保留｜将划痕、上色与人脸检查放在可分别检查的步骤中 | Stable_Yogi · [教程正文](https://civitai.com/articles/40869) · [Qwen 2.1 工作流 v1.0](https://civitai.com/models/3077540?modelVersionId=3507727) | 查损伤图、回混扫描细节并给出人脸差异提醒。 | 正文、公开 JSON 和三张对照已读。 |
| 提示词教程 | [Particles / Dust / Powder Physics 101](#n05) | 提示词组织、氛围设计｜用运动方向和光照说明尘粒怎样进入画面 | 设计思路：微粒材质、空间层次｜把粒径、运动、几何、光照与媒介写成可组合条件 | Tekvorian · [教程正文](https://civitai.com/articles/40965) · [窗光尘埃示范](https://civitai.com/images/151646898) | 用悬浮、流动和聚集区分尘埃与粉末，给出构词表和示范。 | 正文和三张插图已读，逐图配方未知。 |
| 重绘与瑕疵实践 | [Krea 2 重绘噪斑与 IntoRealism 颗粒对照](#n06) | 采样精修、兼容排错｜分别检查重绘步段、平面彩点和皮肤颗粒 | 设计思路：局部放大、条件对照｜保留对照条件并分开检查平底色和皮肤纹理 | 想飞的鱼&、gmanski · [贴吧重绘原帖](https://tieba.baidu.com/p/11272415876) · [IntoRealism 原文](https://civitai.com/articles/40890) | 贴吧讨论八步 Turbo 的重绘区间，另一篇区分采样链彩点和版本颗粒。 | 首楼、作者补充及文章正文已读，对照图片未核。 |
| 硬件实测／回补 | [RTX 3080 12G 的 Qwen Image 2.1 Turbo 分辨率实测](#n07) | 资源选型、VAE 解码｜按分辨率查看两套系统的耗时和解码限制 | — | 剑灵 · [comfyui 吧原帖](https://tieba.baidu.com/p/11260006234) | 同机记录两系统速度，补充 Win11 约 10MP 的分块 VAE 条件。 | 首楼及同页回复文字已读。 |
| 低显存实践／改进版 | [WebUI Forge Neo 的 Anima 低显存方案其二](#n08) | 兼容排错、采样精修｜查阅低显存生成与后段放大的取舍 | — | Steve12089 · [其二原帖](https://tieba.baidu.com/p/11270860549) · [前篇](https://tieba.baidu.com/p/10907961332) | 用半边长 latent、后段放大和 TeaCache 配合作者改写的 UniPC。 | 首楼及回复文字已读，图片设置和一处未公开改动未得。 |
| 多人分镜提示 | [MiniMax H3 湖边走戏的左右位与背景提示 EP69](#n09) | 多主体关系、镜头设计｜给两人走戏固定左右位置、视线和近景背景 | 设计思路：空间锚点、逐镜提示｜总提示固定机位和站位，每个近景重申背景与视线 | 三六条666 · [B 站 EP69](https://www.bilibili.com/video/BV1hKkYziEpK/) | 就同一题材比较只写台词、加参考图和逐镜写空间约束三种做法。 | 完整简介已读，字幕与 P1 画面受限。 |
| 迭代超分节点修复 | [Impact Pack 的分块超分调度钩子修复](#n10) | 采样精修、兼容排错｜排查迭代放大时 CFG、步数与降噪失效 | — | ltdrdata／ComfyUI-Impact-Pack · [修复提交 · PR #1366](https://github.com/ltdrdata/ComfyUI-Impact-Pack/commit/ae36fec6354d32a4d609e7b4c632646f0104ca2b) | 分块超分采样前调用调度钩子，让每轮参数进入采样。 | 提交说明与差异已读，未运行代码或测试。 |

## 当日分享

<a id="n01"></a>

### N01 Ideogram 4.6 dev 与 ComfyUI 编辑模板

**适用方向：图像编辑、版式保留｜把每轮编辑集中在一个要求并保留其余画面**

**设计思路：逐轮修改、像素回贴｜参考图同时引导生成、改写与未改区域回贴**

- Ideogram 模型卡北京时间 12 月 10 日 02:25 更新。Comfy-Org 在 01:45 将两模板加入 0.11.130，02:33 在 0.11.131 调整排序。ComfyUI 官方 B 站简介列出 0.48.0 支持及最高 4MP 输出。模型卡的直接推理支持一张或多张参考图，本轮固定编辑示例使用一张。 [固定模型卡](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev/blob/3293483fef40536b15b2edbb9696ecb870432493/README.md) · [模板 PR #1562](https://github.com/Comfy-Org/workflow_templates/pull/1562) · [排序 PR #1563](https://github.com/Comfy-Org/workflow_templates/pull/1563) · [官方视频](https://www.bilibili.com/video/BV1wWCzzGEe8/)
- 作者建议每轮写清一处变化与保留项。编辑模板把参考图编码为条件 latent，另交给 Magic Prompt 和 Snapback。两模板预设为 INT8、Qwen3-VL 8B、Flux2 VAE、Euler 12 步和固定种子 42。编辑示例默认改写提示，要求字面文本、色号或 JSON 原样传入时可关。Snapback 预设 15／8／60，启用色调匹配。改写后实际文本未知。 [编辑 JSON](https://github.com/Comfy-Org/workflow_templates/blob/3e8383770ee8e4e7fb0665a7184e149f78fb7a5c/templates/image_ideogram_4_6_image_edit.json) · [文生图 JSON](https://github.com/Comfy-Org/workflow_templates/blob/3e8383770ee8e4e7fb0665a7184e149f78fb7a5c/templates/image_ideogram_4_6_text_to_image.json)
- 实看三组官方 WebP 首尾帧。空砖墙变成苍鹭荷叶壁画，砖缝仍贯穿画面；马年海报更换配色、标题，保留主体和版式位置；水獭换帽色与表情，保留左侧全身、右侧表情和下排转面布局。模型卡区分 Apache 2.0 代码许可与单独权重条款，并描述年营收低于 100 万美元的商用条件。独立权重许可端点 401，使用条件以原许可为准。 [作者示范与许可说明](https://huggingface.co/ideogram-ai/Ideogram-4.6-dev/blob/3293483fef40536b15b2edbb9696ecb870432493/README.md#license)

<a id="n02"></a>

### N02 HaDeS MOSS Sakuga8 v1.0 INT8

**适用方向：人物插画、媒介探索｜在同一模型下参考漫画封面与版画式示例**

**美术风格方向：动画插画、版画式装饰｜作者样图从金属排线到强对比平涂，常用利落轮廓**

- _HaDeS_ 于 12 月 9 日 23:19 发布 INT8。按作者说明，以 duongve 的 MossYume v0.1 为基础，内合 Turbo Faithful 8-Steps v0.1 与权重 0.60 的 QwenLook Base。建议 8 步、CFG 3–6（常用 3.5）、Flow Shift 9，并列出 Euler／Er Sde／Res Multistep 和 Simple／Sgm Uniform。 [v1.0 INT8](https://civitai.com/models/3076577?modelVersionId=3509692)
- 实看三张作者样图。封面半身男性的宽肩、尖下颌、窄眼和侧视很突出，银灰铠甲用密排线和局部红色。小提琴例呈前倾演奏、低垂眉眼，红窗与深部阴影分开人物和背景。红叶和服例用深蓝轮廓、平涂红橙与金色衣纹，身体比例多被长衣遮住。三个场景跨媒介，按图描述。
- 三图版本嵌入元数据均列 er_sde、simple、8 步、CFG 3.5、种子 1200、1536×2048、Shift 9、flux2-vae，原作品可核对公开提示。作者发布的 INT8 文件 AutoV2 为 B1267D9E4F，是该文件所列 SHA-256 前 10 位，未下载核算。 [封面](https://civitai.com/images/151665387) · [小提琴](https://civitai.com/images/151665504) · [红叶和服](https://civitai.com/images/151665515)

<a id="n03"></a>

### N03 Astrae Oratio 新增 MOSS Image 版

**适用方向：画风搭配、人物插画｜对照同一题材下的自然语言与标签写法**

**美术风格方向：赛璐珞人物、清透点光｜节庆与雪山例以清晰发束、成块阴影和点光组织人物**

- 贝果Official／bag3l 于 12 月 8 日 13:29 发布 MOSS v1.0，15:43 分享视频。本次更新接续库内早前的 Anima／Krea 2 双基座条目。作者称 MOSS Image Base 沿用原 78 张，水平翻转后计 156 张，训练 4000 步、rank／alpha 32／32、学习率 1e-4。建议以 **astrae_oratio, 1girl, solo** 开头接自然语言。视频简介称 MOSS 权重 1.0。Anima 版采用标签，作者示范使用 JANIMA v10 与后段精修。 [演示视频](https://www.bilibili.com/video/BV1phkZzxEhK/) · [MOSS v1.0](https://civitai.com/models/3057111?modelVersionId=3507617) · [Anima v1.0](https://civitai.com/models/3057111?modelVersionId=3477942) · [11 月 28 日旧记录](../2026-11-28/README.md#n06)
- 实看两版本各四张资源页图。节庆两图都用宽帽、烟花和棉花糖，MOSS 例为正面张口笑，Anima 例为侧身回望。雪山提灯例用厚外衣放大肩部体量，以暖灯对照冷雪。两张 MOSS 对照图元数据为 25 步、CFG 3、ER-SDE、种子 77012345；Anima 对照的种子、流程和取景有差异。P1 67 秒媒体主址 567、备用 403，指定字幕需登录。 [MOSS 节庆](https://civitai.com/images/151517089) · [Anima 节庆](https://civitai.com/images/149404885) · [MOSS 雪山](https://civitai.com/images/151516935) · [Anima 雪山](https://civitai.com/images/149404890)

<a id="n04"></a>

### N04 Restore Old Photos v1.0 的人脸检查

**适用方向：老照片修复、局部对照｜修补划痕后对照原照检查小脸是否改变**

**设计思路：损伤识别、人脸保留｜将划痕、上色与人脸检查放在可分别检查的步骤中**

- Stable_Yogi 于 12 月 9 日 22:15 发文和 v1.0 工作流。作者报告九人受损合照得到 35 分触发警示，建议逐脸与扫描原图比照。实看的三张作者对照包括黑白坐姿肖像、多人军装合照和划痕较多的室内合影。 [教程正文](https://civitai.com/articles/40869) · [v1.0 版本](https://civitai.com/models/3077540?modelVersionId=3507727) · [多人合影对照](https://civitai.com/images/151523520)
- 公开 JSON 预设 Qwen Image 2.1 INT8、4 步 Turbo LoRA（1.0）、1MP 输入、Euler／beta、CFG 1、全降噪。上色默认关闭，脸部回混量 0.60、人脸检查阈值 55。损伤图从扫描输入检测，保留细节与差异检查在生成后执行。样图逐张种子和选项未知。 [作者公开 JSON](https://civitai.com/api/download/models/3507727?fileId=3422176)

<a id="n05"></a>

### N05 Particles / Dust / Powder Physics 101

**适用方向：提示词组织、氛围设计｜用运动方向和光照说明尘粒怎样进入画面**

**设计思路：微粒材质、空间层次｜把粒径、运动、几何、光照与媒介写成可组合条件**

- Tekvorian 于 12 月 9 日 19:39 发布，12 月 10 日 00:45 更新。作者以扬尘、松散粉末和撞击飞溅为例整理粒径、材质、密度及运动，把轨道、聚集、悬浮等效果映射到画面关键词。建议从物质、物理效果、形状、照明、媒介五项组织描述。 [教程正文](https://civitai.com/articles/40965)
- 实看三张作者插图。蓝色粒子图为球棍示意，窗光图让细尘沿斜射光束显现，粉末图从底部堆积向上散开，以暗背景衬出较密的白色云团。作者写明整篇示范用 GPT 模型 2.6、1K。公开的是通用词表及构词范例，逐图实际提示、种子或采样配置未知。 [粒子](https://civitai.com/images/151646897) · [窗光尘埃](https://civitai.com/images/151646898) · [扬粉](https://civitai.com/images/151646899)

<a id="n06"></a>

### N06 Krea 2 重绘噪斑与 IntoRealism 颗粒对照

**适用方向：采样精修、兼容排错｜分别检查重绘步段、平面彩点和皮肤颗粒**

**设计思路：局部放大、条件对照｜保留对照条件并分开检查平底色和皮肤纹理**

- stablediffusion 吧 想飞的鱼& 12 月 9 日 06:55 发帖，称在同种子、1.5× 模型放大、denoise 0.25 下比较 2、4、8 步，随步数加多见到更多噪斑。建议高级采样器固定 8 步，移动开始步控制重绘，3 楼把图中的 beta 更正为 Simple 并配 Euler。读到首楼及作者后续文字，未读到原图和完整工作流。时间表成因是作者解释。 [贴吧原帖与更正](https://tieba.baidu.com/p/11272415876)
- gmanski 于 12 月 9 日 03:14 发布 IntoRealism 对照。作者称同提示及种子的 1024² 测试里，平坦底色彩点随旧两段扩展采样链出现，用普通单段 KSampler 减轻。对皮肤颗粒另检查 v4.0 fp8 与 v5.0 int8 文件头，指出量化与微调同时改变。其常用对照为 res_2s／beta、20 步、CFG 1、编码器在 CPU。此为 IntoRealism 条件，与八步 Krea 2 Turbo 各自保留。本库读正文和图注，未独立核文件头或裁图。 [Civitai 文章](https://civitai.com/articles/40890) · [作者扩展解读](https://www.gmanski.com/academy/krea2-artifacts)

<a id="n07"></a>

### N07 RTX 3080 12G 的 Qwen Image 2.1 Turbo 分辨率实测

**适用方向：资源选型、VAE 解码｜按分辨率查看两套系统的耗时和解码限制**

- 剑灵于 12 月 5 日 16:10 在 comfyui 吧发帖，本轮按水位回补。作者列 RTX 3080 12G 默认频率、i7-12700K、32 GB 内存、PCIe 3.0 固态、ComfyUI v0.47.3，用 Qwen Image 2.1 Turbo INT8 官方工作流并关闭提示优化。Ubuntu＋CUDA 13.0／Win11 耗时分别为 1024² 的 4.23／5.11 秒、2048² 的 21.55／24.91 秒、3840×2160 的 56.67／65.24 秒。
- 作者称 4320×2432 在 Ubuntu 约 104.64 秒，Win11 需要分块 VAE，普通 VAE 直出会卡。读到首楼和其余五楼文字，具体 VAE 节点、驱动、预热和重复次数未知。 [comfyui 吧原帖](https://tieba.baidu.com/p/11260006234)

<a id="n08"></a>

### N08 WebUI Forge Neo 的 Anima 低显存方案其二

**适用方向：兼容排错、采样精修｜查阅低显存生成与后段放大的取舍**

- Steve12089 于 12 月 8 日 18:07 分享第二版。在 WebUI Forge Neo 先生成目标边长一半的 latent，再做后段放大，叠加 TeaCache 和作者改写的 UniPC。作者记录 768×1024、Simple、CFG 3–5，Base 23 步、微调版约 20 步，3.8B 未试。提速、纹理更稳和手脚失败变多均为作者观察。
- 第 1 页 12 条楼层文字已读。准确 TeaCache／采样设置在图片中，未核；作者当时还未公开调整过的 Speed 部件。硬件和分步骤峰值在所读文字中未确认，2 GB 为作者帖名所列范围。 [其二](https://tieba.baidu.com/p/11270860549) · [前篇](https://tieba.baidu.com/p/10907961332) · [作者 TeaCache](https://github.com/Steve12089/ANIMA-teacache-neo) · [作者 UniPC](https://github.com/Steve12089/unipc-advanced-for-webui-forge-neo)

<a id="n09"></a>

### N09 MiniMax H3 湖边走戏的左右位与背景提示 EP69

**适用方向：多主体关系、镜头设计｜给两人走戏固定左右位置、视线和近景背景**

**设计思路：空间锚点、逐镜提示｜总提示固定机位和站位，每个近景重申背景与视线**

- 三六条666 于 12 月 8 日 12:00 发布。完整简介写湖边两人对话，目标 10 秒 5 镜头、960×544、30 步。第一组只写台词与外观，作者报告少一镜。第二组加全景与裁出的两人参考，报告脸和服饰接上，近景背景却换边。第三组固定左右位、湖栏与银杏对应哪一侧、机位在前方倒退，再在每个近景重申背景与视线。作者称两个种子下均得到五镜头。
- 精确 checkpoint、字面提示、种子值、图和工作流未知。P1 149 秒媒体主址 567、同一响应备用 403，指定字幕需登录。本条从原作者完整简介整理写法，画面待核。 [B 站 EP69](https://www.bilibili.com/video/BV1hKkYziEpK/)

<a id="n10"></a>

### N10 Impact Pack 的分块超分调度钩子修复

**适用方向：采样精修、兼容排错｜排查迭代放大时 CFG、步数与降噪失效**

- 12 月 6 日 11:45 的 GitHub 历史回补。提交 ae36fec 位于 v9.5 版本提升之后。作者说明 PixelTiledKSampleUpscalerProvider 及其 pipe 形式此前能传递迭代和图像，分块采样处却没有读取钩子给出的 Denoise／CFG／Steps。提交在分块采样前接入 pre_ksample 并使用更新值。作者指出绑定钩子的旧流程可出现输出变化。
- 已读提交说明、核心代码差异及项目随附测试内容。已安装发行包是否包含修复须核对对应提交，本库未运行项目或测试。 [修复提交 · PR #1366](https://github.com/ltdrdata/ComfyUI-Impact-Pack/commit/ae36fec6354d32a4d609e7b4c632646f0104ca2b)

## 来源覆盖与检索记录

| 来源 | 实际覆盖与限制 |
|---|---|
| 百度贴吧 stablediffusion | aiotieba 4.8.2 游客态 CREATE 第 1–4 页各 30 条。第 1 页有置顶，普通帖最新 12 月 10 日 01:22，第 3 页跨过旧水位。带空格的 stable diffusion 入口实际返回另一个 stable 吧（26 条，最新普通帖 2 月 9 日）。百度网页入口 403。全站补搜“工作流 提示词”“模型 LoRA”“教程 分享”各得 28／30／30 条原始结果，核对吧名、tid 与楼主首楼日期。另读 [多人布局](https://tieba.baidu.com/p/11270927780)、[真人 LoRA 数据经验](https://tieba.baidu.com/p/11272663428)、[MOSS／Krea2 三次采样](https://tieba.baidu.com/p/11264875841) 的楼层文字。多人帖以建议为主，部分测试关键证据在图片。本轮精选见 N06、N08。 |
| 百度贴吧 comfyui | 同版脚本 CREATE 第 1 页 30 条，2 条置顶，最新普通帖 12 月 9 日 17:17，页末 12 月 3 日 11:26，跨过旧水位。用同批全站结果补线索，核首楼和日期后收录 N07。[多人物锁脸贴](https://tieba.baidu.com/p/11267750149) 得到 LTX2.3 MSR 运行简述，[自动提示贴](https://tieba.baidu.com/p/11264056412) 的楼主首楼未返回可用文字。贴吧本轮读正文文字，图片与楼中楼未核。Astron 未启用。 |
| bilibili | SDK 17.4.2 按 pubdate 搜“ComfyUI 教程”第 1–25 页，第 20 页跨过旧水位。“生图 模型”“Anima 生图”“LoRA 画风”“AI生图 提示词”“ComfyUI 姿态 深度”各第 1 页。去重得 592 个 BV，436 个在本轮补查窗；姿态深度该页只返回旧结果，时间窗无命中。另读 [SDXL／Anima 画风 LoRA／LoKr 数据准备](https://www.bilibili.com/video/BV1kRCYzdEZ2/)、[Krea2 画风 LoRA 三档对照](https://www.bilibili.com/video/BV18nCwzUEDn/) 等完整简介。六条常规候选及 Sena 两条的指定字幕均需登录。八条 P1 仅尝试媒体主址及同一响应中的一个备用，返回 403／567 或 567／403。无抽样画面、OCR、ASR 或从画面导出的配置。 |
| Reddit | 分别查 r/StableDiffusion、r/comfyui 的最新列表、RSS 和工作流搜索。JSON 403，RSS 遇到 404／429，网页和旧域跳转后只返回通用页。Bing RSS 无帖子条目，Google 429。访问受限，本轮无可读原帖。 |
| Hugging Face | 文生图按更新、创建各取 70／35，图生图更新时间 35；另扫 Anima、Illustrious、NoobAI、ControlNet、Ideogram 各 15／15／15／20／15 条。读 Ideogram 官方及社区卡片，另读 [Kandinsky ImageSR 2.0 Comfy](https://huggingface.co/t8star/Kandinsky-ImageSR-2.0-Comfy/blob/5ce92009b982b56374db4e708af94dfe418d21d1/README.md)、[HDiT+ 编辑实验](https://huggingface.co/SimpleTuner/hdit-plus-512px-edit-moe-10e/blob/f02ad9289d1ea78d7eaba676603354dcd48aa154/README.md)。收录 N01，独立权重许可文件 401。 |
| GitHub | 用 ComfyUI workflow、prompt、LoRA、ControlNet、image node、model 搜近期更新，核对具体提交、版本及 JSON。精选 N01、N10。另查 [Qwen 2.1 ControlNet Union 工作流提交](https://github.com/ohcaidek/comfyui-qwen-image-2.1/commit/7b4328da377178df3eeba677a5b7ae4ac61370de) 和 [OmniChar 角色条件说明更新](https://github.com/omnichar/ComfyUI-Omnichar/commit/28e4d9e74f827b38c527b15954b3f5aed33c5991)，未增选。 |
| Civitai | 社区文章两页各 30 条，读 11 篇原始正文，包含教程、版本／用法讨论和精修笔记。最新模型 40、Checkpoint／LoRA 各 35、工作流 29、作品抽样 25 条。通用作品列表未返回配方，具体版本嵌入的样图有部分真实元数据，见 N02、N03。另读 [MOSS ControlNet](https://civitai.com/articles/40834) 与 [Anima Essentials v1.0](https://civitai.com/models/3078939?modelVersionId=3509866)。独立评论列表未读到。旧照 JSON 可读，Anima Essentials 配置地址返回 HTML；部分作品与讨论受限。 |
| 其他来源 | 对照 Ideogram 作者图、Comfy 文档及 gmanski 的扩展页。Comfy Forum 读取最新条目及[论坛停止运营公告](https://forum.comfy.org/t/sunsetting-forum-comfy-org-on-nov-18th-2026/4909)，未选新增；日语 note 关键词接口 403。 |

<a id="sena404"></a>

### Sena404 作者跟进

UID 341674866 投稿首屏返回 30 条，覆盖 10 月 25 日至 12 月 8 日。相对 12 月 5 日记录新增 [投稿第 38 期](https://www.bilibili.com/video/BV1ZECMz5E4U/)（12 月 6 日 10:36:55）和 [投稿第 39 期](https://www.bilibili.com/video/BV1zrCFz4Eky/)（12 月 8 日 18:47:28）。P1 均为 54 秒，完整简介均为单一连字符。指定 zh-CN 字幕需登录；媒体主址 403，同一响应中的备用 567。第 36、37 期待补状态沿用 12 月 5 日记录。片内号、标签、画面及参数待核，已核水位仍为投稿第 35 期／片内第 45 期。 [系列索引](../2026-11-09/notes/Sena404画师串与相关分享.md)

## 后续关注

- 补读 Sena404 第 36–39 期片内标签与卡片，以及 B 站精选视频样片。重查 Reddit 两社区在缺口时间窗内的原帖。
- 跟进 Anima Essentials 可用配置、Ideogram 权重原许可正文及两条 Krea 2 实践的对照图。保留 Turbo 重绘与 IntoRealism 各自的条件。
- 本轮归档中文概述和原文链接。第三方图、音视频、转录、附件及权重未入库。
