# 2026-11-30 每日生图社区发现

- **北京时间与时间窗**：11 月 30 日约 04:02 开始。承接 11 月 29 日约 04:05 的检索水位，分页至更早列表，再以原帖首楼、发布日期和版本记录核对。日期除另注均用北京时间。
- **检索类型**：无具体差距要求的每日广泛发现。
- **执行状态**：精选 9 项。两吧最新列表及 Sena404 的投稿第 1 页可读取。Reddit 原生最新列表、B 站指定字幕及部分 Civitai 评论、附件、逐图配方受限。阅读范围见各条。编译／加载、原样复跑／偏离复现、实际成图、收益验证均未执行，用户认可未记录。
- 感谢各位原作者与社区维护者。以下为本库中文概述和学习备注，请回原文查看完整教程、示范、使用条件和后续更新。

## 今日值得阅读

Kandinsky 发布同尺寸增强和倍数放大的官方 GGUF。两份社区实测分别记录 H3 量化加 LoRA 的实际开销、MOSS 小适配器的文件大小与过拟合。World Streets v4.1 调整提示中的地标顺序并补底图。两段 B 站实操分别演示从原照保留指定地物、用三个框排咖啡海报。另收录 H3 透明精灵图、跨版本彩色素描 LoRA 与运行时优化对照。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 模型更新／放大 | [Kandinsky ImageSR 2.0 GGUF 官方量化](#n01) | 采样精修、资源选型｜查阅同尺寸增强与二倍四倍放大的配置 | — | Kandinsky Lab · [固定模型卡](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-GGUF/blob/b8906694bf0f7cd92553da5f8897654fcc44b5b3/README.md) · [ComfyUI 节点](https://registry.comfy.org/nodes/kandinsky-imagesr) | Q8_0 文件和原生 ImageSR 加载入口，覆盖 ×1、×2 和 ×4。 | 模型卡、提交与文件清单已读，示例未运行。 |
| 量化／工作流教程 | [MiniMax H3 Image NVFP4 exact-adaLN 与 Bypass LoRA v1.0](#n02) | 采样精修、兼容排错｜核对量化分支的六步采样与 LoRA 加载 | — | ZoeJoe · [量化与细节教程](https://civitai.com/articles/40160) · [工作流 v1.0](https://civitai.com/models/3068783?modelVersionId=3494810) | 精确时步、旁路加载和同机 BF16／INT8／NVFP4 对照。 | 文章、版本说明、文件元数据；JSON 和逐图实值未取得。 |
| 训练实践／探索 | [MOSS-Image Base 上的 GCMP 与 LoRA 小样本对照](#n03) | 训练实践、资源选型｜对照小适配器的体积、用时和过拟合 | — | textclf／thousandml · [Reddit 原帖](https://www.reddit.com/r/comfyui/comments/1y8m53v/update_on_my_small_lora_replacement_first_results/) · [固定实验说明](https://github.com/thousandml/training-factory/blob/995dbf2aa8e3f0564810b00a5e46f85c050418eb/training/diffusion/README.md) | 小文件可学到主体，作者同样报告更慢及三个适配器共同过拟合。 | 主帖正文、可见讨论和固定实验说明；未独立评图。 |
| 节点／角色素材 | [Qwen-Image 2.1 角色表转 H3 动画与透明精灵图](#n04) | 角色动画、自动化工作流｜由角色设定图制作透明帧与精灵图集 | 设计思路：角色素材、帧序列｜从同一角色表派生动作并对齐帧 | scooglecops／Ercelcan · [实践原帖](https://www.reddit.com/r/StableDiffusion/comments/1y83go9/messsing_around_with_sprite_animation_in_minimax/) · [H3Anim 固定说明](https://github.com/Ercelcan/Comfyui-H3Anim/blob/d22b8a376db456d385c2b0b1eaf5ccba22f2b69e/README.md) | 角色表生成短片，选帧、去背景和对齐后导出 atlas JSON。 | 主帖、部分回复、节点文档；未视读原视频与导出逐帧。 |
| 深度工作流／版本更新 | [World Streets Underdrawings v4.1 地标提示和底图修订](#n05) | 构图／深度控制、提示词组织｜让地标优先入画并修正底图缺口 | 设计思路：街景布局、地标层级｜先写地标，再交代附近较小的招牌 | Tsumugi_Lab · [Civitai v4.1](https://civitai.com/models/3064332?modelVersionId=3495060) | 更新地标提示优先级、建筑下部补绘和唐人街招牌。 | 资源正文与 v4.1 改动已读；4 图元数据为空、未看新图。 |
| 画风 LoRA | [Artistic Sketchy Illustration 的 Krea 2／MOSS SFT 版本](#n06) | 画风／LoRA 搭配、场景插画｜比较彩色素描在动物和叙事场景中的表现 | 美术风格方向：彩色素描、叙事插画｜块面上色配粗细线痕，主体轮廓有明显明暗反差 | Artikuz_Ai · [Illus-K2](https://civitai.com/models/3068942?modelVersionId=3495102) · [MossSFT](https://civitai.com/models/3068942?modelVersionId=3495036) | 两版均公布触发词 asi，Krea 2 的平台底模字段存在冲突。 | 正文、两版本和 4 个画廊样本已读图；逐图配方未取得。 |
| 照片转绘教程 | [用 ComfyUI 把旅行照片画成线条水彩](#n07) | 照片转绘、提示词组织｜用参考原照约束保留物件与水彩笔触 | 设计思路：线条、水彩转绘｜把保留的地物和转绘媒介分别写入描述 | Mr数据杨 · [B 站原视频](https://www.bilibili.com/video/BV1tb1jz4EVv/) · [作者同款应用](https://www.runninghub.cn/ai-detail/2126595328093806594) | 输入原照和保留物件说明，示例保留自行车、百叶窗及远处海面。 | 完整简介、P1 11 张画面和 OCR，人工核对要点，平台字幕受限。 |
| 区域构图教程 | [用 ComfyUI 先定标题和主体位置再生成海报](#n08) | 构图控制、提示词组织｜用三区域框确定主副标题和咖啡杯位置 | 设计思路：版式分区、文字层级｜先划标题、主物和副题区域再定整体描述 | Mr数据杨 · [B 站原视频](https://www.bilibili.com/video/BV1mb1jz4EZm/) · [作者同款应用](https://www.runninghub.cn/ai-detail/2126592167924817922) | MOSS Image 单例展示按顶部、主体、底部三个区域排版。 | 完整简介、P1 11 张画面和 OCR，分区与输出人工核对。 |
| 性能实践／采样 | [Faster Isn't Free：168 项图像与视频加速试验](#n09) | 兼容排错、性能调优｜用固定种子和单变量对比速度与画面代价 | — | lonecatone23 · [Civitai 原文与附件入口](https://civitai.com/articles/40154) | 作者区分热运行与首轮，记录 EasyCache 纹理及编译失败个案。 | 文章正文和附件清单；附件数据、部分图表和评论未取得。 |

## 当日分享

<a id="n01"></a>

### Kandinsky ImageSR 2.0 GGUF 官方量化

**适用方向：采样精修、资源选型｜查阅同尺寸增强与二倍四倍放大的配置**

- 原作者与原文：Kandinsky Lab · [固定模型卡](https://huggingface.co/kandinskylab/Kandinsky-ImageSR-2.0-GGUF/blob/b8906694bf0f7cd92553da5f8897654fcc44b5b3/README.md) · [ComfyUI 节点](https://registry.comfy.org/nodes/kandinsky-imagesr)
- 原作者分享了 ImageSR 2.0 的 Q8_0 Transformer、匹配配置和 VAE。仓库 11 月 29 日 05:17 创建，11 月 30 日 01:07 的提交补了 ComfyUI 节点入口。本次增量为官方 GGUF，原版定位见[11 月 26 日 N02](../2026-11-26/README.md#n02)。
- 模型卡配置：`Kandinsky-ImageSR-2.0-x1-Q8_0.gguf` 磁盘占用 3.95 GiB，架构 `kandinsky-imagesr`，由 ImageSR 加载器选择本地 Transformer 文件，同一权重覆盖 ×1、×2、×4。Creativity 0–8，默认 4，×1 默认 `t=0.05`。模型卡标记 MIT，所附 FLUX.1-schnell VAE 另为 Apache-2.0。
- 作者基准：H100 80 GB，1024² 输入，25% 重叠、每次一瓦片，编译 DiT 与 VAE 解码并用 FlashAttention-3，三次热运行取中位数。×1（`t=0.025`）、×2、×4 分别为 0.178／1.52／4.25 秒，不含 PNG 写入。本库概述：该表可查对测试条件，显存下限和其他设备速度未知。
- 证据范围：固定版模型卡、提交与资源列表。逐图提示、设置和本地兼容性未取得。

<a id="n02"></a>

### MiniMax H3 Image NVFP4 exact-adaLN 与 Bypass LoRA v1.0

**适用方向：采样精修、兼容排错｜核对量化分支的六步采样与 LoRA 加载**

- 原作者与原文：ZoeJoe · [量化与细节教程](https://civitai.com/articles/40160) · [工作流 v1.0](https://civitai.com/models/3068783?modelVersionId=3494810)
- 原作者于 11 月 29 日 23:04 发布工作流，23:06 发布教程。作者用六个离散时步的查表补丁替换裁剪版 adaLN 的曲线插值，并说明量化底模接普通 LoRA 时怎样保留量化权重。适用版本按工作流作者说明为 ComfyUI ≥ 0.45.0，NVFP4 路线面向 Blackwell FP4 Tensor Core。
- 作者公布的图配置为 Euler、BasicGuider CFG 1、无负面提示，ManualSigmas 依次为 `1.0, 0.9675236940383911, 0.8875485062599182, 0.75, 0.5327739119529724, 0.23200887441635132, 0.0`。默认 1024²，LoRA 槽默认旁路，启用示例为 0.80。作者建议量化 H3 用 LoraLoaderBypassModelOnly，BF16 用普通加载器。作者指出旁路忽略 DoRA 的 `dora_scale`，ConvRot LoRA 基底对照尚待完成。
- 作者实测采用 GB10 Blackwell 统一内存、1664×2432、6 步固定种子，报的是 DiT 阶段用时。NVFP4 纯文生图 10.6 秒、角色 LoRA 19.5 秒，BF16 分别为 15.0、14.6 秒。同篇另描述采样末两步挂 detail LoRA 的方案。本库学习备注：硬件、时步表、LoRA 路径和计时区间需要一起读，社区 W4A8 反馈在正文中由作者转述。
- 证据范围：教程正文、版本栏、文件名与作者标记的 SHA-256，哈希范围为 `minimax-h3-nvfp4-bypass-ui.json`（10,940 B）。本库未读取文件内容或核算哈希。查询 4 个工作流示例，作品接口逐图生成元数据为空，未据此补配方。

<a id="n03"></a>

### MOSS-Image Base 上的 GCMP 与 LoRA 小样本对照

**适用方向：训练实践、资源选型｜对照小适配器的体积、用时和过拟合**

- 原作者与原文：textclf／thousandml · [Reddit 原帖](https://www.reddit.com/r/comfyui/comments/1y8m53v/update_on_my_small_lora_replacement_first_results/) · [固定实验说明](https://github.com/thousandml/training-factory/blob/995dbf2aa8e3f0564810b00a5e46f85c050418eb/training/diffusion/README.md)
- 原作者分享首次 MOSS-Image-Base 比较。固定实验说明的提交为 11 月 30 日 02:43，主帖页面显示近期相对时间。用 DreamBooth 狗图 4 张训练、1 张留出，在一张 A40 48 GB 上以 BF16、相同 262 层和 1,000 步分别训练 GCMP、LoRA r16 与 r32。
- 作者报告适配器分别为 2.9、77.7、155.4 MB。GCMP 训练 9.0 秒／步、生成 229 秒／张，两种 LoRA 分别约 3.3 秒／步、74 秒／张。采样对照采用 1024²、50 步、CFG 3、种子 0 和 1。三个方案均串入橙色训练背景，猫提示也向训练主体偏移。留出仅一张，作者计划补短训和权重合并。
- 本库学习备注：这份记录可参考同设置比较的方法。作者在原帖明确写目前没有 ComfyUI 节点，速度差还包含 LoRA 已合并和 GCMP 逐步应用的实现差异。未独立判定主体相似度、未视读整套示范。

<a id="n04"></a>

### Qwen-Image 2.1 角色表转 H3 动画与透明精灵图

**适用方向：角色动画、自动化工作流｜由角色设定图制作透明帧与精灵图集**

**设计思路：角色素材、帧序列｜从同一角色表派生动作并对齐帧**

- 原作者与原文：scooglecops／Ercelcan · [实践原帖](https://www.reddit.com/r/StableDiffusion/comments/1y83go9/messsing_around_with_sprite_animation_in_minimax/) · [H3Anim 固定说明](https://github.com/Ercelcan/Comfyui-H3Anim/blob/d22b8a376db456d385c2b0b1eaf5ccba22f2b69e/README.md)
- scooglecops 分享如何把 Qwen-Image 2.1 的角色设定表交给 MiniMax H3 做短动作。主帖页面显示近期相对时间，工具仓库固定提交为 11 月 30 日 02:49。按原帖说明，该次示范为 1:1、约 1 MP、约 2 秒。完整提示、采样器和种子未知。
- Ercelcan 的 H3Anim 说明列出外部遮罩、可选去背景模型、色键三路抠像，以及选帧、重排、位置偏移、帧稳定和透明 PNG／atlas JSON／动作清单导出。需要带原生 MiniMax H3 支持的 ComfyUI，参考生成依赖 MiniMaxH3ReferenceToVideo，图生视频另需 MiniMaxH3ImageToVideo。项目代码与模型分别适用其许可。
- 本库概述：可借鉴设定图、动作、透明图集的分工。循环衔接和逐帧一致性在这一轮仅作为作者示范语境，未实测或评价视觉。

<a id="n05"></a>

### World Streets Underdrawings v4.1 地标提示和底图修订

**适用方向：构图／深度控制、提示词组织｜让地标优先入画并修正底图缺口**

**设计思路：街景布局、地标层级｜先写地标，再交代附近较小的招牌**

- 原作者与原文：Tsumugi_Lab · [Civitai v4.1](https://civitai.com/models/3064332?modelVersionId=3495060)
- 11 月 30 日 02:58 更新。原作者把地标名称和外观提前，附近店招降为次要内容。对只登记高处 `building:part` 的建筑补画下部轮廓。银座 Wako 用 85° 镜头重画，新加坡部分塔顶恢复下方楼体，曼谷耀华力更新为虚构中文招牌。
- 作者用 Z-Image Turbo + Fun ControlNet Union 2.1、深度强度 0.6 检查 30 个地标机位，描述几乎每个机位都得到其地标，无逐图计算的成功数。版本页也保留其他基座的通用使用例。v4.1 文件名保留 v4，可按同名深度底图回查。此前版本见[11 月 29 日 N01](../2026-11-29/README.md#n01)。
- 本库学习备注：对这种“画面主体被文案抢掉”的描述，可比对提示中实体先后顺序和深度底图覆盖范围。作者把街道布局与合成店面材质、文字分别说明，小字准确性仍需逐图核对。
- 读取范围：模型、固定版本与四个作品记录，meta 为空，未读 v4.1 附件与图像。原作者数据署名见版本入口。

<a id="n06"></a>

### Artistic Sketchy Illustration 的 Krea 2／MOSS SFT 版本

**适用方向：画风／LoRA 搭配、场景插画｜比较彩色素描在动物和叙事场景中的表现**

**美术风格方向：彩色素描、叙事插画｜块面上色配粗细线痕，主体轮廓有明显明暗反差**

- 原作者与原文：Artikuz_Ai · [Illus-K2](https://civitai.com/models/3068942?modelVersionId=3495102) · [MossSFT](https://civitai.com/models/3068942?modelVersionId=3495036)
- 作者将其描述为彩色速写插画 LoRA。MossSFT 11 月 30 日 02:33 发布，Illus-K2 03:53 发布，触发词均为 `asi`。Illus-K2 版名及作者说明指 Krea 2，Civitai API 的 `baseModel` 在两个版本均返回 MOSS Image。Krea 2 兼容性待查作者说明与实际加载。作者要求在跨站转载模型或售卖图像前取得其书面同意。
- 本库实看：Krea 2 版的[荒漠鹰蛇](https://civitai.com/images/150621178)以浓重羽翼和暖沙色形成明暗对照，MossSFT 版的[机甲街战](https://civitai.com/images/150614528)用低饱和暖灰街景托出火光，并保留建筑和地面的粗线痕。两版[月光白鸮之一](https://civitai.com/images/150621180)与[另一版入口](https://civitai.com/images/150615249)呈同一示范，冷灰蓝和白色块面突出剪影；该图只作一个示范观察。机甲街战人物较小，可见的特点为跨步、屈膝和披风斜向形成动作线，脸型比例无从确认。
- 两版各查询 3 个作品元数据，实际看各 2 张。逐图底模、LoRA 权重、正负提示、种子与采样值均未取得。作品视觉观察限于以上样本，未据此归纳两版差别。

<a id="n07"></a>

### 用 ComfyUI 把旅行照片画成线条水彩

**适用方向：照片转绘、提示词组织｜用参考原照约束保留物件与水彩笔触**

**设计思路：线条、水彩转绘｜把保留的地物和转绘媒介分别写入描述**

- 原作者与原文：Mr数据杨 · [B 站原视频](https://www.bilibili.com/video/BV1tb1jz4EVv/) · [作者同款应用](https://www.runninghub.cn/ai-detail/2126595328093806594)
- 11 月 29 日 14:55 发布。原作者用街巷原照及线条、水彩和必须保留内容的文字描述做转绘。片内口径是 Qwen 编辑路线，展示图像与图文编码输入，精确模型检查点未辨认。
- 本库实看：片头并排对照里，原照的车、薄荷绿百叶窗、向海的透视仍可辨。示范输出用较清楚的墙沿轮廓、淡色块和简化远景形成速写感。这是单个案例，原输入的逐像素保真和其他照片效果未知。
- 读取范围：简介和 P1 81 秒，短边 480，约每 8 秒一帧含尾帧，共 11 帧。Tesseract 中英 OCR 后人工对照标题、节点分工与画面文字。平台指定 zh-CN 查询提示需登录，未做 ASR。完整正负提示、节点 JSON、种子及各权重未知。

<a id="n08"></a>

### 用 ComfyUI 先定标题和主体位置再生成海报

**适用方向：构图控制、提示词组织｜用三区域框确定主副标题和咖啡杯位置**

**设计思路：版式分区、文字层级｜先划标题、主物和副题区域再定整体描述**

- 原作者与原文：Mr数据杨 · [B 站原视频](https://www.bilibili.com/video/BV1mb1jz4EZm/) · [作者同款应用](https://www.runninghub.cn/ai-detail/2126592167924817922)
- 11 月 29 日 14:58 发布。原作者在 1024×1024 方形画布上画上方标题、中部咖啡杯和下方副标题三框，把区域说明与整体咖啡海报描述放入工作流并预览结构化内容。简介写明 MOSS Image，未辨认精确检查点。
- 本库实看：片头例图顶部是两行白字 MORNING BREW，杯子居中，下方为 FRESH COFFEE；暖棕背景和靠前的深色杯身让文字、主体层次清楚。作者片尾建议检查拼写、边缘留白与三个位置。仅确认该例画面，其他文字长度或语种未比对。
- 读取范围：完整简介，P1 68 秒，短边 480，约每 7 秒一帧含尾帧，共 11 帧。首媒体地址 567，同一 SDK 给出的备用地址成功。Tesseract 中英 OCR 后人工核对画布、分区和输出字面。平台 zh-CN 需登录，未做 ASR。完整结构化提示、模型权重、种子和可导入配置未取得。

<a id="n09"></a>

### Faster Isn't Free：168 项图像与视频加速试验

**适用方向：兼容排错、性能调优｜用固定种子和单变量对比速度与画面代价**

- 原作者与原文：lonecatone23 · [Civitai 原文与附件入口](https://civitai.com/articles/40154)
- 原作者 11 月 29 日 22:21 发布、11 月 30 日 02:05 更新，将运行时优化放在固定提示、种子与变更项的测试中。硬件为 RTX 5090 与 RTX 5060 8 GB 笔记本，通常在模型已加载后计时。文中的 168 为作者报告的基准次数，文章也介绍作者自己的优化节点。
- 作者公布其中一组的设置：Krealism V3.1 INT8 + Animosity 0.6，768×1344，8 步 Euler／simple，CFG 1；MOSS SFT INT8 + 对应 Animosity 0.6，1024²，25 步 er_sde／simple，CFG 2.5。使用 Parka Girl、种子 42 和 43。作者将该 8 步样本的皮肤纹理变化归于 EasyCache，并报告 MOSS INT8 走该 torch.compile 路径时追踪失败。
- 本库学习备注：可参考用固定配置拆开叠加项，并把首轮编译和热运行分开。速度、画面与失败案例留在作者硬件和模型条件下。作者附件名为 Speed and VRAM data.md，本次未取得文件正文，也未逐张复核测图。

## 来源覆盖与检索记录

| 平台 | 实际覆盖 | 结果与边界 |
|---|---|---|
| 百度贴吧 stablediffusion | aiotieba 4.8.2 CREATE 第 1 页 30 条，去置顶后 11 月 30 日 03:18 至 11 月 28 日 11:25，跨上次水位。带空格 stable diffusion 的入口解析为 stable，返回 26 条，该吧最新非置顶条目为 2026 年 2 月 9 日。 | 全站最新“工作流 提示词”“模型 LoRA”“教程 分享”分别取 29／28／25 条，涵盖其他吧和旧帖。按 tid 去重并核楼主首楼后读[Anima 清晰度讨论](https://tieba.baidu.com/p/11241098603)13 楼与[MOSS 二次元立绘](https://tieba.baidu.com/p/11242213871)9 楼。作者与参与者提及二次重绘及画风 LoRA，未取得正文对应精确版本、配置或例图核读。本范围未入选独立条目。 |
| 百度贴吧 comfyui | CREATE 第 1 页 29 条，去置顶后 11 月 30 日 02:28 至 11 月 26 日 02:29，跨上次水位，结果吧名为 comfyui。 | 核首楼实际日期，读 [FLUX 2.5D 古风](https://tieba.baidu.com/p/11242346505)、[H3 麦克风及字幕](https://tieba.baidu.com/p/11241195277)、[连线消失](https://tieba.baidu.com/p/11242543465)各 1 楼。FLUX 作者给国风 LoRA 权重大约 0.8 及 16 GB 使用经验，底模、LoRA 版本和例图未核。余为问题描述。本范围未入选，未启动 Astron。 |
| bilibili 广泛发现 | bilibili-api-python 17.4.2 pubdate 搜索，“ComfyUI 教程”第 1–8 页共 160 个原始条目，11 月 28 日 17:45 至 11 月 30 日 01:14，跨过上次水位。另查“生图 模型”“Anima 生图”“LoRA 画风”“AI生图 提示词”各第 1 页 20 条。 | 按 BV 去重后读两个入选视频完整简介并抽帧。另读 [MOSS／Anima V7.3](https://www.bilibili.com/video/BV1Qm1MzGEEh/)（1113 秒，仅读简介）、[姿态参考调整](https://www.bilibili.com/video/BV1Ss1jzFEYc/)、[MOSS 提示分享](https://www.bilibili.com/video/BV1m412zgEbY/)（简介为空）与[角色 LoRA 人工打标](https://www.bilibili.com/video/BV12Q1LzQE7K/)元数据及可得简介。字幕未取，未调用 ASR，画面证据见 N07、N08。 |
| bilibili Sena404 | UID 341674866 投稿第 1 页恢复，30 条，10 月 19 日 13:05 至 11 月 28 日 10:50。核系列索引，最新为[已收录 piromizu](https://www.bilibili.com/video/BV1Ba1KzyEPN/)投稿第 34／片内第 44 期。 | 补看[11 月 27 日短视频](https://www.bilibili.com/video/BV1Ts1WzVEbe/)完整简介（仅一个短横）及 P1 11 秒的 4 个采样帧。所见为街景中的角色动作画面，无系列期号或配方，未推进水位。 |
| Reddit | r/StableDiffusion 与 r/comfyui 原生 newest 列表均 403。用日期和 workflow、LoRA、prompt、editing 等类目交叉搜索。 | 打开 GCMP 与精灵图主帖并抽读可见回复，另读 [H3 RefMod Timeline](https://www.reddit.com/r/comfyui/comments/1y84ixa/minimax_h3_refmod_timeline_node/)与 [PxC 1.2.0](https://github.com/phil-haderer/pxc/releases/tag/v1.2.0)的主帖及上游版本线索。合并跨版重复。完整最新评论未取得。 |
| Hugging Face | text-to-image 最新 70，image-to-image 最新 35。Anima、Illustrious、NoobAI 各查 15。 | 追官方 Kandinsky GGUF 的固定卡、提交、许可和运行条件。另读 [ScaleSR](https://huggingface.co/wangjg333/ScaleSR)及其配置范围、候选模型卡，家族搜索含镜像及误命中，未认作正式发布。 |
| GitHub | 工作流更新搜索 25 项，提示和节点检索 8 项。 | 打开 H3Anim、GCMP、[H3 RefMod Timeline 固定版本](https://github.com/SirHopsy/ComfyUI-H3-RefMod-Timeline/tree/188abff63e90765eaf0d6dbfc91f7f37b8b8c1a5)及 [Profile Calibrator](https://github.com/nutsmind/comfyui-profile-calibrator)项目说明。仓库说明及版本摘要用于互证。 |
| Civitai 文章／讨论 | Newest 30 篇。读 H3 量化、加速对照、[H3 LoRA 训练成本](https://civitai.com/articles/40095)和[ComfyUI 新手入门](https://civitai.com/articles/39864)正文。 | 量化与加速文章分别显示 1、5 条评论，未取得评论正文。单独区分主文中转述的社区意见。加速实验的数据附件未读。 |
| Civitai 模型、工作流、作品 | 最新模型 40、工作流 20。核 N02、N05、N06，另读 [SimplePlus Anima](https://civitai.com/models/3068760?modelVersionId=3494786)、[MASTERFRAME H3](https://civitai.com/models/2924516?modelVersionId=3495085)及[像素版本更新](https://civitai.com/models/3042109?modelVersionId=3494655)版本说明。 | 对 H3 工作流、画风 LoRA 两版、SimplePlus、World Streets、MASTERFRAME 查询 4／3+3／2／4／4 个作品，当前取得的生成 meta 均为空，未取到可与当图绑定的配方。实际视觉观察为 N06 的画廊样本。 |
| 补充来源 | ComfyUI 官方论坛 latest.json 返回 200，列表首条为安装求助，其后见较旧 LTX 主题。note.com 的 ComfyUI 最新搜索返回 403。 | 论坛读列表，本范围无入选。 |

## 后续关注与更正

- Sena404 投稿页恢复读取。按现有已收录水位继续跟进投稿第 34 期／片内第 44 期之后的系列增量。
- World Streets v4.1 与 v4 同名机位可回查。后续优先找新旧示例、实际文字配方和逐字对比。
- Artistic Sketchy Illus-K2 的底模字段待作者确认。H3 量化可续查工作流文件与加速实验的原始表格，以及 GCMP 的短训和合并方案。
