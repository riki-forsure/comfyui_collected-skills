# 2026-12-04 每日生图社区发现

- **北京时间与时间窗**：12 月 4 日约 04:00 开始站内检索。承接 12 月 3 日约 03:55 的水位，以首楼、原帖及版本信息区分新增与旧资源更新。日期除另注均为北京时间。
- **检索类型**：无具体差距要求的每日广泛发现。
- **执行状态**：精选 9 项。两贴吧与 Sena404 投稿列表可读。Reddit 原生最新列表、B 站指定字幕及所尝试的公开媒体、部分 Civitai 评论与逐图配方受限。编译／加载、原样复跑／偏离复现、实际成图和收益验证未执行，用户认可未记录。
- 感谢各位社区作者、工具维护者和上游团队。以下为本库的中文整理及学习备注，完整说明与使用条件请回原文查看。

## 今日值得阅读

MOSS SFT 四步蒸馏到 60K，作者公开比较了 39K 与 60K 的亮度、纹理与文字结果。Qwen 多参考先命名、再按索引写编辑提示，给漏项保留人工覆盖。另收录 HaDeS 插画转照片、Ming 的 MLX 分层、Kandinsky 定尺寸放大、MOSS 加速对照、提示词积木、Penna 和卡通画风 LoRA。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 后训练更新 | [MOSS-Image SFT 四步蒸馏 LoRA 更新至 60K](#n01) | 采样精修、版本选型｜核对四步检查点的亮度与文字变化 | 设计思路：色调与纹理分评｜同噪声下分别比较纹理、暗部和招牌文字 | lvladikov／TimeTruth2490 · [固定模型卡](https://huggingface.co/lvladikov/MOSS-SFT-Distill-4step-LoRA/blob/6b1230836e749074698c3986aaea6dc58563ac85/README.md) · [Reddit 原帖](https://www.reddit.com/r/StableDiffusion/comments/1ybrub0/mossimage_sft_update_checkpoint_60k_4step/) | 新增 21,000 个训练样本，公开同条件 39K／60K 对照。 | 固定卡、检查点清单和两张三栏示范已读。 |
| 采样工作流 | [MOSS Image Acceleration Suite v2.0](#n02) | 采样精修、性能调优｜按模型调用次数比较快速采样与精修 | 设计思路：早期构图、后段精修｜在高噪阶段保留较强引导，分别检查细节 | ZoeJoe · [Civitai v2.0 原版](https://civitai.com/models/3072907?modelVersionId=3500854) | 公开多种无需新训练的采样预设，并列裸模和叠画风 LoRA 的数据。 | 版本正文、测试表、附件清单与两张例图预览；ZIP 未取。 |
| 图生图／自动提示 | [Qwen Image 2.1：多参考图自动命名和编辑提示](#n03) | 自动化工作流、多主体关系｜给参考图命名并按索引写编辑指令 | 设计思路：参考索引、语义校正｜先标注每张参考，再为漏写对象补名称 | Altruistic_Tax1317 · [Reddit 原帖](https://www.reddit.com/r/comfyui/comments/1ybwh14/qwen_image_21_automated_multireference_editing_in/) · [作者工作流](https://drive.google.com/file/d/1D5oSlJbskeYVrSv6_vYNXMu7G_xutwfU/view) | 输入一张底图和最多九张参考，两遍 TextGenerate 分别命名、写提示。 | 主帖与 UI JSON 已读；视频和逐图参数未核。 |
| 图像编辑 LoRA | [HaDeS MOSS Edit Anime2Photo SFT v0.1](#n04) | 参考图控制、照片转绘｜用深度和文字保留插画站位与造型 | 设计思路：形体与材质分工｜用深度锁构图，用文字指定肤色和材质 | DeVilDoNia · [固定模型卡](https://huggingface.co/DeVilDoNia/HaDeS-MOSS-Edit/blob/26f1d2e14b0f3316daab410c327ac7c50dde8a69/README.md) · [作者工作流](https://huggingface.co/DeVilDoNia/HaDeS-MOSS-Edit/blob/26f1d2e14b0f3316daab410c327ac7c50dde8a69/HaDeS_MOSS_Anime_to_Photo.json) | 原作者将插画深度、照片描述和编辑参考合并，再做低 denoise 二采。 | 模型卡、UI JSON 与四组作者拼图已读。 |
| 模型移植／分层 | [Ming-Image-0.2-Design-Layer 的 Apple Silicon MLX 量化](#n05) | 版面分层、资源选型｜把平面设计按对象拆成可编辑透明层 | 设计思路：层序与对象框｜用前后顺序和坐标框分别约束分层 | mlx-community／xocialize，基于 inclusionAI · [4-bit 固定卡](https://huggingface.co/mlx-community/Ming-Image-0.2-Design-Layer-4bit/blob/04efc48b8efc5132ec1e46eb24e1835a1077969e/README.md) · [8-bit 固定卡](https://huggingface.co/mlx-community/Ming-Image-0.2-Design-Layer-8bit/blob/5e6d232f5becebac2257fc9a54ca85acba02ba3c/README.md) | Swift／MLX 路线支持分层草案、对象框与角色部件拆分。 | 两份模型卡及量化和运行条件已读，未取模型及示例图。 |
| 提示词节点 | [ComfyUI-PromptBlocks：中英积木、上游锁定与语法整理](#n06) | 提示词组织、兼容排错｜拆分长提示并确认实际送入编码的文本 | — | MagnusLunar · [固定项目说明](https://github.com/MagnusLunar/ComfyUI-PromptBlocks/blob/a29cc0deac42563f880fead3ddf284fc2df008df/README.md) · [锁定提交](https://github.com/MagnusLunar/ComfyUI-PromptBlocks/commit/a29cc0deac42563f880fead3ddf284fc2df008df) | 给标签、长句和局部短语做编辑，并明确上游更新与锁定的区别。 | 项目说明与固定提交已读；界面行为未实测。 |
| 画风 LoRA | [Ukos style（Krea2）v1.0](#n07) | 画风／LoRA 搭配、角色插画｜参考清晰轮廓与夸张角色表情的画法 | 美术风格方向：卡通动物、平涂线稿｜细长耳尾、清晰外轮廓与少量色块突出表情 | someyoungguy69 · [Civitai v1.0](https://civitai.com/models/3072952?modelVersionId=3500928) | 作者将它用于卡通兔等题材，模型描述提供触发词。 | 版本页和两张展示已读；逐图生成 meta 为空。 |
| 超分工作流 | [Kandinsky ImageSR 2.0 Native Upscaler v2.0](#n08) | 采样精修、尺寸控制｜分别查目标边长放大和保尺寸细节增强 | — | d0z0z0d884，节点由 PedroMarinhoDev、Lepraz 等提供 · [Civitai v2.0](https://civitai.com/models/3072787?modelVersionId=3500681) | 第三方原生实现加目标尺寸包装，UI 给出尺寸与细节来源控制。 | 版本描述、23,633 字节 JSON 与两张节点截图已读。 |
| 提示词工作台／视频导读 | [Penna 羽毛笔：逐段确认与 MOSS 区域布局](#n09) | 提示词组织、漫画构图｜逐段审阅改词并用区域框组织分镜 | 设计思路：提示分段、分格布局｜对照修改内容，分块写主体与光影 | 艾玛工坊／storyAura · [B 站原视频](https://www.bilibili.com/video/BV1Nrk1zcEma/) · [固定项目说明](https://github.com/storyAura/Penna/blob/aef088e41949518fd4354302e5e81c946340cf38/README.md) | B 站作者介绍桌面写词，项目文档补充差异确认、草图分格与布局 JSON。 | 完整视频简介、元数据和固定 README 已读；视频实际操作未视读。 |

## 当日分享

<a id="n01"></a>

### MOSS-Image SFT 四步蒸馏 LoRA 更新至 60K

**适用方向：采样精修、版本选型｜核对四步检查点的亮度与文字变化**

**设计思路：色调与纹理分评｜同噪声下分别比较纹理、暗部和招牌文字**

- 原作者与原文：lvladikov／TimeTruth2490 · [固定模型卡](https://huggingface.co/lvladikov/MOSS-SFT-Distill-4step-LoRA/blob/6b1230836e749074698c3986aaea6dc58563ac85/README.md) · [Reddit 原帖](https://www.reddit.com/r/StableDiffusion/comments/1ybrub0/mossimage_sft_update_checkpoint_60k_4step/)
- 12 月 3 日 17:11 发布 60K。较[此前 39K](../2026-11-27/README.md#n01)新增 21,000 个训练样本。作者说明后段调整更新配比，最后 9,000 样本专练四步噪声序列。以 MOSS-Image SFT 为底模，默认按四步、CFG 1，使用 `_comfyui` 版本与标准加载器时强度为 1.0。更高 CFG 和负向使用在作者文档单列为实验路线。
- 作者测试的 22 个 1024² 同噪声样本，39K／60K 的细纹理指标分别为教师的 1.08／1.07，亮度较教师高 0.5／3.4 L*。文字测试 15／15 变为 14／15。作者列出的 [SHA-256](https://huggingface.co/lvladikov/MOSS-SFT-Distill-4step-LoRA/blob/6b1230836e749074698c3986aaea6dc58563ac85/moss_sft_4step_rank_64_lora_checkpoint_info.md) 覆盖两个发布文件的整文件，本库未下载或重算。同名文件的版本以固定提交与 checkpoint 元数据为准。
- 本库实看[窗边人像](https://huggingface.co/lvladikov/MOSS-SFT-Distill-4step-LoRA/blob/6b1230836e749074698c3986aaea6dc58563ac85/assets/portrait_compare.jpg)和[五人海边合照](https://huggingface.co/lvladikov/MOSS-SFT-Distill-4step-LoRA/blob/6b1230836e749074698c3986aaea6dc58563ac85/assets/group5_compare.jpg)两个三栏样本。60K 人像有清晰雀斑与发丝，窗位置和头部方向有差异。合照三栏均有五人，衣着与裁切不完全一致。这两张比较的是教师、另一四步 LoRA 和 60K，39K／60K 的变化见作者表格。

<a id="n02"></a>

### MOSS Image Acceleration Suite v2.0

**适用方向：采样精修、性能调优｜按模型调用次数比较快速采样与精修**

**设计思路：早期构图、后段精修｜在高噪阶段保留较强引导，分别检查细节**

- 原作者与原文：ZoeJoe · [Civitai v2.0 原版](https://civitai.com/models/3072907?modelVersionId=3500854)
- 12 月 4 日 02:35 发布。作者汇总 MOSS-Image Base、社区合并及 INT8 方案，10 多个 UI／API 文件在同一 ZIP 中。预设 `tcfg_20` 为 20 步、33 次模型调用，`ab2_restart_24` 为 15 步、24 次，复用 CFG 的另一路为 15 步、20 次。作者同时列举需专用硬件的编译或加速路径。
- 一组作者测试为 RTX 5080 16 GB、Base INT8 ConvRot、896×1600、CFG 3.0、shift 5。50 步基线裸模 28.32 秒、画风 LoRA 0.85 时 76.74 秒。AB2 24 调用相应为 7.14／19.01 秒。倍率受计时区间、量化和 LoRA 路径影响，不能移作其他设备的数值。与 N01 的 SFT 蒸馏属于不同路线。
- 本库打开[雨伞](https://civitai.com/images/151048462)和[暖色拱廊](https://civitai.com/images/151048463)两幅示例。作品接口生成 meta 为空，无法将图绑定到某行倍率或具体预设。

<a id="n03"></a>

### Qwen Image 2.1：多参考图自动命名和编辑提示

**适用方向：自动化工作流、多主体关系｜给参考图命名并按索引写编辑指令**

**设计思路：参考索引、语义校正｜先标注每张参考，再为漏写对象补名称**

- 原作者与原文：Altruistic_Tax1317 · [Reddit 原帖](https://www.reddit.com/r/comfyui/comments/1ybwh14/qwen_image_21_automated_multireference_editing_in/) · [作者工作流](https://drive.google.com/file/d/1D5oSlJbskeYVrSv6_vYNXMu7G_xutwfU/view)
- 原帖在本轮读取时显示当日相对时间。作者先用 Qwen3-VL 给每张参考标一个名称，再让模型读取带标签的参考图，以图像编号写分槽编辑指令。作者反馈全九槽示范漏掉窗帘，在该槽手填名称后，同 seed、同设置下纳入了窗帘。
- 作者链接的 87,911 字节 UI JSON 可读。图内有九个 Reference 子图，两个 TextGenerate 分别标为 Labeller 与 Prompt writer，默认模型输入为 `qwen_image_2.1_int8_convrot.safetensors`、`qwen3vl_8b_int8_convrot.safetensors` 与 `qwen_image_2.1_vae_bf16.safetensors`。原文列出 KJNodes、Comfyroll、pysssss、WAS、ControlAltAI、rgthree 等依赖。
- 本库学习备注：中间名称可读、可改，便于对照是标注漏项还是编辑漏项。正文与 JSON 已核，原视频和同图实际提交内容未取得。跨板转载按一条处理。

<a id="n04"></a>

### HaDeS MOSS Edit Anime2Photo SFT v0.1

**适用方向：参考图控制、照片转绘｜用深度和文字保留插画站位与造型**

**设计思路：形体与材质分工｜用深度锁构图，用文字指定肤色和材质**

- 原作者与原文：DeVilDoNia · [固定模型卡](https://huggingface.co/DeVilDoNia/HaDeS-MOSS-Edit/blob/26f1d2e14b0f3316daab410c327ac7c50dde8a69/README.md) · [作者工作流](https://huggingface.co/DeVilDoNia/HaDeS-MOSS-Edit/blob/26f1d2e14b0f3316daab410c327ac7c50dde8a69/HaDeS_MOSS_Anime_to_Photo.json)
- 12 月 4 日 00:45 发布 beta，02:51 补兼容说明。目标为 MOSS-Image SFT，要求 HaDeS MOSS Suite ≥1.0.3。作者说明旧版 1.0.2 的 Multi-LoRA 组合会丢该 LoRA 的 embedder 部分。流程以深度定姿态和构图，再由 Qwen 给照片描述，同时保留原画作为编辑参考。
- 作者给出的工作流口径为 LoRA 1.0、Turbo Faithful v0.1、8 步 CFG 3，后段以 Turbo v0.7、denoise 0.3、2 步补绘。作者在 6 张参考上报告 3 张有可辨的编辑 LoRA 差异，其余仅描述与深度已产生近摄影结果。深度和颜色差度量的是保真，摄影感来自作者目测。
- 本库实看[四组展示](https://huggingface.co/DeVilDoNia/HaDeS-MOSS-Edit/blob/26f1d2e14b0f3316daab410c327ac7c50dde8a69/images/showcase.jpg)。盔甲站姿、拉面店构图和双人并坐位置大体保留，皮肤、衣料及背景向摄影材质变化。蓝紫短发侧例出现较浅蓝色。上述为拼图观察，未逐组核分支是否使用同样设置。

<a id="n05"></a>

### Ming-Image-0.2-Design-Layer 的 Apple Silicon MLX 量化

**适用方向：版面分层、资源选型｜把平面设计按对象拆成可编辑透明层**

**设计思路：层序与对象框｜用前后顺序和坐标框分别约束分层**

- 原作者与原文：mlx-community／xocialize，基于 inclusionAI · [4-bit 固定卡](https://huggingface.co/mlx-community/Ming-Image-0.2-Design-Layer-4bit/blob/04efc48b8efc5132ec1e46eb24e1835a1077969e/README.md) · [8-bit 固定卡](https://huggingface.co/mlx-community/Ming-Image-0.2-Design-Layer-8bit/blob/5e6d232f5becebac2257fc9a54ca85acba02ba3c/README.md)
- 12 月 4 日约 01:00 建库，02:47 补充透明底层限制。两个版本都使用 Apple Silicon 的 Swift／MLX 移植，输出按前到后排列的直通 alpha RGBA。4-bit 档是 MLLM 4 位、连接器及 DiT 为 8 位的混合实现，卡上文件总量 20.5 GB；8-bit 档 28.3 GB，文件占用与机器所需内存是不同字段。
- 模型卡公开计划文本约定，图层可用主体描写或 0–999 归一化 xyxy 坐标。作者展示的角色拆解按发、眼、眉、口和衣物等部件分层。作者另记录个别 1024 档输出中最底层部分透明，且一张标牌测试的标题层与 Logo 层串位。卡片 MIT。实图、节点导入和机器最低配置未核。

<a id="n06"></a>

### ComfyUI-PromptBlocks：中英积木、上游锁定与语法整理

**适用方向：提示词组织、兼容排错｜拆分长提示并确认实际送入编码的文本**

- 原作者与原文：MagnusLunar · [固定项目说明](https://github.com/MagnusLunar/ComfyUI-PromptBlocks/blob/a29cc0deac42563f880fead3ddf284fc2df008df/README.md) · [锁定提交](https://github.com/MagnusLunar/ComfyUI-PromptBlocks/commit/a29cc0deac42563f880fead3ddf284fc2df008df)
- 12 月 3 日 21:23 的提交加入上游文本自动载入、恢复上一组修改与锁定。作者的提示词积木可查中英词义、移动标签、按短语编辑权重。其分类颜色只用于显示。作者建议用最终复制结果核对实际输出。
- 文档说明自动整理开启时会移除传统 LoRA 内联标记和 BREAK，并换算部分 SD 旧权重写法。关闭可直接输出原样。项目将 Krea 2 权重写法与 KJNodes 的 Krea2 Prompt Weight 配合说明，普通 SD CLIP 只使用词库翻译。未核前端版本差异或任何实际编码结果。

<a id="n07"></a>

### Ukos style（Krea2）v1.0

**适用方向：画风／LoRA 搭配、角色插画｜参考清晰轮廓与夸张角色表情的画法**

**美术风格方向：卡通动物、平涂线稿｜细长耳尾、清晰外轮廓与少量色块突出表情**

- 原作者与原文：someyoungguy69 · [Civitai v1.0](https://civitai.com/models/3072952?modelVersionId=3500928)
- 12 月 4 日 03:49 发布。作者说明面向卡通兔等题材，触发词 `@ukos` 来自描述正文，版本字段没有独立 trainedWords，权重文件名为 `Ukos_v1.0_krea2.safetensors`。仅记录 Krea 2 版。
- 本库看了[蓝线兔头像](https://civitai.com/images/151055622)与[红狐狸全身](https://civitai.com/images/151055637)。前者本例用垂眼、鼓颊、双手收在下巴与回旋线加强俏皮表情，后者本例弯膝、弓手、张口斜看，夸大尾巴和耳尖。两张共见清楚外轮廓和成片色区，身体比例随各自角色而异。示范没有可绑定的权重、提示、种子和采样配置。

<a id="n08"></a>

### Kandinsky ImageSR 2.0 Native Upscaler v2.0

**适用方向：采样精修、尺寸控制｜分别查目标边长放大和保尺寸细节增强**

- 原作者与原文：d0z0z0d884，节点由 PedroMarinhoDev、Lepraz 等提供 · [Civitai v2.0](https://civitai.com/models/3072787?modelVersionId=3500681)
- 12 月 3 日 23:53 发布。作者提供基于第三方 ComfyUI-KandinskySR 的流程，另接 KandinskyTargetUpscale 包装节点。描述选择单文件 INT8 ConvRot／BF16，与 FLUX.1 VAE 配套。可设定目标长边、使用 2×／4× 或保尺寸增强。
- 可读取的 v2.0 UI JSON 存档状态为 `target size`、custom 2560、`model (4x)`、creativity 8、fast、tile batch 1。[目标长边示例](https://civitai.com/images/151035157)与[保尺寸截图](https://civitai.com/images/151035156)显示不同模式。上述是配置文件和节点截屏的参数，非逐图生成证据。
- 作者所述速度倍率及身份保真未复核。此条与[官方 GGUF](../2026-11-30/README.md#n01)不同，节点与模型打包条件分别查对应版本。

<a id="n09"></a>

### Penna 羽毛笔：逐段确认与 MOSS 区域布局

**适用方向：提示词组织、漫画构图｜逐段审阅改词并用区域框组织分镜**

**设计思路：提示分段、分格布局｜对照修改内容，分块写主体与光影**

- 原作者与原文：艾玛工坊／storyAura · [B 站原视频](https://www.bilibili.com/video/BV1Nrk1zcEma/) · [固定项目说明](https://github.com/storyAura/Penna/blob/aef088e41949518fd4354302e5e81c946340cf38/README.md)
- 12 月 3 日 23:03 发布视频，P1 76 秒。简介写可撰写、修改、润色和翻译提示，并在接受后写入。项目 README 标为 v1.0.4、Windows／Linux，并说明正面提示词按主体、光影等分段，修改可逐段采纳。
- 作者文档另介绍按区域框写描述、输出 MOSS 布局 JSON，以及先做漫画分格与人偶草图再生成。可用接口和运行条件见原说明。版本来自固定 README 徽标，未核视频所用客户端版本或本地接口行为。媒体、字幕与成图均未检查。

## 来源覆盖与检索记录

| 平台 | 实际覆盖 | 结果与边界 |
|---|---|---|
| 百度贴吧 stablediffusion | aiotieba 4.8.2 CREATE 第 1 页 29 条，去置顶后最新 12 月 4 日 02:31，页末 12 月 1 日 18:34，跨过上次水位。带空格 stable diffusion 解析成 stable，26 条，首个非置顶为 2 月 9 日。 | 全站最新“工作流 提示词”“模型 LoRA”“教程 分享”各一页，29／28／30 条，有其他吧和旧帖。核首楼和 tid 后读 [训练混入画风](https://tieba.baidu.com/p/11254938288)3 楼、[画师串打标](https://tieba.baidu.com/p/11254645810)5 楼、[MOSS 中文提示](https://tieba.baidu.com/p/11254617447)4 楼、[质量词讨论](https://tieba.baidu.com/p/11254110952)5 楼、[SDXL 风格分享](https://tieba.baidu.com/p/11254457724)与[近似重复帖](https://tieba.baidu.com/p/11254457627)各首楼。讨论提示训练多样性和自然语言写法，缺具体对照，SDXL 两帖正文同样只述上游参数来源，按线索合并。本范围未独立入选。 |
| 百度贴吧 comfyui | CREATE 第 1 页 30 条，去置顶后最新 12 月 3 日 16:19，页末 11 月 28 日 21:55，跨过上次水位。实际吧名 comfyui。 | 读 [只出灰图](https://tieba.baidu.com/p/11253137857)和[存储内存求助](https://tieba.baidu.com/p/11253863594)各首楼。所得文字为问题描述，未获得解决过程，截图及楼中楼未读。本范围未独立入选，未启用备用工具。 |
| bilibili 广泛发现 | SDK 17.4.2 按 pubdate，“ComfyUI 教程”第 1–12 页共 240 原始结果，11 月 30 日 19:40 至 12 月 3 日 23:55，跨水位。另查“生图 模型”“Anima 生图”“LoRA 画风”“AI生图 提示词”“ComfyUI 姿态 深度”各第 1 页 20 条。姿态深度该页无窗口内命中。 | 按 BV 去重。读 [Penna](https://www.bilibili.com/video/BV1Nrk1zcEma/)、[Moss-Frame INT8](https://www.bilibili.com/video/BV1fRk1znETZ/)、[MOSS 提示词](https://www.bilibili.com/video/BV1Lnk1zyEQd/)、[产品文字](https://www.bilibili.com/video/BV1t21iz2Ebv/)及 [Wan 动作迁移](https://www.bilibili.com/video/BV1iekkzMEsK/)完整简介与分 P，MOSS 提示词和产品文字的简介为空。MOSS 提示、产品文字的公开主媒体与唯一备用分别 567／403、403／567，指定字幕需登录。Wan 9818 秒，P1 字幕需登录，未下载全片。Moss-Frame 的网盘资源未打开，实际 checkpoint 未核。 |
| bilibili Sena404 | UID 341674866 投稿第 1 页可读，30 条，10 月 20 日至 12 月 2 日，最新仍为 [第 36 期](https://www.bilibili.com/video/BV1TF1CzwEfq/)，12 月 2 日 17:53:13。 | 继续查该条 P1 54 秒。主媒体 567、同一 SDK 唯一备用 403，指定 zh-CN 需登录。仅得元数据和完整简介（短横），未得画面、OCR 或 ASR。已定位投稿 36，画面标签及片内号待核。已核收录仍为投稿 35／片内 45。 |
| Reddit | r/StableDiffusion 及 r/comfyui 的原生最新 JSON 均 403，改用日期、模型、工作流、提示、局部编辑与构图等类别交叉查找。 | 打开 Qwen 九参考、MOSS 60K 与 [MOSS 多人区域](https://www.reddit.com/r/StableDiffusion/comments/1ybsagn/regional_prompting_for_mossimage_with_character/)等主帖。区域帖与[前一日报的仓库来源](../2026-12-03/README.md#n05)同源，留作发布补证。Qwen 跨板合并。最新全量评论未取。 |
| Hugging Face | 文生图更新列表初次 full 响应触读入上限，改精简字段取到 70 条；按新建取 35 条，图生图更新取 35 条。Anima、Illustrious、NoobAI 各查 15 条。 | 读 MOSS 60K 两份卡、HaDeS、Ming 两档及 [Anima v1.2b 社区 GGUF](https://huggingface.co/EternalDragon/Anima-Turbo-V1.2b-GGUF/blob/c292972999aa9017a626f6429193917079bd31af/README.md)、[Qwen Edit 2511 多角度 LoRA](https://huggingface.co/SPIKEGPT/Qwen-Image-Edit-2511-Multiple-Angles-LoRA/blob/d8d01a89630e163b50e96a9f795e6c2f484b78f0/README.md)卡片。精简列表字段只供发现，具体用途回原文核。 |
| GitHub | 工作流更新 25 项，提示节点搜索 13 项，LoRA 更新 20 项。 | 核 PromptBlocks、Penna、[Adaptive Prompting 固定说明](https://github.com/Lmagic26/ComfyUI-Adaptive-Prompting/blob/f87e7815aef761ed44be90f26c7571fde9be461c/README.md)及[生成档案库](https://github.com/yucode-kk/ComfyUI_Image_Archive/blob/642296f6cae8801b61883657eb0433b87ea536b7/README.md)。整理说明，未安装。 |
| Civitai 文章与讨论 | Newest 30 篇。读 [H3 RefMod](https://civitai.com/articles/40461)、[Creator Hub 0.18.0](https://civitai.com/articles/40490)、[Forge Neo 实践](https://civitai.com/articles/40444)、[V50 LoRA 组件](https://civitai.com/articles/40483)等原文。 | 有原作者流程和项目入口。所列四篇在检查时评论计数为 0，未扩写社区意见。 |
| Civitai 模型、工作流与作品 | 最新模型 40、工作流 20。核 N02、N07、N08，另查 [KISMOS](https://civitai.com/models/3072586?modelVersionId=3500394)、[Krea Wildcard](https://civitai.com/models/3072680?modelVersionId=3500530)、[SimplePlus Flux／Chroma](https://civitai.com/models/3072537?modelVersionId=3500326)及[Hazy Dreams](https://civitai.com/models/3072945?modelVersionId=3500919)。 | 加速、KISMOS、定尺寸、Wildcard、SimplePlus、Hazy、Ukos 作品查询分别返回 4／3／4／4／3／4／4 条，逐图生成 meta 均为空。实际看加速、Ukos 和定尺寸截图及一张 Hazy 展示。定尺寸 JSON 可读，Wildcard 返回登录页，其他 ZIP 未取。 |
| 补充论坛 | ComfyUI 官方论坛 latest.json 可读，首项仍为[安装求助](https://forum.comfy.org/t/cant-install-comfy/4933)。日文 note.com 最新取 15 项。 | 读 [SeedVR2 旧图放大个案](https://note.com/shimarisusuzuki/n/n06f2a085e94d)及[云端生成工具体验](https://note.com/midea684/n/na9e079858c29)文字。前者作者用 RTX 3060 12 GB、418² 到 3344² 报约 30 秒，图和精确参数未核。本范围未独立入选。 |

## 后续关注与更正

- Sena404 投稿第 36 期的画面标签与片内号待补，系列保留上次已核水位。
- MOSS 60K 继续区分同噪声指标、小文字失败与逐图印象。第三方加速预设保留设备、精度、调用次数与叠 LoRA 条件。
- 关注 Qwen 多参考的实际输出文本、HaDeS 的兼容说明和 Ming 分层的底层透明现象。
