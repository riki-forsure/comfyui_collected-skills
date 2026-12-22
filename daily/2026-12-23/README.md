# 2026-12-23 每日生图社区发现

- **日期与时间窗**　北京时间 12 月 23 日 04:00–04:07 检索与整理。两吧、B 站、Hugging Face、GitHub 和 Civitai 从 [22 日](../2026-12-22/README.md#来源覆盖与检索记录)实际范围重叠查起，Reddit 与 Civitai 作品流另保留此前缺口。
- **类型与状态**　每日广泛发现，收录 11 项。Reddit 正文、B 站字幕与媒体、Civitai 版本评论和部分附件受限。
- **署名与证据**　感谢原作者的模型、教程、工作流和示范。下文为本库中文概述、短摘译与浏览标注。请回原文查阅完整资料、许可及更新。只对注明的示例写视觉观察，未取得的逐图参数未知。未安装节点、下载大模型、编译加载、原样或偏离复跑、实际成图、验证收益或取得用户评价。

## 今日值得阅读

- [SnapRef Moss v4](#n01)把人物、画风和各自动作拆成不同参考与提示，双人示范值得对照。
- [Anima Role Ref KV v3.1](#n02)解释了新版节点要求，也记录了作者观察到的背景改善与换装回退。
- [词语注意力热图](#n05)可以帮助定位帽子、球和背景，但不能直接证明删除某个词后的效果。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 参考图更新 | [SnapRef Moss v4 Stable：双人、风格与故事分镜](#n01) | 多主体关系、参考图｜给人物和画风分配不同参考，再写动作与位置 | 设计思路：身份与风格分工｜以角色图锁定身份，用场景提示分配人物动作 | ArcAnima / 0ppxnhximxr · [SnapRef Moss v4 Stable](https://huggingface.co/0ppxnhximxr/SnapRef-Moss-v4/blob/6f274820fce56ba6ab8cf9bc03b631057bd6de9f/README.md) | 参考卡片顺序不能单独锁定站位 | 模型卡、提示册、工作流与双人示范 |
| 角色参考更新 | [Anima Role Ref KV v3.1：姿态参考与背景取舍](#n02) | 人物插画、姿态控制｜核对 Anima Base v1.0 的姿态参考和换装限制 | 设计思路：人物与背景平衡｜用姿态图定动作，再检查衣服和背景是否符合文字 | AnticPan · [Anima Role Ref KV v3.1](https://huggingface.co/AnticPan/Anima-Role-Ref-KV/blob/bdb6448aa792982741c88d60c95b81aca42a6471/README.md) | 旧节点可能加载成功但给参考分支错误文本 | 模型卡、作者开发集与兼容说明 |
| 扩图 LoRA | [P-Q-Image-2.1-Outpaint：原图与灰区分工](#n03) | 扩图、场景延展｜在灰色画布外延续照片的光线与空间 | 设计思路：原图保护、画外延伸｜保留已有画面，再围绕边界补足天空与前景 | PrunaAI · [P-Q-Image-2.1-Outpaint](https://huggingface.co/PrunaAI/P-Q-Image-2.1-Outpaint/blob/e292b13ea282a014378690341719b143bbc6ec9c/README.md) | 六步、八步与基础模型使用不同适配器 | 模型卡与海浪输入／结果 |
| 画风 LoRA | [Krea 2 中世纪现代科技海报](#n04) | 平面设计、画风搭配｜用几何线条和留白组织机械题材海报 | 美术风格方向：丝网印刷、复古科技｜大块深青与赭黄线束围绕中心机械轮廓 | BlipForge · [1960s Mid-Century Technical Screenprint Posters](https://huggingface.co/Blip/krea2-midcentury-tech-posters/blob/bb7115c5c84afbd7e9ba00fe77b71baaf241bfe1/README.md) | 让线条节奏服务主体轮廓 | 模型卡、节点图、同种子对照 |
| 注意力可视化 | [dit-daam：把提示词映到画面区域](#n05) | 提示词组织、可视化｜查看 Krea 2 或 MOSS 图像中词语的注意力分布 | 设计思路：词语与画面｜分别查看帽子、球和背景的空间对应关系 | MxVoid · [dit-daam](https://github.com/MxVoid/dit-daam/blob/c7642a8a7de15c95bef8f32a14a89e6cf3142f89/README.md) | 每一张热图单独归一化，不能直接比较亮度 | README、方法文档、柯基热图 |
| 人物风格 | [Anima Lumen「流明」v1.0](#n06) | 人物插画、光影｜用 Anima 版画风 LoRA 组织树影与逆光 | 美术风格方向：二次元、逆光｜按作者描述，围绕发缘、树影和夜间反光组织明暗 | 贝果Official · [【Anima】Lumen「流明」v1.0 发布](https://www.bilibili.com/video/BV1c8U6zRE4d/) | Anima 版新增触发词 lumen，需区分 Krea 版 | 完整简介与分 P，画面未取得 |
| 换装实践 | [给猫换装：锁定特征并回贴原头部](#n07) | 图像编辑、角色一致性｜把服饰变化与猫脸细节保持拆成两步 | 设计思路：参照与局部合成｜先描述不可变特征，再用原头部修接缝 | 三六条666 · [给AI猫换装总变脸：先锁脸再贴头两步](https://www.bilibili.com/video/BV1ptSAzsEpD/) | 记录领口边界与羽化而非只写换装提示 | 完整简介，画面未取得 |
| 训练参考 | [角色 LoRA 检查点与强度对照表](#n08) | LoRA、训练选型｜固定种子比较不同检查点、强度和场景提示 | 设计思路：身份与场景分工｜用未参与训练的场景检查脸、服装和镜头变化 | Bravikron · [LoRA Epoch Tester · Krea 2 v1.0](https://civitai.com/models/3090825?modelVersionId=3527968) · gmanski · [十图检查法](https://civitai.com/articles/42044) | 在训练图之外检查身份与场景的取舍 | 版本页与两位作者文章 |
| 自动化工作流 | [Carousel Maker：一人多场景的分镜清单](#n09) | 自动化工作流、人物一致性｜复用角色和服饰描述，逐行切换场景与景别 | 设计思路：固定角色、变换镜头｜将人物服饰写一次，每行单独指定动作与景别 | Bravikron · [Carousel Maker · Z-Image v1.0](https://civitai.com/models/3090868?modelVersionId=3528043) | 局部重跑后需注意总览表不会自动更新 | 版本页与作者说明 |
| 采样节点更新 | [RS MultiCharacter Sampler 1.3.0 的变体种子](#n10) | 采样、构图探索｜固定主种子并调整第二种子的初始噪声占比 | — | raspie10032 · [Variation seed 1.3.0](https://github.com/raspie10032/ComfyUI_RS_MultiCharacter_Sampler/blob/bc03d48776aa42045470fe0feecef32ccbe30f4a/docs/release-1.3.0.md) | 变体强度为 1 时仍需保留主种子 | 版本说明与 README |
| 模型更新 | [Anima-Gem 3.8B v1 的双文本编码](#n11) | 底模选型、兼容排错｜区分 3.8B 模型包与两套文本编码器 | 美术风格方向：日系二次元｜按作者描述，目标是清晰赛璐璐和多人物文字排版 | aivv73 · [Anima-Gem-3.8B v1](https://huggingface.co/aivv73/Anima-Gem-3.8B/blob/13b22833ace9b8355d9851f2e8262e396e9ed556/README.md) | 模型包内含连接器，文本编码器仍须单独配置 | 模型卡与作者评测说明 |

## 当日分享

<a id="n01"></a>

### N01 SnapRef Moss v4 Stable：双人、风格与故事分镜

适用方向：多主体关系、参考图｜给人物和画风分配不同参考，再写动作与位置

设计思路：身份与风格分工｜以角色图锁定身份，用场景提示分配人物动作

**作者分享**　ArcAnima / 0ppxnhximxr · [SnapRef Moss v4 Stable](https://huggingface.co/0ppxnhximxr/SnapRef-Moss-v4/blob/6f274820fce56ba6ab8cf9bc03b631057bd6de9f/README.md)，Hugging Face，12 月 22 日 22:53 更新。接续[昨日 PRE1 工作流](../2026-12-22/README.md#n11)，本次读取 v4 Stable 适配器。作者为 MOSS-Image Base 提供 Character、Character & Style、Style、Mix 四种模式。人物卡与风格卡可分工，面板最多八张图，Advanced 节点接收最多四组图和遮罩。两张及以上身份卡可启用 Separate characters；作者提醒卡片顺序不足以确定站位。

**本库看图**　[四组双人示范](https://huggingface.co/0ppxnhximxr/SnapRef-Moss-v4/blob/6f274820fce56ba6ab8cf9bc03b631057bd6de9f/figures/03_duo.jpg)中，帆船图让红发人物掌舵、浅发人物拉绳，双人都位于斜倾甲板上。舞台图以深蓝雨幕拉开背景，左侧暖光中人物仰头，右侧人物向后拉绳。两组共用清晰人物轮廓，但场景与分工不同，不能据此评价全部组合。

**公开配置**　[提示册](https://huggingface.co/0ppxnhximxr/SnapRef-Moss-v4/blob/6f274820fce56ba6ab8cf9bc03b631057bd6de9f/EXAMPLES.md)注明画廊使用 MOSS-Image Base BF16、28 步、Euler / simple、CFG 4、降噪 1、SLG block 22，Fidelity 1。[舞台例](https://huggingface.co/0ppxnhximxr/SnapRef-Moss-v4/blob/6f274820fce56ba6ab8cf9bc03b631057bd6de9f/EXAMPLES.md#the-dress-rehearsal)为两张身份卡、1216×896、种子 460105、强度 1。工作流默认 FP32 适配器，作者提醒 FP8 同种子细节可能不同，PRE1 旧节点应移出避免重复。作者画廊从 164 次生成筛选了 29 张，不代表未经筛选的稳定通过率。未加载节点。

<a id="n02"></a>

### N02 Anima Role Ref KV v3.1：姿态参考与背景取舍

适用方向：人物插画、姿态控制｜核对 Anima Base v1.0 的姿态参考和换装限制

设计思路：人物与背景平衡｜用姿态图定动作，再检查衣服和背景是否符合文字

**作者分享**　AnticPan · [Anima Role Ref KV v3.1](https://huggingface.co/AnticPan/Anima-Role-Ref-KV/blob/bdb6448aa792982741c88d60c95b81aca42a6471/README.md)，Hugging Face，12 月 22 日 21:43 更新。接续[原 v3 记录](../2026-11-16/README.md#n03)。v3.1 以 Anima Base v1.0 重新训练，仍支持角色图加可选姿态图，并允许仅接姿态图。作者报告参考分支不再读取提示词，背景和姿态表现与 v3.0 有变化。

**作者对照与兼容条件**　作者以自动评判、相同噪声比较，98 个案例各四种子中，破碎背景比例从 34.7% 降至 5.9%。另一组 68 案例各两种子中，文字要求换装的采用率从 44.5% 降至 34.9%，作者建议需要换装时考虑 v3.0 或 v2.0。上述均为开发集与作者评判，未由本库复跑。[ComfyUI 节点 3.1.0](https://huggingface.co/AnticPan/Anima-Role-Ref-KV/tree/bdb6448aa792982741c88d60c95b81aca42a6471/comfyui)是 v3.1 的明确条件，旧节点可能无报错但给参考分支错误文字，不能把加载成功当作兼容。未逐张核对比较图。

<a id="n03"></a>

### N03 P-Q-Image-2.1-Outpaint：原图与灰区分工

适用方向：扩图、场景延展｜在灰色画布外延续照片的光线与空间

设计思路：原图保护、画外延伸｜保留已有画面，再围绕边界补足天空与前景

**作者分享**　PrunaAI · [P-Q-Image-2.1-Outpaint](https://huggingface.co/PrunaAI/P-Q-Image-2.1-Outpaint/blob/e292b13ea282a014378690341719b143bbc6ec9c/README.md)，Hugging Face，12 月 23 日 00:51 更新。Qwen-Image-2.1 扩图 LoRA 将待补区域放在 RGB 128 的灰色画布上，并以文字交代延续场景。作者说明保留原照片像素，具体实现需以原代码为准。

**本库看图**　[输入](https://huggingface.co/PrunaAI/P-Q-Image-2.1-Outpaint/blob/e292b13ea282a014378690341719b143bbc6ec9c/examples/15_wave_crest_input.jpg)只有中央的深蓝色浪峰，周围是灰边。[结果](https://huggingface.co/PrunaAI/P-Q-Image-2.1-Outpaint/blob/e292b13ea282a014378690341719b143bbc6ec9c/examples/15_wave_crest_result.jpg)在上方延伸橙粉晚霞和云层，在下方补足深色水面。作者称该例补全了 84% 画布，使用六步版本。这里只核看示例，未逐像素比较。

**适用条件**　六步扩图 v0.2 需叠加 Pruna 六步蒸馏 LoRA v0.2。八步扩图 v0.2 对应其八步蒸馏 LoRA v0.1，Turbo v0.2 对应 Qwen-Image-2.1-Turbo，基础版 v0.1 走 40 步。各版本适配强度 1，示例使用无 CFG 的采样设置。底模是 Qwen 的研究许可，未验证其他加载器或任意比例的效果。

<a id="n04"></a>

### N04 Krea 2 中世纪现代科技海报

适用方向：平面设计、画风搭配｜用几何线条和留白组织机械题材海报

美术风格方向：丝网印刷、复古科技｜大块深青与赭黄线束围绕中心机械轮廓

**作者分享**　BlipForge · [1960s Mid-Century Technical Screenprint Posters](https://huggingface.co/Blip/krea2-midcentury-tech-posters/blob/bb7115c5c84afbd7e9ba00fe77b71baaf241bfe1/README.md)，Hugging Face，12 月 23 日 01:50 更新。Krea 2 Raw 风格 LoRA 面向机械、建筑、车辆及科学器具。作者的提示先写 1960 年代科技丝印，再描述主体，以几何形状、丝印纹理、留白及无字要求收尾。推荐强度 1。

**本库看图**　[汽车风洞对照](https://huggingface.co/Blip/krea2-midcentury-tech-posters/blob/bb7115c5c84afbd7e9ba00fe77b71baaf241bfe1/previews/before_after_m04_wind_tunnel.png)右侧海报本例以黑色侧视跑车压住画面中下部。赭黄、米白和深青条带从上方收束，在车前后形成弯曲流线，再向下扩张。左侧底模同提示同种子图以更密的细线和平直色带呈现。未核其他主题图。

**公开配置**　[工作流](https://huggingface.co/Blip/krea2-midcentury-tech-posters/blob/bb7115c5c84afbd7e9ba00fe77b71baaf241bfe1/workflow_krea2_midcentury_tech_posters.json)保存 Krea 2 Raw BF16、Qwen3-VL 4B FP8、Qwen Image VAE，832×1216、种子 93032、52 步、CFG 4、Euler / simple、LoRA 1。上述为工作流保存值，作者仅称对照图同种子，未确认其图内元数据与全部节点一致。

<a id="n05"></a>

### N05 dit-daam：把提示词映到画面区域

适用方向：提示词组织、可视化｜查看 Krea 2 或 MOSS 图像中词语的注意力分布

设计思路：词语与画面｜分别查看帽子、球和背景的空间对应关系

**作者分享**　MxVoid · [dit-daam](https://github.com/MxVoid/dit-daam/blob/c7642a8a7de15c95bef8f32a14a89e6cf3142f89/README.md)，GitHub，12 月 23 日 00:17 提交。该工具记录 Krea 2 Raw / Turbo 或 MOSS-Image Base / SFT 生成时的词语注意力，生成原图与各词的热图。作者提醒，每个面板有自己的色阶，热图本身无法说明删除某词会如何改变图像。

**本库看图**　[柯基示例](https://github.com/MxVoid/dit-daam/blob/c7642a8a7de15c95bef8f32a14a89e6cf3142f89/assets/krea2_corgi_sheet.jpg)中，帽子和 red 面板在头顶集中，ball 面板主要点亮草地上的球，bench 面板则突出长椅。图像本例为戴红帽蓝围巾的柯基坐在长椅上，背景是秋树。

**公开配置与边界**　[文档](https://github.com/MxVoid/dit-daam/blob/c7642a8a7de15c95bef8f32a14a89e6cf3142f89/docs/comfyui.md)给示例为 Krea 2 Raw 加 Turbo LoRA 1.0、1024²、8 步、Euler / simple、CFG 1。采集节点接在最后一个 LoRA 后、采样器前，热图节点还需同一 CLIP 和原始正向文本。[方法文档](https://github.com/MxVoid/dit-daam/blob/c7642a8a7de15c95bef8f32a14a89e6cf3142f89/docs/method.md)指出 ComfyUI 采用文本键归一化，离线工具默认对全部键归一化，比较前需对齐模式。未执行采样。

<a id="n06"></a>

### N06 Anima Lumen「流明」v1.0

适用方向：人物插画、光影｜用 Anima 版画风 LoRA 组织树影与逆光

美术风格方向：二次元、逆光｜按作者描述，围绕发缘、树影和夜间反光组织明暗

**作者分享**　贝果Official · [【Anima】Lumen「流明」v1.0 发布](https://www.bilibili.com/video/BV1c8U6zRE4d/)，bilibili，12 月 22 日 15:03。接续[昨日 Krea 2 版](../2026-12-22/README.md#n04)，本次为 Anima-Base v1.0 独立微调。作者描述该版强调逆光和明暗层次，复杂光线控制仍较难。树荫场景可描述头发和衣服上的光斑，夜景可用提灯、霓虹或水面反光勾出人物轮廓。

**公开条件**　作者建议将触发词 `lumen` 放在正向提示开头。单独强度从 1.0 试起，叠加其他画风时可先试 0.6–0.8。作者示例词包括 `dappled sunlight, leaf shadow` 与 `backlighting, rim light`。作品经过选图、放大、剪辑及光效处理，动态水纹、粒子和转场属于后期。遵循 Anima 非商业许可。P1 64 秒，字幕需登录，媒体主地址和同响应唯一备用均失败，未看画面或取得文件。

<a id="n07"></a>

### N07 给猫换装：锁定特征并回贴原头部

适用方向：图像编辑、角色一致性｜把服饰变化与猫脸细节保持拆成两步

设计思路：参照与局部合成｜先描述不可变特征，再用原头部修接缝

**作者分享**　三六条666 · [给AI猫换装总变脸：先锁脸再贴头两步](https://www.bilibili.com/video/BV1ptSAzsEpD/)，bilibili，12 月 22 日 12:00。作者在简介中说，先明确黑耳朵、芝麻点、琥珀眼与红领结不可改变，再用 Qwen 编辑生成穿新衣的全身图。接着把原猫头抠出并贴回，遮罩羽化 12 像素。领口以下保留新衣，最后检查斑点是否意外印在衣服或尾巴。

**作者报告与读取边界**　作者报告原方案 14 张有 7 张失败，两步方案换七套衣服后 14 张没有丢失指定特征。作者使用 RTX 6000 Ada 46 GB，较小显存未实测。两组流程整体不同，数字只反映作者所述结果。P1 79 秒，字幕需会话、媒体主地址与一个备用均未取得，未看图或拿到精确 Qwen 版本、种子和蒙版配置。

<a id="n08"></a>

### N08 角色 LoRA 检查点与强度对照表

适用方向：LoRA、训练选型｜固定种子比较不同检查点、强度和场景提示

设计思路：身份与场景分工｜用未参与训练的场景检查脸、服装和镜头变化

**作者分享**　Bravikron 的工作流版本于 12 月 22 日 15:36 发布，提供最多五个检查点、两档强度、三条提示和固定种子的标注表。第一列为无 LoRA 的底模。不同模型需用各自版本，当前所读精确版本是 Krea 2 Turbo v1.0。作者还列出 MOSS-Image Base 和 Z-Image Base 版本。

**测试条件与限制**　作者在 Windows 11、ComfyUI 0.48.2、RTX 5060 Ti 16 GB、1024² 下记录。Krea 2 Turbo 使用 8 步、CFG 1，完整五检查点流程只在该版本测试。MOSS Base 25 步 CFG 2.5，Z-Image Base 28 步 CFG 4，两者只试两个检查点。Krea 同种子两次生成有 5/15 图像像素略不同，作者提醒不要依据极小差异判断。JSON 附件未下载，版本讨论接口 404。

**相关作者建议**　gmanski 的[文章](https://civitai.com/articles/42044)于 12 月 23 日 01:37 发布，建议用训练外的新场景、衣装和景别比较身份与场景控制，并提出数据多样化、标注和训练步数等可能调整。作者经验不能单独证明过拟合或欠拟合的原因。

<a id="n09"></a>

### N09 Carousel Maker：一人多场景的分镜清单

适用方向：自动化工作流、人物一致性｜复用角色和服饰描述，逐行切换场景与景别

设计思路：固定角色、变换镜头｜将人物服饰写一次，每行单独指定动作与景别

**作者分享**　Bravikron · [Carousel Maker · Z-Image v1.0](https://civitai.com/models/3090868?modelVersionId=3528043)，Civitai，12 月 22 日 23:30 发布。工作流最多接十行场景，每行单独标 close-up、waist-up 或 full body，人物、衣服和风格共用。原文还提供 Krea 2 版本，本条精确版本为 Z-Image Base v1.0，要求 ComfyUI 0.36 及以上。作者说明角色 LoRA 默认关闭，需使用与底模相符的文件。

**条件与限制**　输出以 1080×1350 单图和总览表排列，可指定序号重跑某一场景。作者提示重跑不会同步更新总览表，鞋、戒指等小细节仍会变化。样图使用未公开的私人角色 LoRA，且两组示范各有第 7 场独立重跑，不能当作完整一次运行的无筛选结果。作者仅报告单一女性角色与 RTX 5060 Ti 16 GB、Windows 11、ComfyUI 0.48.2 的测试。未取得 JSON 或评论。

<a id="n10"></a>

### N10 RS MultiCharacter Sampler 1.3.0 的变体种子

适用方向：采样、构图探索｜固定主种子并调整第二种子的初始噪声占比

**作者分享**　raspie10032 · [Variation seed 1.3.0](https://github.com/raspie10032/ComfyUI_RS_MultiCharacter_Sampler/blob/bc03d48776aa42045470fe0feecef32ccbe30f4a/docs/release-1.3.0.md)，GitHub，12 月 23 日 02:41 的提交快照。接续[12 月 21 日的多角色使用记录](../2026-12-21/README.md#n05)，1.3.0 在 Multi Character Sampler 与 Progressive Sampler 增加 `variation_seed`、`variation_strength`、`variation_method`。作者建议比较时固定两个种子，可从强度 0.10 开始。默认强度 0，相同种子或零强度会跳过第二次噪声抽样。

**适用条件**　默认 slerp，近乎平行、相反或零向量会退回线性插值。强度 1 时初始噪声来自第二种子，但后续随机采样和 Progressive 扩张仍使用主种子，结果不保证等于单独以第二种子运行。修改强度也可能改变构图。本库只读版本说明，未复跑或加载节点。

<a id="n11"></a>

### N11 Anima-Gem 3.8B v1 的双文本编码

适用方向：底模选型、兼容排错｜区分 3.8B 模型包与两套文本编码器

美术风格方向：日系二次元｜按作者描述，目标是清晰赛璐璐和多人物文字排版

**作者分享**　aivv73 · [Anima-Gem-3.8B v1](https://huggingface.co/aivv73/Anima-Gem-3.8B/blob/13b22833ace9b8355d9851f2e8262e396e9ed556/README.md)，Hugging Face，12 月 23 日 03:59 更新。接续 [Anima-Gem 2.9B v3](../2026-12-21/README.md#n09)，本次是 52 层 3.8B 架构 v1。作者说明单文件内含 transformer、原生 llm_adapter 与 Semantic Connector v2，但 ComfyUI 路线仍需分别连接 Qwen3 0.6B 和 Qwen3.5 4B 文本编码器，以及 Anima VAE。

**作者对照与边界**　模型卡列出同种子、30 步、CFG 5、res_multistep / beta 和 gemini-decision-2 的 24 提示对照，并称 2.9B v3 的跨架构对照只有 12 条。作者给出的权重文件 SHA-256 为 `edb227fa8283d4f6fc597070207f12420043fd62be246dd06436f4ec2a4ff8c2`，来自模型卡，未下载文件重算。模型遵循上游非商业条款。本库未看示范图、验证字体或加载模型。

## 来源覆盖与检索记录

绑定环境等待就绪，`pwd` 返回 `/workspace/comfyui_collected-skills`。远端 main 规范、索引与最近日报通过 GitHub 连接器读取，本地原有未提交修改保留。两站只读脚本与深读脚本的 Git blob SHA 与远端一致，复用 aiotieba 4.8.2 和 bilibili-api-python 17.4.2。以下是实际读取范围，列表检索不代表逐条读完。

| 平台／吧名 | 实际入口或查询 | 读取范围 | 结果／限制 |
|---|---|---|---|
| 百度贴吧 · stablediffusion | aiotieba CREATE 第 1–2 页 | 30＋30 条，第一页 11 条在 22 日 03:58 后，第二页无窗内新增，页尾到 19 日 02:49。读 7 个候选首楼与部分回复 | 本次候选主要是训练与提示词求助，未选独立教程。带空格的 stable diffusion 返回 26 条，实际吧名均为 stable，排除。未核网页重定向链 |
| 百度贴吧 · comfyui | 独立查 CREATE 第 1–2 页 | 26＋25 条，窗内 1 条，页尾到 11 日 06:11。读该候选首楼 | 候选为整合包转存，未取得工作流说明，不作为教程收录。未看附件和楼中楼 |
| 贴吧全站 | 工作流分享、LoRA 画师、提示词教程、MOSS、Anima、模型经验、构图控制、LoKr、Noob2、Krea2、多人物、深度姿态、H3 编辑 | 13 组按 tid 去重 227 条，两吧 41 条 | 作为最新列表的补充；以返回吧名、首楼和 tid 核对。未启用备用工具 |
| bilibili | pubdate 查 ComfyUI 教程、模型、Anima、LoRA 画风、提示词、姿态深度、工作流、LoKr、多人物、采样精修、MOSS、画师串、Ideogram、配方、Illustrious、Krea2、NoobAI、H3、自动提示与 Qwen 编辑 | 34 页去重 612 个 BV，其中 110 个在 22 日 04:02 后。对 5 条候选读完整简介、分 P 与 zh-CN 字幕状态，5 条短视频请求媒体 | N06、N07。5 次字幕提示未配置会话，5 条主媒体及同响应一个备用均遇 403／567。未看视频画面、执行 OCR／ASR 或读评论 |
| bilibili · Sena404 | UID 341674866 无词、画师关键词和站内作者词 | 无词 uploader 返回 NetworkException；画师关键词 30 条、站内搜索 20 条，最新仍见[投稿第 44 期](../2026-12-22/README.md#n10) | 无词接口失败，不能据此判断是否有其他新投稿。投稿 36–44 的画面、字面标签和权重仍待补 |
| Reddit · r/StableDiffusion | new 网页、new.json、RSS、周内 workflow 搜索与公开周索引 | 网页为空壳，JSON 403、RSS 404。按周索引访问 20 个原帖 | 原帖为空壳或人机验证，未取得正文 |
| Reddit · r/comfyui | 独立查相同入口和该版周索引 | 网页空壳，JSON 403、RSS 429。按索引访问 20 个原帖 | 个帖遇人机验证。两版均保留 [12 月 7 日可读位置](../2026-12-07/README.md#来源覆盖与检索记录)以来缺口 |
| Hugging Face | 文生图新建／更新、图生图更新；Anima、Illustrious、NoobAI、ControlNet、LoKr、Krea2、MOSS、Ideogram、Qwen、image-edit | 主列表 80／90／50 条，十组各 20；追加 8 张模型卡，读取 N01、N03、N04 工作流或提示册及公开图 | N01–04、N11。精确 revision 与例图范围见条目，未下载权重 |
| GitHub | 21 日 20:00 UTC 起查 ComfyUI workflow、prompt、Anima LoRA、MOSS、Krea2、Illustrious LoKr、NoobAI、VAE、pose、生图工作流、sampler、depth、画师串、多人物 | 14 组按仓库去重 81 项，选读 10 份 README，并读 N05 方法文档、N10 版本说明及热图 | N05、N10。Illustrious LoKr 查询组合零命中，未逐仓库全文阅读 |
| Civitai 社区／论坛 | 新文章、模型、LoRA、工作流、Checkpoint、作品及 Community Posts；另查 LoKr、artist、Anima、Illustrious、NoobAI、MOSS、pose、depth、sampler、upscale | 文章 2 页 120 条，选读 8 篇。模型 9 页 450 条、LoRA 9 页 540 条、工作流 2 页 120 条、Checkpoint 2 页 100 条、作品 9 页 450 条。另读 4 份具体版本和关联作品列表 | N08、N09。四次版本讨论接口均 404，未读评论。作品流只翻至 23 日 03:20 左右，保留 17 日以来旧缺口；未下载工作流附件 |
| 其他来源 | note 日文 ComfyUI 新着入口与公开聚合订阅 | 只读列表、未取具体文章 | 未计入分享 |

### Reddit 转引待核

[lethanhson9901 的 StableDiffusion 索引](https://github.com/lethanhson9901/repo-dashboard/blob/869abd7d3ad5a17162da8e052639719719f23fbd/src/data/reddit/community_news/StableDiffusion.json)列出 [MOSSFET VAE 比较](https://reddit.com/r/StableDiffusion/comments/1ymopxi/mossfet_vae_replacement_for_mossimage/)和 [Qwen-Image 2.1 LoRA](https://reddit.com/r/StableDiffusion/comments/1ymforz/loras_for_qwenimage_21_one_for_quality_one_for/)。[comfyui 索引](https://github.com/lethanhson9901/repo-dashboard/blob/869abd7d3ad5a17162da8e052639719719f23fbd/src/data/reddit/community_news/comfyui.json)列出 [Ideogram 4.6 换脸流程](https://reddit.com/r/comfyui/comments/1ylcldy/ideogram_46_face_swap_in_comfyui_without_a_lora/)和 [MiniMax H3 场景参考](https://reddit.com/r/comfyui/comments/1ymqh6u/minimax_h3_image_workflow_how_i_use_google_earth/)。另查 [flyryan 公开订阅](https://github.com/flyryan/ai-news-aggregator/blob/main/web/data/feeds/reddit-100.xml)。均未读通原帖，不计入分享数。

## 后续关注与更正

- Sena404 无词投稿列表从 [19 日可读水位](../2026-12-19/README.md#sena404)续查，投稿 36–44 的原画面、转义和权重待核。关键词查询不能代替无词投稿列表。
- Civitai 作品流补 17 日以来缺页与版本讨论。Reddit 两版从各自可读位置补查，转引不推进原站时间窗。
- N01 的未筛选样本、N02 的实际版本兼容、N03 的像素保留、N06 的视频画面、N08 和 N09 的 JSON 附件均待原始资料补读。新证据按日期及原链接追加。

[返回总索引](../../每日检索可速查总结.md)
