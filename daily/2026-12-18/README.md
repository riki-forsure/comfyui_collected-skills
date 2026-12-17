# 2026-12-18 每日社区发现

- **北京日期与实际时间**　2026 年 12 月 18 日 04:05–04:11 检索与核对，下文时间均为北京时间。
- **检索类型**　每日广泛发现，无指定差距或主动专题。
- **执行状态**　部分完成。精选 10 项 GitHub 分享，核看一张合成预览和一组含参考图的三图对照。云端执行器未能启动终端，其他原站未直接检索。
- **覆盖时间窗**　从[上期](../2026-12-17/README.md)12 月 17 日 03:58 前后重叠查找，项目查询扩至 12 月 16 日。入选依据是窗口内的提交或修订，日期不代表整个项目首次发布。缺站按下方记录分别续查。

感谢作者公开制作方法、示例与修订记录。以下为本库中文概述和局部译述，日期、署名据 GitHub 项目与提交，链接固定到阅读版本。请回原文查看完整提示、许可和后续更新。短标注为本库整理，观察只限所列示范。未安装节点、下载权重、编译加载、复跑或成图，未验证效果，也未取得用户评价。

## 今日值得阅读

- [HyacineFengJin 的四层展板](https://github.com/HyacineFengJin/moss-image-craft/blob/c8d67732be6b6334c2abb3fe56035e7b49d81c1a/showcase/01_furina_editorial_breakout/README.md)把主角、舞台和两个表情特写分开生成。沿着长发看人物如何越过画框，再看两张小卡怎样补足表情。
- [Devildonia 的九宫格](https://github.com/Devildonia/HaDeS-MOSS-Suite/blob/63ba4375715d87d4c672490eafe5ac6b0f969e0e/examples/advanced/HaDeS%20MOSS%20Suite%20-%20Game%20Assets.json)示范如何一次设计一套道具。药瓶里的白色能否保住，取决于轮廓有没有缺口。
- [comfyui-wiki 更新的 SenseNova 模板](https://github.com/Comfy-Org/workflow_templates/blob/95f12929acee07b33f5a2fe67c2d1b810a836e2e/templates/image_sensenova_u16_t2i.json)中，提示增强、快速采样、自纠各有开关。看连线能发现说明文字与实际预设的画幅不同。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 分层插画 | [芙宁娜 70/20/10 美术馆破框展板](#n01) | 画风搭配、构图｜拆开 MOSS 主角、背景和两块表情特写 | 美术风格方向：蓝金舞台、漫画拼贴｜本例以长发越框，用黑白眼神和红蓝小卡呼应主角 | HyacineFengJin · [芙宁娜 70/20/10 美术馆破框不对称展板（24 楼）](https://github.com/HyacineFengJin/moss-image-craft/blob/c8d67732be6b6334c2abb3fe56035e7b49d81c1a/showcase/01_furina_editorial_breakout/README.md) | 四次生成分配不同媒介，再组版 | 看最终 JPG，读拆解、主角 API 和合成脚本 |
| 游戏素材 | [HaDeS MOSS Suite 1.2.0 的透明道具九宫格](#n02) | 游戏素材、抠图｜按格切开 MOSS 白底道具并保留内部高光 | 设计思路：同页统一画风、边界抠图｜只去掉连到格子边缘的白色，保留物体内的亮部 | Devildonia · [HaDeS MOSS Suite · Game Assets](https://github.com/Devildonia/HaDeS-MOSS-Suite/blob/63ba4375715d87d4c672490eafe5ac6b0f969e0e/examples/advanced/HaDeS%20MOSS%20Suite%20-%20Game%20Assets.json) | 道具靠边和轮廓有缺口时容易误切 | 示例 JSON、说明、作者测量表 |
| 角色参考 | [anima-cpu 的 SnapRef v3 咖啡馆对照](#n03) | 人物插画、参考图｜看 Anima Turbo v1.1 保留了哪些角色线索 | 美术风格方向：暖窗光、柔色日漫｜本例中深发髻和领结随参考保留，微笑与姿态有变化 | sepiablue-ai · [anima-cpu · SnapRef](https://github.com/sepiablue-ai/anima-cpu/blob/ade08176c22b535c58dd8007b0fae954734153f1/README.en.md) | 把人物相似度、跨实现差异和耗时分开读 | 参考图、两张对照图与基准文档 |
| 多主体 | [RS MultiCharacter Sampler 1.2.7 双人示例](#n04) | 多主体关系、构图｜在 Anima 双人图中分开指定场景、外观和位置 | 设计思路：共享背景、分人描述｜先交代同一庭院，再用两个位置点分配人物 | raspie10032 · [RS MultiCharacter Sampler](https://github.com/raspie10032/ComfyUI_RS_MultiCharacter_Sampler/blob/035c94d18dd67c00f467385930de2f3e569e239a/README.md) | 带 LoRA 节点的示例也可能没有加载 LoRA | 双人 JSON、README 及发行说明 |
| 分区工作流 | [Nougan Moss Regional 的遮挡与区域 LoRA](#n05) | 多主体关系、LoRA 搭配｜在原生 MOSS 中区分重叠区域和全局画风 | 设计思路：前后层次、局部身份｜按区域安排行动，把环境与用光留给全图 | Winnougan · [Nougan Moss Regional](https://github.com/Winnougan/comfyui-Nougan-Moss-Regional/blob/590e8ea61a1d3426ca7bf1c1cffb31a8d8613b04/README.md) | 区分层次顺序、蒙版软边与互斥开关 | README 固定修订 590e8ea6 |
| 漫画工作流 | [Prompt2Panel 的试画、分镜与终校](#n06) | 漫画制作、画风管理｜把一次试画的风格设置交给整本漫画复用 | 设计思路：风格试样、分镜｜测试人物可替换，画风与工作流随作品保存 | Fablestarexpanse · [Prompt2Panel · Comic Pages](https://github.com/Fablestarexpanse/Prompt2Panel-Studio/blob/3391bb3d241b6cceb325ad9756379ae60305ba5d/docs/wiki/Comic-Pages.md) | 试画记录、跨作品预设和页序是三件事 | 项目说明、操作手册、更新提交 |
| 资源选型 | [Illustrious／NoobAI 漫画参考图接线](#n07) | 人物参考、姿态控制｜按底模族配对 IP-Adapter 与视觉编码器 | 设计思路：身份与动作分工｜把角色参考和骨架姿态分别交给两路控制 | ViewAJirapat · [Local AI Cartoon & Comic Creation Workflow](https://github.com/ViewAJirapat/CT3080Ti/blob/eb033b1862bc57f66c25584648489acd8c087867/local_ai_cartoon_creation_workflow.md) | 同为 SDXL 路线也要核对视觉编码器 | 教程正文，硬件反馈来自作者 |
| 版式与编辑 | [TS Ideogram Designer 1.1.0](#n08) | 文字排版、局部编辑｜在 Ideogram 4.6 中分配字稿与主体参考 | 设计思路：版式锚定、局部回贴｜让布局保存字句和位置，描述只补足物件细节 | AlexYez · [TS Ideogram Designer](https://github.com/AlexYez/comfyui-ts-ideogram-designer/blob/94f5e4d88ba59cdc085e907ae0c19cbd6d93b5e2/README.en.md) | DMD2 文件名、节点接线与界面步数分别核对 | 英文指南、变更记录、示例 JSON |
| 自动提示 | [SenseNova U1.6 的提示增强与输出开关](#n09) | 提示词组织、文字海报｜核对模板实际采用的改写、采样和自纠路径 | 设计思路：字稿与描述｜给必须上图的字加引号，把场景细节交给增强器 | comfyui-wiki／Comfy-Org · [image_sensenova_u16_t2i.json](https://github.com/Comfy-Org/workflow_templates/blob/95f12929acee07b33f5a2fe67c2d1b810a836e2e/templates/image_sensenova_u16_t2i.json) | 开了增强不代表也开启了五轮自纠 | 模板、提交与开关连线 |
| 采样与精修 | [BABUL KSampler 3.0.0 的高光检查](#n10) | VAE 解码、采样精修｜分辨潜空间解码与已有图像调光的输入边界 | 设计思路：高光层次｜先看超出白点的范围，再决定怎样压缩亮部 | babul2015 · [ComfyUI-BABUL-KSampler](https://github.com/babul2015/ComfyUI-BABUL-KSampler/blob/19256b4b55808ec7fc06401cb53a10dfd2b7073b/README.md) | 辨认哪些输入仍保留大于 1 的亮度信息 | 参数说明与项目版本文件 |

## 当日分享

<a id="n01"></a>

### N01 芙宁娜 70/20/10 美术馆破框展板

适用方向：画风搭配、构图｜拆开 MOSS 主角、背景和两块表情特写

美术风格方向：蓝金舞台、漫画拼贴｜本例以长发越框，用黑白眼神和红蓝小卡呼应主角

**作者分享**　HyacineFengJin · [芙宁娜 70/20/10 美术馆破框不对称展板（24 楼）](https://github.com/HyacineFengJin/moss-image-craft/blob/c8d67732be6b6334c2abb3fe56035e7b49d81c1a/showcase/01_furina_editorial_breakout/README.md)，12 月 17 日 19:59 提交至 [MOSS-Image Craft & Multi-Pass Studio](https://github.com/HyacineFengJin/moss-image-craft/blob/c8d67732be6b6334c2abb3fe56035e7b49d81c1a/README.md)。作者将主角、歌剧院、眼部横条和手势方卡分开生成。按原文，背景用水粉与 Reverse1999，眼部用 VINE 与 betanonink，方卡用 KeiMochizuki 与 DWEI。让三处人物各自承担姿态、视线和表情，比在同一张图里堆四套风格更容易看清每层的职责。项目自述整理自贴吧并参考 [Luxvanyu 的 Prompt Craft](https://github.com/Luxvanyu/prompt-craft)。本条据 GitHub 公开版，未核贴吧原帖楼层。

**本库看图**　[最终预览](https://github.com/HyacineFengJin/moss-image-craft/blob/c8d67732be6b6334c2abb3fe56035e7b49d81c1a/showcase/01_furina_editorial_breakout/previews/00_furina_asymmetric_keyvisual.jpg)里，主角偏右，躯干修长，收腰与外张的衣摆拉开宽度。人物背身回头，一臂折起扶帽，紧凑的小下颌、细鼻、亮蓝眼和微抬的嘴角让神情显得从容。蓝白长发绕过金色剧院的直边，越入纸白留空处。左上横框以密集黑线托出直视的蓝眼，左下红蓝网点里眨眼竖指。三个表情来自不同图层。主图截至大腿，无法估计站立头身。

**配置与差异**　[第一层 API](https://github.com/HyacineFengJin/moss-image-craft/blob/c8d67732be6b6334c2abb3fe56035e7b49d81c1a/showcase/01_furina_editorial_breakout/workflows/f1_furina_hero_greenscreen.api.json) 使用 MOSS Image Base INT8 ConvRot、Qwen3.5 9B W4A8 GPTQ、FLUX.2 VAE。模型依次接 DWEI_moss_v1 0.52、xiaoquandianer-lora-comfy 0.48、SLG 单层 22。1280×1792，种子 2026120521，Euler／simple、32 步、CFG 4，分块解码 512、重叠 64。提示为纯绿背景，要求帽子、衣尾和手留出绿边。[合成脚本](https://github.com/HyacineFengJin/moss-image-craft/blob/c8d67732be6b6334c2abb3fe56035e7b49d81c1a/showcase/01_furina_editorial_breakout/composite_exp1_furina.py) 先分辨绿色连通区域，再压低边缘溢色。作者注明原图另开 Style Shield，公开版移除了实验补丁，不能视为原图完整配方。

<a id="n02"></a>

### N02 HaDeS MOSS Suite 1.2.0 的透明道具九宫格

适用方向：游戏素材、抠图｜按格切开 MOSS 白底道具并保留内部高光

设计思路：同页统一画风、边界抠图｜只去掉连到格子边缘的白色，保留物体内的亮部

**作者分享**　Devildonia · [HaDeS MOSS Suite · Game Assets](https://github.com/Devildonia/HaDeS-MOSS-Suite/blob/63ba4375715d87d4c672490eafe5ac6b0f969e0e/examples/advanced/HaDeS%20MOSS%20Suite%20-%20Game%20Assets.json)，12 月 17 日 05:15 提交 1.2.0，06:27 补充法杖越界案例。继[上次眼手精修](../2026-12-11/README.md#n01)后，新增 Background Key。先写纯白底和 3×3 格，再逐格写物品，最后统一指定画风。整幅 1536² 等分后，按每格边缘估算背景色，只剔除与外沿相通的背景，剑刃高光和药瓶内的白色得以保留。

**文件实值**　#3 给出种子 11，#4 的 Turbo v2.0 接入 #5。[套件说明](https://github.com/Devildonia/HaDeS-MOSS-Suite/blob/63ba4375715d87d4c672490eafe5ac6b0f969e0e/README.md)解释了为何 #5 上仍可见 25 步和 CFG 2.5。接入时优先采用 Turbo 的自动配置，该文件按作者记录是 8 步、CFG 1、Euler／simple。#7 均分，#8 容差 16，透明输出接 #10。

**作者记录**　[12 月 16 日测试](https://github.com/Devildonia/HaDeS-MOSS-Suite/blob/63ba4375715d87d4c672490eafe5ac6b0f969e0e/tools/RESULTS.md#moss-background-key-game-assets-pilot-2026-12-16)中，作者目检 24 张均能分配九件物品，但三张有物品碰边。容差提高到 32 时，药瓶轮廓的缺口让内部也被抠掉。指定绿色仍出白底。这与上一条不同任务、模型配置下的绿幕经验应分别看待。未读本地实验原件。

<a id="n03"></a>

### N03 anima-cpu 的 SnapRef v3 咖啡馆对照

适用方向：人物插画、参考图｜看 Anima Turbo v1.1 保留了哪些角色线索

美术风格方向：暖窗光、柔色日漫｜本例中深发髻和领结随参考保留，微笑与姿态有变化

**作者分享**　sepiablue-ai · [anima-cpu · SnapRef](https://github.com/sepiablue-ai/anima-cpu/blob/ade08176c22b535c58dd8007b0fae954734153f1/README.en.md)，12 月 17 日 19:04。作者为 stable-diffusion.cpp 的特定分支加入 SnapRef v3，基于 `master-1239-786ac39`。在同提示、同种子下，咖啡馆场景只写持杯等动作，省去发色、眼睛与服饰描述。此处是 CPU 移植与对照，区别于[前期画风参考实践](../2026-11-26/README.md#n07)。

**本库看图**　[白底参考](https://github.com/sepiablue-ai/anima-cpu/blob/ade08176c22b535c58dd8007b0fae954734153f1/docs/images/snapref_reference.png)是肩胸像，头略侧，深色盘发、灰紫圆眼、收尖下颌，张嘴微笑，白衬衫配细黑蝴蝶结。[开参考](https://github.com/sepiablue-ai/anima-cpu/blob/ade08176c22b535c58dd8007b0fae954734153f1/docs/images/wsl_snapref_512x512_4step.png)时刘海、盘发和领结仍可辨，人物双肘靠桌、肩膀稍前收，垂眼浅笑，手把杯子捧近下巴。[关参考](https://github.com/sepiablue-ai/anima-cpu/blob/ade08176c22b535c58dd8007b0fae954734153f1/docs/images/wsl_nosnapref_512x512_4step.png)改成长棕发、金棕眼和浅色圆领。两幅都用左侧暖光照亮发缘和袖褶。仅此一组，无法判断连续多张的稳定性。

**作者记录**　[测量页](https://github.com/sepiablue-ai/anima-cpu/blob/ade08176c22b535c58dd8007b0fae954734153f1/docs/benchmarks.md)的 WSL2、i3-12100F、双线程、Anima Turbo v1.1 Q3_K_M、512²、Euler 4 步、CFG 1 案例，关闭与开启分别用时 78.7、115.6 秒。另一次跨 ComfyUI 和 sd-cli 的比较用 10 步、种子 42，不能把它的种子当作这组四步图的实值。作者注明 SnapRef v3 适配器受 CircleStone Labs 非商业许可约束。

<a id="n04"></a>

### N04 RS MultiCharacter Sampler 1.2.7 双人示例

适用方向：多主体关系、构图｜在 Anima 双人图中分开指定场景、外观和位置

设计思路：共享背景、分人描述｜先交代同一庭院，再用两个位置点分配人物

**作者分享**　raspie10032 · [RS MultiCharacter Sampler](https://github.com/raspie10032/ComfyUI_RS_MultiCharacter_Sampler/blob/035c94d18dd67c00f467385930de2f3e569e239a/README.md)，12 月 17 日 17:38。公共提示把两个成年人放在阳光下的大学花园，花木和砖楼组成连续背景。短黑发红夹克、金色长发蓝裙分别写入两个字符串节点。按编号配合位置，比重复书写整套背景更方便检查谁站在哪里。

**文件实值**　[双人 UI JSON](https://github.com/raspie10032/ComfyUI_RS_MultiCharacter_Sampler/blob/035c94d18dd67c00f467385930de2f3e569e239a/examples/modular/two-characters-anima.json) 中 #10 两个 point 的坐标是 (0.25, 0.60)、(0.75, 0.60)，#11 对应 LoRA 选择均为 None。加载 Anima Aesthetic v1.1、Qwen 3 0.6B Base 和 Qwen Image VAE，1024×768，种子 250917，30 步、CFG 4、Euler ancestral／sgm_uniform。未看示范图。

**版本说明**　[1.2.7 Hangeul](https://github.com/raspie10032/ComfyUI_RS_MultiCharacter_Sampler/blob/035c94d18dd67c00f467385930de2f3e569e239a/docs/release-1.2.7.md) 更新了 Anima Cosmos 的 Boost 判断。单行 CFG 共享检查失败后，仍可检查双行结果，按位一致才启用相应优化。未取得该示例的运行日志，不能认定加速已触发。

<a id="n05"></a>

### N05 Nougan Moss Regional 的遮挡与区域 LoRA

适用方向：多主体关系、LoRA 搭配｜在原生 MOSS 中区分重叠区域和全局画风

设计思路：前后层次、局部身份｜按区域安排行动，把环境与用光留给全图

**作者分享**　Winnougan · [Nougan Moss Regional](https://github.com/Winnougan/comfyui-Nougan-Moss-Regional/blob/590e8ea61a1d3426ca7bf1c1cffb31a8d8613b04/README.md)，12 月 18 日 03:45 的仓库版本。作者注明改自 [januspluto 的 Krea2 Regional](https://github.com/januspluto/ComfyUI-Krea2-Regional)。用矩形或套索分区，把场地、媒介、照明放在共享栏，每个人的身份与动作放回各区。`region_append` 会追加到每区，适合共同细节要求。

**使用边界**　列表上方代表前景，在强度相等时优先。羽化可连续调节区域 LoRA 强度，硬注意力按 0.5 判定。默认关闭的 `exclusive_masks` 打开后，每个位置只保留最强区域。作者列出线性 LoKr 支持，且要求加载器返回原生 `MOSSImage` 实现。不能只凭 GGUF 文件名判定。读到参数表与限制，分区不保证主体严格留在框内。

<a id="n06"></a>

### N06 Prompt2Panel 的试画、分镜与终校

适用方向：漫画制作、画风管理｜把一次试画的风格设置交给整本漫画复用

设计思路：风格试样、分镜｜测试人物可替换，画风与工作流随作品保存

**作者分享**　Fablestarexpanse · [Prompt2Panel · Comic Pages](https://github.com/Fablestarexpanse/Prompt2Panel-Studio/blob/3391bb3d241b6cceb325ad9756379ae60305ba5d/docs/wiki/Comic-Pages.md)，12 月 18 日 02:36 合入界面修订，按提交 3391bb3d 阅读。[Windows 桌面工具](https://github.com/Fablestarexpanse/Prompt2Panel-Studio/blob/3391bb3d241b6cceb325ad9756379ae60305ba5d/README.md) 借本地 ComfyUI 出图。Style Lab 分开填写 Test subject 和 Look，先让不同工作流或 LoRA 组合画同一个主体。每次试画保留图和设置，可以并排看，也可以拖动分割线比较。

**本库摘记**　试画历史保留这一次画了谁。另存风格只带工作流、设置、LoRA 与 Look，下一部作品可换人再用。确定后将设置应用到漫画，分格放置角色，最后加字、校页。作者还说明[终校按钮改名](https://github.com/Fablestarexpanse/Prompt2Panel-Studio/commit/461a1ff5e2539022f9c2cb5be7ae2cfe006408db)的原因，Move earlier／later 会移动选中页，翻页时容易误改次序。未运行应用或检查导出的书。

<a id="n07"></a>

### N07 Illustrious／NoobAI 漫画参考图接线

适用方向：人物参考、姿态控制｜按底模族配对 IP-Adapter 与视觉编码器

设计思路：身份与动作分工｜把角色参考和骨架姿态分别交给两路控制

**作者分享**　ViewAJirapat · [Local AI Cartoon & Comic Creation Workflow](https://github.com/ViewAJirapat/CT3080Ti/blob/eb033b1862bc57f66c25584648489acd8c087867/local_ai_cartoon_creation_workflow.md)，12 月 17 日 23:51。作者把连续漫画的人物识别、姿态和镜头提示分开处理。Illustrious XL／NoobAI 系建议将 `noobIPAMARK1_mark1` 与 `CLIP-ViT-bigG-14-laion2B-39B-b160k` 分别加载，接到 IPAdapterAdvanced。普通 SDXL、Animagine XL 的示例才用 Plus／Plus Face 与 ViT-H。

**作者经验**　文中建议权重 0.6–0.8 起步，姿态另走 OpenPose，提示按主体、动作、衣装、环境、光线和镜头排列。作者报告 RTX 3080 Ti 上 Illustrious XL v2 与常用 ViT-H 组合出现偏淡、丢脸部特征的现象。未取得同图工作流和可比输出，不推广到所有衍生模型。

<a id="n08"></a>

### N08 TS Ideogram Designer 1.1.0

适用方向：文字排版、局部编辑｜在 Ideogram 4.6 中分配字稿与主体参考

设计思路：版式锚定、局部回贴｜让布局保存字句和位置，描述只补足物件细节

**作者分享**　AlexYez · [TS Ideogram Designer](https://github.com/AlexYez/comfyui-ts-ideogram-designer/blob/94f5e4d88ba59cdc085e907ae0c19cbd6d93b5e2/README.en.md)，12 月 17 日 21:28 [发布 1.1.0](https://github.com/AlexYez/comfyui-ts-ideogram-designer/blob/94f5e4d88ba59cdc085e907ae0c19cbd6d93b5e2/CHANGELOG.md)。Designer 把文字、位置和尺寸交给版面，Prompt Enhance 翻译描述、细化对象。风格最多三张卡，第一张主导。每人独立建卡，所有人物合计最多五张参考照片。局部编辑可用 Snapback 恢复变化小的区域。若目的是全图轻微调色，作者建议关闭，以免把细微变化一并还原。

**文件实值与建议**　[示例工作流](https://github.com/AlexYez/comfyui-ts-ideogram-designer/blob/94f5e4d88ba59cdc085e907ae0c19cbd6d93b5e2/example_workflows/Ideogram%204.6%20Studio.json)中 #1 原模型直达 #5，另经 #6 以权重 1 接 DMD2 到快速入口。#4 Magic Prompt 的模型／文本端强度分别为 0／1。原文将 Standard 默认设为 12 步、Fast 为 3 步，文件名里的 2steps 指训练设定。与[此前两步模型条目](../2026-12-15/README.md#n06)分开查阅。未看输出图。作者自有代码和素材标明 PolyForm Noncommercial 1.0.0，模型另依各自许可。

<a id="n09"></a>

### N09 SenseNova U1.6 的提示增强与输出开关

适用方向：提示词组织、文字海报｜核对模板实际采用的改写、采样和自纠路径

设计思路：字稿与描述｜给必须上图的字加引号，把场景细节交给增强器

**作者更新**　comfyui-wiki／Comfy-Org · [image_sensenova_u16_t2i.json](https://github.com/Comfy-Org/workflow_templates/blob/95f12929acee07b33f5a2fe67c2d1b810a836e2e/templates/image_sensenova_u16_t2i.json)，12 月 18 日 02:36 [更新提示增强](https://github.com/Comfy-Org/workflow_templates/commit/95f12929acee07b33f5a2fe67c2d1b810a836e2e)，接续[11 月 25 日的自纠开关记录](../2026-11-25/README.md#n01)。新版用独立 Qwen3.5 9B PE 扩写描述。模板说明建议把必须出现的字句用引号括起，密集图表或编号再考虑自纠。作者另提示 Turbo 可能令部分肖像过饱和。

**静态连线**　#60 增强和 #123 分类都为 true，#64 用户文本经 #128 子图送给 #4。#4 留存的 `1girl` 已有输入线，不能当成最终编码文本。#34 Turbo 关闭，#41、#47、#40 选择原模型、50 步和 CFG 4。#75 关闭自纠，#74 选择 #69 的普通解码结果。开启 Turbo 才走 8 步 LoRA 和 CFG 1。

**版本差异**　#133 说明写默认 4:3，#42 实选 9:16、4 MP、32 倍数，宽高接入 #6。用户提示首句又要求横版街拍，使用时值得先核对画幅。未执行子图，最终改写文本、像素尺寸和成图未知。

<a id="n10"></a>

### N10 BABUL KSampler 3.0.0 的高光检查

适用方向：VAE 解码、采样精修｜分辨潜空间解码与已有图像调光的输入边界

设计思路：高光层次｜先看超出白点的范围，再决定怎样压缩亮部

**作者分享**　babul2015 · [ComfyUI-BABUL-KSampler](https://github.com/babul2015/ComfyUI-BABUL-KSampler/blob/19256b4b55808ec7fc06401cb53a10dfd2b7073b/README.md)，12 月 18 日 03:12 修订说明，[项目文件](https://github.com/babul2015/ComfyUI-BABUL-KSampler/blob/19256b4b55808ec7fc06401cb53a10dfd2b7073b/pyproject.toml)标 3.0.0。采样后有潜变量和 VAE 时，Bridge 可以报告解码值的范围和越界区域。已有图片、分块解码输出或放大结果则进入 Lighting Mastering。后者能做局部明暗调整，不能据此认定被上游裁掉的高光仍可找回。

**作者设置**　通常保留余量，默认 `soft_shoulder` 从 0.85 起平滑压缩亮部。若要向下游传递大于 1 的浮点数，文档要求同时设 `tonemap_mode=raw_unclamped` 与 `enable_mastering=False`。检查 `CLIP_MASK` 和 `RANGE_REPORT` 有助于定位变化。未读示范像素或实测显存。

## 来源覆盖与检索记录

04:05 核对本次绑定环境，`pwd` 未执行。环境状态一度显示 starting，等待工具明确报执行器配置能力查询失败。稍后显示 running，04:11 归档前再次实测 `pwd` 仍返回所选环境不可用。通过 GitHub 连接器读取 main 的 `1717acd`、规范、近期记录及作者索引，继续查项目与站外引用。没有来自其他站点的本次 HTTP 响应，不能判为站点拒绝或零更新。

| 平台／吧名 | 实际入口或查询 | 检查时间与读取范围 | 结果／限制 |
|---|---|---|---|
| GitHub | ComfyUI 搭配 workflow、LoRA、prompt、pose、depth、sampling、VAE、upscale、Anima、MOSS、Illustrious、LoKr、NoobAI、image edit | 04:06–04:11，14 组按仓库名去重 190 个候选，追 24 个项目近期提交与 README，精选条目另读版本文档、工作流、预览或源码 | 项目查询 LoKr、NoobAI 两组无命中，从 MOSS 项目说明找到 N05 的线性 LoKr 支持，从提交搜索找到 N07 的 NoobAI 配对资料 |
| GitHub 补充 | 查工作流、教程、画师串、LoKr、模型微调、MOSS、Anima、VAE 等提交，并查中文生图、提示词和外站路径 | 04:06–04:11，提交筛选从 12 月 17 日 03:50 起，另做 14 组文件搜索，排除本库 | 仅收有直接文档或作品支持的内容。项目维护者的数据与本库观察分列 |
| stable diffusion／stablediffusion 吧 | GitHub 查贴吧原帖路径与 stablediffusion | 04:06–04:11，仅取到转引，未执行 aiotieba | 本次未核带空格入口去向、CREATE、全站最新与首楼。上期带空格入口返回 stable，不能当作本日核查 |
| comfyui 吧 | GitHub 独立查贴吧路径与 ComfyUI、工作流 | 同时段，转引中有其他吧名，未确认目标吧新帖 | CREATE 与首楼未执行，未启用备用。两吧均从 12 月 17 日 03:59 前后补查 |
| bilibili | GitHub 查视频路径、ComfyUI、Sena404 和画师串 | 同时段，Sena404 与画师串组合文件查询无命中，另取得视频引用 | 17.4.2 的搜索、投稿、详情、字幕均未执行，无媒体、抽帧、OCR、ASR。由上期 03:59 起重叠补查 |
| Reddit · r/StableDiffusion | 单独查评论路径、2026-12、公开订阅 XML | 同时段，读 GitHub 引用与索引 | 新见音频拆分话题未入选。未访问原版列表或帖子 |
| Reddit · r/comfyui | 独立查评论路径与 2026-12，追 Emperiusm 的笔记 | 同时段，仅有既有讨论转引 | 原站未查，两版均从[12 月 7 日实际可读范围](../2026-12-07/README.md#来源覆盖与检索记录)补查 |
| Hugging Face | GitHub 查模型路径、MOSS-Image、Anima 和工作流内链接 | 同时段，仅作者引用及第三方索引 | 未查 Hub 最新列表、模型卡或修订，保留上期 03:59 起点 |
| Civitai 社区／论坛 | GitHub 分查 articles、models、modelVersionId、workflow、images、posts | 同时段，核对文章、流程资源和作品的转引。posts 命中含测试占位，剔除 | 模型、版本讨论、经验帖与作品元数据均未从原站读取。列表从上期 03:59 起补，讨论沿用此前缺口 |

<a id="sena404"></a>

### 作者跟进与转引待核

以下均为出处与直链，未计入 10 项或相应原站覆盖。旧线索不记作今天发布。

- [Sena404 系列索引](../2026-11-09/notes/Sena404画师串与相关分享.md)已登记 UID 341674866 至[投稿第 42 期](https://www.bilibili.com/video/BV1aRCRzKE1d/)，画面至投稿 35／片内 45。本次无法判断是否出现第 43 期。
- [BANG644 的文档](https://github.com/BANG644/project-collection/blob/2642386a4c68c5b38d54452b59961b32c10edb46/full-analysis/lllyasviel-stable-diffusion-webui-forge-深度调研.md)引用[贴吧 9548827636](https://tieba.baidu.com/p/9548827636)，是旧版环境经验，待核真实吧名与主楼。与 N01 的“24 楼”没有已知对应关系。
- [686f6c61 收录的 AI-KSK 279 索引](https://github.com/686f6c61/radar-huggingface-dataset/blob/027f054c38e4d679b5e59acf65dbfaf5d09d4ddd/data/ai-ksk/anima-aesthetic-1-1-workflows-279.md)同时指向 [B 站视频](https://www.bilibili.com/video/BV1xJKB6vEfp/)、[Hugging Face 工作流](https://huggingface.co/AI-KSK/anima-aesthetic-1-1-workflows-279)与 [Civitai ControlNet](https://civitai.com/models/3040552)、[三阶段流程](https://civitai.com/models/3040555)。先按同一线索合并，未核版本。
- [nagaihimitsu 的指南](https://github.com/nagaihimitsu/dreamscape/blob/6ca0d3a3c3f6741dbda5f3536c4acdb11e9a9c3c/authoring/KREA2_PHOTO_GUIDE.md)经存档提到 [Krea 2 与 Z-Image Turbo 的写法](https://civitai.com/articles/33736)。[brookjordan 的文章](https://github.com/brookjordan/brookjordan.github.io/blob/ab958f4154307f83d1576d5ff9c5a3d8b3e5a7b7/projects/localimagegen/blog/2026-12-12-the-recipe-was-in-the-graph-all-along.html)提到[作品 143213616](https://civitai.com/images/143213616)的工作流数据，尚未从原站核对。
- [flyryan 的公开订阅](https://github.com/flyryan/ai-news-aggregator/blob/29154a9dd69411a34d4c68d8d08f99cd546d48b0/web/data/feeds/reddit-100.xml)列出 [r/StableDiffusion 新线索](https://reddit.com/r/StableDiffusion/comments/1ym4tjk/i_put_way_too_much_effort_into_this_video_just_to/)及此前的 [DUST](https://reddit.com/r/StableDiffusion/comments/1ylk7ou/dust_small_openweights_models_2b_4b_9b_imageto3d/)。[Emperiusm 的笔记](https://github.com/Emperiusm/skill_library/blob/50d7a9e1c4b73ead1213c675da917412e067e9c0/docs/scout-reports/have-vs-need-2026-12-10.md)引用 [r/comfyui 1yfx9t2](https://www.reddit.com/r/comfyui/comments/1yfx9t2/)。延续[上期未读清单](../2026-12-17/README.md#reddit-转引待核)。

## 后续关注与更正

- 优先补两吧 CREATE 及全站关键词、B 站综合投稿与 Sena404 缺期，再核 AI-KSK 跨站资源、Civitai 版本讨论和两版 Reddit。仅有 GitHub 转引的站点不推进检索边界。
- 关注 N01 原图补丁有无公开记录，N09 的纵横比说明是否随模板更新。上期 Rupa 文件名与工作流版本疑点也保留。访问未执行不标作链接失效。

[返回总索引](../../每日检索可速查总结.md)
