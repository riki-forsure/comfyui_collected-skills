# 2027-01-02 每日生图社区发现

- 北京时间：2027-01-02；执行约 03:59–04:04。类型：无指定差距的每日广泛分享搜索；本次部分完成，10 项分享与 1 条作者跟进。
- 时间窗：优先补查上次实际覆盖的 [2026-12-29 日报](../2026-12-29/README.md)之后；2027-01-01 约 04:03–04:05 曾执行但尚未归档的原站阅读，本次明确作为实际补读记录合并。2026-12-30、12-31 和 2027-01-01 没有因此被标为已归档的日报。各源覆盖范围和缺口见文末；Reddit 未推进水位。
- 以下归纳属于资料整理，感谢原作者分享；请回原文查看完整内容及更新。作者试验结果不等于本库已验证。未安装节点、下载模型、运行生图或复现。

## 分享速查

| 条目 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 本次读取状态 |
|---|---|---|---|---|
| [触发词还是 LoRA 在起作用？](#n01) | 提示词组织、LoRA 排错｜用四组对照区分触发词与权重作用 | 设计思路：变量分离｜固定提示和种子，分别移除触发词与 LoRA | [Nyx_x](https://civitai.com/articles/42997) | 作者正文；原实验未复跑 |
| [CompositionConditioning：草图控制构图](#n02) | 构图、光影控制｜用色块与目标标记提示主体位置及光影 | 设计思路：构图草图｜用简形区分主体落点与明暗布局 | [HowCanIHelpU / weaselww](https://civitai.com/articles/42917) | 文章及 GitHub README；未加载节点 |
| [Anima 细节 LoRA 后半程生效](#n03) | 采样精修、画风搭配｜调整 Anima 细节 LoRA 的采样生效时机 | 设计思路：细节与构图分工｜先固定构图，再在后半程叠加细节 LoRA | [halflight](https://civitai.com/articles/42906) | 作者正文；未查看对照原图或复跑 |
| [训练滑杆前先测试两端描述](#n04) | 提示词组织、LoRA 训练｜先检查正反描述各自引入的画面变化 | 设计思路：变量分离｜固定人物、机位和布置，检查两端描述 | [TheNightKiln](https://civitai.com/articles/42800) | 作者正文；未复跑或读取训练集 |
| [Anima Regional Attention 多角色分区](#n05) | 多主体关系、画风搭配｜用区域提示与角色 LoRA 分配人物信息 | 设计思路：共享与分区｜公共提示描述场景，各角色单独描述外观动作 | [drawaing](https://github.com/drawaing/comfyui-anima-regional-attention) | README；未加载节点 |
| [联发科 NPU 本地 Anima 应用](#n06) | 移动端、Anima｜了解天玑设备上的本地推理方案 | — | [caacobe / haozhan2002](https://tieba.baidu.com/p/11356803668) | 贴吧首楼与回复、项目 README；未安装或实测 |
| [水心脏 Anima 画风 LoRA v1.0](#n07) | 人物插画、画风搭配｜探索人物与抽象金属结构交织的风格 | 美术风格方向：动漫人物、金属水感｜单例以纤细人物和冷青反光结构构成斜向画面 | [BronyaMagicSword](https://civitai.com/models/3098159?modelVersionId=3538544) | 作者说明、版本元数据及一张例图；视频画面未读取 |
| [Photo×2D Anime Collage MOSS-Heal V2](#n08) | 人物插画、拼贴画风｜了解 MOSS-Heal 的照片与动漫拼贴资源 | 美术风格方向：动漫拼贴、夜景｜单例以卡通人物叠置夜色街景与暖色灯火 | [zabei_72](https://civitai.com/models/3098892?modelVersionId=3541750) | 版本说明及一张例图；视频画面未读取 |
| [Solstice 62M 1.0 像素素材模型](#n09) | 像素素材、模型选型｜生成原生 32×32 透明像素素材 | 美术风格方向：像素素材｜按作者描述，生成透明背景的像素角色与道具 | [ThalisAI](https://civitai.com/articles/42786) | 作者文章、Hugging Face 模型卡；未看示例图或复跑 |
| [Danbooru 标签补全器 v2](#n10) | 提示词组织、自动补全｜从简短中文或标签扩写 Danbooru 提示 | 设计思路：主体锚定｜先指定人数主体，再交由补全器扩写 | [霜若冰封](https://tieba.baidu.com/p/11355809940) | 贴吧文字首楼及本页回复；资源地址和配图待核 |

## 当日分享

<a id="n01"></a>
### N01 触发词还是 LoRA 在起作用？

**适用方向：提示词组织、LoRA 排错｜用四组对照区分触发词与权重作用**

**设计思路：变量分离｜固定提示和种子，分别移除触发词与 LoRA**

**作者原文**：Civitai，2027-01-02 03:39 发布。Nyx_x 用一个 SDXL 底模、nerijs 的 Pixel Art XL 和同一提示／种子，分为无词无 LoRA、仅词、仅 LoRA、两者皆有四组；预选 4 个种子，共 16 张。作者报告该案例里只有两者同时使用才有明显像素画结果；无词时提高 LoRA 至 1.5 仍非等价。

**用途与条件**：检验某个资源是否依赖触发词。作者使用 1024×1024、28 步、Euler a/Karras、CFG 5、种子 11000–11003；这些属于作者对照配置，不是普适参数。作者强调一底模一 LoRA 不代表其他资源。本库读正文，未查看对照图或复跑。

<a id="n02"></a>
### N02 CompositionConditioning：草图控制构图

**适用方向：构图、光影控制｜用色块与目标标记提示主体位置及光影**

**设计思路：构图草图｜用简形区分主体落点与明暗布局**

**作者原文**：Civitai，2027-01-01 05:28 发布；[节点项目及 README](https://github.com/weaselww/CompositionConditioning)。作者用 ComfyUI 的 Pad 画亮暗色块和目标椭圆，再经 Shift 建议主体位置／比例及光影；画面仍由模型解释。示范为 Krea 2 Turbo、1024×576，README 的一组示例用 `sketch_strength 0.30`、`when 0.30`、`target_size 0.80`。

**条件与限制**：Shift 在 LoRA 后、采样前连接模型并接相同 VAE；Pad 的 target 和 sketch 分开。作者指出光源可能不按亮斑移动，过强可能留下色块，较晚移动可能出现残影。读取文章和 README；未看原图、安装或加载节点。

<a id="n03"></a>
### N03 Anima 细节 LoRA 后半程生效

**适用方向：采样精修、画风搭配｜调整 Anima 细节 LoRA 的采样生效时机**

**设计思路：细节与构图分工｜先固定构图，再在后半程叠加细节 LoRA**

**作者原文**：Civitai，2027-01-01 03:16 发布。halflight 以 Anima Base v1.0、50 个场景、每场景固定种子与提示，对比六个细节 LoRA 作为一组从第 0 步或第 20 步开始生效；作者评分中后者对构图和颜色的改动较小，同时细节增强较弱。角色和画风 LoRA 在两边保留。

**公开条件**：40 步 Euler/simple、CFG 4、1024×1536 或 1536×1024；两个 KSampler Advanced 连续运行，第一个 0→20 并保留剩余噪声，第二个不再加噪、20→10000，并在第二段加载细节 LoRA。六个 LoRA 的效果不能逐一归因；一个种子／场景、单一模型家族，且作者说基础构图很差时不能靠后段修复。未看对照图或复跑。

<a id="n04"></a>
### N04 训练滑杆前先测试两端描述

**适用方向：提示词组织、LoRA 训练｜先检查正反描述各自引入的画面变化**

**设计思路：变量分离｜固定人物、机位和布置，检查两端描述**

**作者原文**：Civitai，2026-12-31 11:02 发布。作者先用相同种子、至少两组结果，比较滑杆训练两端描述是否只改变想要的概念；在房间大小案例中，宽敞／拥挤等词还可能带来凌乱、灰尘、洞穴与人物变化，因而建议固定人物、镜头和家具后重新组织描述。

**阅读状态**：作者也比较了自己的训练结果，但场景与部分加速条件并非完全一致，薄雾效果仍弱；不可推断单变量收益。已读正文，训练数据和对照图未核，本库未训练。

<a id="n05"></a>
### N05 Anima Regional Attention 多角色分区

**适用方向：多主体关系、画风搭配｜用区域提示与角色 LoRA 分配人物信息**

**设计思路：共享与分区｜公共提示描述场景，各角色单独描述外观动作**

**作者原文**：[项目 README](https://github.com/drawaing/comfyui-anima-regional-attention)，2026-12-30 23:39 左右有更新。作者将公共场景、人数和互动写进公共正向提示，各人物外观、表情、动作与 LoRA 放入角色标签；最多六个角色，使用方框或手绘遮罩择一。

**版本与条件**：README 明确面向 Anima，不能直接宣称 SDXL 等兼容。遮罩接触区域可留白让公共提示参与；面部和躯体避免压在边界。LoRA Manager 可选，精修还涉及额外组件；具体看原文。与 [12 月 26 日已收录的注意力传输](../2026-12-26/README.md)属于不同项目。仅读 README，未安装或成图。

<a id="n06"></a>
### N06 联发科 NPU 本地 Anima 应用

**适用方向：移动端、Anima｜了解天玑设备上的本地推理方案**

**作者原文**：stablediffusion 吧 caacobe，2026-12-31 15:27 发帖；[DimensityAnimaNPU 源码](https://github.com/haozhan2002/DimensityAnimaNPU)为帖子回复所列地址。帖子称实测天玑 9400+，其他 SoC 中部分仅为理论支持；README 记载 Anima-Turbo v1.2 / v1.1、LiteRT 与 NeuroPilot 分工及 v1.4.0 应用。

**作者的特定设备记录**：一加 Ace 5 至尊版、天玑 9400+、Android 16／16GB 内存；v1.2 的 512×768、8 步热缓存约 82 秒，768×1024、6 步约 232 秒，含文本编码及解码。速度、兼容性均为作者设备数据，其他芯片并未由本库验证。只读帖子文字与 README；未下载 APK、模型或运行。

<a id="n07"></a>
### N07 水心脏 Anima 画风 LoRA v1.0

**适用方向：人物插画、画风搭配｜探索人物与抽象金属结构交织的风格**

**美术风格方向：动漫人物、金属水感｜单例以纤细人物和冷青反光结构构成斜向画面**

**作者原文**：BronyaMagicSword，[B 站视频](https://www.bilibili.com/video/BV1hZ2TzzEM7/) 2026-12-29 22:00 发布；[Civitai v1.0 精确版本](https://civitai.com/models/3098159?modelVersionId=3538544)，文件 `BMS_WATER_HEART_ANIMA_v1-000003.safetensors`，基底 Anima。作者描述把可爱人物与复杂抽象金属结构结合，并建议 Anima Turbo v1.2b，风格 LoRA 0.8–1；角色 LoRA 导致结构问题时可试 0.4–0.5。触发词未取得，参数是作者建议而非某例图实值。

**本库观察**：仅看了[一张版本例图](https://civitai.com/images/153781687)：纤细长肢人物以侧坐／漂浮姿态置于斜向画面，脸部较小、明亮眼睛和柔和表情；深色服装与冷青、白色高反光的液态金属般结构形成对照，逆光勾勒轮廓。这是单例，不推为所有作品稳定特征。B 站已读完整简介，媒体主／备用地址分别 567／403，未取得视频画面、字幕、网盘工作流或图像完整参数；未复跑。

<a id="n08"></a>
### N08 Photo×2D Anime Collage MOSS-Heal V2

**适用方向：人物插画、拼贴画风｜了解 MOSS-Heal 的照片与动漫拼贴资源**

**美术风格方向：动漫拼贴、夜景｜单例以卡通人物叠置夜色街景与暖色灯火**

**作者原文**：[Civitai 版本页](https://civitai.com/models/3098892?modelVersionId=3541750)，zabei_72，MOSS-Heal LoKr V2 (BF16)，2027-01-01 00:00 发布；`Photo_x_2D_Anime_Collage_MOSS_Heal_LoKr_BF16_V2.safetensors`，基底 MOSS-Image-Heal，无公开触发词。作者称 V2 扩充训练集并调整风格；另有 Krea 2 和初版 Heal，不能混同。

**本库观察**：仅看了[一张 V2 例图](https://civitai.com/images/154022534)：三位动漫人物与较写实的夜景街巷同框，黑色线条与平涂式服装对比暖色灯火、冷色雪景；人物比例与表情各异。单图不代表全部风格。陆玹玙 [B 站介绍](https://www.bilibili.com/video/BV1Nr2mzCE6X/)于 2026-12-31 12:00 发布，早于 V2，简介描述的是当时资源与建议权重 0.8–1.2，不能直接算作 V2 配方；媒体 403／567，未读取视频画面与实际生成参数。

<a id="n09"></a>
### N09 Solstice 62M 1.0 像素素材模型

**适用方向：像素素材、模型选型｜生成原生 32×32 透明像素素材**

**美术风格方向：像素素材｜按作者描述，生成透明背景的像素角色与道具**

**作者原文**：ThalisAI，Civitai 文章 2026-12-31 00:56 发布；[Solstice 62M 1.0 模型卡](https://huggingface.co/ThalisAI/solstice-62m-pixel-art)与 [ComfyUI Pixel Art Nodes](https://github.com/thalismind/comfyui-pixel-art-nodes)。作者分享原生 32×32 RGBA 透明像素 sprite 模型；推荐 d62-1224 Turbo 20-step，ComfyUI 文章要求 Pixel Art Nodes 至少 0.5.0，并使用兼容文本编码器。

**条件与限制**：按作者描述，较多同类对象、文字和等距视角不可靠，SDXL／Flux LoRA 不可直接套用。模型和代码标 Apache 2.0，Prism 编码器还涉及 Gemma 条款；分别查看原始许可。文章与模型卡文字已读，未看例图、下载或复跑，故视觉描述仅依据作者定位。

<a id="n10"></a>
### N10 Danbooru 标签补全器 v2

**适用方向：提示词组织、自动补全｜从简短中文或标签扩写 Danbooru 提示**

**设计思路：主体锚定｜先指定人数主体，再交由补全器扩写**

**作者原文**：霜若冰封，stablediffusion 吧，2026-12-31 10:49 发帖。作者介绍 `qwen3.5-4b-danbooru` v2，可输入简短中文、中英混合或 Danbooru 标签来扩写；声称数据集 6600 条，包括单人和多人，建议先写 `1girl` 等锚定所需主体。

**读取状态**：已读首楼和第一页文字回复；作者提到的样板、训练配置、对照表及模型下载地址未从文字楼层取得，配图和楼中楼未读。具体基座、许可、运行环境和输出质量待核，未使用或训练。

## 指定作者跟进

Sena404（UID 341674866）[Anima 画师串第四十五期](https://www.bilibili.com/video/BV1342szREPH/)，2026-12-31 19:35 发布、54 秒。1 月 1 日投稿页与 1 月 2 日按发布时间搜索均定位该视频；简介为 `-`。1 月 2 日 UID 投稿列表报 NetworkException，不能断言之后没有投稿。1 月 1 日限定 P1、短边 480 抽帧时主／同响应备用媒体地址返回 403／567；字幕需登录，未获得画面或字幕，具体画师、提示词、参数及视觉特点均待核。先前 36–44 期的画面缺口仍参照 [12 月 29 日记录](../2026-12-29/README.md)。

## 来源覆盖与检索记录

- **stablediffusion 吧**：1 月 2 日约 04:00 以 aiotieba 4.8.2 的 CREATE 列表查第 1–2 页（29、30 条，含置顶；非置顶到 12 月 29 日 14:41）；另 13 类全站词检索。核对首楼日期、吧名，按 tid 去重并读 N06、N10 文字；配图、楼中楼未覆盖。`stable diffusion` 带空格入口实际指向其他吧，未混作本吧。1 月 1 日另查两页并读两帖。
- **comfyui 吧**：同工具查 CREATE 第 1–2 页（26、19 条，含置顶；非置顶到 12 月 20 日），另全站词检索；本次未选出已充分读取的新分享，不等于无新增。两个吧分别核对，未启用备用工具。
- **bilibili**：SDK 17.4.2，按 pubdate 搜索 21 组主题共 34 页，614 个 BV 去重，其中 319 个发布时间不早于 12 月 29 日 20:39；搜索结果非全面站内覆盖。1 月 1 日对 N07、N08 和 Sena45 读取完整简介并按需抽取 P1，媒体主／备用均失败；未取得画面、OCR、字幕。1 月 2 日 Sena UID 列表失败，但画师串公开搜索找到 45 期；不可据此确定最新水位。
- **Reddit r/StableDiffusion**：1 月 2 日 new JSON 与搜索 JSON 返回 403，网页 200 为空壳，RSS 404；原帖未读。**r/comfyui**：JSON 403，网页空壳、RSS 429；原帖未读。公开索引和 GitHub 引用补查，仅线索：[转引来源](https://github.com/uptonking/note4yaoo/blob/25c74de055c05a349d9197838b1033857d6f2177/lib-aigc-image-comfyui-examples-diffusers.md)引用的 [StableDiffusion 讨论](https://www.reddit.com/r/StableDiffusion/comments/1if36so/same_workflow_significantly_faster_with_swarmui/)；[转引来源](https://github.com/icecranberry/galgame-with-comfyUI/blob/240b891f725229cdda02d4263ad83db463774462/docs/hires-workflow.md)引用的 [comfyui 讨论](https://www.reddit.com/r/comfyui/comments/18fcpk4/reproduce_a1111_hires_fix_with_resrgan_in_comfyui/)。两条均为旧线索，原帖未核，不算原站覆盖或新增；下次继续补查此前中断时间窗。
- **Hugging Face**：1 月 2 日查 text-to-image 最新 80、近期更新 90、image-to-image 50，以及 Anima、MOSS、LoKr、ControlNet 等关键词各 20；另读 N09 原始模型卡。列表是抽样，非所有模型／提交的完整扫描，模型与图片未下载运行。
- **GitHub**：按 ComfyUI workflow、Anima LoRA、MOSS、Krea、提示词与多角色等检索近期项目／提交；补读 N02、N05、N06 README。结果是检索窗口内的候选，不代表全站覆盖；未编译、加载或执行。
- **Civitai**：1 月 2 日读取最新文章 60 项，列表最早到 12 月 30 日 20:12 UTC；检查模型 50、LoRA 60、工作流 60、checkpoint 50 和公开作品 50 的一页，补读入选正文及版本页；模型和作品流只有一页，不能声称全覆盖，讨论与逐图完整参数未系统读取。N09 来自 1 月 1 日实际读取，文章不在本次文章首 60 项中。详情示例图仅 N07、N08 各看一张。
- **其他入口**：检查 note.com 搜索与 Latent Space 最新页作为线索，未将其搜索摘要充当原文。

## 后续关注

1. Reddit 两版恢复后按上次实际成功覆盖的时间继续补查，核对转引原帖；不能用本文推进缺站水位。
2. Sena45 及先前 36–44 的视频画面、字面画师标签与参数待可访问时核对；UID 列表恢复后确认新投稿。
3. N10 对照表、权重与许可待作者公开地址核对；N07／N08 其他示范与实际配方、N02／N05 的运行兼容性均未验证。
4. 本库只做阅读与整理：原样运行、实际成图及用户认可均未发生。
