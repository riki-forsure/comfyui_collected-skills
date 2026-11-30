# 2026-12-01 每日生图社区发现

- **北京时间与时间窗**：12 月 1 日 04:00 启动，站内列表约 04:03 起查，承接 11 月 30 日约 04:02 的水位。按首楼、视频发布时间和精确版本筛选；日期除另注均为北京时间。
- **检索类型**：无具体差距要求的每日广泛发现。
- **执行状态**：精选 11 项。两贴吧 CREATE 数据可读，Sena404 投稿页受限后以关键词和单条视频补读。Reddit 原生最新列表、B 站指定字幕、部分 Civitai 评论及配置受限。阅读、视觉取样详见下文。编译／加载、原样复跑／偏离复现、实际成图和收益验证未执行，用户认可未记录。
- 感谢分享教程、图例和工作流的作者及上游维护者。正文是本库整理与学习备注，请回原文阅读完整内容、使用条件与更新。

## 今日值得阅读

Krea 2 像素教程把等距视角放在首轮，第二轮才转素材，并展示三种不同结果。两份线稿 ONNX 转换明确了灰度、尺寸和补边约定。四方位照片环景教程、五视角角色参考以及 MOSS 框景提示卡提供了三种组织空间与参考的方式。另收录浮世绘 LoRA、按调用次数对照的 H3 采样、低显存 Anima 讨论、提示词节点、商品去褶和 Sena404 新一期。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 教程／像素素材 | [Ink creature to pixel sprite in two steps on Krea 2](#n01) | 像素素材、构图控制｜先定等距视角与轮廓，再转成像素素材 | 设计思路：等距视角、两段转绘｜首轮定视角和结构，第二轮处理像素化 | AriaMaiven · [Civitai 原文](https://civitai.com/articles/40205) | 同一作者用三只生物回顾二段式做法与失败示范。 | 正文、3 组对照图和 LoRA 版本页；未得逐图元数据。 |
| 采样实践 | [Self-Refining Sampler：MiniMax H3 Image 的 Predict-and-Perturb](#n02) | 采样精修、细节表现｜用相同模型调用次数比较高噪段精修 | 设计思路：细节表现｜比较高噪段回看对网纱、珠饰和阴影的影响 | VelvetHorizon／FlashMind Sampler Lab · [Civitai 原文](https://civitai.com/articles/40194) · [方法来源论文](https://arxiv.org/abs/2601.18577) | 对比同为 8 次调用的采样路线，说明细部和暗部各有变化。 | 正文、公开设置与附件名称，未取得代码、未视读示例图。 |
| Krea 2 工作流 | [PulpTheory Krea2 Tutorial #3：五视角角色参考](#n03) | 角色一致性、参考图控制｜用五张角色角度图引导新场景构图 | 设计思路：角色参考、场景变化｜把角色角度图与服装场景文字分开给定 | PulpTheory · [Civitai v1.0](https://civitai.com/models/3069696?modelVersionId=3496071) | 把多图参考批次送入 Krea2 Image Edit Rebalance，留出场景文字。 | 版本说明、1 张成图及 1 张节点截图；JSON、ZIP、逐图配方未取得。 |
| 风格适配器 | [TBI Ukiyo-e v1.0：Z-Image 浮世绘 LoRA](#n04) | 画风／LoRA 搭配、场景插画｜参考版画线条与浅色纸面表现不同题材 | 美术风格方向：浮世绘、木版画｜细描边配平涂、靛蓝朱红和带留边的暖纸色 | The Brihaspati Infotech／mrinaltbi · [Hugging Face 固定模型卡](https://huggingface.co/mrinaltbi/tbi-ukiyoe-z-image-lora/blob/8dd9616be1cd8540e7a290993ed14063ab7aca41/README.md) | Z-Image 原版的画风 LoRA，作者同时提供古典和现代题材示范。 | 模型卡、文件清单及 3 张示范图已读；未取得独立复现。 |
| 模型导出／线稿 | [MangaLineExtraction 与 Informative Drawings Anime 的 ONNX 导出](#n05) | 漫画线稿、兼容排错｜按灰度和尺寸约定接入两种线稿前处理 | — | hironow · [MangaLineExtraction 固定卡](https://huggingface.co/hironow/MangaLineExtraction-ONNX/blob/2cf818fd73462c67c9e5d2c2b338723e98aa29b1/README.md) · [Informative Drawings 固定卡](https://huggingface.co/hironow/informative-drawings-anime-ONNX/blob/a692615551d9dcadc11cc5ad755846b767cb506a/README.md) | 漫画去网点和照片转线稿两路输入不同，模型卡标清补边及整图要求。 | 两份固定卡、权重和哈希清单；实图效果与运行兼容性未验证。 |
| 提示词组织节点 | [ComfyUI-PromptUINode：内嵌 WeiLin 的双向编辑器](#n06) | 提示词组织、自动化工作流｜在同一节点保存正负文本并连接下游 | — | Jianmiao · [固定提交说明](https://github.com/Jianmiao/ComfyUI-PromptUINode/blob/287d3378115138043aa44c19f0a12f4f74ed46d5/README.md) · [WeiLin 上游](https://github.com/weilin9999/WeiLin-ComfyUI-prompt-all-in-one) | 用上游页面编辑正负提示，序列化并按需输出条件。 | 固定 README 与依赖说明；未加载或核验插件行为。 |
| 环景／多视角工作流 | [Good Start：四方位环境照、角色多视角和环景片段](#n07) | 多视角、角色构图、自动化工作流｜用四方位照片构建可放置角色的环景 | 设计思路：场景环接、角色落地｜先查接缝和地平线，再对齐脚底与阴影 | o0ANARKY0o · [Reddit 原帖与手册](https://www.reddit.com/r/comfyui/comments/1y9hx5m/i_would_love_to_share_my_workflow_with_you_guys/) · [作者链接的工作流文件](https://drive.google.com/file/d/1MfrR9oYksQW2vsFgq4V6-lFFzDX4TVHU/view) | 以一张角色和四个方位的场景图为输入，分预览、角色融合和视频阶段。 | 主帖手册与作者链接的整份 JSON 可读；分支未执行，视频未视读。 |
| 低显存工作流／讨论 | [4GB-VRAM Anima Turbo 4S INT8 v1.0 与速度取舍](#n08) | 资源选型、采样精修｜查四步量化的组件及提示遵循讨论 | — | gamevalley123259 · [Civitai v1.0](https://civitai.com/models/3069781?modelVersionId=3496213) · 公子炔🍁及回帖者 · [stablediffusion 吧独立讨论](https://tieba.baidu.com/p/11243480379) | 作者给出低显存量化配置，贴吧另有对提示细节与画风的经验反馈。 | 版本正文、附件索引及贴吧 15 楼；未取得配置文件或同条件对照。 |
| 商品图教程 | [【ComfyUI】衬衫商品图去褶并抠图](#n09) | 商品图修整、抠图｜减轻衣物折痕并回查结构和面料纹理 | 设计思路：材质保留、裁图｜分开控制去褶范围与边缘，保留款式识别点 | Mr数据杨 · [B 站原视频](https://www.bilibili.com/video/BV1BV1XzVEAj/) | 按前襟与袖口修褶，检查领口、纽扣和面料，再导出透明 PNG。 | 完整简介、P1 12 帧、中英 OCR 和界面人工核对，平台字幕需登录。 |
| 提示词与构图视频 | [提示词分享｜mossimage-难以置信，我竟追逐着太阳](#n10) | 提示词组织、构图与光影｜参考前景框景、视线和光线的描述顺序 | 设计思路：框景、光影提示｜用前景留口、手部动作和光束限定叙事 | 陆奇-记录 · [B 站原视频](https://www.bilibili.com/video/BV1t61RzYE3i/) | 用中英提示卡展示书架框景、景别、视线和光照的写法。 | 完整简介为空，P1 12 帧、中英 OCR 与指定画面核读。 |
| 画师标签／系列增量 | [Sena404 Anima 画师串投稿第 35 期／片内第 45 期](#n11) | 人物插画、画风搭配｜查看曲线体块与高对比服装光影的处理 | 美术风格方向：二次元人物、强反差色面｜收腰与圆润体块，亮眼和布褶高光清楚 | Sena404，画师署名嘉神ヒロタカ · [B 站原视频](https://www.bilibili.com/video/BV1kt19zXEXk/) | 本期标签 @kagami hirotaka，分享该标签下的 Anima 人物画风样本。 | 完整简介、P1 12 张样本帧、中英 OCR，片头标签及期号已核。 |

## 当日分享

<a id="n01"></a>

### Ink creature to pixel sprite in two steps on Krea 2

**适用方向：像素素材、构图控制｜先定等距视角与轮廓，再转成像素素材**

**设计思路：等距视角、两段转绘｜首轮定视角和结构，第二轮处理像素化**

- 原作者与原文：AriaMaiven · [Civitai 原文](https://civitai.com/articles/40205)
- 11 月 30 日 12:13 发布。原作者在 Civitai 生成器里制作三只原创生物。第一步用 Krea 2 Turbo 同时指定生物特征和俯视等距构图，第二步将结果带入 Krea 2 Raw 编辑，保留生物身份描述并转为整身像素素材。
- 作者公开设置：Turbo 为 1:1、8 步、CFG 1、Tinta Bestiary 1.0、Sint Isometric 0.75。Raw 为 30 步、CFG 3.5、Sint Pixel 0.75。三个触发词为 `tintasint`、`sintiso`、`sintpixel`。本次核到 Krea 对应的公开版本为 [Tinta Bestiary](https://civitai.com/models/3047205?modelVersionId=3464426)、[Sint Isometric](https://civitai.com/models/3054567?modelVersionId=3474384)和 [Sint Pixel](https://civitai.com/models/3050706?modelVersionId=3469260)，原文未将这些版本 ID 逐一绑定到每张图。种子、实际分辨率和逐图负向未知。
- 作者反馈：俯视角与干净像素各达到 2／3，直立蛙近正面，后置等距布局四次均未改变甲虫视角。本库实看[灯笼甲虫](https://civitai.com/images/150664892)、[风箱蛙](https://civitai.com/images/150664893)、[茶壶龟](https://civitai.com/images/150664894)三组并排图。像素版甲虫缩成居中小图，蛙保留腰带和黄铜嘴，龟的蓝花有简化、头部改成较大的绿垫状色块。
- 本库学习备注：在第一次生成里锁定视角和辨识度，像素化时回查小脸、装饰和裁切位置。比较限同一作者的三组示范，未复核跨模型收益。

<a id="n02"></a>

### Self-Refining Sampler：MiniMax H3 Image 的 Predict-and-Perturb

**适用方向：采样精修、细节表现｜用相同模型调用次数比较高噪段精修**

**设计思路：细节表现｜比较高噪段回看对网纱、珠饰和阴影的影响**

- 原作者与原文：VelvetHorizon／FlashMind Sampler Lab · [Civitai 原文](https://civitai.com/articles/40194) · [方法来源论文](https://arxiv.org/abs/2601.18577)
- 11 月 30 日 09:57 发布。原作者给 MiniMax H3 Image 改写 Predict-and-Perturb 思路，在最初的纯噪声步之后，对仍处高噪的早期步反复预测和重加同幅度的新噪声，再用 Euler 前进。作者公布的 4 步调度有 8 次模型调用，6 步调度有 14 次，步数字段与真实调用次数要分别读。
- 作者对照用相同提示、相同种子、H3 Image INT8、3584×4096、CFG 1。四步版加四次回看，和 LCM、Euler、SA solver、ER SDE 的 8 步结果均用 8 次调用，作者报 67–73 秒。按作者描述，四步版面纱和珠饰较齐整，深阴影也减弱。硬件、种子字面值与完整正负未取得。
- 读取范围：文章列出采样器及两种调度，附件清单文件名带 `fm_lab_`，正文用 `fm_pnp` 一组名称。未读下载内容或逐图实值。本库未评图，保留作者对网纱、皮肤和对比度的表述。

<a id="n03"></a>

### PulpTheory Krea2 Tutorial #3：五视角角色参考

**适用方向：角色一致性、参考图控制｜用五张角色角度图引导新场景构图**

**设计思路：角色参考、场景变化｜把角色角度图与服装场景文字分开给定**

- 原作者与原文：PulpTheory · [Civitai v1.0](https://civitai.com/models/3069696?modelVersionId=3496071)
- 11 月 30 日 22:16 发布。原教程把五张参考照送入 Batch Image Referencing，配合 Krea2 Image Edit Rebalance 改变场景和构图。作者提供插画人物 Frankie Day 和摄影人物 Morgan 两组参考，每组五视角，示范可另叠选用风格 LoRA，作者称六张展示图共用工作流设置、未加角色 LoRA。
- 作者开放两个入口，工作流 `PulpTheory_Krea2_Batch_Reference_Flow_Tutorial_3.json`、参考包 `PulpTheory Krea2 Reference Batch Kit.zip`。页面说 ZIP 包含十张参考、人像 POV 提示和说明。JSON 下载请求返回 Civitai 登录页，ZIP 内容未读。逐图提示、种子、实际基座文件和强度未知。
- 本库实看[咖啡馆近景](https://civitai.com/images/150705516)和[节点全图](https://civitai.com/images/150705773)。咖啡馆本例是侧向窗光下手持杯子、看向画外微笑的半身照片，图中织物与室内暗背景区分清楚。该观察限一张成图，未据此判断角色一致性或稳定画风。查询到 3 个版本作品记录，生成 meta 为空。

<a id="n04"></a>

### TBI Ukiyo-e v1.0：Z-Image 浮世绘 LoRA

**适用方向：画风／LoRA 搭配、场景插画｜参考版画线条与浅色纸面表现不同题材**

**美术风格方向：浮世绘、木版画｜细描边配平涂、靛蓝朱红和带留边的暖纸色**

- 原作者与原文：The Brihaspati Infotech／mrinaltbi · [Hugging Face 固定模型卡](https://huggingface.co/mrinaltbi/tbi-ukiyoe-z-image-lora/blob/8dd9616be1cd8540e7a290993ed14063ab7aca41/README.md)
- 11 月 30 日 23:07 创建，23:19 更新。原作者将日本木版画的描边、平面色区和纸色做成 Z-Image 风格 LoRA，模型卡标 Apache-2.0，称训练用 CC0 博物馆藏品。目标底模明确为 Tongyi-MAI/Z-Image，公开演示走 Diffusers／PEFT。原文无其它 Z-Image 变体或 ComfyUI 节点的兼容结论。
- 触发短语 `tbi_ukiyoe style Japanese woodblock print`。作者列出的画廊示范为 50 步、guidance 4.0，多数 1024²，歌舞伎例为 832×1216。原文同种子前后对照另用 768²、30 步、guidance 4.0。两组设置分别保留，示范逐图种子与记录未知。
- 本库实看[歌舞伎近像](https://huggingface.co/mrinaltbi/tbi-ukiyoe-z-image-lora/blob/8dd9616be1cd8540e7a290993ed14063ab7aca41/images/kabuki_portrait.jpg)、[雨桥](https://huggingface.co/mrinaltbi/tbi-ukiyoe-z-image-lora/blob/8dd9616be1cd8540e7a290993ed14063ab7aca41/images/rainy_bridge.jpg)和[列车过富士山](https://huggingface.co/mrinaltbi/tbi-ukiyoe-z-image-lora/blob/8dd9616be1cd8540e7a290993ed14063ab7aca41/images/bullet_train.jpg)。三例可见平整色块、细线及偏暖底纸。雨线斜穿桥景。歌舞伎本例以粗黑斜眉、瞪视、皱鼻线和露齿夸张表情，仅有近像范围的造型依据。

<a id="n05"></a>

### MangaLineExtraction 与 Informative Drawings Anime 的 ONNX 导出

**适用方向：漫画线稿、兼容排错｜按灰度和尺寸约定接入两种线稿前处理**

- 原作者与原文：hironow · [MangaLineExtraction 固定卡](https://huggingface.co/hironow/MangaLineExtraction-ONNX/blob/2cf818fd73462c67c9e5d2c2b338723e98aa29b1/README.md) · [Informative Drawings 固定卡](https://huggingface.co/hironow/informative-drawings-anime-ONNX/blob/a692615551d9dcadc11cc5ad755846b767cb506a/README.md)
- 12 月 1 日 02:30 至 02:41 出现两份导出。原作者追溯 MangaLineExtraction 至 ljsabc 等人的 `erika.pth` v1（上游提交 `88e757abf6cd0c43da7a04048590216fd9b38d6b`）。目标是抽出漫画结构线与去除网点。输入为 float32 `[1,1,H,W]` 灰度、0–255，长宽补到 16 的倍数，白填充在调用侧做。导出的 fp16 版本仍用 float32 I/O。
- Informative Drawings 路线面向照片或绘图，输入 float32 `[1,3,H,W]` RGB 0–1，输出一通道，白为 1。作者说明实例归一化受画幅影响，建议整图。两份卡都标 MIT，分别列出了源权重、导出哈希和转换限制。
- 证据范围：两份模型卡及元数据。Manga 的作者误差对照使用合成笔画等输入，真实漫画页面结果待查。未下载 ONNX 或重新计算整文件哈希，ComfyUI 接入节点及版本未知。

<a id="n06"></a>

### ComfyUI-PromptUINode：内嵌 WeiLin 的双向编辑器

**适用方向：提示词组织、自动化工作流｜在同一节点保存正负文本并连接下游**

- 原作者与原文：Jianmiao · [固定提交说明](https://github.com/Jianmiao/ComfyUI-PromptUINode/blob/287d3378115138043aa44c19f0a12f4f74ed46d5/README.md) · [WeiLin 上游](https://github.com/weilin9999/WeiLin-ComfyUI-prompt-all-in-one)
- 12 月 1 日 00:10 的提交。Jianmiao 把 WeiLin Prompt All In One 面板嵌进节点，沿用原页面的通信协议，将正向与反向提示双向同步并保存到工作流。作者说明多个节点分别存储，文字可用于后续文本节点，连接 CLIP 才走对应的正负 CONDITIONING。
- 作者在 ComfyUI 0.3.x 新版前端节点 API 开发和测试，依赖同级安装的 WeiLin 插件，两个项目都标 MIT。上游面板页面结构改动可能影响节点高度测量，翻译和 LLM 配置由上游管理。读取了项目说明和固定提交，未取得其他版本上的运行记录。

<a id="n07"></a>

### Good Start：四方位环境照、角色多视角和环景片段

**适用方向：多视角、角色构图、自动化工作流｜用四方位照片构建可放置角色的环景**

**设计思路：场景环接、角色落地｜先查接缝和地平线，再对齐脚底与阴影**

- 原作者与原文：o0ANARKY0o · [Reddit 原帖与手册](https://www.reddit.com/r/comfyui/comments/1y9hx5m/i_would_love_to_share_my_workflow_with_you_guys/) · [作者链接的工作流文件](https://drive.google.com/file/d/1MfrR9oYksQW2vsFgq4V6-lFFzDX4TVHU/view)
- 原帖在本轮读取时显示当日相对时间，未取得绝对发布时戳。作者手册以 “Good Start v1.0” 标示，输入一张原创角色图和同一地点 0／90／180／270 度四张照片，天空图可选。先从四照补中间环境视角，再做角色转面、把人放入环景和输出角色走动或空景等片段。
- 手册公布的默认包括接缝混合宽 256 px、落地线 4950、角色比例 0.88，并指定 3360×5024 供放置计算。作者写 MiniMax-H3-Image、MiniMax-H3、Qwen3.5 与 H3 Turbo LoRA 等资源，要求文件名照工作流填写。作者建议在合成前检查环景地平线，分段确认脚落地、光向一致和走路参考，最后再跑各视频段。
- 原帖附件实际文件名为 `goodstart_v11.5_extras.json`（2,347,650 字节），其 UI schema 为 0.4。已读主面板、环境／角度组、角色摆放组和首尾帧说明，文件名与手册保留各自标记。未从图中恢复所有生效分支、实际生成参数或逐段结果，也未将此 JSON 转载入库。

<a id="n08"></a>

### 4GB-VRAM Anima Turbo 4S INT8 v1.0 与速度取舍

**适用方向：资源选型、采样精修｜查四步量化的组件及提示遵循讨论**

- 原作者与原文：gamevalley123259 · [Civitai v1.0](https://civitai.com/models/3069781?modelVersionId=3496213) · 公子炔🍁及回帖者 · [stablediffusion 吧独立讨论](https://tieba.baidu.com/p/11243480379)
- 12 月 1 日 00:28 发布。Civitai 作者分享 Anima Turbo v1.1 四步 INT8 ConvRot 文生图工作流。组件为 `anima-turbo-v1.1-4s-int8-convrot.safetensors`、`qwen_3_06b_base.safetensors`、`qwen_image_vae.safetensors`。作者推荐 er_sde／simple、4 步、CFG 1，提到 4 GB 显存机型将分辨率控制到约 1 MP 并搭配 16 GB 系统内存。实际最低显存、向下兼容与逐图参数未验证。
- 独立贴吧原帖 11 月 30 日 10:57 发布，公子炔🍁提到自己感到 Turbo 更快。可读回复提到细节词可能遗漏、画风趋同，也有回帖要求同变量配对。楼内未核定 Civitai 所选 INT8 ConvRot 版本，故保留为 Anima Turbo 速度取舍的讨论。原分享没有可引用的同机倍率，帖子标题的“三倍”留在原帖语境。
- 读取范围：Civitai 版本正文与一个例图元数据记录，逐图生成 meta 为空。公开 JSON 下载入口返回登录页，未读 JSON 和例图。贴吧读 15 楼文字，未读取图或楼中楼全量。

<a id="n09"></a>

### 【ComfyUI】衬衫商品图去褶并抠图

**适用方向：商品图修整、抠图｜减轻衣物折痕并回查结构和面料纹理**

**设计思路：材质保留、裁图｜分开控制去褶范围与边缘，保留款式识别点**

- 原作者与原文：Mr数据杨 · [B 站原视频](https://www.bilibili.com/video/BV1BV1XzVEAj/)
- 11 月 30 日 21:44 发布。原作者给一张棉麻衬衫平铺照减轻前襟和袖口折痕，指定保留领线、口袋、纽扣和纹理，另做抠图输出 PNG。本库实看开头输入和输出并排，深褶成片减少，领线和中部纽扣仍见，观察限这张衬衫。
- 画面显示 FLUX.1 Kontext Dev FP8 路线，去皱权重名尾部可读 `remove wrinkles_V2.safetensors`、强度 1.50。节点 20 的画面显示 20 步、CFG 1.0、euler／simple、denoise 1.00。这些是片中可辨的界面设置，LoRA 完整文件名、实际输出种子、精确抠图参数和全配置未知。
- 读取范围：P1 100 秒、短边 480、约 9 秒一帧含片尾共 12 帧。SDK 主媒体地址 567，备用成功。指定 zh-CN 字幕需登录，未作 ASR。

<a id="n10"></a>

### 提示词分享｜mossimage-难以置信，我竟追逐着太阳

**适用方向：提示词组织、构图与光影｜参考前景框景、视线和光线的描述顺序**

**设计思路：框景、光影提示｜用前景留口、手部动作和光束限定叙事**

- 原作者与原文：陆奇-记录 · [B 站原视频](https://www.bilibili.com/video/BV1t61RzYE3i/)
- 11 月 30 日 23:58 发布。原作者以 MOSS Image 为标题，穿插插画和多张中英提示卡。本库读到书架卡用双层木架构造前景，两侧摆书、中心留空，指定画面中人物的手部动作、下视及透过高窗的光束。对照另一卡，作者从竖构图和侧脸景别起笔，再写暖轮廓光、暗背景和粗画布肌理。可参考将空间、动作和光质分开表达。
- 本库看过片中侧脸暖灯、室外与雪夜等多个插画样本。本轮抽样看到的是卡片与示范的不同时间点，未确认书架卡的同图输出。完整参数界面、MOSS 检查点、负向条件和种子未取得。原文卡保留在视频，本库用中文概述。
- 读取范围：P1 45 秒、短边 480、约每 4 秒一帧含片尾共 12 帧。SDK 首媒体地址 567，备用成功。指定 zh-CN 字幕需登录，未作 ASR。

<a id="n11"></a>

### Sena404 Anima 画师串投稿第 35 期／片内第 45 期

**适用方向：人物插画、画风搭配｜查看曲线体块与高对比服装光影的处理**

**美术风格方向：二次元人物、强反差色面｜收腰与圆润体块，亮眼和布褶高光清楚**

- 原作者与原文：Sena404，画师署名嘉神ヒロタカ · [B 站原视频](https://www.bilibili.com/video/BV1kt19zXEXk/)
- 11 月 30 日 18:16:06 发布。Sena404 的投稿标题为第三十五期。片头标“第 45 期”和“20 图实测”，字面标签人工核为 `@kagami hirotaka`（两词间为空格）。上一期见[11 月 29 日归档](../2026-11-29/README.md#n09)，历次记录见[本库系列索引](../2026-11-09/notes/Sena404画师串与相关分享.md)。
- 本库实看片头冬装、绿色服装角色、黑裙和近景卡。多例人物有收腰及饱满的躯干体块，轮廓线清楚，服装用较大的暗面和尖亮褶边塑形；近景常见大虹膜、尖圆下颌及小鼻口。冬装单例是正面收肩、平静直视，冷光与黄褐围巾相对；另有侧身回望与夸张笑眼的角色示范，表情和衣着各随该图。作者将体型和高饱和对比作为点评，以上视觉概括限所看画面。
- 读取范围：UID 投稿接口报 NetworkException，关键词定位并读完整简介（只有短横）和 P1 54 秒。按 5 秒取样及末帧共 12 帧，本地视频实际短边 480。SDK 脚本在 OCR 阶段外层超时，已对保留帧补做三张中英 OCR 并人工核关键卡，未再次下载媒体。指定 zh-CN 需登录。未逐张核片头所述 20 例，未取得完整正负提示、Anima 精确检查点、逐图资源权重和种子。

## 来源覆盖与检索记录

| 平台 | 实际覆盖 | 结果与边界 |
|---|---|---|
| 百度贴吧 stablediffusion | aiotieba 4.8.2 CREATE 第 1 页 30 条，去置顶后最晚 12 月 1 日 03:15，页末 11 月 28 日 19:54，跨过上次水位。带空格 stable diffusion 查询实回 stable，26 条，该吧首个非置顶条目为 2 月 9 日。 | 全站最新“工作流 提示词”“模型 LoRA”“教程 分享”各查 1 页，29／28／27 条，有其他贴吧和旧帖。按 tid 去重，核楼主首楼后读 [Anima Turbo](https://tieba.baidu.com/p/11243480379)15 楼、[MOSS 换种子](https://tieba.baidu.com/p/11244809955)3 楼、[Krea 2 角色主体](https://tieba.baidu.com/p/11243449599)3 楼和[默认工作流不出图](https://tieba.baidu.com/p/11245930064)首楼。Turbo 作为 N08 的独立讨论。MOSS 回复仅给 LoRA／二采方向，角色帖提及附加标签，实际示范和资源版本未核。 |
| 百度贴吧 comfyui | CREATE 第 1 页 30 条，去置顶后最晚 12 月 1 日 00:15，页末 11 月 26 日 15:06，已跨过水位，结果吧名 comfyui。 | 读 [漫画线稿上色](https://tieba.baidu.com/p/11244878708)和[管理器安装问题](https://tieba.baidu.com/p/11245069211)首楼。前者记录作者用 Qwen-Image-Edit-2511、MOSS、Krea 2 路线遇到色差或添背景，未核版本配对和图；后者仅得现象。本范围无独立入选，未启动 Astron。 |
| bilibili 广泛发现 | SDK 17.4.2 pubdate，“ComfyUI 教程”第 1–8 页共 160 原始条目，11 月 29 日 13:43 至 11 月 30 日 23:22，跨上次水位。“生图 模型”“Anima 生图”“LoRA 画风”“AI生图 提示词”“ComfyUI 姿态 深度”各查第 1 页 20 条。姿态深度该页无窗口内命中。 | 按 BV 去重。N09、N10 已读简介及抽帧；另读 [Qwen-Image-HD 解读](https://www.bilibili.com/video/BV1Zi19zjEJj/)、[Integral 论文解读](https://www.bilibili.com/video/BV13T19zTEoP/)、[Pixaroma 无缝图案中文视频](https://www.bilibili.com/video/BV1351dzgET6/)及 [Taco 广告译介](https://www.bilibili.com/video/BV1uT1QzbE9P/)简介和分 P 信息。后两者 737／1235 秒，媒体未全量取得。无缝图案 zh-CN 字幕需登录，[Pixaroma 原帖](https://www.reddit.com/r/comfyui/comments/1y4h114/how_to_make_seamless_patterns_in_comfyui_fabric/)正文称可做同边检查、重复预览和四个模型家族，按原分享历史日期留在覆盖。 |
| bilibili Sena404 | UID 341674866 最新投稿 NetworkException，使用 SDK pubdate 查“Sena404 anima 画师串”第 1 页 20 条，10 月 20 日至 11 月 30 日，页首命中投稿 35。 | 已查[新一期](https://www.bilibili.com/video/BV1kt19zXEXk/)完整简介、P1 抽帧和 OCR，经人工核到片内第 45 期。上一日已收录水位是投稿 34／片内 44。投稿完整列表今天未取得。 |
| Reddit | r/StableDiffusion newest 50、r/comfyui newest 30 的原生 JSON 均 403。网页 newest 可开旧缓存，抓取时间分别约两周和两天前。随后做类别词、模型名及日期交叉检索。 | 打开 Good Start、[商品九宫格试验](https://www.reddit.com/r/comfyui/comments/1y9518z/built_a_3x3_gird_for_product_image_workflow_in/)、[工作流拆分与组开关](https://www.reddit.com/r/comfyui/comments/1y9cv4d/keep_one_big_comfyui_workflow_or_split_it_into/)和 [H3 到 DaVinci 实践](https://www.reddit.com/r/comfyui/comments/1y98y74/local_16gb_vram_rtx_5060_ti_pipeline_minimax_h3/)主帖正文及可见回复。已核 Good Start 的附文件，其他帖未取得对应配置与媒体，未获完整最新评论。 |
| Hugging Face | 文生图按更新取 70、按创建取 35，图生图按更新取 35。Anima、Illustrious、NoobAI 各 15。 | 读固定版浮世绘模型卡及示范、两份线稿 ONNX 卡，另读 [Hayai Inpaint Nano](https://huggingface.co/JustANormalTinkerer/hayai-inpaint-nano/blob/1c7158b15a0ff089c0c45e95e944323987530238/README.md)、[CodecOPSD-H3-Image](https://huggingface.co/HikariDawn/CodecOPSD-H3-Image/blob/7e5fbd64c7687b7fdf02c7af190e0833102428b8/README.md)、Chitra-Tiny 的训练状态卡等。模型列表含镜像、未发布卡与误命中。 |
| GitHub | 工作流更新 25 项，提示词与节点返回 17 项，LoRA 更新取 20 项。 | 核 PromptUINode、[Auto-LoRA-Loader 固定版](https://github.com/datenklo/Auto-LORA-Loader/blob/0b9ce1a59950435e01c227e734be30c243025c47/README.md)、[Moyun-Anima v2](https://github.com/Howard0524/Moyun-Anima/releases/tag/v2)及[墨池 Mochi](https://github.com/bosen12/danbooru_tag_mochi)的项目说明或版本入口。保留 LoRA 热度排序属于工具规则，无效果含义。 |
| Civitai 文章／讨论 | Newest 30 篇。读两篇入选教程和 [KARLA 人像清单](https://civitai.com/articles/40249)、[Creator Hub 0.17.2](https://civitai.com/articles/40212)、[FIBO 2.0 编辑体验](https://civitai.com/articles/40096)、[Garty’s Architect v1.2.0](https://civitai.com/articles/40234)等正文。 | 像素教程的 3 幅并排图已看，逐图生成 meta 未取得，文章显示 1 条评论，回复正文未读。PNP 的代码附件及逐图配置未取得。 |
| Civitai 模型、工作流、作品 | 最新模型 40、工作流 20。查五图角色参考、Anima 四步、[KREA Studio REPAIR](https://civitai.com/models/3069837?modelVersionId=3496317)、[Illustrious／Pony V26.1](https://civitai.com/models/2189190?modelVersionId=3495813)、[Anima DeltaMix v9](https://civitai.com/models/2896329?modelVersionId=3496239)、[BBox Studio v1.9](https://civitai.com/models/3047619?modelVersionId=3495355)等版本。 | 角色参考、四步 Anima 和 BBox 独立查询分别取到 3／1／1 个作品记录，生成 meta 为空；其余所查询的风格或合并版作品返回空列表。实际看五图教程的成图及节点截图各一。三个配置下载请求实际返回登录页。BBox v1.9 的画布工具栏更新保留在版本入口，[旧版用法](../2026-11-14/README.md#n04)可回查。 |
| 其他来源 | ComfyUI 官方论坛 latest.json 返回 200，首条为[安装求助](https://forum.comfy.org/t/cant-install-comfy/4933)，其余见更早的 LTX 等主题。note.com 的 ComfyUI 最新搜索返回 403。 | 官方论坛可查列表，本范围无入选。 |

## 后续关注与更正

- Sena404 收录推进至[投稿第 35 期](#n11)／片内第 45 期。UID 入口恢复后继续核关键词以外的投稿。
- Good Start 的原帖手册和 JSON 有不同版本标记，后续只在作者说明变更后更新。Krea 五图参考与 Anima 四步工作流待补可读配置和同条件样本。
- PNP 保留真实模型调用次数、暗部差异及代码附件缺口。漫画线稿工具如有实际页面对照可补读。
