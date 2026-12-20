# 2026-12-21 每日生图社区发现

- **日期与时间窗**　北京时间 2026 年 12 月 21 日 03:57–04:08。按[19 日实际覆盖](../2026-12-19/README.md#来源覆盖与检索记录)和[20 日缺站记录](../2026-12-20/README.md#来源覆盖与检索记录)，两吧、bilibili、Hugging Face 与 Civitai 从 19 日 04:02 重叠补查。GitHub 从 20 日 04:00 起，Civitai 高频列表和 Reddit 另追旧缺口。下文时间均为北京时间。
- **类型与状态**　每日广泛发现，收录 13 项。云端终端本次可用。Reddit 原帖、B 站字幕与视频、Civitai 版本评论等仍受限。N05、N09、N11 回链前期记录。文末另列转引与历史补核。
- **资料与署名**　感谢各位作者公开分享。下文为本库中文概述、选段译述、浏览标注与学习备注。请通过原文阅读完整教程、查看示例和许可、支持原作者。标明看图的部分限于所列示例，未取得的逐图参数未知。未安装节点、下载大模型、编译加载、原样或偏离复跑、成图、验证收益或取得用户评价。

## 今日值得阅读

- [ゆうり的咖啡馆对照](https://note.com/yuuri_seisaku/n/n03b6c46747c1)用一枚铃铛辨认角色特征有没有串到另一个人身上。[三张图的变化](#n01)值得连起来看。
- [byvfx 的三通道流程](https://github.com/byvfx/comfyui-workflows/blob/d382b13a3730d49320f8f72c1c4499628c4992d2/README.md)把立体形状、线条和材质拆开处理。[节点记录](#n06)指出了色块和控制强度的细节。
- [鹿灵图](https://civitai.com/images/152820998)的树影、发光鹿角和水中倒影如何排布？[作品元数据](#n07)还说明了为什么仅凭这张图无法还原首轮生成。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 双人实践 | [咖啡桌前，谁戴着铃铛？](#n01) | 多主体关系、区域采样｜先定双人座位，再分区加载各自的角色 LoRA | 设计思路：构图优先、特征归属｜先让两个人坐稳，再检查铃铛和发辫属于谁 | ゆうりの製作ログ · [ComfyUIで2人のキャラを混ざらずに描くまで](https://note.com/yuuri_seisaku/n/n03b6c46747c1) | 三种画法中分别出现了复制、融合和局部残留 | 日文正文、后记、三张配图 |
| 社区讨论 | [MOSS 双人互动时角色特征混用](#n02) | 多主体关系、LoRA｜比较双参考图、区域权重与布局文字的不同用法 | 设计思路：区域归属｜用人物框限定外观，用场景描述交代互动 | 传统女人😘 · [人物lora局限性太大](https://tieba.baidu.com/p/11314223158) | 回复提供了分区工具，也有不同使用体验 | 首楼及 2–4 楼、关联项目文档 |
| 图像编辑 | [先换姿势，再把原来的衣服换回来](#n03) | 姿态控制、服装一致性｜按 Qwen 2.1 编辑、二采和换装的顺序查偏差 | 设计思路：姿态与服装分步｜先完成动作，再用原图或四视图补回服饰 | 贴吧用户_5XMt7yW · [生图经验分享，关于图片一致性的保持，尤其是衣物和姿态](https://tieba.baidu.com/p/11310281292) | 把动作参考和衣服参考分开保留 | 首楼五步及 2–3 楼 |
| 提示词 | [Krea 2 连续镜头的六条提示规则](#n04) | 提示词组织、角色一致性｜把固定身份、当镜服装和视线目标分开写 | 设计思路：镜头语言、视线引导｜把机位写成空间坐标，把目光落到具体道具 | gmanski · [One character, many shots: six Krea 2 prompt rules for consistent sequences](https://civitai.com/articles/41724) | 避免把临时服装或参考图姿势固定下来 | Civitai 正文与作者课程入口 |
| 节点实践 | [Anima 双人采样中何时加入共同场景](#n05) | 多主体关系、采样｜区分 Anima Turbo 和 Base 的共同提示介入强度 | 设计思路：共享背景、角色分述｜同一背景写进各段，动作和站位由场景段串联 | tosermepls · [Multiple character Loras in one image - no bleed](https://civitai.com/articles/41312) | 理解分离距离和场景介入之间的取舍 | 教程正文，未取附件 |
| 工作流 | [从三张渲染通道图到生物肖像](#n06) | 深度、线稿、分区提示｜用同帧三张图分别约束形体、轮廓和表面 | 设计思路：结构与材质分工｜深度定体积，线稿定褶皱，色块分开眼睛与皮肤 | byvfx · [ComfyUI workflows · Render passes to creature](https://github.com/byvfx/comfyui-workflows/blob/d382b13a3730d49320f8f72c1c4499628c4992d2/README.md) | 把轮廓漂移、描边太硬与接缝分别定位 | README、节点图、四栏示例实看 |
| 模型与作品 | [FantasyCel v1.0 与林中鹿灵](#n07) | 奇幻插画、放大精修｜从低视角水面构图读到作品的二次采样参数 | 美术风格方向：夜林幻想、冷色辉光｜青白鹿角如花枝展开，涟漪切断倒影 | lazyelysia · [FantasyCel v1.0](https://civitai.com/models/3089329?modelVersionId=3525779) · [作品 152820998](https://civitai.com/images/152820998) | 辨认图中低机位与放大阶段的证据 | 版本、原图实看、作品 meta 和 14 节点 |
| 特化模型 | [Chibimusubi Mix Anima v1.0](#n08) | 人物插画、Q 版造型｜看短身比例在近景手势和全身运动中的差别 | 美术风格方向：Q 版、赛璐璐｜大圆眼与小下巴配短四肢，衣褶用整块阴影概括 | AI_Omusubi · [Chibimusubi Mix Anima v1.0](https://civitai.com/models/3088611?modelVersionId=3524712) | 作者说明与两幅图的放大模型不同 | 版本、两图实看、内嵌工作流 |
| 模型更新 | [Anima-Gem 2.9B v3](#n09) | 后训练、模型选型｜区分 v3 出图、v2 复查旧种子与 v1.1 微调 | 美术风格方向：日系插画、暖色逆光｜两例都用金色边光把深色发束或衣摆从背景中提亮 | zamay · [HF 模型卡](https://huggingface.co/zamay/Anima-Gem-2.9B/blob/3dfef6ca5fe26365af5b235fa163e4aa0946e6e1/README.md) · debil2000 · [Civitai v3](https://civitai.com/models/3086582?modelVersionId=3525849) | 读清作者 48 题对照的真正基线 | 双站版本文字、两幅作品与参数 |
| 视频与模型卡 | [MOSS-Image 的 Gemma3-270M 文本编码器](#n10) | 资源选型、兼容排错｜分清合并主干与外挂投影，了解中文招牌风险 | — | 昵称咋写233 · [【氛围训练】MOSS-Image, 但是文本编码器是 Gemma3 270M????](https://www.bilibili.com/video/BV1rqUHzTED4/) · cyberlangke · [模型卡](https://huggingface.co/cyberlangke/moss-image-mini-encoder/blob/762ef293dbd23736cefe9eba5951ed04b61c5f29/README.md) | 小编码器可能影响字形和长描述理解 | 简介、HF 卡、GitHub 作者测量 |
| 工作台更新 | [全能生图工作台 V8.5 多人版](#n11) | 多人关系、姿态控制｜查看 MOSS 与 Anima 的多人机位和手部对位入口 | 设计思路：接触动作｜用双手接触展示自动对位失误后如何改为手动定位 | lyf的3号小笨蛋 · [【moss/anima】想要什么动作自己摆？多人版来了！ 全能生图工作台 V8.5](https://www.bilibili.com/video/BV1dZUjz7E8T/) | 简介明确保留了一次自动对位未命中的示范 | 完整简介和分 P，未读画面 |
| 采样教程 | [SDXL 的步数与 CFG 双轴图](#n12) | 采样精修、参数阅读｜用同一种子横读步数，纵读提示引导强度 | 设计思路：色彩与细节｜分开观察建筑边缘、秋叶饱和度和水面反光 | Tomeka · [Understanding Sampling Steps and CFG in ComfyUI: A Visual Guide](https://civitai.com/articles/41737) | 20 到 40 步的变化需连同 CFG 一起看 | 教程设置与分图解说 |
| 后处理 | [SDXL 转像素画，抖动是否适合面部？](#n13) | 像素画、色彩处理｜先固定调色板，再比较抖动对肤色块的影响 | 设计思路：限色与块面｜把色带和点状噪声分开看，检查近邻放大的影响 | 真夜中のAI工房 · [SDXLのドット化後処理、ディザリングは効くか](https://note.com/mayonaka_ai_kobo/n/n3129499553bb) | 调色板生成与颜色映射分两次做 | 日文公开正文、数据摘要 |

## 当日分享

<a id="n01"></a>

### N01 咖啡桌前，谁戴着铃铛？

适用方向：多主体关系、区域采样｜先定双人座位，再分区加载各自的角色 LoRA

设计思路：构图优先、特征归属｜先让两个人坐稳，再检查铃铛和发辫属于谁

**作者分享**　ゆうりの製作ログ · [ComfyUIで2人のキャラを混ざらずに描くまで](https://note.com/yuuri_seisaku/n/n03b6c46747c1)，note，12 月 20 日 23:52。作者用一枚铃铛追踪角色特征。金发的ルチア应戴铃铛，银发的ラナ应有侧辫和红发带。两份 LoRA 共用一段描述时，四张都把铃铛画给了两人。直接左右拆词时，四张都把两人合成了一人。改用 RegionalSampler，先让全图构图形成，再分区使用各自的描述和 LoRA，四张里没有再复制铃铛。作者记时约 52 秒一张，约为直接叠加的两倍。

**本库看图**　实看正文三张咖啡馆示范。两人靠近窗边，细碎的暖色反光沿发丝、浅色衣褶和杯沿分布。第一张两人颈前各有银色铃铛。第二张只剩一张脸，左右眼分呈蓝、金两色。第三张金发人物直坐，银发人物支颊，两人都朝画外微笑，浅色尖下颌、明亮的大眼与细眉在逆光中很清楚。银发人物颈前仍有红结。

**阅读边界**　作者报告第三组四张都残留红结，仅一张清楚画出侧辫。后记的重叠构图头像换过 LoRA，耳侧蓝结还做了后期补绘，独立于上述对比。未取得底模版本、分区界线、切换步和全组原图。

<a id="n02"></a>

### N02 MOSS 双人互动时角色特征混用

适用方向：多主体关系、LoRA｜比较双参考图、区域权重与布局文字的不同用法

设计思路：区域归属｜用人物框限定外观，用场景描述交代互动

**楼主分享**　传统女人😘 · [人物lora局限性太大](https://tieba.baidu.com/p/11314223158)，百度贴吧 stablediffusion 吧，12 月 20 日 13:57。楼主训练的两个 MOSS 人物分别单出时可用，互动时特征混用，更倾向编辑模型的双参考图。未给底模小版本、训练集、权重或提示。

**社区反馈**　2 楼血刃高悬提到区域 LoRA，明确只试过三人，未试复杂互动。3 楼 dw不平凡 也遇到多人动作不稳。4 楼雷蛇Official 表示用 layout 加人物特征限定能同框。各楼条件不同，不能据此判定哪种方法胜出。

**本库追读**　2 楼引出的 [csywtf · MOSS-Image Regional LoRA + Layout Prompt](https://github.com/csywtf/comfyui-moss-image-fancy-bbox/blob/c4d74f6d55cc234d1150e6d6b956e6a846acb7c5/README.md) 为 11 月 10 日 12:24 提交快照，按历史资料补读。每个框能分别携带布局描述、配色和有独立强度曲线的 LoRA，节点输出补丁后的模型和布局字符串。框能分开写外观，手的接触与前后遮挡仍需单独说明。未读楼中楼或附件。

<a id="n03"></a>

### N03 先换姿势，再把原来的衣服换回来

适用方向：姿态控制、服装一致性｜按 Qwen 2.1 编辑、二采和换装的顺序查偏差

设计思路：姿态与服装分步｜先完成动作，再用原图或四视图补回服饰

**楼主分享**　贴吧用户_5XMt7yW · [生图经验分享，关于图片一致性的保持，尤其是衣物和姿态](https://tieba.baidu.com/p/11310281292)，百度贴吧 comfyui 吧，12 月 19 日 11:00。先由参考图逆推提示，用多底模和种子挑选底图。用 Qwen 2.1 编辑换姿势，提示里同时写明目标动作。若姿态显得生硬，作者把换姿后的图作为潜空间起点，让 K 采样器从中间步介入，二采沿用原设置，提示从换姿结果重新逆推。

**作者建议与本库备注**　再用编辑模型把底图衣服换回去。作者建议可先准备四视图，按需加一致性 LoRA，最后再决定是否修脸。值得保留的是两个参照各管什么，避免精修后的图成为唯一服装依据。未取得具体底模、LoRA、起止步、例图或工作流。回复未补实参，参考素材使用仍须核实许可。

<a id="n04"></a>

### N04 Krea 2 连续镜头的六条提示规则

适用方向：提示词组织、角色一致性｜把固定身份、当镜服装和视线目标分开写

设计思路：镜头语言、视线引导｜把机位写成空间坐标，把目光落到具体道具

**作者分享**　gmanski · [One character, many shots: six Krea 2 prompt rules for consistent sequences](https://civitai.com/articles/41724)，12 月 19 日 08:23 发布，21 日 02:07 更新。作者把年龄段、脸、头发、肤色、永久标记和体型放入身份段。衣服、表情、动作、环境、光线与镜头逐张重写。引用照片时，明确哪些特征保留，哪些姿势和背景忽略，尽量用干净的头肩照。

**本库译述**　每张都重新交代在场人物和手中物。用机位高度、角度和距离表示视角，避免提及一个模型可能画出来的旁观者。双人图明确人数、姓名、左右站位和四只手的动作。把“看向旁边”改成“看向 Jade 手里的咖啡杯”，视线就有了落点。[作者配套课程](https://www.gmanski.com/academy/characters/06-one-character-many-shots)另有模板入口。正文未绑定某次采样、权重版本或完整成图配置。

<a id="n05"></a>

### N05 Anima 双人采样中何时加入共同场景

适用方向：多主体关系、采样｜区分 Anima Turbo 和 Base 的共同提示介入强度

设计思路：共享背景、角色分述｜同一背景写进各段，动作和站位由场景段串联

**作者分享**　tosermepls · [Multiple character Loras in one image - no bleed](https://civitai.com/articles/41312)，Civitai，12 月 20 日 01:45 发布、02:08 更新。接续 [18 日 raspie10032 的节点示例](../2026-12-18/README.md#n04)。这次是使用者在 Anima 上的配参经验，原文未标所用节点版本。先按各自 LoRA 写触发词，再在共同提示里写站位和动作。需要背景统一时，各段都放相同的背景词。

**作者用值**　LoRA 强度 1.0，偏好 Euler / simple。初始空间分离约 0.65 时人物更近，也较易粘连，0.90 时可能隔得太远。作者把 `initial_common_prior` 降至 0.01–0.05，`common_after_step3_boost` 在 Turbo 用 0.60、Base 用 0.10。Turbo 建议为 8 步、CFG 1。不能将这些经验值逐项套到附件中的每张图。未下载附件，作者也没有逐一测试其他家族。

<a id="n06"></a>

### N06 从三张渲染通道图到生物肖像

适用方向：深度、线稿、分区提示｜用同帧三张图分别约束形体、轮廓和表面

设计思路：结构与材质分工｜深度定体积，线稿定褶皱，色块分开眼睛与皮肤

**作者分享**　byvfx · [ComfyUI workflows · Render passes to creature](https://github.com/byvfx/comfyui-workflows/blob/d382b13a3730d49320f8f72c1c4499628c4992d2/README.md)，GitHub，12 月 21 日 02:49 提交。作者报告在 ComfyUI 0.44、12 GB 显卡使用。深度、线稿、纯色遮罩必须来自同一帧。形状偏离时提高深度控制，像描线稿时降低线条强度，分区接缝硬时增加对应遮罩模糊。另一份从静帧输出 EXR 的图只读说明。

**本库看图**　[四栏示范](https://github.com/byvfx/comfyui-workflows/blob/d382b13a3730d49320f8f72c1c4499628c4992d2/examples/render_passes_to_creature.jpg)左侧红色头肩、绿色眼区和蓝底分得很开。中间两栏分别保留大块明暗与面部细褶。右栏本例呈现额顶宽大、下颌急收的正面生物头像，眼窝深陷，细唇微抿，视线平直。冷绿暗底衬出头顶一束白光，浅色皮肤上的刻痕和颈侧肌束沿线稿延伸。

**本库读配置**　[工作流](https://github.com/byvfx/comfyui-workflows/blob/d382b13a3730d49320f8f72c1c4499628c4992d2/workflows/render_passes_to_creature.json)用 WildCardX-XL Turbo V10。节点 190 的 depth rank256 为 0.94、区间 0–0.8，正负条件再进 206 的 mistoLine rank256，0.89、区间 0–1。节点 76 为 720×1280、种子 42、15 步、CFG 5、dpmpp_2s_ancestral / karras。文档说使用纯蓝，节点 158 保存的是 `#0606ff`，换遮罩时值得核色。未核输出文件内嵌信息。

<a id="n07"></a>

### N07 FantasyCel v1.0 与林中鹿灵

适用方向：奇幻插画、放大精修｜从低视角水面构图读到作品的二次采样参数

美术风格方向：夜林幻想、冷色辉光｜青白鹿角如花枝展开，涟漪切断倒影

**作者分享**　lazyelysia · [FantasyCel v1.0](https://civitai.com/models/3089329?modelVersionId=3525779) · [作品 152820998](https://civitai.com/images/152820998)，Civitai，作品记录时间为 12 月 21 日 01:05，版本发布于 01:43。作者说明以 AnimaYume v0.5 为基础，结合 FantasyBubble v1.0 提取的 LoRA 和 Blazing Metaphor 的 LoRA，面向奇幻插画。

**本库看图**　本例中巨鹿正面立于水中央，发光的青白鹿角向画幅两边伸展，末端长出白花。两侧近黑树干构成竖框，岸边几处黄绿萤光将视线带到蹄下。低机位让倒影占据下方，水纹把倒影切成横向亮片。提示把 `from below, ripples, light rays` 与贴近水面观察的自然语言结合。

**本库读配置**　作品内嵌图从 659 读取已有 PNG，671 用 4x_foolhardy_Remacri 放大，672 用 Lanczos 调至 1344×1728，660 经 qwen_image_vae 编码。664 为种子 972143715、30 步、CFG 3、er_sde / sgm_uniform、降噪 0.4，经 669 解码后保存。656、657 有正负文字。无法由此还原输入 PNG 的首轮采样。

**版本提示**　模型加载器 670 写作 `FantasyCel-Anima-v07.safetensors`，版本文件为 `FantasyCel-Anima-v10.safetensors`。图中 Model hash 为 `7501564765`，与平台文件的 AutoV2 及 SHA-256 前十位相同。图中未明示哈希算法与范围，未重新计算，不能单靠短值断定两文件完全相同。

<a id="n08"></a>

### N08 Chibimusubi Mix Anima v1.0

适用方向：人物插画、Q 版造型｜看短身比例在近景手势和全身运动中的差别

美术风格方向：Q 版、赛璐璐｜大圆眼与小下巴配短四肢，衣褶用整块阴影概括

**作者分享**　AI_Omusubi · [Chibimusubi Mix Anima v1.0](https://civitai.com/models/3088611?modelVersionId=3524712)，Civitai，12 月 20 日 09:00。作者通过分层合并，目标为三头身左右、圆眼、柔和粉彩和更密的衣装与背景细节。页面列出的示例值为 ER SDE / Simple、35 步、CFG 4、896×1152、R-ESRGAN 4x+ Anime6B，作者未指定唯一推荐配方。

**本库看图**　[公园近景](https://civitai.com/images/152748384)里，黑色短发外沿圆润，人物歪身举起 V 字手势。薄荷色卫衣用深青色块压出袖口和腰部褶皱。[球场全身](https://civitai.com/images/152748399)本例接近三头身，头宽超过肩宽，躯干紧凑，短臂向两侧打开，前伸的球鞋被透视放大。两张都以细眉、大面积红粉虹膜和极小弧线嘴表现轻松笑意。下颌短圆，深色外轮廓配明亮蓝天，头发高光呈小块分组。

**本库读配置**　两图内嵌图都用 v10，种子依次为 957937983025908、429174718852902。首轮 896×1152，35 步、CFG 4，er_sde 经 DetailDaemon（0.15）到 SharkSampler_Beta，调度 simple。放大节点 45 接的是 44 的 `4x-AnimeSharp.pth`，倍率 1.5、CFG 4.5、降噪 0.25，步数来自 `round(35 × 0.3)`。与页面概述的放大器有差异，未确定原因。未逐字还原通配符处理后的输入。

<a id="n09"></a>

### N09 Anima-Gem 2.9B v3

适用方向：后训练、模型选型｜区分 v3 出图、v2 复查旧种子与 v1.1 微调

美术风格方向：日系插画、暖色逆光｜两例都用金色边光把深色发束或衣摆从背景中提亮

**作者分享**　zamay · [HF 模型卡](https://huggingface.co/zamay/Anima-Gem-2.9B/blob/3dfef6ca5fe26365af5b235fa163e4aa0946e6e1/README.md) · debil2000 · [Civitai v3](https://civitai.com/models/3086582?modelVersionId=3525849)，HF 快照更新于 12 月 21 日 01:28，Civitai 02:48 发布。接续 [19 日 v2 与 v1.1](../2026-12-19/README.md#n04)。v3 在 v2 的 12 个扩展块加入 0.25 × ΔG1，再做新一轮后训练。作者现推荐 v3 日常出图，保留 v2 复查原种子、v1.1 供继续微调。许可见模型卡的非商业条款与上游约束。

**作者数据**　同种子、Euler 30 步、CFG 4.5 的 48 题对照为 14 胜、27 平、7 负，由 gemini-decision-2 评判。比较基线是已加入 ΔG1 的训练前版本，不能解读为直接对原版 v2 的胜率。卡片通用建议 28–50 步、CFG 3.5–5.0。

**本库看图**　[闭眼头像](https://civitai.com/images/152824044)中长直深发包住窄下颌，细眉舒展，眼睫压成两道弧线，嘴角平静。胸前金色光源照亮颏下，双侧蝶饰与发缘呼应。[城市上空](https://civitai.com/images/152824030)改用倾斜天际线和大面积紫红暗面，人物向前探身，伸开的手臂与翻卷的白布形成对角线。橙色天光从身后透出。仅限两例。作品参数依次为 Euler 25 步／CFG 4／种子 444498333、Euler 28 步／CFG 4.5／种子 20202。两份 meta 都写 `Anima-Gem-2.9B-v3-la0.75`，未用完整哈希核实与发布文件的对应关系。

<a id="n10"></a>

### N10 MOSS-Image 的 Gemma3-270M 文本编码器

适用方向：资源选型、兼容排错｜分清合并主干与外挂投影，了解中文招牌风险

**作者分享**　昵称咋写233 · [【氛围训练】MOSS-Image, 但是文本编码器是 Gemma3 270M????](https://www.bilibili.com/video/BV1rqUHzTED4/) · cyberlangke · [模型卡](https://huggingface.co/cyberlangke/moss-image-mini-encoder/blob/762ef293dbd23736cefe9eba5951ed04b61c5f29/README.md)，bilibili 12 月 20 日 13:51，HF 同日 12:04 更新。视频作者提醒小 Gemma 可能降低生图表现，并提醒代码可能有误。模型卡解释如何把小模型的多层文本特征投影到 MOSS 所需维度。Gemma3-270M 的 Hook 方案使用配对的 `lora_linear.safetensors` 与 `text_lora.safetensors`。使用 merged 主干时，保留对应投影，不重复挂文本 LoRA。

**作者测量**　[1cyberlangke1 · 评测记录](https://github.com/1cyberlangke1/moss-image-mini-encoder/blob/3c27b9d6017f038144596ba4046262ce4b66f986/docs/benchmark.md)，12 月 20 日 14:05 仓库快照。作者在 RTX 4060 Laptop 8 GB、MOSS-Image SFT INT8 ConvRot、四步加速 LoRA 1.0、1024²、Euler / sgm_uniform、CFG 1、种子 42 下比较十条提示。热态端到端中位数为 9B w4a8 的 6.0 秒和 Gemma3-270M LoRA 的 3.6 秒。作者提到小模型能排出四格，气泡里却可能是伪汉字，长描述也会漏要素。

**本库备注**　这组时间包含采样和解码，无法当作纯编码速度。视频 P1 共 14 秒，已读完整简介和分 P，未取得字幕、媒体或逐帧配置。测量与文字识别结论来自项目报告。

<a id="n11"></a>

### N11 全能生图工作台 V8.5 多人版

适用方向：多人关系、姿态控制｜查看 MOSS 与 Anima 的多人机位和手部对位入口

设计思路：接触动作｜用双手接触展示自动对位失误后如何改为手动定位

**作者分享**　lyf的3号小笨蛋 · [【moss/anima】想要什么动作自己摆？多人版来了！ 全能生图工作台 V8.5](https://www.bilibili.com/video/BV1dZUjz7E8T/)，bilibili，12 月 19 日 22:38。接续 [17 日 V7.8 跑姿与机位](../2026-12-17/README.md#n07)。按作者简介，16 个任务归入四个入口，涵盖底模选择、LoRA 自动触发词、参考图、遮罩、深度与线稿。此次重点是多人机位和双手接触，片尾用四幅插画说明不同思路，并保留自动对位落空后改为手动中心的例子。

**本库备注**　值得回看的是手部接触点如何调整。P1 为 21 分 35 秒，仅标 Timeline 1，未取得字幕或可定位章节，未全量下载。实际坐标、深度权重、底模版本、逐图提示和成图观感未知。

<a id="n12"></a>

### N12 SDXL 的步数与 CFG 双轴图

适用方向：采样精修、参数阅读｜用同一种子横读步数，纵读提示引导强度

设计思路：色彩与细节｜分开观察建筑边缘、秋叶饱和度和水面反光

**作者分享**　Tomeka · [Understanding Sampling Steps and CFG in ComfyUI: A Visual Guide](https://civitai.com/articles/41737)，Civitai，12 月 19 日 16:05。作者用雾山、古寺、秋枫、行舟和湖面倒影做同景对照。SDXL Base 1.0，绕过可选 LoRA，1024²，批量 1，dpmpp_2m / karras，固定种子 1235，降噪 1。横轴 5、10、20、40 步，纵轴 CFG 1、4、8、15，共 16 格。

**按作者描述**　CFG 4 时从 20 到 40 步，建筑和用色大致稳定，局部枝叶与反射有差异。CFG 15 时增加步数可改善结构，重饱和与强反差仍在。作者把 20–30 步和 CFG 4–8 作为 SDXL Base 1.0 的起点。本文只读参数、提示与解说，未逐格看图。这个单种子场景不能据以推定其他底模的最佳值。

<a id="n13"></a>

### N13 SDXL 转像素画，抖动是否适合面部？

适用方向：像素画、色彩处理｜先固定调色板，再比较抖动对肤色块的影响

设计思路：限色与块面｜把色带和点状噪声分开看，检查近邻放大的影响

**作者分享**　真夜中のAI工房 · [SDXLのドット化後処理、ディザリングは効くか](https://note.com/mayonaka_ai_kobo/n/n3129499553bb)，note，12 月 21 日 02:50。作者沿用写真风人物和咖啡馆静物各一张。先用 Pillow 的 BOX 把 1024² 缩成 128²，以中位切分生成并固定 16 色或 32 色调色板，只在映射到该色板时开关 Floyd–Steinberg，最后用最近邻放大回 1024²。

**按作者描述**　16 色人物脸上的色阶仍在，误差扩散的点被放大成斑点。人物相对原图的平均绝对差从 14.95 增至 17.33，静物从 16.47 增至 18.69。作者还发现，若生成调色板和分配颜色合为一次调用，其写法下开关抖动会输出相同文件。分两步后才看得出差别。

**本库备注**　想保留平整色块时，先辨认噪点在哪一步出现。指标反映和原图的差距，不能独立衡量像素画的美感。只读公开文字和数字，未读付费内容或核看对照原图。

## 来源覆盖与检索记录

绑定环境等待至 ready 后实测 `pwd` 返回 `/workspace`。通过 GitHub 连接器读取 main 最新规范、系列索引、总索引与近期日报。云端本地有历史改动，保留原状。两站只读脚本和媒体脚本的 Git blob SHA 均与远端相同，复用已有依赖。下列列表数量按实际响应统计，跨页、跨来源有重复，列表检索不代表逐篇读完。

| 平台／吧名 | 实际入口或查询 | 检查时间与读取范围 | 结果／限制 |
|---|---|---|---|
| 百度贴吧 · stablediffusion | aiotieba 4.8.2，仓库只读脚本 CREATE 第 1–2 页 | 03:58–04:00，30＋29 条，去重后窗内 36 条，页尾至 17 日 06:14。读 12 个 tid 首楼与可见回复 | N02。带空格的 stable diffusion 入口 27 条实际均为 stable，排除。核对了返回吧名，未取得网页重定向链。Noob2 讨论中未见可核实的官方发布依据 |
| 百度贴吧 · comfyui | 同一主工具独立查 CREATE 第 1–2 页 | 03:58–04:00，28＋26 条，窗内 9 条，页尾至 10 日 14:13。读 3 个 tid | N03。另读 [NoobAI 训练问题](https://tieba.baidu.com/p/11315697578)等，未取得足以解释训练差异的完整条件 |
| 贴吧全站 | 最新排序，工作流分享、LoRA 画师、提示词教程、MOSS、Anima、模型经验、构图控制、LoKr、Noob2、Krea2、多人物、深度姿态、H3 编辑 | 03:58–03:59，13 组按 tid 去重 278 条，两吧 77 条 | 两吧窗内未增加 CREATE 列表之外的新 tid。未读图片与楼中楼，未启用备用工具 |
| bilibili | bilibili-api-python 17.4.2，pubdate。ComfyUI 教程 9 页、AI 生图提示词 4 页、工作流分享 3 页，另查生图模型、Anima、LoRA 画风、姿态深度、LoKr、多人物、采样精修、MOSS、画师串、Ideogram、配方、Illustrious、Krea2、经验、NoobAI、H3、自动提示与 Qwen 编辑各 1 页 | 03:58–04:02，34 页去重 602 个 BV，窗内 174 个。含旧线索共取 14 个 info 完整简介和分 P。14 次 zh-CN 均提示会话未配置。8 段短片 P1 按短边 480、600 秒和 40 MiB 上限请求 | N10、N11。短片主地址和同一响应的一个备用均遇 403／567，无媒体可抽帧，未执行 OCR、ASR 或读评论。长片未全量下载 |
| bilibili · Sena404 | UID 341674866，uploader 及站内作者词 | 03:58–04:02，无词投稿请求返回 NetworkException。限定“画师”返回 30 条，另以 Sena404 搜 20 条 | 相关投稿最新仍见[第 43 期](../2026-12-19/README.md#sena404)。[系列索引](../2026-11-09/notes/Sena404画师串与相关分享.md)画面至投稿 35／片内 45。本轮不能判断其他投稿是否更新 |
| Reddit · r/StableDiffusion | new 网页、new.json、RSS、周内 workflow 搜索、原帖 | 03:58–04:06，网页空壳，两个 JSON 403、RSS 429。按该版公开周索引访问 20 条原帖 | 未取到原帖正文，另查 GitHub 引用，线索见下 |
| Reddit · r/comfyui | 独立查相同四个入口和该版原帖 | 同期，网页空壳，两个 JSON 403、RSS 429。按该版索引访问 20 条原帖 | 原帖返回通用页面或人机验证。两版均保留 [7 日可读记录](../2026-12-07/README.md#来源覆盖与检索记录)以来的缺口 |
| Hugging Face | 文生图新建／更新、图生图更新，追加 Anima、Illustrious、NoobAI、ControlNet、LoKr、Krea2、MOSS-Image、Ideogram、Qwen-Image、image-edit | 03:58–04:02，主列表 80／90／50 条，十组各 20 条。另查 22 个候选仓库及指定提交 README，追溯上期卡片与 Space | N09、N10。两份候选 README 返回 404。部分资源为旧模型或已有资源的再上传，未按更新时间直接列为首发 |
| GitHub | 从 20 日 04:00 查 ComfyUI workflow、prompt、Anima LoRA、MOSS、Krea 2、Illustrious LoKr、NoobAI、VAE、pose、生图工作流、sampler 等提交。另按 20 日起推送查 depth、画师串、upscale、multi character、Ideogram、LoKr、workflow、自动提示词 | 03:59–04:03，11 组提交查询有返回，按仓库去重 64 个候选，另 5 组未取得结果。项目检索 8 组共 52 条，选读 13 份固定快照 README，另查原帖所引项目、节点图与例图 | N02、N06、N10。Illustrious LoKr 提交组合、项目 LoKr 和自动提示词在指定条件下为零命中。另查两版 Reddit 外链和订阅 |
| Civitai 社区／论坛 | Newest 文章、模型、LoRA、工作流、Checkpoint、作品及 Community Posts。补查 LoKr、artist、Anima、Illustrious、NoobAI、MOSS、pose、depth、sampler、upscale | 03:58–04:04，文章 60 条，取 14 篇详情及上期旧文。模型 46 页 2300 条、LoRA 35 页 2100 条，均按游标翻至 17 日 03:55 之前。工作流 2 页 120 条、Checkpoint 2 页 100 条，十组关键词共 298 条。取 13 份版本和对应作品列表，5 个版本网页 | N04、N05、N07–09、N12。5 个讨论接口均 404，Posts 入口可达，未核实评论。独立作品流 6 页 298 条，只到 21 日 03:33 左右，列表未见可用 prompt，逐图配方取自版本关联作品。作品流旧缺口保留 |
| 其他公开来源 | note 日文 ComfyUI 新着、Gmanski 课程页、作者资料与公开订阅 | 03:58–04:03，筛 note 9 个页面，重点读两篇正文与三个对照画面 | N01、N13。仅摘要公开内容，未取付费附件 |

### Reddit 转引待核

回查 7–20 日存档中的原帖链接，并用 GitHub 代码搜索、flyryan 的[公开订阅](https://github.com/flyryan/ai-news-aggregator/blob/main/web/data/feeds/reddit-100.xml)与以下两份周索引找具体帖号。均未读通 Reddit 原帖，保留下列可继续追查的入口，未计入 13 项。

- [lethanhson9901 · r/StableDiffusion 索引](https://github.com/lethanhson9901/repo-dashboard/blob/fd379de2905f4323b82565858fec3cec8b333104/src/data/reddit/community_news/StableDiffusion.json)引到 [Anima Studio 2.0 的画布与区域提示](https://reddit.com/r/StableDiffusion/comments/1yjz4lj/anima_studio_20_canvas_regional_prompter_and/)和 [Atlas 节点 V8 的离线提示助手](https://reddit.com/r/StableDiffusion/comments/1ykvyx0/atlas_nodes_v8_for_comfyui_offline_prompt_helpers/)。
- [lethanhson9901 · r/comfyui 索引](https://github.com/lethanhson9901/repo-dashboard/blob/fd379de2905f4323b82565858fec3cec8b333104/src/data/reddit/community_news/comfyui.json)引到[把工作流变成遮罩编辑工具](https://reddit.com/r/comfyui/comments/1yn2q8k/turn_comfyui_workflows_into_editing_tools_mask/)与 [Ideogram 4.6 五种编辑提示](https://reddit.com/r/comfyui/comments/1ymcwsu/one_photo_5_edits_same_face_ideogram_46_dev_image/)。

## 后续关注与更正

- [20 日转引](../2026-12-20/README.md#转引待核)已部分补核。[AI-KSK 视频](https://www.bilibili.com/video/BV1Q1w1zKEwk/)是 3 月 17 日的 Anima Preview 2 介绍，简介含画师批量测试入口。另见 [AI-KSK 第 262 期](https://huggingface.co/AI-KSK/ksk-video-262-comfyui-workflows/blob/0c14f4a1c57be1c778753e94086a4c18eb99c9e4/README.md)，卡片明确未附工作流 JSON，[Civitai 资源](https://civitai.com/models/3051809)为 11 月旧版本。
- [ZoeJoe 的 12 月 13 日文章](https://civitai.com/articles/41268)与 [kefallrain 模型卡](https://huggingface.co/kefallrain/moss-sft-turbo-v1/blob/e575672b8117724e77e4fb7d66a86a2856a26bfd/README.md)均指向 MOSS-Image-SFT 的八步加速路线，卡片说明只发布未合并 LoRA。[wertz6969 的 MOSSFET Space](https://huggingface.co/spaces/wertz6969/MOSSFET)说明列出 20 张 Base 图的 VAE 比较，未操作滑块或核实 Reddit 讨论。[旧作品](https://civitai.com/images/151604831)的本次按编号查询为空，未判断链接失效。
- 下一轮从各站实际列表时间重叠查新。Sena404 无词投稿列表保留 19 日起点，投稿 36–43 的画师字面、转义、权重与片内号待核。继续补 Civitai 作品流 17 日以来的缺页和版本讨论、Reddit 两版。优先追 N07 首轮输入与 N08 放大器差异。新证据按日期及原链接追加。

[返回总索引](../../每日检索可速查总结.md)
