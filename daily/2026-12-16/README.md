# 2026-12-16 每日生图社区发现

- **北京日期与时间**　2026 年 12 月 16 日 04:00–04:10 检索、阅读与核对。下文时间均为北京时间，另标时区的除外。
- **检索类型**　每日广泛发现，无指定差距或主动专题。
- **执行状态**　部分受限，精选 13 项。两贴吧、bilibili、Hugging Face、GitHub、Civitai 与 note 取得具体资料。Reddit 原帖、B 站字幕和媒体、Civitai 部分版本讨论受限。
- **覆盖时间窗**　从[上期](../2026-12-15/README.md)12 月 15 日 04:04 起重叠检索，旧材料随新教程标明实际日期。Reddit 单独保留未补区间。[分站记录](#来源覆盖与检索记录)列明分页和读取限制。

感谢社区作者分享实践、工作流与例图。请循署名链接阅读原文、核对许可并支持作者。文中的中文转述、用途和美术标注均由本库整理。短引与配置字段保留原意，未取得的设置未知，未自行补值。本轮仅阅读，未安装节点、编译或加载模型、原样复跑、偏离复现、成图或验证收益，未记录用户认可。

## 今日值得阅读

- [flyfront 的 Alba v2](https://civitai.com/models/2983890?modelVersionId=3518328)有两张同种子的冷暖夜景。对照发缘、衣料与表情，再看五张图的实际解码配置。
- [TensorBananas 的印刷教程](https://civitai.com/articles/41410)用两款 LoRA 分别处理黑白涂色页和模切贴纸，原图能核对触发词、采样器和种子。
- [ausboss 的旋转扩图](https://huggingface.co/ausboss/Ideogram-4.6-Dev-Outpaint-LoRA/blob/1fb7552918bda61011bc810abbeeb591382b5841/README.md)展示了补灰角之后、原图回贴之前的样子，适合判断边缘是怎样接起来的。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 特化模型 | [FFF_ANIMA-Alba v2.0](#n01) | 人物插画、画风选型｜对照 Anima 全量微调的日夜配色与表情 | 美术风格方向：细线、柔和明暗、亮瞳｜轻薄发丝围住短尖下颌，暗衣靠色光分层 | flyfront · [Civitai v2.0](https://civitai.com/models/2983890?modelVersionId=3518328) · [HF 模型卡](https://huggingface.co/flyfront/FFF_ANIMA-Alba/blob/03058451c1ddf17d8991ce1780384ea3c99f7a9e/README.md) | 同种子看两种夜景，另看动态和双人例 | 两端说明、五图与 PNG 参数 |
| 印刷与 LoRA | [Krea 2 Turbo 涂色页和贴纸 v1.0](#n02) | 线稿、印刷素材｜区分涂色页留白与模切贴纸外轮廓的写法 | 设计思路：轮廓、负空间｜涂色页减少灰面和排线，贴纸用粗白边分隔独立元素 | TensorBananas · [教程](https://civitai.com/articles/41410) · [涂色页](https://civitai.com/models/3083644?modelVersionId=3517086) · [贴纸](https://civitai.com/models/3083903?modelVersionId=3517521) | 同样的采样设置，轮廓用途不同 | 教程、版本、四张作者原图与配置 |
| 扩图与工作流 | [Ideogram 4.6 Dev 旋转补边 LoRA](#n03) | 扩图、编辑保真｜用纯灰标记新增画布，再把原区域贴回 | 设计思路：画外延伸、边界衔接｜先让模型续画街面和倒影，再用遮罩保护原图 | ausboss · [模型卡](https://huggingface.co/ausboss/Ideogram-4.6-Dev-Outpaint-LoRA/blob/1fb7552918bda61011bc810abbeeb591382b5841/README.md) · [工作流](https://huggingface.co/ausboss/Ideogram-4.6-Dev-Outpaint-LoRA/blob/1fb7552918bda61011bc810abbeeb591382b5841/workflows/ideogram-4.6-dev-rotate-outpaint.json) | 原始扩图和回贴合成分开看 | 模型卡、JSON 子图与两组比较图 |
| 角色设计 | [Ideogram 4.6 Character Sheet Designer v0.10.0](#n04) | 多视图、人物比例｜从一张清楚的单人正面图安排左右侧与背面 | 设计思路：分组构图、非对称细节｜头像和全身分开生成，左右侧分别画再核对服饰 | ukr8b3g201 · [Civitai 版本](https://civitai.com/models/3083780?modelVersionId=3517288) · ukr8b3g-cmyk · [GitHub v0.10.0](https://github.com/ukr8b3g-cmyk/ComfyUI-Ideogram-46-Character-Sheet-Designer/blob/v0.10.0/README.md) | 区分布局预览和实际送入的参考图 | 说明、示例 JSON、两张发布图 |
| 人物构图 | [从 85 mm 改写到站位与景别](#n05) | 镜头构图、提示词组织｜分别说明人物占幅、相机站位和背景层次 | 设计思路：景别、空间压缩｜先写画面收到哪里，再用可见背景交代距离 | archiprompts · [85mm Is a Number. Distance Is the Picture.](https://civitai.com/articles/40918) | 看四组焦段与六档景别的不同结果 | 文章正文，未核图 |
| 采样精修 | [MOSS-Image-Base Turbo 夜景排查](#n06) | 夜景、采样精修｜把低噪段调度、二次采样和放大锁色分开看 | 设计思路：夜景明暗、细节修整｜先修暗部灰雾与高光，再把影调传给放大流程 | 课秋雨 · [MOSS-Image-Base Turbo 夜景过白发灰？四步排查 + 1K→2K→4K 实测工作流](https://www.bilibili.com/video/BV15SUgz8EPL/) | 基础出图与二次精修使用不同模型分支 | 完整简介、两份项目说明，未取画面 |
| 提示词管理 | [异常浏览器 v1.68 的模型词包](#n07) | LoRA 搭配、提示词管理｜切换服装或模型时只替换该组触发词与权重 | 设计思路：词组分工｜角色服装词跟随模型切换，保留场景和共用描述 | 屑魔女的炼金失败手札 · [在 ComfyUI 里换 LoRA 忘删旧词总是串画风？不用往画布塞新节点，我直接给单个模型绑上了「词包」](https://www.bilibili.com/video/BV1VAUKzLE5v/) | 同一角色可维护多组可替换描述 | 完整简介与章节，未核画面 |
| 标签补全 | [ComfyUI Danbooru Autocomplete 中文支持](#n08) | 自动补全、中文检索｜在原生提示框查中文并插入英文标签 | — | 夏咲稟 · [我的comfyui自动补全插件加入中文支持了](https://tieba.baidu.com/p/11295213559) · Schabe-Antimonfeld · [GitHub 固定说明](https://github.com/Schabe-Antimonfeld/comfyui-danbooru-autocomplete/blob/92da851a1024a4799238dc3484868b6bd13293c5/README.md) | 中文本地查，英文联网失败可回退 | 首楼、提交和 README |
| 数据制作 | [从一张原画扩充两轮 Anima 角色素材](#n09) | 角色 LoRA、训练集｜先补齐视角，再用新姿势稀释固定动作 | 设计思路：转面、姿态变化｜第一轮保留服设转视角，第二轮改动作和表情 | 靠靠213 · [自己研究了一套训练集制作法，大伙来讨论一下正误](https://tieba.baidu.com/p/11295788183) | 避免把放大工作流添出的细节教回模型 | 读首楼和五条回帖 |
| 训练经验 | [五位原创角色的筛图与标注](#n10) | 角色一致性、训练集｜对照基准图筛选素材，再检查角色是否记住瞳色 | 设计思路：固定特征、表情变化｜用基准图核对轮廓与衣背，试图时暂不写发色瞳色 | ムラさめさんち · [無料サービスを組み合わせて自キャラ5人分のLoRAを作った話](https://note.com/murasame3chi/n/n1b8081ab9970) | 从实际错标找到训练前的检查点 | note 日文正文，未核训练文件 |
| 解码研究 | [Anima NoVAE Pixel Decoder V1](#n11) | 解码、兼容排错｜辨认 Anima 2B 文生图直接解码的适用边界 | — | NekoPatsu · [Anima NoVAE Pixel Decoder (V1)](https://huggingface.co/NekoPatsu/Anima-NoVAE-PixelDecoder/blob/10f83f3e89897a5e46959e4abc5885bd507ffdcb/README.md) | 文生图的末层读出与图生图编码分开判断 | 模型卡及作者评测，ComfyUI 仍为 Beta |
| 人工精修 | [ComfyUI External Editor](#n12) | 人工精修、工作流｜在本机用 GIMP 或 Krita 改完临时图再续跑 | — | Diffussy · [Civitai 教程](https://civitai.com/articles/41444) · diffussy69 · [GitHub 说明](https://github.com/diffussy69/ComfyUI-External-Editor/blob/4e80cb95e443d87ecb002e23fe3fea349838883e/README.md) | 确认写回临时 PNG，注意队列暂停 | 正文与固定提交文档 |
| 社区问答 | [从原图找回工作流的条件](#n13) | 元数据、工作流排错｜先判断手里是否有保留工作流信息的原始图片 | — | 6699m · [comfyui 吧《图片反推》](https://tieba.baidu.com/p/11295468108) · [stablediffusion 吧同题](https://tieba.baidu.com/p/11295469024) | 两个吧的同一提问合并收录 | 两首楼及共五条回帖 |

## 当日分享

<a id="n01"></a>

### N01 FFF_ANIMA-Alba v2.0

适用方向：人物插画、画风选型｜对照 Anima 全量微调的日夜配色与表情

美术风格方向：细线、柔和明暗、亮瞳｜轻薄发丝围住短尖下颌，暗衣靠色光分层

**作者分享**　flyfront 从与 v1 相同的基座重训《FFF_ANIMA-Alba》。按作者描述，v2 色调偏冷、更中性，默认淡红晕减少，同种子也会换画面。重做训练集时压低暖光倾向，补写发色和姿势，1,578 张图训练 6,939 步后，又用 826 步增加小区域的损失权重。

**原文与条件**　flyfront · [Civitai v2.0](https://civitai.com/models/2983890?modelVersionId=3518328) · [HF 模型卡](https://huggingface.co/flyfront/FFF_ANIMA-Alba/blob/03058451c1ddf17d8991ce1780384ea3c99f7a9e/README.md)。Hugging Face 卡于 12 月 15 日 00:48 更新，Civitai 版本发布于 20:28。模型卡标注 CircleStone Labs 非商用许可。作者建议 `@fyfnt` 只写一次，放开头或末尾品质词旁，ER SDE 或 Euler，25–30 步，CFG 4，Shift 3，1536 方图。另需 Anima 文本编码器与 VAE。

**本库看图**　[圣诞灯](https://civitai.com/images/152278656)与[霓虹雨夜](https://civitai.com/images/152278648)都是短发上半身正视，脸颊略圆，下颌短而收尖，眉线细，眼睛占脸宽的比例较大，鼻口用笔很轻。前者指尖靠颊，笑时微露齿，红毛衣的扭花和暖色散景清楚。后者嘴线收平，蓝粉两侧轮廓光把深色衣帽从夜景里分出来。

[跳跃](https://huggingface.co/flyfront/FFF_ANIMA-Alba/blob/03058451c1ddf17d8991ce1780384ea3c99f7a9e/samples/v2_jump.png)本例肩窄、腰短，双臂上举，屈膝后小腿向后折，裙褶向外散开。[伸手](https://huggingface.co/flyfront/FFF_ANIMA-Alba/blob/03058451c1ddf17d8991ce1780384ea3c99f7a9e/samples/v2_knight.png)用前伸手掌拉开纵深。[咖啡桌双人](https://huggingface.co/flyfront/FFF_ANIMA-Alba/blob/03058451c1ddf17d8991ce1780384ea3c99f7a9e/samples/v2_cafe_duo.png)两人侧坐相对，深衣和围巾映在亮窗前，杯口和手指把视线引向桌心。取景有裁切和透视，不推算固定头身。

**五张原图实值**　`neo-2.34`，ER SDE／Normal，25 步，CFG 4，Shift 3，CPU RNG，`OOO_Anima_VAE_v3.5` 与 `qwen_3_06b_base`。竖幅 1344×1792，双人例 1792×1344。跳跃 seed 864213570，其余 1590237468。PNG 的 Model hash 为 `da149ef5f2`，与 Civitai BF16 文件的 AutoV2 和 HF 公布的文件 SHA-256 前十位相符。未下载权重验算。两张夜景的负面均含 `embarrassed`，不能把面部表现单独归因于训练。

<a id="n02"></a>

### N02 Krea 2 Turbo 涂色页和贴纸 v1.0

适用方向：线稿、印刷素材｜区分涂色页留白与模切贴纸外轮廓的写法

设计思路：轮廓、负空间｜涂色页减少灰面和排线，贴纸用粗白边分隔独立元素

**作者分享**　《Printable Coloring Pages and Sticker Sheets with Krea 2: A Quick Guide》把两种打印任务放在一起讲。涂色页用 `c0l0rbook page`，主体居中，灰块太多时补 `bold outlines, no shading`。密度过大可把权重降到约 0.8。贴纸用 `st1ck3r`，点名 3–6 种物件，加 `die-cut stickers, thick white border`，准备给裁切机用时建议纯白背景。

**原文与条件**　TensorBananas · [教程](https://civitai.com/articles/41410) · [涂色页](https://civitai.com/models/3083644?modelVersionId=3517086) · [贴纸](https://civitai.com/models/3083903?modelVersionId=3517521)。Civitai 教程 12 月 15 日 12:52 发布，所引 Krea2 Coloring Book Pages 和 Krea2 Sticker Sheets 均为 v1.0，分别于 14 日 21:50、15 日 05:02 发布。作者用 Krea 2 RAW 训练，musubi-tuner、768 px、rank／alpha 32、1,600 步，出图建议用 Turbo。遵循 Krea 2 Community License。

**本库看图与原图配置**　[飞碟 3212](https://civitai.com/images/152251078)把仙人掌与飞碟分到上下两层。[机甲 3203](https://civitai.com/images/152251075)关节线多，仍有成块白面，正向明确排除灰调和排线。两者用 `Krea2_ColoringBook_v1.safetensors`。[猫咪 5000](https://civitai.com/images/152212867)有多只近似睡姿，[太空 5001](https://civitai.com/images/152212865)把火箭、星球、宇航员和星星分散排列。两张贴纸用 `Krea2_StickerSheets_v1.safetensors`，实际背景分别为浅灰和浅蓝。链接数字为 seed。

四张 PNG 均为 `krea2_turbo_fp8.safetensors`、`qwen3vl_4b_fp8_scaled.safetensors`、`qwen_image_vae.safetensors`，仅模型侧挂对应 LoRA 0.9，1024×1024，Euler／simple，8 步，CFG 1，denoise 1，负向走 ConditioningZeroOut。未验证印刷或裁切。

<a id="n03"></a>

### N03 Ideogram 4.6 Dev 旋转补边 LoRA

适用方向：扩图、编辑保真｜用纯灰标记新增画布，再把原区域贴回

设计思路：画外延伸、边界衔接｜先让模型续画街面和倒影，再用遮罩保护原图

**作者分享**　《Ideogram 4.6 Dev Outpaint LoRA》用纯灰 `#808080` 表示要续画的区域，适合扩边和旋转后补角。指令开头为 `Outpaint the image: replace the solid gray areas with a seamless continuation of the scene, keeping the existing picture unchanged.` 后面可加一句说明新区域应有什么。重要人脸应完整留在原图内。

**原文与配置**　ausboss · [模型卡](https://huggingface.co/ausboss/Ideogram-4.6-Dev-Outpaint-LoRA/blob/1fb7552918bda61011bc810abbeeb591382b5841/README.md) · [工作流](https://huggingface.co/ausboss/Ideogram-4.6-Dev-Outpaint-LoRA/blob/1fb7552918bda61011bc810abbeeb591382b5841/workflows/ideogram-4.6-dev-rotate-outpaint.json)，Hugging Face，12 月 15 日 08:01 更新，非商用许可。`ideogram-4.6-dev-outpaint.safetensors` 为 rank 32、第 2,500 步权重。作者建议模型侧 0.5、约 1–1.5 MP。公开 JSON 的填边节点设 1.4 MP、尺寸按 32 对齐，初始旋转和四边扩展为 0。参考图保留分辨率，采样子图为 seed 42、Euler、Ideogram4Scheduler 12 步，μ 1.25、标准差 2.25、alpha 0.25。Snapback 使用填边遮罩，阈值 255、模糊 0、羽化 24。

**本库看图**　[普通扩边](https://huggingface.co/ausboss/Ideogram-4.6-Dev-Outpaint-LoRA/blob/1fb7552918bda61011bc810abbeeb591382b5841/comparison.jpg)的夜街和树廊例中，未挂载列均留有灰块，0.5 列向外续出建筑、湿路与两侧树干。[旋转 7°](https://huggingface.co/ausboss/Ideogram-4.6-Dev-Outpaint-LoRA/blob/1fb7552918bda61011bc810abbeeb591382b5841/rotation.jpg)例用 1.0，楼角之外补出灰天和积水倒影。作者标明这些比较图是回贴前结果。22 张测试中未挂载有 16 张的大半新增区域仍为灰色，挂载后为 0 张，这是作者统计，不能据此推断原区域像素不变。

<a id="n04"></a>

### N04 Ideogram 4.6 Character Sheet Designer v0.10.0

适用方向：多视图、人物比例｜从一张清楚的单人正面图安排左右侧与背面

设计思路：分组构图、非对称细节｜头像和全身分开生成，左右侧分别画再核对服饰

**作者分享**　可从 14 个视图中选取，也可排六种表情。四面转身预设分别画正、左右和背面，适合核对偏在一侧的饰物。Auto 会尽可能把肖像和全身分批处理。选择 Follow generation 且包含全身时，预览留在界面，布局图不送给模型。旧选择仍可用，但 Auto 的新分组可能改变同种子结果。

**原文与版本**　ukr8b3g201 · [Civitai 版本](https://civitai.com/models/3083780?modelVersionId=3517288) · ukr8b3g-cmyk · [GitHub v0.10.0](https://github.com/ukr8b3g-cmyk/ComfyUI-Ideogram-46-Character-Sheet-Designer/blob/v0.10.0/README.md)。Civitai《Ideogram 4.6 Character Sheet Designer ｜ 14 Views & Expressions ｜ ComfyUI Workflow》于 12 月 15 日 23:25 发布。与[此前 Anima／MOSS 版](../2026-12-03/README.md#n06)分别记录。需 Designer 节点与支持 Ideogram4Scheduler 和 ideogram4 编码类型的 ComfyUI，作者测试 0.48.0。

**公开配置与本库观察**　[六节点示例](https://github.com/ukr8b3g-cmyk/ComfyUI-Ideogram-46-Character-Sheet-Designer/blob/v0.10.0/example_workflows/Ideogram%204.6%20Character%20Sheet%20Designer.json)使用 Ideogram 4.6 INT8 ConvRot、Qwen3-VL 8B INT8 ConvRot 和 FLUX.2 VAE，选正／侧脸及正／侧／背全身。作者起步建议 Auto、Instruction JSON、12 步。[封面下栏](https://civitai.com/images/152278899)把四个全身和头部小格并置，[五视图](https://civitai.com/images/152290162)则把两个头像和三幅全身横排。这两图的具体参数未知。

<a id="n05"></a>

### N05 从 85 mm 改写到站位与景别

适用方向：镜头构图、提示词组织｜分别说明人物占幅、相机站位和背景层次

设计思路：景别、空间压缩｜先写画面收到哪里，再用可见背景交代距离

**作者分享**　同一房间、同一位 Luna、固定头肩取景，换 24、50、85、135 mm，作者报告四张相近，主要是虚化略变。接着把景别从阁楼全景推到手握杯子的细节，画面才逐步裁掉环境与面部。窗边示例还写明约两米外拍摄，背景压缩成柔暖色块，脸部比例自然。

**原文与本库学习备注**　archiprompts · [85mm Is a Number. Distance Is the Picture.](https://civitai.com/articles/40918)，Civitai，12 月 16 日 02:00。文中指向 Luna for Krea 2，实际底模文件、角色权重与种子未知。街道例同时改变焦段描述和距离，卧室例要求全景时差别又很小。可借鉴的是把人物占幅、相机位置和背景分别写清，不能从这些例子推出某个焦段数字在所有模型上都无效。与[上一期屋顶布光](../2026-12-15/README.md#n04)同作者、不同主题。

<a id="n06"></a>

### N06 MOSS-Image-Base Turbo 夜景排查

适用方向：夜景、采样精修｜把低噪段调度、二次采样和放大锁色分开看

设计思路：夜景明暗、细节修整｜先修暗部灰雾与高光，再把影调传给放大流程

**作者分享**　课秋雨 · [MOSS-Image-Base Turbo 夜景过白发灰？四步排查 + 1K→2K→4K 实测工作流](https://www.bilibili.com/video/BV15SUgz8EPL/)，bilibili，12 月 16 日 02:28，39 秒。作者把常规出图、精修和 4K 放大分开，先处理曝光再放大。以下是简介所列做法。

1. 用 MOSSTailDenseScheduler 替换 simple，10 步、shift 5.0、tail_power 1.4。原简介另列 ManualSigmas 的 11 个值。
2. 改用 `moss_image_base_int8_convrot.safetensors`，由 MOSSQuantLoRADelivery 的 speed 槽以 `packed_bf16` 挂 Turbo LoRA。
3. Lanczos 放大到约 2 MP 后卸掉 Turbo，基础模型配 SkipLayerGuidanceDiTSimple（single_layers 为 22，double_layers 为空）及 refine 预设，Euler／simple，9 步，CFG 3，denoise 0.35–0.375。
4. 影调处理后再接 MOSSGuidedFreqLock。作者给跳过第三步的备选做法是在送入 source_image 前用 gamma 0.90–0.95 轻压中灰。

**本库区分**　[加速项目说明](https://github.com/lepetitprince716-prog/comfyui-moss-accel/blob/27e0c23693aad6b81d44c29f333ad1b7d190e088/README.md)提到 packed_bf16 的精度取舍，[放大项目](https://github.com/lepetitprince716-prog/comfyui-moss-sr/blob/d443e2ae39d6f1adb00af50cd22e59c3c219b6a1/README.md)说明频率锁定。与[此前双阶段流程](../2026-11-26/README.md#n04)相比，本次重点是夜景的分支切换。视频具体节点版本、同图实值和对照画面未核，不能把整套变化归于单个调度器。

<a id="n07"></a>

### N07 异常浏览器 v1.68 的模型词包

适用方向：LoRA 搭配、提示词管理｜切换服装或模型时只替换该组触发词与权重

设计思路：词组分工｜角色服装词跟随模型切换，保留场景和共用描述

**作者分享**　屑魔女的炼金失败手札 · [在 ComfyUI 里换 LoRA 忘删旧词总是串画风？不用往画布塞新节点，我直接给单个模型绑上了「词包」](https://www.bilibili.com/video/BV1VAUKzLE5v/)，bilibili，12 月 15 日 20:00，148 秒。作者演示给 LoRA 或主模型绑定触发词与推荐权重，粉裙换黑裙时保留白围裙与场景词。切换 LoRA 时可一起更新词和节点强度，并以 Ctrl+Z 撤回。详情页可先预览外部资源的触发词，文件指纹不同时要求人工确认。

**本库学习备注**　值得参考的是把随模型替换的文字从整条提示中拆出来。作者说明 v1.68 使用合成数据演示，结果写入原生文本框和强度字段。没有取得演示文件，重叠词的删除规则和跨工作流表现未知。

<a id="n08"></a>

### N08 ComfyUI Danbooru Autocomplete 中文支持

适用方向：自动补全、中文检索｜在原生提示框查中文并插入英文标签

**作者分享**　夏咲稟 · [我的comfyui自动补全插件加入中文支持了](https://tieba.baidu.com/p/11295213559) · Schabe-Antimonfeld · [GitHub 固定说明](https://github.com/Schabe-Antimonfeld/comfyui-danbooru-autocomplete/blob/92da851a1024a4799238dc3484868b6bd13293c5/README.md)。stablediffusion 吧 12 月 15 日 12:15，原帖所链项目的[中文支持提交](https://github.com/Schabe-Antimonfeld/comfyui-danbooru-autocomplete/commit/92da851a1024a4799238dc3484868b6bd13293c5)为同日 11:44。输入法完成选字后，至少一个汉字或两个英文字符触发候选。比如搜「长发」，候选带译文，插入的只有 `long hair`。含汉字的查询留在本地，英文优先联网，失败可回退，插入时处理逗号、空格与括号转义。

**本库核对**　README 列举 CLIPTextEncode、SDXL 与 SDXLRefiner 提示框。内置词库取自 ffdkj 12 月 15 日快照 10ceab6，按原标签名精确匹配且 count ≥ 100，作者列出 56,083 条非空译文。与[昨天的 MOSS 词库适配层](../2026-12-15/README.md#n08)是不同项目，不共用计数。未实测补全。

<a id="n09"></a>

### N09 从一张原画扩充两轮 Anima 角色素材

适用方向：角色 LoRA、训练集｜先补齐视角，再用新姿势稀释固定动作

设计思路：转面、姿态变化｜第一轮保留服设转视角，第二轮改动作和表情

**作者分享**　靠靠213 · [自己研究了一套训练集制作法，大伙来讨论一下正误](https://tieba.baidu.com/p/11295788183)，stablediffusion 吧，12 月 15 日 15:20。首轮含原图共 12 张，以千问 2.1 或 2511 转侧面、斜面和背面，尽量固定表情与背景。困难的角度用原画与挑好的背面图作为 MiniMax H3 首尾帧，左右转身分别选帧。标注写出以后想换的姿势、视角、表情和场景。

第二轮用目标底模挂第一版 LoRA 文生图，补 12 张正面、中立和不同动作表情，再以共 24 张重训。作者特别提醒补图时关掉超分、细节滑块，以免新添的细节反复进入训练集。

**社区反馈与本库备注**　鸣濑白羽🌼提醒人工监督，楼主在 5 楼也承认手工筛图的优势。原文以 Anima 为例，描述由工具辅助整理、按步骤复查的做法。底模小版本、训练参数、数据和图像对照未取，12＋12 是当事人的分配方式。

<a id="n10"></a>

### N10 五位原创角色的筛图与标注

适用方向：角色一致性、训练集｜对照基准图筛选素材，再检查角色是否记住瞳色

设计思路：固定特征、表情变化｜用基准图核对轮廓与衣背，试图时暂不写发色瞳色

**作者分享**　ムラさめさんち · [無料サービスを組み合わせて自キャラ5人分のLoRAを作った話](https://note.com/murasame3chi/n/n1b8081ab9970)，note，12 月 16 日 02:04（日本时间 03:04）。作者以五位原创成人角色为例，建议准备约 40 张候选，分成 18 张全身、12 张表情、6 张视角变化与 4 张基准图。先看眼色、脸部轮廓、头身、背面发长与服装，再查重复和标注。实际遇过图里是裙子、说明却写成 `black shorts` 的情况。

**公开条件**　文中一份配置用 SDXL 的 Illustrious 系与 kohya-ss sd-scripts。五个角色最终都用 1,200 步的文件。作者先用 0.8 试正面站姿，不写发色和眼色，避免提示词代替 LoRA 给出答案。另介绍的 XL Lora Trainer 与本人所用笔记本不同。

**本库学习备注**　40 张是候选分配示例。与 N09 连读时可把基准图用于筛选新生成的姿势，两个作者没有做过共同对照。更详细的失败版比较留待作者后文。

<a id="n11"></a>

### N11 Anima NoVAE Pixel Decoder V1

适用方向：解码、兼容排错｜辨认 Anima 2B 文生图直接解码的适用边界

**作者分享**　NekoPatsu · [Anima NoVAE Pixel Decoder (V1)](https://huggingface.co/NekoPatsu/Anima-NoVAE-PixelDecoder/blob/10f83f3e89897a5e46959e4abc5885bd507ffdcb/README.md)，Hugging Face，12 月 15 日 09:41 建库、13:33 更新。受 [sorryhyun 的像素解码工作](../2026-11-20/README.md#n02)启发，作者另训 `anima_pid_basic.safetensors`，从 Anima 2B DiT 末步特征直接输出 RGB。ComfyUI 连接示意为 MODEL → Pixel Tap → KSampler → Pixel Decode → SaveImage。图生图和局部重绘的输入编码仍需标准 Wan／Qwen VAE。

**证据边界**　作者列出 anima_baseV10、anima_aestheticV11 及自家 Dynamic V2，指出重训 final_layer 的模型可能错位。1024 方图、ER SDE／simple、CFG 4、Shift 3 条件下，作者报告 20–50 步共 16 例相对常规 VAE 的 PSNR 33.27 dB、SSIM 0.9595。这衡量重建差异。作者标明 Forge-Neo 用过，ComfyUI Beta 未在实际环境测试。本库未验证显存、速度，也未确认与 N01 兼容。

<a id="n12"></a>

### N12 ComfyUI External Editor

适用方向：人工精修、工作流｜在本机用 GIMP 或 Krita 改完临时图再续跑

**作者分享**　Diffussy · [Civitai 教程](https://civitai.com/articles/41444) · diffussy69 · [GitHub 说明](https://github.com/diffussy69/ComfyUI-External-Editor/blob/4e80cb95e443d87ecb002e23fe3fea349838883e/README.md)。《ComfyUI External Editor》于 12 月 16 日 01:52 发布，对照 GitHub 01:43 的 README 提交。External Editor (Pause & Edit) 接收 IMAGE 或一批图片，暂停队列并让编辑器打开每帧的临时 PNG。修改后逐张覆盖 PNG，再点 Finalize Edit。仅保存 XCF 或 KRA 工程时，节点仍可能把原帧交给下一步。

**本库学习备注**　作者说默认等待 600 秒，改了尺寸会缩回原大小，队列在此期间阻塞。编辑器开在运行 ComfyUI 的机器上，作者明确不建议用于他人可访问的共享服务器。未运行节点。

<a id="n13"></a>

### N13 从原图找回工作流的条件

适用方向：元数据、工作流排错｜先判断手里是否有保留工作流信息的原始图片

**原帖与社区反馈**　6699m · [comfyui 吧《图片反推》](https://tieba.baidu.com/p/11295468108) · [stablediffusion 吧同题](https://tieba.baidu.com/p/11295469024)。12 月 15 日 13:35、13:36，楼主询问怎样查看出图的参数、环境、采样器与步数。comfyui 吧剑灵建议拖入图片。另一吧 2、3 楼补充，前提是原图里的元数据尚在。4 楼 mink9527 提醒可能另需私人 LoRA 或自定义节点。

**本库核对**　本次 N01 原图读到的是 `parameters` 文字，N02 原图读到的是 `prompt` 执行图。两者能核实的字段不同。即使能读出步数和文件名，也不说明能恢复可编辑画布、完整运行环境或私人权重。未操作拖图加载。

## 来源覆盖与检索记录

绑定环境从启动中转为就绪，终端实测 `pwd` 返回 `/workspace`。读取 main 的 `27b3d79` 版本和[上期记录](../2026-12-15/README.md)，用独立副本和已有依赖读取。下面的数量为本次实际取样，各查询有重叠。页末只说明翻页边界。

| 平台／吧名 | 实际入口或查询 | 检查时间与读取范围 | 结果／限制 |
|---|---|---|---|
| 贴吧 · stablediffusion | aiotieba 4.8.2，CREATE 1–2 页 | 04:00 起，30＋30 条，页末为 13 日 21:06、9 日 10:25 | 吧名确认为 stablediffusion。带空格的 stable diffusion 返回 stable 吧 26 条，排除。N08、N09、N13 |
| 贴吧 · comfyui | 单独读取 CREATE 1–2 页 | 04:00 起，25＋30 条，页末为 12 日 03:13、7 日 20:51 | 确认 comfyui 吧。N13 与另一吧同作者同题，保留两端回复 |
| 贴吧全站最新 | 工作流 分享、LoRA 画师、提示词 教程、MOSS、Anima、模型 经验、构图 控制、自动补全、Noob2 | 04:00–04:02，各返回 8、31、30、30、4、27、28、21、9 条 | 结合两吧按 tid 去重，回读 10 帖首楼及可见文字。没把 Noob2 的猜测当正式发布。未启动备用工具 |
| bilibili | SDK 17.4.2，按 pubdate 查 ComfyUI 教程 1–5 页、AI生图 提示词 1–3 页。另查生图模型、Anima、LoRA 画风、姿态深度、工作流分享、LoKr 训练、多人物构图、采样精修、MOSS Image、画师串、Ideogram 4.6、AI绘画配方各首页 | 04:00–04:03，去重 357 BV，窗内 117 条。取 11 条 info 的完整简介字段和分 P，其中两条简介空。主查询第 5、2 页已越过起点，教程第 4、5 页之间有日期跳跃 | 收录 N06、N07。9 条 zh-CN 字幕请求提示登录，无人工或 AI 字幕。8 条短视频按默认限制请求 P1，主地址及同一响应一个备用均遇 403／567，未取得帧、OCR、ASR、画面配方或视频评论 |
| Hugging Face | 文生图新建 80、修改 90，图生图修改 50。Anima、Illustrious、NoobAI、ControlNet、LoKr、Krea2、MOSS-Image、Ideogram 各 20 条 | 04:00–04:05，按 revision 取 16 个 README，14 个有实质文字，1 个仅许可头，1 个 404。另核公开 JSON 与示范图 | N01、N03、N11。未下载权重。Moody_Moss_Image 此次 README 404，不据此判断资源已删除 |
| GitHub | ComfyUI 加 workflow、LoRA、prompt、upscale、pose、sampling、depth、VAE，pushed ≥ 12 月 14 日 | 04:00–04:05，依次返回 25、25、25、25、11、9、4、6 项。追读相关仓库、版本提交、示例工作流，并分版检索 Reddit 引用 | N04、N06、N08、N12。跨站同一项目合并 |
| Civitai | 新文章、综合模型、工作流、LoRA、Checkpoint、帖子页、作品与模型版本讨论 | 04:00–04:05，文章 40 条中取 11 篇详情。四类资源列表分别 50、40、40、30，追 18 个版本，最新作品 30 条、9 组版本作品，择图核元数据 | N01、N02、N04、N05、N12。列表 meta 缺失时回看作者原图。6 个版本页可读，评论接口均返回 404，未证实评论内容。未据帖子页外框推断分享量 |
| Reddit · r/StableDiffusion | new、workflow 站内搜索、RSS、网页和具体帖 | 04:00–04:05，列表及搜索 JSON 403，RSS 404，网页无帖文列表，重访转引仍只得通用框架 | 原站受限，只作待核 |
| Reddit · r/comfyui | 单独查同类入口与原帖 | 04:00–04:05，JSON 403、RSS 429，网页无帖文列表，个帖未读到正文 | 原站受限，保留上次可读起点 |
| 补充来源 | [note 新着](https://note.com/search?q=ComfyUI&sort=new)、[Latent Space](https://latent.space/news/) | 04:01–04:05，日文候选 5 页，择读 2 篇，英文索引及 5 篇汇编检索引用 | N10。日文局部回贴文章的操作段付费，未采用。英文汇编命中既有线索 |

<a id="sena404"></a>

### Sena404 与受限视频

[系列记录](../2026-11-09/notes/Sena404画师串与相关分享.md)已登记至[投稿第 42 期](https://www.bilibili.com/video/BV1aRCRzKE1d/)。UID 341674866 最新页 30 条从 10 月 28 日到 12 月 14 日 18:20:08，页首仍为第 42 期，本页没有更新投稿。未重复拉取旧媒体，画面已核至投稿 35／片内 45，第 36–42 期继续待核。

另查谁家猫猫Gemini 的[多 LoRA 配方精选 Vol.1](https://www.bilibili.com/video/BV1HcCmzFEh9/)（12 月 15 日 08:00）。简介列出 seed 20261214 及 Krea 2 和 MOSS 的方案名称，画面与逐项权重未核，未把耗时表转成效果排名。伊羲的 [MOSS 插画资源分享](https://www.bilibili.com/video/BV1wYUMzYEu5/)长 902 秒，简介未定位到所需片段，字幕需登录，未下载整段。

### Reddit 转引待核

从 [12 月 7 日实际可读范围](../2026-12-07/README.md#来源覆盖与检索记录)接续。复查[13 日](../2026-12-13/README.md#reddit-转引待核)和[15 日](../2026-12-15/README.md#reddit-转引待核)各五条原帖，另查下列两条。均未读到原站正文，无法确认原帖时间、作者与社区结论，不计入分享数。

- [flyryan 的订阅记录](https://github.com/flyryan/ai-news-aggregator/blob/9cc8bf9ed3760e28153e9f8fb86f8624fe4553c1/web/data/feeds/reddit-100.xml)指向 [r/StableDiffusion 的 MOSS-Image-SFT Mini Turbo LoRA 讨论](https://reddit.com/r/StableDiffusion/comments/1yhjkg3/mossimagesft_mini_turbo_loras_12_gb_9_mb/)。
- [Emperiusm 的公开笔记](https://github.com/Emperiusm/skill_library/blob/50d7a9e1c4b73ead1213c675da917412e067e9c0/docs/scout-reports/have-vs-need-2026-12-10.md)指向 [r/comfyui 原帖 1yg6j2k](https://www.reddit.com/r/comfyui/comments/1yg6j2k/)。

## 后续关注与更正

- 补查两版 Reddit 与 Civitai 版本讨论，缺站和未读栏目不推进检索时间。B 站媒体恢复后，优先补 Sena404 第 36–42 期与多 LoRA 片中的字面组合。
- [昨日 N06](../2026-12-15/README.md#n06) 的 linoyts 两步 DMD2 [模型卡于 12 月 15 日 19:36 更新](https://huggingface.co/linoyts/Ideogram-4.6-dev-DMD2-2steps/blob/71a948e610c03e1945822c07a99b6876291c0327/README.md)。比对两版文字，新加同八条 Parti 提示经官方 Magic Prompt 改写为 JSON 后的比较组。上期原文组仍在，未核新比较图，不推断权重变化。
- 留意 N11 作者是否给出 ComfyUI 实机记录。若原作者修订资料或迁移链接，保留旧版本、日期及更正依据。

[返回总索引](../../每日检索可速查总结.md)
