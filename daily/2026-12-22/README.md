# 2026-12-22 每日生图社区发现

- **日期与时间窗**　北京时间 12 月 22 日 03:56–04:03 检索和整理。两吧、B 站、Hugging Face 和 Civitai 自 [21 日](../2026-12-21/README.md)实际列表水位重叠查起，GitHub 从 21 日 04:00 开始。Reddit 两版和 Civitai 作品流另保留此前缺口。
- **类型与状态**　每日广泛发现，归档 11 项。各站列表实际范围见文末，Reddit 正文、B 站字幕和媒体、Civitai 部分讨论仍受限。
- **署名与证据**　感谢各位作者公开作品、模型和经验。下文是本库中文概述、短摘译和浏览标注，欢迎回原文阅读完整内容、许可与更新。仅对注明的四幅图写视觉观察。未安装节点、下载大模型、编译加载、原样或偏离复跑、实际成图、验证收益或取得用户评价。

## 今日值得阅读

- [镜中海浪越框](#n01)把容器、主体和阴影放进同一段构图提示。
- [Ideogram 的二维码与藏图](#n02)用一张引导图确定明暗，再用文字描述寿司和拼布。
- [古籍文字清理](#n03)记录了生成结果与原始笔画回贴的区别，以及评测参照的限制。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 创意 LoRA | [Krea 2 Raw 出框与镜中海浪](#n01) | 构图、视觉错视｜让主体穿过画框边界并留下投影 | 设计思路：边界、纵深｜明确容器边缘、越框主体和投向室内的光影 | BlipForge · [Frame-Breaking Portal Emergence](https://huggingface.co/Blip/krea2-frame-breaking-portal/blob/c8076dd8b8434d67a05bc787df0197a3bbfb0a11/README.md) | 先定位框，再交代越过边界的物体 | 模型卡、工作流与同种子对照图 |
| 构图控制 | [Ideogram 4.6 二维码与隐藏图形 ControlNet](#n02) | 图文设计、结构控制｜用黑白引导安排明暗，再用文字描述材料 | 设计思路：图形与材质｜把隐藏轮廓交给引导图，把纹理交给场景提示 | gili123123 · [Ideogram 4.6 QR ControlNet](https://huggingface.co/gili123123/ideogram-4.6-qr-controlnet/blob/6600b2ce33fe59325add324a68389a049fd19139/README.md) | 同一控制模型用于二维码或藏图 | 模型卡与寿司、拼布两幅原图 |
| 文档图像 | [古籍手稿文字清理 LoRA](#n03) | 文档修复、图像编辑｜分块提取正文并回贴原扫描的笔画 | 设计思路：文字与装饰分离｜去除污渍与装饰，同时留意正文笔画损失 | yale-cultural-heritage · [Manuscript Page Cleaner](https://huggingface.co/yale-cultural-heritage/manuscript-page-cleaner-qwen-image-lora/blob/6bbc88aea0d2fedee2336e9ab2c88f793c7ae10d/README.md) | 生成清理与原图笔画回贴是两步 | 模型卡与示例图 |
| 人物风格 | [Krea 2 Lumen「流明」v1.0](#n04) | 人物插画、光影｜在提示中指定逆光经过的物体和落点 | 美术风格方向：半写实二次元、逆光｜按作者描述，深色暗部衬发缘和透光层次 | 贝果Official · [Krea 2 Lumen「流明」v1.0 发布](https://www.bilibili.com/video/BV1RgUdzXETe/) | 按作者提示先确定光源、遮挡和受光面 | 完整简介，画面与资源文件未取得 |
| 采样精修 | [Krea 2 人像皮肤的三次平滑](#n05) | 人像、采样精修｜检查面部重绘、全图二采和放大是否叠加 | 设计思路：皮肤纹理｜先看主图毛孔，再判断哪一段修整真正必要 | gmanski · [Krea 2 skin looks plastic?](https://civitai.com/articles/41950) | 分别检查小脸修复与整图再采样 | 作者文章正文，未核示例图 |
| 模型工具 | [Model Breeder v2.6 合并与烘焙](#n06) | 模型合并、兼容排错｜查看 Krea 2、Anima 和 Z-Image 的合并条件 | — | ParadiseLAB · [Model Breeder v2.6](https://civitai.com/articles/41909) | 了解 beta 对文件格式和基座类型的约束 | 作者文章正文 |
| 空间素材 | [IsoLift 等距图的法线与相对高度](#n07) | 游戏素材、光照｜为固定相机角度的等距精灵准备重光照信息 | 设计思路：材质复用｜保留原始颜色与轮廓，另预测法线和高度图 | GelerCAT · [IsoLift H1 step 28921](https://huggingface.co/GelerCAT/IsoLift/blob/18889e8d037de97e09d657aece7b71f958d1b493/README.md) | 先确认图像的相机角度再解释法线 | 模型卡与坐标约定 |
| 全景模型 | [iris-360 Dev 全景生成](#n08) | 场景设计、全景｜从文字或多张照片组织 360° 等距柱状画面 | 设计思路：环绕空间｜把方向提示和多张参考合成一张可环视的场景 | speridlabs · [iris-360](https://huggingface.co/speridlabs/iris-360/blob/062d32569f5299e904003916be7141e9cce19244/README.md) | 区分文本生全景和照片扩展全景 | 模型卡及评测条件 |
| 兼容加载 | [Anima 的多种适配器加载器](#n09) | LoRA、兼容排错｜分开调整 LoRA 与 ReFT，识别特殊适配器文件 | — | sorryhyun · [Anima Adapter / FeRA / Soft-Token Loaders](https://github.com/sorryhyun/ComfyUI-Anima_lora-Adapter/blob/d428a0b4e67dff52d9c09d87d9d2befb48693fbb/README.md) | 从文件类型和两个强度输入判断实际启用分支 | 固定提交 README |
| 作者跟进 | [Sena404 画师串投稿第 44 期](#n10) | 画风搭配、人物插画｜跟进 Anima 画师串系列的新投稿 | 美术风格方向：画风资源分享｜按作者标题，本期继续展示 Anima 画师串 | Sena404 · [anima画师串第四十四期](https://www.bilibili.com/video/BV1t3UfzSE71/) | 记录新投稿并保留画面参数待核 | 完整简介与分 P |
| 参考图工作流 | [MOSS SnapRef PRE1 多参考角色图](#n11) | 人物插画、参考图｜按姿势、衣装和背景组织多张角色参考 | 设计思路：角色保持｜让参考图负责人物特征，提示词交代新的场景 | L_L_L_ · [MOSS SnapRef PRE1 v1.0](https://civitai.com/models/3089807?modelVersionId=3526532) | 最多四张参考，区分动画和写实提示分支 | 资源版本和作者说明 |

## 当日分享

<a id="n01"></a>

### N01 Krea 2 Raw 出框与镜中海浪

适用方向：构图、视觉错视｜让主体穿过画框边界并留下投影

设计思路：边界、纵深｜明确容器边缘、越框主体和投向室内的光影

**作者分享**　BlipForge · [Frame-Breaking Portal Emergence](https://huggingface.co/Blip/krea2-frame-breaking-portal/blob/c8076dd8b8434d67a05bc787df0197a3bbfb0a11/README.md)，Hugging Face，12 月 22 日 00:39 更新。Krea 2 Raw 专用 rank 128 LoRA，让画框、镜子、屏幕或明信片中的主体进入框外空间。作者建议从 `3D frame-breaking optical illusion,` 开始描述，写清框架、穿出的物体和投影。建议强度 0.85–1.0，原例使用 1.0。

**本库看图**　[镜中海浪对照](https://huggingface.co/Blip/krea2-frame-breaking-portal/blob/c8076dd8b8434d67a05bc787df0197a3bbfb0a11/previews/before_after_p05_mirror_wave.png)左侧海面局限在金色椭圆镜框内，右侧青绿色浪峰越过右侧框边，白色水花投向卧室与床边。本次仅看这一组，不归纳所有场景的稳定效果。

**配置与限制**　[工作流](https://huggingface.co/Blip/krea2-frame-breaking-portal/blob/c8076dd8b8434d67a05bc787df0197a3bbfb0a11/workflow_krea2_frame_breaking_portal.json)载入 Krea 2 Raw BF16、Qwen3-VL 4B、Qwen Image VAE，模型 LoRA 强度 1。KSampler 保存种子 52001、1024²、52 步、CFG 4、Euler / simple、降噪 1。作者称八组盲评 7 胜 0 负 1 平，另有 32 条中 11 条通过严格筛选。评分来自作者，未复核全部样本。作者提示透明水花的阴影可能变软，桌面物件可能无支撑地直立。

<a id="n02"></a>

### N02 Ideogram 4.6 二维码与隐藏图形 ControlNet

适用方向：图文设计、结构控制｜用黑白引导安排明暗，再用文字描述材料

设计思路：图形与材质｜把隐藏轮廓交给引导图，把纹理交给场景提示

**作者分享**　gili123123 · [Ideogram 4.6 QR ControlNet](https://huggingface.co/gili123123/ideogram-4.6-qr-controlnet/blob/6600b2ce33fe59325add324a68389a049fd19139/README.md)，Hugging Face，12 月 21 日 17:31 更新。模型针对 Ideogram 4.6 dev，提供二维码和隐藏图形两种工作流。作者说明引导图决定明暗轮廓，提示词决定画面材料。文件为 2000 步的 `ideogram46_qr_cn_02000_fp8.safetensors`，许可条件见原模型卡。

**本库看图**　[寿司示例](https://huggingface.co/gili123123/ideogram-4.6-qr-controlnet/blob/6600b2ce33fe59325add324a68389a049fd19139/examples/sushi-roll-material.png)用海苔和米饭围出外轮廓，深色食材形成眉眼和夸张笑口。作者只在文字中描述食材，引导图承载笑脸。其示例种子 87305、控制强度 0.9，12 步的第 1–7 步生效，CFG 1。[拼布图](https://huggingface.co/gili123123/ideogram-4.6-qr-controlnet/blob/6600b2ce33fe59325add324a68389a049fd19139/examples/indigo-quilt.png)顶部趴着一只橘猫，下方蓝白布块组成二维码。作者报告 ZXing 和 Apple Vision 均可识别，种子 88403、强度 1.24、第 2–10 步、总 12 步、CFG 1。本库未实际扫码。

<a id="n03"></a>

### N03 古籍手稿文字清理 LoRA

适用方向：文档修复、图像编辑｜分块提取正文并回贴原扫描的笔画

设计思路：文字与装饰分离｜去除污渍与装饰，同时留意正文笔画损失

**作者分享**　yale-cultural-heritage · [Manuscript Page Cleaner](https://huggingface.co/yale-cultural-heritage/manuscript-page-cleaner-qwen-image-lora/blob/6bbc88aea0d2fedee2336e9ab2c88f793c7ae10d/README.md)，Hugging Face，12 月 22 日 01:20 更新。Qwen-Image 2.1 LoRA 将 1024² 手稿块处理成黑字白底，去掉纸张、污渍、透印、线条和边饰。整页以重叠块处理，再混合、阈值化并映回原扫描，使最终笔画来自原图。原作者提醒生成阶段一旦漏字，后续回贴无法补回。

**本库看图**　[示例页](https://huggingface.co/yale-cultural-heritage/manuscript-page-cleaner-qwen-image-lora/blob/6bbc88aea0d2fedee2336e9ab2c88f793c7ae10d/examples/page.jpg)左侧双栏旧纸带彩色装饰，右侧剩下黑色正文和白底，装饰首字与边饰随背景去掉。仅观察缩放后的对照，未逐字符审校。

**作者测量与边界**　评测用 25 步、guidance 3、LoRA 1。24 页测试集与分割模型的 F1 都为 0.956，作者报告 H100 约每页两分钟与两秒。参照本身是图像模型结果，数字表示一致性。作者一般建议优先使用分割模型。LoRA 基于 Qwen-Image 2.1、使用研究许可，ai-toolkit 格式未测试其他加载器。

<a id="n04"></a>

### N04 Krea 2 Lumen「流明」v1.0

适用方向：人物插画、光影｜在提示中指定逆光经过的物体和落点

美术风格方向：半写实二次元、逆光｜按作者描述，深色暗部衬发缘和透光层次

**作者分享**　贝果Official · [Krea 2 Lumen「流明」v1.0 发布](https://www.bilibili.com/video/BV1RgUdzXETe/)，bilibili，12 月 21 日 07:37。按作者描述，该画风 LoRA 结合清晰线条、色块与较深暗部，强调发缘轮廓光、树影光斑和薄纱透光。作者提示可把光从哪边来、穿过什么、落在哪里写清楚。

**公开条件**　作者说明基于 Krea 2 Raw 微调，无需触发词。单独使用建议 1.0，叠加其他画风 LoRA 建议 0.6–0.8。示范工作流按简介使用 RedCraft Krea 2 Edition v2.2 INT8、Euler / simple、10 步、CFG 1。两组均为作者建议或示范说明，未经本库验证。P1 共 64 秒，字幕需会话，主媒体与同响应备用返回 403／567，未观看画面或取得工作流与权重。

<a id="n05"></a>

### N05 Krea 2 人像皮肤的三次平滑

适用方向：人像、采样精修｜检查面部重绘、全图二采和放大是否叠加

设计思路：皮肤纹理｜先看主图毛孔，再判断哪一段修整真正必要

**作者分享**　gmanski · [Krea 2 skin looks plastic?](https://civitai.com/articles/41950)，Civitai，12 月 22 日 01:37。作者认为 FaceDetailer、全图低降噪精修和插值放大可能逐段抹平细节，建议先在 400% 局部看主图，再决定是否增加处理。文章的观察基于作者所述 Krea 2 RAW 加 turbo 0.6、20 步等条件。

**作者建议**　去掉全图二采，单次采样采用 res_2s / beta、20 步、CFG 1。脸部面积很小时才考虑 FaceDetailer，建议降噪 0.30–0.40。作者称 0.45–0.55 可能抹平毛孔并移动痣，0.6 以上可能重画脸部，再按素材选择一次放大并最后加颗粒。作者提到的脸部占比约 15% 属其经验范围。未取得该文比较图的逐图配方，不把这些阈值视作普遍规律。

<a id="n06"></a>

### N06 Model Breeder v2.6 合并与烘焙

适用方向：模型合并、兼容排错｜查看 Krea 2、Anima 和 Z-Image 的合并条件

**作者分享**　ParadiseLAB · [Model Breeder v2.6](https://civitai.com/articles/41909)，Civitai，12 月 21 日 12:16。v2.6 在 SD 1.5、SDXL、Illustrious 之外新增 Krea 2、Z-Image、Anima 合并与 LoRA 烘焙。文章称新模型按 IN、B01–B18、OUT 分块，结果保存为 BF16，最多可加入 12 个分别设置权重的 LoRA。

**作者给出的范围**　只支持新模型的单个 safetensors 文件，不接分片目录。文章称混合模型类型和 scaled-fp8 文件会被拒绝。示例以 Krea 2 Turbo 为底、LoRA 大约 0.3–0.5 开始。作者明确表示 v2.6 使用按真实代码构建的小型模型验证，尚未在完整 12.9B Krea 2 权重上验证。未下载附件或执行合并。

<a id="n07"></a>

### N07 IsoLift 等距图的法线与相对高度

适用方向：游戏素材、光照｜为固定相机角度的等距精灵准备重光照信息

设计思路：材质复用｜保留原始颜色与轮廓，另预测法线和高度图

**作者分享**　GelerCAT · [IsoLift H1 step 28921](https://huggingface.co/GelerCAT/IsoLift/blob/18889e8d037de97e09d657aece7b71f958d1b493/README.md)，Hugging Face，12 月 22 日 02:06 更新。IsoLift 为可见的等距像素素材预测相机空间法线和相对高度，可供渲染器重新布光。发布的 H1 step 28921 是包含编码器、几何网络和解码器的单文件模型，需专用推理代码，不能直接当文生图流水线载入。

**使用条件**　训练视角为正交投影、方位 45°、俯角 30°。模型不接收相机参数，也不修正透视。作者指出俯视、透视及其他俯角，包括标准等距的约 35.26°，可能导致法线和高度不可靠。未读取或验证例图。

<a id="n08"></a>

### N08 iris-360 Dev 全景生成

适用方向：场景设计、全景｜从文字或多张照片组织 360° 等距柱状画面

设计思路：环绕空间｜把方向提示和多张参考合成一张可环视的场景

**作者分享**　speridlabs · [iris-360](https://huggingface.co/speridlabs/iris-360/blob/062d32569f5299e904003916be7141e9cce19244/README.md)，Hugging Face，12 月 22 日 01:49 更新。模型卡描述 9B 方案可使用文字、照片或二者生成 3200×1600 的等距柱状全景，Dev 基于 FLUX.2-klein-base-9B。文档示例还将前方和左侧两张图片作为输入，或以文字补充参考照片之外的空间。

**公开条件**　作者列出的 dev 变体为 50 步，另有 fast 与 base 变体。许可证为作者的非商业开放权重条款，具体权限以原卡为准。文中有多模型比较，基于作者选择的提示集和硬件。本库只读模型卡，未观看全景、下载权重或验证接缝。

<a id="n09"></a>

### N09 Anima 的多种适配器加载器

适用方向：LoRA、兼容排错｜分开调整 LoRA 与 ReFT，识别特殊适配器文件

**作者分享**　sorryhyun · [Anima Adapter / FeRA / Soft-Token Loaders](https://github.com/sorryhyun/ComfyUI-Anima_lora-Adapter/blob/d428a0b4e67dff52d9c09d87d9d2befb48693fbb/README.md)，GitHub，12 月 21 日 21:10。节点包针对 Anima 训练出的干预组件，按 MODEL 连接多个加载器。Adapter Loader 检查 safetensors 的键并分别处理 LoRA / HydraLoRA 和 ReFT，`strength_lora` 为 0 可关闭前两者并保留 ReFT，`strength_reft` 为 0 则只关闭 ReFT。

**条件与限制**　作者说明 `fa2_fp16` 需要其训练项目的 sm_120 FlashAttention 构建，否则该选项不起作用。Soft Tokens Loader 使用另一种带 `tokens` 与 `t_offsets.weight` 的文件。旧 Postfix Loader 已移除，历史工作流应核对其依赖。这里只读文档，未安装、加载或验证数值兼容。

<a id="n10"></a>

### N10 Sena404 画师串投稿第 44 期

适用方向：画风搭配、人物插画｜跟进 Anima 画师串系列的新投稿

美术风格方向：画风资源分享｜按作者标题，本期继续展示 Anima 画师串

**作者分享**　Sena404 · [anima画师串第四十四期](https://www.bilibili.com/video/BV1t3UfzSE71/)，bilibili，12 月 21 日 18:17:51。接续[第 43 期](../2026-12-19/README.md#sena404)，本次 UID 画师关键词页 30 条及 Sena404 站内搜索均见该投稿。P1 54 秒，简介为 `-`。

**读取状态**　UID 无关键词投稿请求返回 NetworkException，不能推断作者没有其他新投稿。zh-CN 字幕需登录，主媒体与同响应唯一备用均返回 403／567。画师名称、片内编号、转义括号与权重未读取。系列画面仍核至投稿 35／片内 45，36–44 期待补。

<a id="n11"></a>

### N11 MOSS SnapRef PRE1 多参考角色图

适用方向：人物插画、参考图｜按姿势、衣装和背景组织多张角色参考

设计思路：角色保持｜让参考图负责人物特征，提示词交代新的场景

**作者分享**　L_L_L_ · [MOSS SnapRef PRE1 v1.0](https://civitai.com/models/3089807?modelVersionId=3526532)，Civitai，12 月 21 日 14:06 发布。作者将 MOSS-Image 与 ArcAnima / 0ppxnhximxr 的 SnapRef Moss PRE1 结合，接收最多四张角色参考图，尝试用提示描述新姿势、衣服、背景和构图。工作流设置了动画与写实提示切换，作者提醒底模会明显改变画风。

**公开范围与限制**　作者称配置面向 12 GB 显存，但不保证所有设备运行。资源包说明只包含工作流 JSON，节点和模型权重各遵循原作者许可。只读版本页说明，未下载 JSON、看例图或确认每图参考权重。版本讨论接口返回 404。

## 来源覆盖与检索记录

云端环境等待就绪，`pwd` 返回 `/workspace/comfyui_collected-skills`。远端 main 最新规范与现有记录经 GitHub 连接器读取，本地两站只读脚本与深读脚本的 Git blob SHA 和远端一致。Python 环境复用 aiotieba 4.8.2 与 bilibili-api-python 17.4.2。本地原有未提交文件保留。各列表是抽样，不代表条条全文阅读。

| 平台／吧名 | 实际入口或查询 | 读取范围 | 结果／限制 |
|---|---|---|---|
| 百度贴吧 · stablediffusion | aiotieba CREATE 1–2 页 | 30＋30 条，第一页 14 条在 21 日 03:58 之后，第二页无窗内新增，页尾到 18 日 17:13。另读 7 个候选主楼与可见回复 | 本次候选主要为求助、无文字配方的图片分享与短讨论，未选独立教程。带空格的 stable diffusion 返回 28 条，实际吧名均为 stable，排除。未核网页重定向链 |
| 百度贴吧 · comfyui | 独立查 CREATE 1–2 页 | 27＋25 条，窗内 1 条，页尾到 11 日 00:51。读取 1 个候选 | 本次候选为会员选择提问，未收录。未读附件、图片与楼中楼 |
| 贴吧全站 | 工作流分享、LoRA 画师、提示词教程、MOSS、Anima、模型经验、构图控制、LoKr、Noob2、Krea2、多人物、深度姿态、H3 编辑 | 13 组按 tid 去重 191 条，两吧合计 25 条 | 全站搜索作补充，按吧名及首楼筛选。关键词结果不代表历史全集，未启用备用工具 |
| bilibili | pubdate 搜 ComfyUI 教程、模型、Anima、LoRA 画风、提示词、姿态深度、工作流、LoKr、多人物、采样精修、MOSS、画师串、Ideogram、配方、Illustrious、Krea2、NoobAI、H3、自动提示和 Qwen 编辑 | 34 页，按 BV 去重 605 条，窗内 75 条。对 5 条候选读完整简介、分 P 和 zh-CN 字幕状态，4 条短视频请求媒体 | N04、N10。5 次字幕提示未配置会话，4 条媒体的主地址和同一响应唯一备用均为 403／567。未看视频画面、执行 OCR／ASR 或读评论 |
| bilibili · Sena404 | UID 341674866 无词、画师关键词与站内 Sena404 搜索 | 无词 uploader 返回 NetworkException；画师关键词 30 条、站内搜索 20 条 | 第 44 期已定位见 N10。不能由关键词查询推断其他投稿没有新增，画面水位保留 |
| Reddit · r/StableDiffusion | new 网页、new.json、RSS、周内 workflow 搜索及公开周索引 | 网页为通用空壳，JSON 403、RSS 404。另依索引请求 20 个具体帖 | 个帖返回空壳或人机验证，未读原帖正文。外部线索见下 |
| Reddit · r/comfyui | 独立查相同入口及该版周索引 | 网页空壳、JSON 403、RSS 429，另请求 20 个具体帖 | 个帖返回人机验证。两版从 [12 月 7 日可读记录](../2026-12-07/README.md#来源覆盖与检索记录)保留中断时段 |
| Hugging Face | 文生图新建／更新、图生图更新；Anima、Illustrious、NoobAI、ControlNet、LoKr、Krea2、MOSS、Ideogram、Qwen、image-edit | 主列表 80／90／50，十组各 20；追加 7 个模型卡及固定 revision | N01–03、N07–08。读取 README、部分工作流及 4 张公开示范。未下载模型或核验实际推理 |
| GitHub | 20 日 20:00 UTC 起，ComfyUI workflow、prompt、Anima LoRA、MOSS、Krea2、Illustrious LoKr、NoobAI、VAE、pose、生图工作流、sampler、depth、画师串及 multi character | 13 组有结果，1 组未取得结果，按仓库去重 80 项。选读 12 份 README 与关联工作流 | N09。Illustrious LoKr 搜索组合为零命中。其他仓库未逐一读全文 |
| Civitai 社区／论坛 | 新文章、模型、LoRA、工作流、Checkpoint、作品、Community Posts，另查 LoKr、artist、Anima、Illustrious、NoobAI、MOSS、pose、depth、sampler、upscale | 文章 2 页 120 条、读 7 篇正文。模型 8 页 400 条、LoRA 8 页 480 条、工作流 2 页 120 条、Checkpoint 2 页 100 条，作品 8 页 399 条。另读 SnapRef 精确版本和模型说明 | N05、N06、N11。SnapRef 讨论接口 404，其他版本评论未逐一检查。作品列表只翻至 22 日 03:22 左右，保留 17 日以来旧缺口。列表命中不代表逐图读取配方 |
| 其他来源 | note 的 ComfyUI 新着入口 | 只读列表页，未取具体文章正文 | 未计新增分享 |

### Reddit 转引待核

[lethanhson9901 的 StableDiffusion 索引](https://github.com/lethanhson9901/repo-dashboard/blob/869abd7d3ad5a17162da8e052639719719f23fbd/src/data/reddit/community_news/StableDiffusion.json)列出 [MOSSFET VAE 比较](https://reddit.com/r/StableDiffusion/comments/1ymopxi/mossfet_vae_replacement_for_mossimage/)和 [Qwen-Image 2.1 LoRA](https://reddit.com/r/StableDiffusion/comments/1ymforz/loras_for_qwenimage_21_one_for_quality_one_for/)。[该作者的 comfyui 索引](https://github.com/lethanhson9901/repo-dashboard/blob/869abd7d3ad5a17162da8e052639719719f23fbd/src/data/reddit/community_news/comfyui.json)列出 [Ideogram 4.6 换脸流程](https://reddit.com/r/comfyui/comments/1ylcldy/ideogram_46_face_swap_in_comfyui_without_a_lora/)及 [MiniMax H3 场景参考](https://reddit.com/r/comfyui/comments/1ymqh6u/minimax_h3_image_workflow_how_i_use_google_earth/)。另检索 [flyryan 的公开订阅](https://github.com/flyryan/ai-news-aggregator/blob/main/web/data/feeds/reddit-100.xml)。原帖未读通，未计入分享数。

## 后续关注与更正

- UID 无词投稿列表仍从 [19 日可读水位](../2026-12-19/README.md#sena404)补查。投稿 36–44 的画师名、转义括号、权重和片内编号仍待核对原画面。
- Civitai 作品流继续补 17 日以来的缺页与版本讨论。Reddit 两版按各自原站可读位置续查，不将聚合索引算作原站覆盖。
- N01 的示范筛选方法、N03 的逐字符完整性、N04 的原视频与实际权重、N11 的工作流参数均待原作者资料补充。原始链接暂未判定失效。

[返回总索引](../../每日检索可速查总结.md)
