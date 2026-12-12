# 2026-12-13 每日生图社区发现

- **北京日期与实际检索时间**　2026 年 12 月 13 日 04:04–04:14。下文日期时间均为北京时间。
- **检索类型**　每日广泛发现，无指定差距或主动专题。
- **执行状态**　部分受限，新增收录 11 项。两贴吧、bilibili、Hugging Face、GitHub 和 Civitai 均取得具体内容。Reddit 仅有外站引用，B 站字幕和媒体、部分版本讨论受限。
- **覆盖时间窗**　GitHub 重点查 [12 月 12 日](../2026-12-12/README.md)约 04:05 以来的变动。两贴吧、B 站、Hugging Face、Civitai 从 [12 月 10 日](../2026-12-10/README.md)约 04:05–04:13 的实际记录向后补查。Reddit 单独保留缺口。各入口取样范围见[检索记录](#来源覆盖与检索记录)。

感谢社区作者分享教程、参数与作品。除标明的短引和字段外，以下为本库中文概述和阅读标注。请回原文阅读完整内容、查看许可并支持作者。本轮只读资料，未安装节点、编译或加载模型、原样复跑、偏离复现、实际成图或验证收益，未记录用户认可。

## 今日值得阅读

- 想让两人站位和视线都说得清楚，先读 [wice2261 的画板](https://tieba.baidu.com/p/11281834149)，再看[星映怎样处理两个框相交](https://github.com/lingning0806/Anime_Prompt_Studio/blob/fab4797d9d9a5505360ec0be3c58bddb7acc3953/docs/creator_guide.md)。
- 想看一句话能改变多少，读 [KiraPGR 的六格彩铅示范](https://huggingface.co/KiraPGR/Krea-2-chibi-sketch/blob/6c621df38a1e496bde85681ea7ec83c8f084dea9/assets/samples.png)。同一种子下，眼神变了，手和怀表也有变化。
- 镜头始终拉不近时，参考 [Silmas 的改稿记录](https://civitai.com/articles/41198)。作者先删掉要求完整入镜的手和石栏，再调整对象框。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 构图工具 | [Atelier Board v0.5.0](#n01) | 构图控制、区域提示｜用画板把透视、视线和光向写进分区提示 | 设计思路：空间关系、布光｜把视线和光线箭头绑定到具体对象 | [wice2261 · 贴吧](https://tieba.baidu.com/p/11281834149) · [项目说明](https://github.com/wice2261-ux/atelier-board/blob/v0.5.0/README.md) | 从双人过肩模板到分区条件与干净遮罩 | 首楼、回帖及版本说明 |
| 漫画工作流 | [星映 v3.0.0 · 连续漫画](#n02) | 多主体关系、漫画分镜｜分开记录双人区域与跨格沿用的角色设定 | 设计思路：角色连续性、分镜｜固定服装和人物资料，逐格改变动作与机位 | [lingning0806 · 创作指南](https://github.com/lingning0806/Anime_Prompt_Studio/blob/fab4797d9d9a5505360ec0be3c58bddb7acc3953/docs/creator_guide.md) | 重叠区先保主角，次角可单独精修 | README、指南与示例参数 |
| 风格 LoRA | [Krea 2 chibi sketch · 600 步](#n03) | 人物插画、表情控制｜在 Krea 2 Turbo 上用短句改变铅笔肖像的眼神 | 美术风格方向：彩铅、Q 版｜象牙纸底衬大头小手，断线与排线留出纸纹 | [KiraPGR · 模型卡](https://huggingface.co/KiraPGR/Krea-2-chibi-sketch/blob/6c621df38a1e496bde85681ea7ec83c8f084dea9/README.md) | 同种子对照睁眼与闭眼，也看手和怀表变化 | 卡片、六格样图、提示与种子 |
| 合并模型 | [SilkyPalette ANIMA v1](#n04) | 人物插画、采样选型｜对照 Anima 街景半身像的表情与衣料明暗 | 美术风格方向：日系插画、平涂｜发束用窄亮块提光，衣褶以清晰色面塑形 | [Noginowa · 版本 3513304](https://civitai.com/models/3081199?modelVersionId=3513304) | 区分作者建议与三张街景样图的共同实值 | 版本说明、三图及正负词元数据 |
| 画风合集 | [12 月 9 款 LoRA · 跨站对照](#n05) | 画风选型、LoRA 搭配｜按模型编号区分 Anima 与 MOSS 等版本 | 美术风格方向：黑白留白、哥特墨线｜黑面白眼与深蓝绒面展示两种明暗组织 | [课秋雨 · bilibili](https://www.bilibili.com/video/BV1C5CZzcEDe/) · [ZoeJoe · 黑白](https://civitai.com/models/3080571?modelVersionId=3512259) · [哥特](https://civitai.com/models/3070893?modelVersionId=3497871) | 按简介九个编号查版本，再读三张原图参数 | 完整简介、九张资源卡、三张站外作品，未读视频画面 |
| 提示词教程 | [Ideogram 4.6 · 从大全景到近景](#n06) | 构图控制、提示词组织｜用对象框和局部编辑改变人物景别与视线 | 设计思路：景别、视线、明暗｜先删掉迫使镜头拉远的物件，再安排人物与鸟的视线 | [Silmas · Civitai](https://civitai.com/articles/41198) | 手和石栏仍在框内时，改焦距词难以收紧取景 | 教程正文及末版 JSON |
| 角色方法 | [角色 LoRA 与表情倾向](#n07) | 表情设计、角色 LoRA｜区分角色长相与反复出现的神态和姿势 | 设计思路：神态、身体语言｜把眼眉、头部倾斜和手势分开观察 | [HAMWN · Civitai](https://civitai.com/articles/41205) | 辨认数据集共现与底模偏好等不同解释 | 已读文章，作者提出假设 |
| 反推工作流 | [Easy Danbooru Tagger 3.0](#n08) | 自动提示、标签整理｜将图片反推词按服装、姿势和场景拆开 | 设计思路：提示词分组｜服装从头到脚排列，视线、手势和互动另存 | [Babidik · Civitai 3513255](https://civitai.com/models/2382524?modelVersionId=3513255) | 保留未分类词，检查转义括号的去重与排除 | 资源与版本说明，未读工作流文件 |
| 实用提示 | [植物标本与温室漫画两则](#n09) | 提示词组织、照片转绘｜分别从七项文字和单张照片组织植物画面 | 设计思路：主体分层、黑白关系｜用镜头词说明标本，用线条与网点区分建筑和暗叶 | [Mr数据杨 · 标本](https://www.bilibili.com/video/BV188C7zZEsS/) · [温室](https://www.bilibili.com/video/BV1xjywzLEZc/) | 读两种输入方式及作者描述的暗部损失 | 两条完整简介，视频帧未取 |
| 视频实践 | [LTX2.3 量化版与 Prompt Relay](#n10) | 漫剧工作流、时间线｜分开输入定妆图和场景图，分段描述镜头动作 | 设计思路：镜头节奏、动作连续性｜把相连动作留在同一段，减少频繁切换提示 | [贴吧用户_5XR7t7J · 贴吧](https://tieba.baidu.com/p/11278870701) | 辨别封装节点长度与原生时序的差异 | 首楼及回帖，未取工作流或视频 |
| 量化工作流 | [CreativeField Slim · Ideogram 4.6 dev](#n11) | 显存管理、兼容排错｜核对非官方混合量化方案所需文件和显存条件 | — | [rhymeas · Hugging Face](https://huggingface.co/rhymeas/CreativeField-Slim-for-Ideogram-4.6-dev/blob/b61b88530af31307ab7573f5b9dcc3549593be22/README.md) | 区分模拟 8 GB 的 2 MP 测量和原生 4K 峰值 | 模型卡、创建工作流 JSON、作者测量摘要 |

## 当日分享

<a id="n01"></a>

### 01 Atelier Board v0.5.0

**适用方向：构图控制、区域提示**｜用画板把透视、视线和光向写进分区提示

**设计思路：空间关系、布光**｜把视线和光线箭头绑定到具体对象

[wice2261 · 贴吧](https://tieba.baidu.com/p/11281834149) · [项目说明](https://github.com/wice2261-ux/atelier-board/blob/v0.5.0/README.md)

**原作者分享**　百度贴吧 stablediffusion 吧《把模糊想法转成可控构图的 AI 画板Atelier Board》，12 月 11 日 20:08:31。wice2261 把构图拆成可拖动的对象。可以从双人过肩、单点透视等八个模板起步，也可用 `push_draft_to_board` 铺出人物、前景、文字框、地平线和消失点。把“谁看谁”和“光从哪边来”分别画成箭头，移动对象时仍能追踪关系。

**公开资料**　Ref A–F 可区分参考，用构图检查发现文字框太小或锁定冲突。导出可选自然语言、标签、16 px 对齐的 MOSS JSON。ComfyUI 分支用 `CLIPTextEncode` 接 `ConditioningSetArea` 或百分比版本，再用 `ConditioningCombine` 汇合，另有 `EmptyLatentImage`。v0.5.0 还可去掉编号和网格，分别导出 `sketch-control.png` 与 `inpaint-mask.png`，遮罩支持羽化和反选。

**本库备注**　读到第 1、3–12 楼及 GitHub 版本 README。楼内有人希望补教程。导出的区域条件仍需接实际采样链，未检查生成文件或试接节点。

<a id="n02"></a>

### 02 星映 v3.0.0 · 连续漫画

**适用方向：多主体关系、漫画分镜**｜分开记录双人区域与跨格沿用的角色设定

**设计思路：角色连续性、分镜**｜固定服装和人物资料，逐格改变动作与机位

[lingning0806 · 创作指南](https://github.com/lingning0806/Anime_Prompt_Studio/blob/fab4797d9d9a5505360ec0be3c58bddb7acc3953/docs/creator_guide.md)

**原作者分享**　GitHub Anime_Prompt_Studio《星映创作库与连续漫画》，12 月 12 日 17:02:43 合入的版本。作者说明如何从已有配方延续人物、服装、正负提示和底模，单独编排每格的动作、镜头和对白。无外部输入的原生配方适合这样接续。项目 README 列有 SDXL、Illustrious、NoobAI-XL V-Pred 和 Anima DiT，各路线支持范围应逐项看指南。

**指南示例**　双人框按百分比给出，宽高至少 8%，框外留场景，重叠处主角优先。示例框为 `[[0,0,46,100],[50,0,50,74]]`，两人权重 `[0.64,0.68]`，次角精修 denoise 0.55。角色 LoRA 权重范围 0–1.5，共用同一权重文件不能靠分框将它拆开。两人都精修时逐人做带遮罩的 10 步处理，缩小范围可少碰到衣服。

**本库备注**　框限定条件覆盖范围，人物并不一定贴着边界。路径检查也无法识别被同名替换的权重。以上为文档示例，未取得某一格的实际出图记录。

<a id="n03"></a>

### 03 Krea 2 chibi sketch · 600 步

**适用方向：人物插画、表情控制**｜在 Krea 2 Turbo 上用短句改变铅笔肖像的眼神

**美术风格方向：彩铅、Q 版**｜象牙纸底衬大头小手，断线与排线留出纸纹

[KiraPGR · 模型卡](https://huggingface.co/KiraPGR/Krea-2-chibi-sketch/blob/6c621df38a1e496bde85681ea7ec83c8f084dea9/README.md)

**原作者分享**　Hugging Face《Krea 2 chibi sketch》，12 月 12 日 15:49:35 的版本。KiraPGR 公开了[六格示范](https://huggingface.co/KiraPGR/Krea-2-chibi-sketch/blob/6c621df38a1e496bde85681ea7ec83c8f084dea9/assets/samples.png)和[逐格提示与种子](https://huggingface.co/KiraPGR/Krea-2-chibi-sketch/blob/6c621df38a1e496bde85681ea7ec83c8f084dea9/assets/prompts.json)。前两格钟表匠都用 73219，把 `Both brown eyes are open.` 换成 `Both eyes are closed.`，保留怀表、衣领和纸面描述。

**本库看图**　六格中五格人物、一格水獭。人物多为宽圆脸、窄肩、蓬袖和小手，鼻口只占很小一块，脸颊用桃色短线排出红晕。头发边缘和衣褶的线条时断时续。前两格深色圆眼合成两道短弧，持表的手和表的位置也略变。右上本例约两到两个半头高，红衣人物背着大过躯干的蓝色琴盒，短腿迈上台阶，回头看向身后。纸鹤一格在蓝紫冷光里用向下看的圆眼表现惊讶。

**版本与限制**　作者在 Krea 2 Raw 上训练，rank／alpha 均 16，600 步。在 Krea 2 Turbo 修订 `98e0fe118d17c9e3547fbb2e25acdbae2cadf7c7` 上用 BF16，六格强度 1.0、尾词 `chibi sketch`、1024×1024、8 步、guidance 0.0。0.85 是另一档对照。作者报告 6 组词共 30 张，未覆盖拥挤场面与宽构图。本库只看上述六格。使用受 Krea 2 社区许可约束。

<a id="n04"></a>

### 04 SilkyPalette ANIMA v1

**适用方向：人物插画、采样选型**｜对照 Anima 街景半身像的表情与衣料明暗

**美术风格方向：日系插画、平涂**｜发束用窄亮块提光，衣褶以清晰色面塑形

[Noginowa · 版本 3513304](https://civitai.com/models/3081199?modelVersionId=3513304)

**原作者分享**　Civitai《SilkyPalette ANIMA》v1，12 月 12 日 10:00:31。按作者描述，这是偏平涂的 Anima 合并模型，配 `qwen_3_06b_base.safetensors` 和 `qwen_image_vae.safetensors`。建议 CFG 4–5、20–40 步，偏好 ER SDE／Beta、4.5、32 步，另列 Euler A／Normal 作为柔和方向。页面标注 CircleStone Labs Non-Commercial License v1.2。

**本库看图**　[树旁正面](https://civitai.com/images/151927325)、[插袋侧倾](https://civitai.com/images/151927339)、[眨眼比 V](https://civitai.com/images/151927353)均在街景中把人物放在近处。三例下颌短而收尖，双眼宽大、上睫线深，鼻尖和嘴以很小的亮点或短线交代。眼神朝镜头，从轻笑到张口眨眼。第一例双臂向身前收，第二例上身倾斜，宽外套和手肘撑开轮廓，第三例泡袖与收腰形成反差。深发上留分段亮带，袖褶暗部边界清楚。取景以半身为主。

**同图资料**　三例按上面顺序种子为 `24441493347167`、`936814483662977`、`364544885331772`。元数据同列 `SilkyPaletteANIMA_v1`、短值 `a01ccad90c`（算法及范围未核）、1136×1440、`er_sde_beta`、32 步、CFG 4.5。第三例正向含 `one eye closed`、`v over eye`、`(head tilt:1.1)`。读到正负词，未据通用建议补写每张的编码器及 VAE。

<a id="n05"></a>

### 05 12 月 9 款 LoRA · 跨站对照

**适用方向：画风选型、LoRA 搭配**｜按模型编号区分 Anima 与 MOSS 等版本

**美术风格方向：黑白留白、哥特墨线**｜黑面白眼与深蓝绒面展示两种明暗组织

[课秋雨 · bilibili](https://www.bilibili.com/video/BV1C5CZzcEDe/) · [ZoeJoe · 黑白](https://civitai.com/models/3080571?modelVersionId=3512259) · [哥特](https://civitai.com/models/3070893?modelVersionId=3497871)

**原作者分享**　课秋雨《12 月新作 9 款画风 LoRA｜泼墨水彩、高饱和撞色、天鹅绒哥特、黑白留白》，12 月 12 日 05:14:06，P1 128 秒。作者在简介中称为自训，每款附 Civitai 模型 ID。对应页面署名 ZoeJoe，以下按 ID 对照，账号身份未独立核实。一个 ID 可能有多套底模，表中各选一个可查版本，片中实际版本未知。

| 简介顺序与版本入口 | Civitai 版本 |
|---|---|
| 01 [Lue](https://civitai.com/models/3070982?modelVersionId=3512803) | MOSS Image SFT v1.0，另列 Base、MiniMax H3 |
| 02 [MikaPikaZo](https://civitai.com/models/3071112?modelVersionId=3508536) | MOSS Image Base v1.0 s2200 |
| 03 [Gothic Victorian Storybook Ink](https://civitai.com/models/3070893?modelVersionId=3497871) | MOSS Image Base v1.0 s2200，12 月 4 日发布，随合集回看 |
| 04 [Cogecha](https://civitai.com/models/3074385?modelVersionId=3503312) | MOSS Image Base s1200 |
| 05 [Mellow Kaede](https://civitai.com/models/3075628?modelVersionId=3504963) | MOSS Image Base v1.0 s800 |
| 06 [Negative Space Monochrome](https://civitai.com/models/3080571?modelVersionId=3512259) | Anima v1.0，12 月 11 日 18:55:17，另列 Illustrious |
| 07 [Ozaki Domino](https://civitai.com/models/3075624?modelVersionId=3504958) | MOSS Image Base v1.0 s1200 |
| 08 [ask_askzy](https://civitai.com/models/3070926?modelVersionId=3506616) | Anima v2.0 ep16，另列 MOSS 与 Illustrious |
| 09 [Arknights CG](https://civitai.com/models/3079313?modelVersionId=3510414) | MOSS Image Base v2.0 |

**黑白两例，本库看图**　[林间回望](https://civitai.com/images/151859950)以侧身回头的长线条带出腰胯转折，[俯拍仰视](https://civitai.com/images/151859951)把手臂斜线铺在向下散开的裙面上。窄下颌、脸和手臂压成大片黑色，鼻口几乎隐去，靠亮白眼形与头部转向交代视线。银灰头发、衣褶与背景仍有很多浅灰层次。尖耳和长裙是这两例的角色设定。

**两张 PNG 的实际配置**　正向均以 `safe, 1girl, @valeria19` 开头，第二张还有 `from above, looking up, foreshortening`。内嵌节点列出 `anima-base-v1.0.safetensors`、`qwen_3_06b_base.safetensors`、`qwen_image_vae.safetensors`，模型侧加载 `graphic_bw_v2_anima_47-000012.safetensors` 0.85，shift 3，896×1344，er_sde／simple，35 步，CFG 4.5，denoise 1，依次为种子 91044、91022。已读正负文本及相关节点，未核权重文件哈希。

**哥特单例**　[阳台持扇](https://civitai.com/images/150838772)本例呈现侧倚姿态，蓬袖和裙摆扩宽外轮廓，窄尖下巴、斜长红眼与微收的嘴形成克制神情。钴蓝反光沿密卷发和深色绒面弯折，浅扇与脸形成两个亮点。图片参数记为 `moss_image_base_int8_convrot`、`gothic_victorian_ink_moss:1`、832×1248、Euler／Simple、50 步、CFG 3、种子 9502，负向 `nsfw`。作者另建议无触发词、强度 0.85–1、shift 5、SLG 22 至 end 1，图片字段未证明其实际 shift 和 SLG。

<a id="n06"></a>

### 06 Ideogram 4.6 · 从大全景到近景

**适用方向：构图控制、提示词组织**｜用对象框和局部编辑改变人物景别与视线

**设计思路：景别、视线、明暗**｜先删掉迫使镜头拉远的物件，再安排人物与鸟的视线

[Silmas · Civitai](https://civitai.com/articles/41198)

**原教程**　《Steering Ideogram 4.6 from Wide Painterly Concept to a 35mm Character Study》，12 月 12 日 16:17:16。Silmas 记录了一个具体的改稿过程。要求镜头靠近的同时又要求把手和石栏完整放入画面，写上 100mm 仍然给近景留不出空间。作者删掉这两个对象，改为只交代头、衣领和上身。

**公开做法**　作者讨论 Ideogram 4.6 和 Dev，使用原始 JSON 时关闭 Magic Prompt。坐标按 `[ymin,xmin,ymax,xmax]`、0–1000 排列。末版人物框 `[115,0,1000,825]`，乌鸦框 `[380,540,660,820]`。人物直视镜头，乌鸦望向右边遗迹，保留一处右侧微弱暮光，左脸融进阴影，避免颈后亮边。固定种子后头仍歪，作者再定向编辑头颈。

**本库备注**　最方便借鉴的是先检查“必须入镜”的清单，再改镜头词。以上是原文步骤和末版坐标，未逐张评图或还原作者每轮设置。

<a id="n07"></a>

### 07 角色 LoRA 与表情倾向

**适用方向：表情设计、角色 LoRA**｜区分角色长相与反复出现的神态和姿势

**设计思路：神态、身体语言**｜把眼眉、头部倾斜和手势分开观察

[HAMWN · Civitai](https://civitai.com/articles/41205)

**原作者分享**　《Beyond Character Appearance: Latent Expression Bias in Character LoRAs》，12 月 12 日 19:01 发布，19:04 更新。HAMWN 提出，角色反复带着相似的眼眉、偏头角度或手势出场，可能与训练图中的共现有关。作者把外貌、神态、身体动作和镜头安排分开描述，便于漫画作者讨论角色在不同格子里的表现。

**证据边界**　原文建议在相同底模、种子和采样条件下，把 LoRA 开关与有无明确姿态表情词交叉比较，再观察多种子差异。作者将它列为待检验方法，四类特征是观察角度。仅凭相似姿势还排除不了底模先验。未见可据此下定论的成组测量，本库未做实验。

<a id="n08"></a>

### 08 Easy Danbooru Tagger 3.0

**适用方向：自动提示、标签整理**｜将图片反推词按服装、姿势和场景拆开

**设计思路：提示词分组**｜服装从头到脚排列，视线、手势和互动另存

[Babidik · Civitai 3513255](https://civitai.com/models/2382524?modelVersionId=3513255)

**原作者分享**　《Easy Danbooru Tagger for ComfyUI with Clothing & Pose Separation (Image Captioning)》3.0，12 月 12 日 08:52:36。Babidik 按换装和姿势复用的需求拆分图片标签。衣物按穿戴位置排序，另一组涵盖表情、视线、取景、手势和互动，场所和灯光可分开看。

**版本变化**　说明列有 EVA02 Large、ViT、SwinV2、ConvNeXt。多个识别模型同时返回带括号的词时，旧版会重复添加。3.0 修订了 `star \(symbol\)` 这类词的去重和排除处理，并把没有匹配到分类的词放进 Unclassified。本库建议阅读时留意这一栏，避免把没分好类的词误当成没识别。未读图文件内的阈值和依赖版本。

<a id="n09"></a>

### 09 植物标本与温室漫画两则

**适用方向：提示词组织、照片转绘**｜分别从七项文字和单张照片组织植物画面

**设计思路：主体分层、黑白关系**｜用镜头词说明标本，用线条与网点区分建筑和暗叶

[Mr数据杨 · 标本](https://www.bilibili.com/video/BV188C7zZEsS/) · [温室](https://www.bilibili.com/video/BV1xjywzLEZc/)

**原作者分享**　bilibili《【ComfyUI】把七项描述拼成标本摄影提示词》（12 月 10 日 15:20:47，72 秒）把主题、风格、主体、氛围、文字约束、镜头、补充条件分开填，再合成一条植物标本提示。这个拆法便于单独保留画面里的文字要求。

**另一种输入**　《【ComfyUI】把温室照片印成黑白漫画单格》（12 月 12 日 11:54:28，101 秒）从一张温室照片提线，再叠网点和单格边框。按作者描述，536×536 时屋顶钢架清楚，暗处植物则并成黑影。本库只读到两份完整简介和分 P 信息，未核实画面、底模、提线阈值和节点图。

<a id="n10"></a>

### 10 LTX2.3 量化版与 Prompt Relay

**适用方向：漫剧工作流、时间线**｜分开输入定妆图和场景图，分段描述镜头动作

**设计思路：镜头节奏、动作连续性**｜把相连动作留在同一段，减少频繁切换提示

[贴吧用户_5XR7t7J · 贴吧](https://tieba.baidu.com/p/11278870701)

**原作者分享**　百度贴吧 comfyui 吧《4060Ti 16G｜LTX2.3 跑出40秒漫剧视频》，12 月 11 日 00:51:44。楼主将定妆图与背景图分两路输入，用 `Prompt Relay Encode (Timeline)` 分段改提示。作者反馈，切得太碎会让动作变形。帧数用 INT 固定为 fixed，VHS 合成 MP4，尾部清缓存。

**本库备注**　作者提示第三方封装可能在内部插帧或上采样，面板 length 不能直接代入原生 LTX 潜空间长度公式。40 秒是楼主在 4060 Ti 16 GB 上报告的个例，已接近显存上限。读到两楼，量化档位、原生帧数、分辨率和完整节点版本未知。

<a id="n11"></a>

### 11 CreativeField Slim · Ideogram 4.6 dev

**适用方向：显存管理、兼容排错**｜核对非官方混合量化方案所需文件和显存条件

[rhymeas · Hugging Face](https://huggingface.co/rhymeas/CreativeField-Slim-for-Ideogram-4.6-dev/blob/b61b88530af31307ab7573f5b9dcc3549593be22/README.md)

**原作者分享**　《CreativeField Slim for Ideogram 4.6 (unofficial)》，12 月 13 日 03:53:20 更新。rhymeas 将图像网络存为 3 bit，文字模型保留 4 bit。作者称 3 bit 文字模型在一项改色编辑中失效。仓库只提供方案和加载节点，需自备官方文件并遵守 Ideogram 非商业许可。

**[创建工作流](https://huggingface.co/rhymeas/CreativeField-Slim-for-Ideogram-4.6-dev/blob/b61b88530af31307ab7573f5b9dcc3549593be22/workflows/create.api.json)**　SlimModel 和 SlimTextEncoder 分别接 `ideogram_4.6_int8_convrot.safetensors`、`qwen3vl_8b_int8_convrot.safetensors`，VAE 为 `flux2-vae.safetensors`。作者列出 Comfy 的 `w3a8_int8` 与 `asym_w4a8_int8`。

**测量边界**　作者在 24 GB 卡上预占 16 GB 模拟 8 GB，2 MP 峰值 6.4 GB，另列原生 4K 峰值 13.9 GB。44 条文字提示完全正确率从 63.6% 到 61.4%，报告差值 −2.3 个百分点，95% 区间为 −9.1 至 4.5。区间包含零，也容许一定退化。读到卡片和 JSON，未复核原始评分、实体 8 GB 卡或运行结果。

## 来源覆盖与检索记录

以下为北京时间 12 月 13 日 04:04–04:14 的实际检索与核对。绑定云环境就绪后执行 `pwd` 成功，归档前再次确认可用。无需连接个人 Codespace。前两天的终端故障记录保留，以下补查计入今天。数量为对应返回页，跨入口有重叠。

| 平台／吧名 | 实际入口或查询 | 检查时间与读取范围 | 结果／限制 |
|---|---|---|---|
| stablediffusion 吧 | aiotieba 4.8.2，仓库只读脚本 CREATE 第 1、2 页 | 04:04 起，30＋30 条，各页可见时间下至 12 月 9 日 05:38、6 日 23:42 | 收录 [Atelier Board](#n01)。带空格的 stable diffusion 返回 stable 吧 26 条，排除 |
| comfyui 吧 | 同工具，独立查询 CREATE 第 1、2 页 | 04:04 起，27＋30 条，首屏下至 12 月 10 日 13:33，第二页下至 3 日 11:26 | 收录 [LTX2.3 漫剧](#n10)。两吧以具体首楼核实日期 |
| 贴吧全站 | 最新搜索“工作流 分享”“LoRA 画师”“提示词 教程”“Krea2”“Anima” | 04:04–04:06，分别返回 18、5、28、26、30 条，结合列表按 tid 去重选读 10 个帖页 | 另读 [Ideogram 界面](https://tieba.baidu.com/p/11277739081)、[MOSS 讨论](https://tieba.baidu.com/p/11277068804)等。未启动备用 |
| bilibili | bilibili-api-python 17.4.2，pubdate 排序。“ComfyUI 教程”第 1–16 页，另查生图 模型、Anima 生图、LoRA 画风、AI生图 提示词、ComfyUI 姿态 深度、ComfyUI 工作流 分享、LoKr 训练、多人物 构图各一页 | 04:04–04:07，主词第 15 页越过 12 月 10 日约 04:05。关键词去重 449 BV，窗内 338。另读 UID 投稿 30 条。合计精选 9 条取完整简介及分 P | 姿态深度与 LoKr 两词所看页仅见旧稿。6 条查指定字幕和媒体，均受限，见下 |
| Hugging Face | 文生图按创建及修改、图生图按修改，另查 Anima、Illustrious、NoobAI、ControlNet、LoKr、Krea2、MOSS-Image、Ideogram | 04:04 起，三组 80／90／50，关键词各限 20。8 份候选 README 取到 7 份 | Dark_Garden_Illustrious 返回 401。MOSS Tile V1 与 [11 月 20 日](../2026-11-20/README.md)重合。选两项并跟读样图或配置 |
| GitHub | ComfyUI 加 workflow、LoRA、prompt、upscale、pose、sampling，pushed 自 12 月 11 日，按更新排序 | 04:04 起，各页 25／25／25／25／12／6 条。对照上次日期并读指定提交、版本指南和跨站引用 | 选星映并与贴吧合并记录画板。仓库活动时间仅作筛选 |
| Civitai 社区／论坛 | 最新文章、模型、LoRA、工作流、Checkpoint、作品及帖子页，另按模型 ID 与版本跳转 | 04:04 起，文章 40 条选取 10 份详情响应，模型分组 50／40／40／30，查 8 个候选版本和 9 个视频关联模型。作品入口 30 条 | 通用作品列表未取到配方，改从版本图核实六例。两个版本的评论请求 404，未取得讨论正文。文章、模型说明和图片参数分列 |
| Reddit · r/StableDiffusion | 最新 JSON、网页、RSS、近一周 workflow 搜索及具体帖子 | 04:04 起，列表和搜索 403，RSS 404，网页 200 只回框架 | 转引见下，原站受限 |
| Reddit · r/comfyui | 单独查同类入口并打开两条引用 | 04:04 起，列表和搜索 403，RSS 429，网页和具体帖均为通用框架 | 原站受限，两个社区均不推进读取日期 |
| 其他 | Latent Space 公开索引与五篇摘要、GitHub 引用、note.com | 本轮补查 Reddit 缺口和其他作者线索 | 前两者只作定位，note.com 403 |

<a id="sena404"></a>

### Sena404 及 B 站媒体读取

[系列索引](../2026-11-09/notes/Sena404画师串与相关分享.md)中已核至投稿第 35 期／片内第 45 期。UID 341674866 投稿首屏跨 10 月 28 日至 12 月 12 日。本轮新增 [anima画师串第四十期](https://www.bilibili.com/video/BV1YCCjzFE1k/)（12 月 10 日 18:21:34）和[第四十一期](https://www.bilibili.com/video/BV1jzywz8E9w/)（12 月 12 日 12:15:32）。两条 P1 各 54 秒，完整简介均只有 `-`。主媒体 567、同一 SDK 响应的一个备用 403。只更新投稿记录，未推算片内编号、画师名或权重。第 36–39 期未重复请求。

这两期、课秋雨合集、Mr数据杨两条及 [Snap ref 示例](https://www.bilibili.com/video/BV1dQCszdEW7/)均查了 zh-CN 字幕，提示需登录。六条媒体主备均遇 403／567，未取得平台字幕、抽样帧、OCR、ASR 或片内配置。未提取浏览器凭据，未循环换源。第 5 项图像观察来自 Civitai 的公开图片。

### Reddit 转引待核

从 [12 月 7 日](../2026-12-07/README.md#来源覆盖与检索记录)的实际可读个帖范围接续。以下仅能核实外站引用，未计入分享数，也未认定原帖作者、发布时间或评论结论。

- r/StableDiffusion　[Latent Space 摘要](https://latent.space/p/ainews-the-race-for-the-personal-superintelligence-muse-30m-mau-32-d14-retention-beating-chatgpt-mus/)引向 [Ideogram 4.6 Dev 发布帖](https://www.reddit.com/r/StableDiffusion/comments/1yguy2b/introducing_ideogram_46_dev_with_open_weights/)。[AnastasiyaW 的资料页](https://github.com/AnastasiyaW/knowledge-space/blob/9017ade0da5a0349f994216c1fda41c783d4695b/docs/projects/ideogram-4-6.md)列出 [AMA](https://www.reddit.com/r/StableDiffusion/comments/1yhoehw/ideogram_46_dev_ama_with_ideogram_ceo_and_head_of/) 和[使用感受](https://www.reddit.com/r/StableDiffusion/comments/1yi893k/my_thoughts_on_ideogram_46/)。
- r/comfyui　[Emperiusm 的 12 月 10 日记录](https://github.com/Emperiusm/skill_library/blob/61e7cc8704dada5ef6db98b3f841c9454cfc1f7c/docs/scout-reports/have-vs-need-2026-12-10.md)列出 H3 显存与风格相关线索 [1yh3o22](https://www.reddit.com/r/comfyui/comments/1yh3o22/) 和 [1yfx9t2](https://www.reddit.com/r/comfyui/comments/1yfx9t2/)。

## 后续关注与更正

优先补读 Reddit 两版原帖与 Civitai 版本讨论。若 B 站媒体恢复，补 Sena404 投稿 36–41 的片内号、字面标签与画面，并核实课秋雨片中各底模版本。出现原作者修订时保留旧版本和日期，回链更正。
