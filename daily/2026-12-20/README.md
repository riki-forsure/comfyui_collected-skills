# 2026-12-20 每日生图社区发现

- **日期与时间窗**　北京时间 2026 年 12 月 20 日 04:03–04:12 检索与整理。GitHub 从 12 月 19 日 04:00 重叠查起。条目所列为 GitHub 固定快照的提交时间，均为北京时间，较早发布或已有内容另注。
- **类型与状态**　每日广泛发现，部分完成。收录 10 项 GitHub 原始资料，含一项旧项目更新。云端终端未恢复，其他站点仅查到外部引用，未推进其检索时间窗。
- **署名与证据**　感谢各位作者公开作品、配置与技术记录。下文为本库中文概述、选段译述与浏览标注，原文链接固定到所读提交。请回原文阅读完整教程、核对许可和更新，支持原作者。未获独立社区反馈，未列出的逐图实值未知。未安装节点、下载模型、编译加载、原样或偏离复跑、实际成图、验证收益或取得用户评价。

## 今日值得阅读

- [《一叶归舟》](#n01)把辨认主角的问题交给颜色。看入峡和过桥两帧，桥与山换了位置，小舟上的红衣仍然醒目。
- [AnyPaint 的局部重绘](#n03)给出一个具体的写词取舍。镜头已经裁到桌边，提示里还要不要介绍整间房？
- [Anima 表情词库](#n04)把“笑出眼泪”和“含泪而笑”并排看，就能看出闭眼这个动作何时值得写明。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 作品拆解 | [《一叶归舟》与横卷分镜](#n01) | 场景插画、构图｜用一处红衣串起青绿长卷的连续镜头 | 美术风格方向：青绿山水、横卷｜山峦层叠渐淡，疏阔水面托出小舟上的红衣 | xiwan · [scroll-painting-animation](https://github.com/xiwan/scroll-painting-animation/blob/6f9e037bf7e4c4417fb5082b7efbef032e154d52/README.md) | 先排完整长卷，逐件改位置，再安排镜头 | 方法文、全局配置、两帧实看 |
| 工作流 | [StudioLight 1.5.0 的 Krea 2 双版本](#n02) | 人像布光、工作流｜对照 Krea 2 Turbo 与 Raw 的重打光接法 | 设计思路：明暗塑形、轮廓光｜先弱化原光照，再分配主光、补光和轮廓光 | Maciej Tajber（maciejtajber）· [ComfyUI-StudioLight](https://github.com/maciejtajber/ComfyUI-StudioLight/blob/2c6bdc9cd4b2274fb74cc0b70169078e22fd9460/README.md) | 沿参考图分支检查两份图的补丁顺序 | 说明、两份节点图、输入人像实看 |
| 版本更新 | [HaDeS MOSS Suite 1.3.0 的 AnyPaint](#n03) | 局部重绘、扩图｜给大画面添加小物时按裁剪范围重写提示 | 设计思路：局部构图｜补物只描述裁区内的关系，向外扩图才写全景 | Devildonia · [HaDeS MOSS Suite](https://github.com/Devildonia/HaDeS-MOSS-Suite/blob/8acc8944eff61b3a2f6ed22a62816b98393e4b92/README.md) | 对照桌上添杯与海滩扩边两个例子 | 版本文、工作流、作者对照记录 |
| 提示词 | [Comfy Image Atelier 的 Anima 表情扩展包](#n04) | 表情设计、提示词组织｜按眼睑、嘴形和视线区分含泪的情绪 | 设计思路：表情拆分｜保留泪水线索，改变眼口动作来表达不同情绪 | 159159pzy-crypto · [Anima 表情包](https://github.com/159159pzy-crypto/comfy-Image-Atelier-Prompts/blob/68d07df824785a3c77973dc66fdcc78af9fbb3d8/anima/expression/README.md) | 比较三个相近中文词对应的实际标签 | 包说明与 JSON 条目 |
| 机位控制 | [Angle Studio · 3D 相机视角工作台](#n05) | 构图、视角控制｜用单图和三组机位词驱动 Qwen-Image-Edit-2511 | 设计思路：镜头选择｜分开指定观察方向、俯仰和景别，再拼成机位提示 | CH0-0HC · [Angle Studio](https://github.com/CH0-0HC/angle-studio/blob/35fa504b6df6b321a721ba300616de9b18913f4a/README.md) | 拖动相机后，查看最终传入的离散机位 | 说明与提示、推理代码 |
| 项目实践 | [《跳棋乱斗》UI 图标流水线](#n06) | 游戏资产、批量出图｜用两张不同用途的参考图统一像素图标 | 设计思路：像素块、造型参照｜第一张定像素块大小，第二张只交代物体结构 | fanboran / pirate-crew-3d-unity · [UI 图标流水线](https://github.com/fanboran/pirate-crew-3d-unity/blob/b610f526a1887b55b19a2eb78db35ca6b59374ba/docs/技术/资产管线/UI图标流水线.md) | 把原生尺寸、排版和去底条件写入设计规范 | 项目手册与提示要求 |
| 节点用法 | [RulZnodes 1.30.0 的组合权重对比](#n07) | LoRA、LoKr、选型｜区分组合文件整体归零与单项归零的含义 | — | speedyrulz · [RulZ OFT + LoRA + LoKr Sweep](https://github.com/speedyrulz/ComfyUI-RulZnodes/blob/10602ec63dcb939bc7aa0dd5c9987d0bec9414ed/docs/model-tools.md) | 固定种子并给每格图片标上实际变化项 | 节点文档、包版本 |
| 训练与导出 | [Ideogram 4.6 dev LoRA 工具包](#n08) | 训练配置、兼容排错｜核对 AMD 训练导出与 ComfyUI 模板实际连线 | — | gq97a6 · [ideogram46-lora](https://github.com/gq97a6/ideogram46-lora/blob/739c11603b5fe6f230979fa9191c5d3e05365b22/README.md) | 节点名写着无 LoRA 时也要追踪模型输入 | 说明与 API 图 |
| VAE 兼容 | [Qwen-Image-2.1 社区单文件 VAE](#n09) | VAE、精度对照｜分清权重转换、同精度解码和跨精度误差 | — | kairin · [The community Qwen-Image-2.1 VAE](https://github.com/kairin/000-222-my-comfyui-nodes/blob/953905c22992d51194ecd0242d3049b87f1b3066/qwen-image-gradio/docs/community-vae.md) | 核对同一潜变量解码时哪些条件相同 | 作者技术报告与限制段 |
| 放大与追溯 | [ComfyUI 高清放大的 PNG 工作流保留机制](#n10) | 采样精修、元数据｜判断放大后的 PNG 拖回画布会恢复哪套流程 | — | s1hcbf · [ComfyUI 高清放大](https://github.com/s1hcbf/comfyui-hd-upscale/blob/cb19e8851a1eb5d6b26b811c70ec25be1fd256d1/README.md) | 原图工作流可能掩盖实际放大步骤 | 说明与 PNG 写入代码 |

## 当日分享

<a id="n01"></a>

### N01 《一叶归舟》与横卷分镜

适用方向：场景插画、构图｜用一处红衣串起青绿长卷的连续镜头

美术风格方向：青绿山水、横卷｜山峦层叠渐淡，疏阔水面托出小舟上的红衣

**作者分享**　xiwan · [scroll-painting-animation](https://github.com/xiwan/scroll-painting-animation/blob/6f9e037bf7e4c4417fb5082b7efbef032e154d52/README.md)，12 月 19 日 10:45。新增 Neta / Cohub 路线。作者从王希孟《千里江山图》提取色调、物象与留白规律，另写归舟故事。对比原有 ComfyUI 路线用规则安排繁忙街市，这次先定主角和辨认他的颜色，再沿水路安排景物。

**本库看图**　[23 秒入峡](https://github.com/xiwan/scroll-painting-animation/blob/6f9e037bf7e4c4417fb5082b7efbef032e154d52/docs/images/yiye-23.jpg)中，画面下方约三分之一铺开灰绿色水面。青绿山脊以深色弧线勾边，远山逐层褪入金色天际。中下方褐色小舟上，红衣人站着略向前倾。[34.6 秒长桥](https://github.com/xiwan/scroll-painting-animation/blob/6f9e037bf7e4c4417fb5082b7efbef032e154d52/docs/images/yiye-34_6.jpg)中，深色桥身从左下斜穿向右上，桥墩间距向远处收紧。右侧瀑布留白，桥下仍能一眼找到那点红。两帧只足以看人物在全景中的位置和动作。

**公开资料与学习备注**　按作者说明，Krea 2 出单件素材，BiRefNet 抠图，四段坐标交给 `compose.py` 排成静态长卷。先按物件编号修改遮挡与疏密，再用 `story.py` 安排镜头和人物运动。[全局配置](https://github.com/xiwan/scroll-painting-animation/blob/6f9e037bf7e4c4417fb5082b7efbef032e154d52/assets/example-qianli/compose/00-global.json)中绢底 RGB 为 236/229/208，水色从 216/222/204 过渡到 164/190/177。适合参照的是相邻镜头如何保持主角可辨。未观看[整片](https://cohub.live/wanxi27/home/w/yiye-guizhou)，单件素材的逐图配方未知。

<a id="n02"></a>

### N02 StudioLight 1.5.0 的 Krea 2 双版本

适用方向：人像布光、工作流｜对照 Krea 2 Turbo 与 Raw 的重打光接法

设计思路：明暗塑形、轮廓光｜先弱化原光照，再分配主光、补光和轮廓光

**作者分享**　Maciej Tajber（maciejtajber）· [ComfyUI-StudioLight](https://github.com/maciejtajber/ComfyUI-StudioLight/blob/2c6bdc9cd4b2274fb74cc0b70169078e22fd9460/README.md)，12 月 20 日 00:26。作者把消除原光照、用法线与深度遮罩布光、扩散精修分开。新增 Krea 2 的两份图要求 ComfyUI ≥ v0.26.0、原生 CLIPLoader 的 `krea2` 类型、Qwen3-VL 4B、Qwen Image VAE 和 ComfyUI-Krea2Edit。旧 FLUX.1 Krea [dev] 有独立流程。

**本库看图**　[示范输入人像](https://github.com/maciejtajber/ComfyUI-StudioLight/blob/2c6bdc9cd4b2274fb74cc0b70169078e22fd9460/assets/studiolight_demo_portrait.jpg)中，人物侧转肩膀，手拢深蓝色厚外套衣领，脸转向镜头。椭圆面部向下颌收窄，杏形眼直视，嘴唇微张，神态克制。散发横过面颊，暖光落在脸颊、鼻梁和指节，身后是虚化的蓝灰色旷野，带细颗粒感。这里只观察了输入，未据此评价输出。

**本库读图记录**　[Turbo](https://github.com/maciejtajber/ComfyUI-StudioLight/blob/2c6bdc9cd4b2274fb74cc0b70169078e22fd9460/workflows_krea2/StudioLight_Krea2_Turbo.json) 与 [Raw](https://github.com/maciejtajber/ComfyUI-StudioLight/blob/2c6bdc9cd4b2274fb74cc0b70169078e22fd9460/workflows_krea2/StudioLight_Krea2_Raw.json) 的节点 105 均指向上述文件。保存时 120 选择 RELIGHT IMAGE，首轮采样 11 为 mode 2，不能把首轮设置并入重打光。Turbo 从加载器 1 经身份 LoRA 113（v1_2 r128，0.85）到 115（ref_boost 1.15），再到采样器 25。Raw 在 113 和 115 之间还接了 118（Turbo rank64，0.85）。两图 25 均为固定种子 42、14 步、CFG 1、Euler / simple、降噪 0.65。以上是保存值，未核实任一输出的 PNG 元数据。

<a id="n03"></a>

### N03 HaDeS MOSS Suite 1.3.0 的 AnyPaint

适用方向：局部重绘、扩图｜给大画面添加小物时按裁剪范围重写提示

设计思路：局部构图｜补物只描述裁区内的关系，向外扩图才写全景

**作者分享**　Devildonia · [HaDeS MOSS Suite](https://github.com/Devildonia/HaDeS-MOSS-Suite/blob/8acc8944eff61b3a2f6ed22a62816b98393e4b92/README.md)，12 月 19 日 19:39。接续 [1.0.7](../2026-12-11/README.md#n01) 和 [1.2.0 的道具流程](../2026-12-18/README.md#n02)，本次追踪 AnyPaint。作者将 [alexw5702-afk 的实现](https://github.com/alexw5702-afk/moss-anypaint)移入单个节点，配合 MOSS-Image Base 和 [yijunwang2 的 rank32 LoRA](https://huggingface.co/yijunwang2/moss-anypaint)。白色遮罩标出重画区域。

**公开配置**　[高级示例](https://github.com/Devildonia/HaDeS-MOSS-Suite/blob/8acc8944eff61b3a2f6ed22a62816b98393e4b92/examples/advanced/HaDeS%20MOSS%20Suite%20-%20AnyPaint.json)的桌面分支用种子 7，裁区 1024，范围系数 3，羽化 16。提示开头是 `a white coffee mug standing on an oak desk`，交代杯子和支撑面。海滩分支用种子 1，左右各扩 256，接缝 32，裁区设为 0，描述完整海岸与两侧棕榈。两支共用 Turbo 8-steps v2.0。

**作者对照与本库备注**　[12 月 17 日记录](https://github.com/Devildonia/HaDeS-MOSS-Suite/blob/8acc8944eff61b3a2f6ed22a62816b98393e4b92/tools/RESULTS.md#moss-anypaint-port-turbo-v20-and-crop-mode-2026-12-17)用 12 张 2048 或 3072 像素级图片、种子 7 和 8、Base BF16、8 步、CFG 1、Euler / simple。作者目测，全画布加场景提示时 10/24 放入目标物，裁剪加局部提示时 21/24，耗时约 44.8 与 10.0 秒。窄长植物遮罩曾画出花瓶，水彩边缘也出现浅晕。提示与裁剪同时改变，数字只描述两套方案。未复核样图、计时或评分，外站模型卡未读。

<a id="n04"></a>

### N04 Comfy Image Atelier 的 Anima 表情扩展包

适用方向：表情设计、提示词组织｜按眼睑、嘴形和视线区分含泪的情绪

设计思路：表情拆分｜保留泪水线索，改变眼口动作来表达不同情绪

**作者分享**　159159pzy-crypto · [Anima 表情包](https://github.com/159159pzy-crypto/comfy-Image-Atelier-Prompts/blob/68d07df824785a3c77973dc66fdcc78af9fbb3d8/anima/expression/README.md)，12 月 19 日 17:19 的独立库快照。[提示词文件](https://github.com/159159pzy-crypto/comfy-Image-Atelier-Prompts/blob/68d07df824785a3c77973dc66fdcc78af9fbb3d8/anima/expression/custom-prompts-expression-expansion-20261211.json)格式版本 1，共九类 117 条。作者说明主项目 main 分支已于 12 月 12 日内置这批内容，稳定版 1.9.0 尚缺。已有同源内容时应避免重复导入。

**本库选读**　“笑出眼泪”用 `happy tears, closed eyes, smile`，“含泪而笑”用 `tears, smile`，“眼含泪光”用 `tears, closed mouth, looking at viewer`。第二条给眼睛留出了选择，第三条把嘴和视线写明。挑词时可以先看哪些动作需要固定，再决定是否加视线限定。这里只核对词条，未见与每条对应的成图、负面词或种子。

<a id="n05"></a>

### N05 Angle Studio · 3D 相机视角工作台

适用方向：构图、视角控制｜用单图和三组机位词驱动 Qwen-Image-Edit-2511

设计思路：镜头选择｜分开指定观察方向、俯仰和景别，再拼成机位提示

**作者分享**　CH0-0HC · [Angle Studio](https://github.com/CH0-0HC/angle-studio/blob/35fa504b6df6b321a721ba300616de9b18913f4a/README.md)，12 月 20 日 00:41。单图配合 Qwen-Image-Edit-2511 和 fal Multiple-Angles LoRA。界面可以连续转动相机，提交时方位取八个 45° 间隔的档位，仰角取 −30°、0°、30°、60°，距离取 0.6、1、1.4。作者示例 `<sks> right side view elevated shot wide shot` 依次指定右侧、高机位、远景。

**公开配置**　[core.py](https://github.com/CH0-0HC/angle-studio/blob/35fa504b6df6b321a721ba300616de9b18913f4a/core.py)用集成 Lightning 的 `qwen_image_edit_2511_fp8_e4m3fn_scaled_lightning_comfyui_4steps_v1.0.safetensors`，机位 LoRA 只接模型、强度 1.0。FluxKontextImageScale 后的图接入正负 QwenImageEditPlus 的 image1，负面文字为空。代码包含 index_timestep_zero、shift 3.1、CFGNorm，默认 4 步、CFG 1、Euler / simple、降噪 1。

**本库阅读备注**　方位先对 360 取模，再按绝对差选最近值。按该快照推算，−1° 会变为 359°，落到 315° 而非 0°。若在正面附近切换，可先核对输出的机位词。仅静态阅读，未运行界面或检查主体一致性。

<a id="n06"></a>

### N06 《跳棋乱斗》UI 图标流水线

适用方向：游戏资产、批量出图｜用两张不同用途的参考图统一像素图标

设计思路：像素块、造型参照｜第一张定像素块大小，第二张只交代物体结构

**作者分享**　fanboran / pirate-crew-3d-unity · [UI 图标流水线](https://github.com/fanboran/pirate-crew-3d-unity/blob/b610f526a1887b55b19a2eb78db35ca6b59374ba/docs/技术/资产管线/UI图标流水线.md)，12 月 19 日 13:33。项目用 Nano Banana 3 制作等距像素卡通图标。按作者描述，先把验收过的小图标用最近邻整数倍放大，合为 1024² 风格参考。遇到多面骰子这类难说清的结构，另附照片，并在文字中限定第二张只管形状。下一批还可参考前一批的成品图。

**公开做法**　1024² 画布排 4×4，每格 256²，四周留出间距、不画格线，背景用纯 `#FF00FF`，外轮廓以一个逻辑像素宽的 `#141216` 闭合，光从左上方来。最终图标按用途落到 20、14、12 或 10 像素等偶数尺寸，与按钮对齐。

**本库学习备注**　手册从每格边界向内找连通的品红背景，条件为红蓝均大于 205、绿小于 85、红蓝差绝对值小于 55。处理封闭孔洞时再收紧阈值，降低误删紫色道具的风险。把背景、描边和去底放在一起读，能理解为什么要画闭合轮廓。未复核整批资产、生成版本号和验收数量。

<a id="n07"></a>

### N07 RulZnodes 1.30.0 的组合权重对比

适用方向：LoRA、LoKr、选型｜区分组合文件整体归零与单项归零的含义

**作者分享**　speedyrulz · [RulZ OFT + LoRA + LoKr Sweep](https://github.com/speedyrulz/ComfyUI-RulZnodes/blob/10602ec63dcb939bc7aa0dd5c9987d0bec9414ed/docs/model-tools.md)，12 月 19 日 22:20。[包版本](https://github.com/speedyrulz/ComfyUI-RulZnodes/blob/10602ec63dcb939bc7aa0dd5c9987d0bec9414ed/pyproject.toml)为 1.30.0。节点读取 RulZ AI Trainer 的组合文件。作者建议接在模型加载器之后、其他 LoRA 之前，先做 OFT 旋转，再依次叠加 LoRA、LoKr。已有补丁会改变 OFT 旋转的内容。

**公开用法与本库备注**　默认序列为 0、0.5、0.75、1.0。`all together` 把三个初始权重都乘以序列值，单项模式则只替换所选权重。比如只变 LoKr 时，首格仍保留原有 OFT 和 LoRA。作者建议固定种子，VAE 解码后把图片交给 RulZ Labeled Grid，并把 Sweep 的 label 连到 labels。每个值都要完整采样一次。未读成图或实测开销，不外推到普通独立权重文件。

<a id="n08"></a>

### N08 Ideogram 4.6 dev LoRA 工具包

适用方向：训练配置、兼容排错｜核对 AMD 训练导出与 ComfyUI 模板实际连线

**作者分享**　gq97a6 · [ideogram46-lora](https://github.com/gq97a6/ideogram46-lora/blob/739c11603b5fe6f230979fa9191c5d3e05365b22/README.md)，12 月 20 日 02:25。文档记录 Linux、AMD ROCm 7.1、RX 7900 XTX 24 GB 下以 BF16 训练 Ideogram 4.6 dev。默认 512、rank 16、最大序列长度 256，目标含注意力层的 `to_q`、`to_k`、`to_v`、`to_out.0`。导出处理合并的 QKV，评估示例按权重文件、强度 0.7 / 1 / 1.3、种子与提示组合比较。

**本库阅读备注**　[API 模板](https://github.com/gq97a6/ideogram46-lora/blob/739c11603b5fe6f230979fa9191c5d3e05365b22/comfy-workflows/ideogram46-api.json)另有一套保存值。节点 58 指向 `sks-dog-500.safetensors`，模型强度 1.5、CLIP 强度 0。58 的 CLIP 输出接到标题含 no LoRA 的文字编码节点 9，模型输出直接接到 BasicGuider 12。节点 63 的文本为空，方形约 1 MP，12 步、Euler、Ideogram4Scheduler，种子 226796853204392。单凭标题不能把这张图当成无权重基线。未加载文件，未获得对应评估图。

<a id="n09"></a>

### N09 Qwen-Image-2.1 社区单文件 VAE

适用方向：VAE、精度对照｜分清权重转换、同精度解码和跨精度误差

**作者分享**　kairin · [The community Qwen-Image-2.1 VAE](https://github.com/kairin/000-222-my-comfyui-nodes/blob/953905c22992d51194ecd0242d3049b87f1b3066/qwen-image-gradio/docs/community-vae.md)，12 月 20 日 03:57。作者将社区单文件的 ComfyUI / Wan 2.2 命名映射到 Diffusers，88 个卷积中有 76 个需移除长度为 1 的时间维。报告称，基础权重先转 BF16 后，238 个张量逐一相等。原文给出的 SHA-256 前缀是社区 `vae/qwen_image_2.1_vae_bf16.safetensors` 的 `bb21f747` 和基础版 Qwen/Qwen-Image-2.1 的 VAE 权重 `a07a1b7c`。未下载重算，前缀不代表整个模型仓库。

**证据范围**　作者分别报告了单张 512²、批量 1、关闭分块时 FP32 与 BF16 的差异（PSNR 约 49.3 dB），以及本地 GB10 上一次 12 步、种子 42、无 LoRA、共用潜变量的两份 BF16 解码（RGBA 相同）。前者比较精度，后者比较同精度下的两份权重。作者未检查 ComfyUI 自身加载器，也未覆盖编辑、其他尺寸或卸载模式。本库仅读报告。

<a id="n10"></a>

### N10 ComfyUI 高清放大的 PNG 工作流保留机制

适用方向：采样精修、元数据｜判断放大后的 PNG 拖回画布会恢复哪套流程

**作者分享**　s1hcbf · [ComfyUI 高清放大](https://github.com/s1hcbf/comfyui-hd-upscale/blob/cb19e8851a1eb5d6b26b811c70ec25be1fd256d1/README.md)，12 月 19 日 22:35。作者在 ComfyUI Desktop（ComfyUI 0.49.2、前端 1.61.21）中按名称调用已保存的放大工作流，将右键选中的图片交给单个标准 LoadImage，随后可在原位对照前后图像。该快照未以独立发行号标识。

**本库阅读备注**　[源码](https://github.com/s1hcbf/comfyui-hd-upscale/blob/cb19e8851a1eb5d6b26b811c70ec25be1fd256d1/__init__.py)的 `_embed_source_workflow_png` 在具备源元数据并处理 PNG 时，会优先回填原图的 prompt / workflow，没有可用源元数据时该函数直接返回原数据。拖回画布看到的可能是初次出图流程。若要追溯放大过程，还需另存放大工作流名称与当时的配置。未操作桌面端，未取得某张图的放大模型、降噪或输出。

## 来源覆盖与检索记录

本轮核对绑定环境，首次执行 `pwd` 未能进入终端。按平台要求等待后，环境明确报执行器能力查询失败。改用 GitHub 连接器继续检索。04:07 归档前复查时，环境虽显示运行且已连接，`pwd` 仍返回所选环境不可用。下表中“未运行”均表示没有发出相应原站请求，无法据此判断站点是否拒访、是否有新增。

| 平台／吧名 | 实际入口或查询 | 检查时间与读取范围 | 结果／限制 |
|---|---|---|---|
| GitHub | 按提交时间查 ComfyUI workflow、LoRA、sampler、VAE、upscale、depth、pose、ControlNet、提示词，另查生图工作流、画师串、Anima、Illustrious LoKr、NoobAI、Krea2、Ideogram 4.6、Qwen Image edit、MOSS、LoRA training 等 | 04:03 起，22 组提交检索，每组至多 14 条。首轮 6 组遇 403，后续取得结果。按仓库去重 129 个候选。另按 19 日起推送筛 9 组项目，选读说明、版本提交、节点图、代码与例图 | N01–N10。提交组合 Illustrious LoKr、项目组合 Stable Diffusion tutorial 和 AI绘画 教程在对应筛选下为零命中。搜索结果有抽样，未全量阅读 |
| 百度贴吧 · stablediffusion | GitHub 搜帖链与 stablediffusion、近期生图引用 | 04:03–04:07 仅外部引用。aiotieba 4.8.2 未运行 | 上期带空格的 stable diffusion 返回吧名 stable。本轮未核别名、重定向、CREATE、全站最新或首楼。保留 19 日 04:02 起点 |
| 百度贴吧 · comfyui | 单查 GitHub 的 comfyui 相关帖链 | 同期仅外部引用，查到已核旧帖 | 未运行 CREATE 或首楼核对，保留 19 日 04:02。两吧均未启动备用工具 |
| bilibili | GitHub 搜 BV 链接与 Anima 画师、Sena404，核对[系列索引](../2026-11-09/notes/Sena404画师串与相关分享.md) | 同期仅转引，Sena404 组合未命中。未运行 bilibili-api-python 17.4.2 的 search、uploader、info、subtitle | UID 341674866 上次查到[投稿 43](../2026-12-19/README.md#sena404)，画面至投稿 35／片内 45。未取新简介、字幕、媒体、抽帧、OCR、ASR 或配置 |
| Reddit · r/StableDiffusion | GitHub 代码引用、周索引、公开订阅 | 同期筛该版索引 20 条，原站未运行 | 转引待核，保留 [12 月 7 日](../2026-12-07/README.md#来源覆盖与检索记录)以来缺口 |
| Reddit · r/comfyui | 独立查该版原帖引用与周索引 | 同期筛该版索引 20 条，原站未运行 | 同样从 7 日可读记录续查，未取得原帖及反馈 |
| Hugging Face | GitHub 查 Krea-2、LoKr、Illustrious 与外链，追 MOSS 和 AI-KSK | 同期仅仓库文档与卡片转引 | 未查原站新建、更新、模型卡及讨论，保留 19 日 04:02 |
| Civitai 社区／论坛 | GitHub 分查 articles、modelVersionId、workflows、images 和实践文章引用 | 同期仅外链，未读原站教程、版本、社区帖子、讨论或作品参数 | 从 19 日 04:02 续查，另保留 17 日 03:55 以来高频列表未翻完的部分 |
| 其他公开资料 | GitHub 上的项目手册、公开聚合订阅和作者文档 | 外链查询合计 15 组 | 未直读其他论坛或视频站。没有把站外引用计作原站覆盖 |

### 转引待核

以下保留转引出处和原站直链，名称按转引简述。未核原站日期、署名、版本变化或配方，不计入今日 10 项。

- **r/StableDiffusion**　[lethanhson9901 的该版索引](https://github.com/lethanhson9901/repo-dashboard/blob/65c6211cc8c3e97c76743c50045f110e10ec07d9/src/data/reddit/community_news/StableDiffusion.json)列出 [MOSSFET VAE](https://reddit.com/r/StableDiffusion/comments/1ymopxi/mossfet_vae_replacement_for_mossimage/)（[Space](https://huggingface.co/spaces/wertz6969/MOSSFET)）和 [Qwen-Image 2.1 LoRA](https://reddit.com/r/StableDiffusion/comments/1ymforz/loras_for_qwenimage_21_one_for_quality_one_for/)。另查 [flyryan 的公开订阅](https://github.com/flyryan/ai-news-aggregator/blob/d7023add7f7bf1fb847785571498509940b89294/web/data/feeds/reddit-100.xml)。
- **r/comfyui**　[同作者的独立索引](https://github.com/lethanhson9901/repo-dashboard/blob/65c6211cc8c3e97c76743c50045f110e10ec07d9/src/data/reddit/community_news/comfyui.json)列出 [MiniMax H3 与 Google Earth](https://reddit.com/r/comfyui/comments/1ymqh6u/minimax_h3_image_workflow_how_i_use_google_earth/)、[分镜规划工具](https://reddit.com/r/comfyui/comments/1yl1bh2/i_built_a_storyboard_tool_on_comfyui_to_plan_films/)。
- **贴吧与 bilibili**　[BANG644 的文档](https://github.com/BANG644/project-collection/blob/45076e70d3f9d790711defbc5d9edb5b2217db03/full-analysis/lllyasviel-stable-diffusion-webui-forge-深度调研.md)所引 [Forge 讨论](https://tieba.baidu.com/p/9548827636)已于[上期](../2026-12-19/README.md#后续关注与更正)核为旧帖，另一个 novelai 吧结果不属两吧。[SuzumiyaAkizuki 的参数说明](https://github.com/SuzumiyaAkizuki/ComfyUI-NewBie-LLM-Formatter/blob/0f2ee5f0225d66c2d9f595fe55a5e22ff8f8ee37/README.md)指向 [Anima 画师列表视频](https://www.bilibili.com/video/BV1Q1w1zKEwk/)。
- **模型与经验**　[686f6c61 整理的卡片](https://github.com/686f6c61/radar-huggingface-dataset/blob/54e5ac6d7fba2dbf545f037a569235c0a67d7e87/data/kefallrain/moss-sft-turbo-v1.md)指向 [kefallrain 的 MOSS SFT Turbo v1](https://huggingface.co/kefallrain/moss-sft-turbo-v1)、[模型页](https://civitai.com/models/3082203)与[文章 41268](https://civitai.com/articles/41268)。[FreeFuse 文档](https://github.com/yaoliliu/FreeFuse/blob/8555718a01121982704399c48dffc38e659ffa22/docs/anima.md)列出 [Anima 资源版本 3332572](https://civitai.com/models/1564966?modelVersionId=3332572)。
- **工作流与作品**　[AI-KSK 第 262 期转引](https://github.com/686f6c61/radar-huggingface-dataset/blob/54e5ac6d7fba2dbf545f037a569235c0a67d7e87/data/ai-ksk/ksk-video-262-comfyui-workflows.md)指向 [HF 工作流](https://huggingface.co/AI-KSK/ksk-video-262-comfyui-workflows)和 [Civitai 资源](https://civitai.com/models/3051809)。[brookjordan 的配方文章](https://github.com/brookjordan/brookjordan.github.io/blob/b1614a9f6a0ba39d185402ecaf233324c4c63a8e/projects/localimagegen/blog/2026-12-12-five-recipes-at-civitai-level-x.html)链接到[作品 151604831](https://civitai.com/images/151604831)，作品自身的元数据待核。

## 后续关注与更正

- 下次先从[上期实际范围](../2026-12-19/README.md#来源覆盖与检索记录)重叠补查两吧、B 站与模型平台。B 站从 19 日 04:02 续查广泛投稿及 UID，投稿 36–43 的画面、转义和权重仍待核。Reddit 两版及 Civitai 的旧缺口另计。
- 关注 N02 实际输出对应的权重组合、N03 逐例评分依据与 N05 方位交界处的作者说明。外站暂未读通，不标失效。若取得新证据，按核对日期和原链接追加更正。

[返回总索引](../../每日检索可速查总结.md)
