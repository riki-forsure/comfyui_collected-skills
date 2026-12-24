# 2026-12-25 每日生图社区发现

- **日期与时间窗**　北京时间 12 月 25 日 03:56–04:03 执行。两贴吧、B 站、Hugging Face、GitHub 和 Civitai 从 [12 月 23 日实际覆盖](../2026-12-23/README.md#来源覆盖与检索记录)重叠补查；更早的 Reddit 和 Civitai 作品流缺口仍保留。仓库无 12 月 24 日日报，不推断当日是否检索。
- **类型与状态**　每日广泛发现，整理 10 项。Reddit 原帖、B 站视频媒体与字幕及部分 Civitai 讨论受限；各站检索范围见下表。
- **署名与证据**　感谢社区作者分享。下文是本库中文概述、少量摘译与浏览标注，回原文查看完整提示、许可及更新。只有注明的两组示例实际看图；作者报告、社区反馈和本库观察分开。未安装节点、下载模型、编译加载、原样或偏离复跑、实际成图、验证收益或取得用户认可。

## 今日值得阅读

- [八种场景灯光](#n01)把灯具是否出现与光是否落到人物脸上分开观察。
- [AutoCast](#n03)将人物位置、提示与参考图分配到不同主体；位置仍是软约束。
- [Anima Native 2K](#n04)按 28 层与 52 层底模分别提供不可互换的适配器。
- [MOSS-Image-360](#n05)从 epoch 5 更新到 epoch 6，接缝对照也改变了管线条件。

## 分享速查

| 类别 | 分享／资源与版本 | 适用方向（短标注） | 美术风格／设计思路 | 原作者与原文 | 分享要点／可学习经验 | 读取状态 |
|---|---|---|---|---|---|---|
| 灯光教程 | [八种实景光源：把光写到人物脸上](#n01) | 人物光影、提示词组织｜分别描述光源位置、受光面和阴影侧 | 设计思路：实景光源、明暗分工｜先确定光的位置，再描述人物受光与暗面 | archiprompts · [原文](https://civitai.com/articles/40930) | 作者以相同角色、服饰和构图测试蜡烛、霓虹等八种光源；仅写灯具时脸部仍常保持均匀照明。 | 已读文章正文及作者描述，未核看配图、逐图种子或完整配置 |
| 角色提示教程 | [Veya Universe：Krea 2 与 MOSS 的四段提示](#n02) | 人物插画、提示词组织｜按身份、动作、服装和环境分块写角色提示 | 设计思路：角色与镜头分工｜用身份触发词固定角色，再组织姿态、服装和光线 | hardicksingh · [原文](https://civitai.com/articles/42129) | 作者介绍四个角色在 Krea 2 与 MOSS Image 的各自 LoRA 版本，将提示拆成触发词与身份、偏轴姿态和动作、服装材质、地点光线与镜头四块；远景小脸与极端侧脸可能产生身份漂移。 | 已读文章全文文字、四组提示与作者配置 |
| 多主体节点 | [AutoCast：Anima 人物提示与参考分配](#n03) | 多主体关系、构图控制｜按人物位置分配提示、区域 LoRA 和参考图 | 设计思路：位置与身份分工｜把人物落点和各自特征写开，再用共享提示描述场景 | asugonomi · [原文](https://github.com/asugonomi/ComfyUI-AutoCast/blob/489864c0880f97a7daf090fb005e344cef3a2c42/README.md) | 实验性 ComfyUI 节点面向 28 层 Anima Base 静态图，将 1–4 个主体的文字、位置、可选区域 LoRA 与参考图组合；坐标建议放在脸附近，共享场景提示需说明人数。 | 已读固定提交 README 与示例入口 |
| 高分辨率 LoRA | [Anima Native 2K：28 层与 52 层分版](#n04) | 人物插画、采样精修｜按 Anima 底模层数选择高分辨率适配器 | 设计思路：高分辨率细节｜按作者的同提示、种子与画幅对照检查建筑和人物细节 | Mike832 · [原文](https://huggingface.co/Mike832/anima-native-2k-dpo/blob/d308aee500f4bfd784a3c34efbf652c7443a1ba1/README.md) | 作者提供两份不可互换的 2–4.82 MP 单次采样 LoRA：28L 面向 Anima Base／WAI-Anima v1，52L 面向 Anima-Gem-3.8B v1；建议尺寸为 64 的倍数，约 1 MP 时关闭或大幅降低强度。 | 已读模型卡、作者建议及这一组对照 |
| 全景模型更新 | [MOSS-Image-360 epoch 6：全景接缝再检查](#n05) | 全景环境、场景构图｜用 2:1 全景生成与边缘接缝对照检查空间 | 设计思路：环形构图、接缝｜把画面左右相邻处作为同一段景物检查 | jimmycarter · [原文](https://huggingface.co/jimmycarter/moss-image-360/blob/687b64ccb23dee3eb5d0b5bd14aa9d2cce24831b/README.md) | 在 [12 月 17 日 epoch 5](../2026-12-17/README.md#n10) 基础上，作者发布 epoch 6、step 27022；面向 2048×1024 或 4096×2048 等距柱状全景，需配套 MOSS360Pipeline。 | 已读模型卡和一张示例缩略图 |
| 图生图教程 | [真人照片转水彩角色设定稿](#n06) | 人物插画、角色设定｜用参考人物组织多视图水彩设定页面 | 设计思路：角色锁定、版面留白｜先写人物不变特征，再分别描述纸张、光线和排版 | 北哥爱学习 · [原文](https://www.bilibili.com/video/BV1YhUXzkE2e/) | 作者在简介中分享 ComfyUI 图生图与 Qwen Image 2.1 的设定稿思路：先约束参考人的面部结构、发型、年龄感与服装，再描述版面、纸光、画风和留白；称测试 12 张，前面多为四视图输入，最后一张为单人照片。 | 已读完整简介和分 P |
| 工作流更新 | [MOSS 17 NFE 与 Guide LoRA 加速](#n07) | 采样精修、自动化工作流｜了解少步采样与引导 LoRA 的组合及取舍 | — | 课秋雨；项目 lepetitprince716-prog、kefallrain 等 · [原文](https://www.bilibili.com/video/BV1uxSnzSEb8/) | 作者介绍 MOSS Image 17 NFE 加 Guide LoRA：前四步保留 CFG，其余引导由 149 MB LoRA 承担。 | 已读视频完整简介和项目 README |
| 兼容排错 | [SnapRef Moss 的低显存卸载实践](#n08) | 兼容排错、参考图｜检查 MOSS 参考适配器的显存卸载与版本条件 | — | BetaDoggo；上游 SnapRef 为 ArcAnima／0ppxnhximxr · [原文](https://github.com/BetaDoggo/snapref-lowvram/blob/a62b040324dfbf75e7de5005a3901bb7f0858dae/README.md) | 在 [SnapRef Moss v4](../2026-12-23/README.md#n01) 上游 4.0.1 节点基础上，作者在低显存卸载时把适配器矩阵与参考键值留在 CPU，逐块送入 GPU；速度会变慢，参考图编码仍需显存。 | 已读固定提交 README 与作者试验范围 |
| 构图工具 | [MOSS Layout：框选角色与深度参考](#n09) | 构图控制、多主体关系｜用方框编辑角色描述，再向 Forge Neo 发送布局 | 设计思路：角色分区、深度参考｜分别填写人物方框与场景，再用深度约束空间 | SillySilk · [原文](https://github.com/SillySilk/sd-forge-moss-layout/blob/d050a846df11a78d8dd753b83380769c216e45b5/README.md) | 作者基于 Forge Neo JSON Builder 制作画布编辑器，可为角色、物体和文字框分别填写 caption、tags，并发送到 txt2img／img2img。 | 已读固定提交 README，未看图、安装扩展、运行深度节点或验证结果。 |
| 提示词分享 | [NaiAnime V2：公园绿植与少女提示词](#n10) | 人物插画、提示词组织｜参考 SD1.5 的人物、服装与环境词组合 | 设计思路：人物与背景组织｜将发型校服、砖墙藤蔓与柔和阳光写进同一提示 | Fenixes231 · [原文](https://tieba.baidu.com/p/11329168904) | 作者分享《绿意盎然的公园与少女》，首楼写明 NaiAnime V2（SD1.5）与英文正向提示，包含栗棕色齐肩水母发、西式校服、爬藤红砖墙、茂密绿叶、柔和阳光及电影光。 | aiotieba 读取首楼与当页两条回复的文字 |

## 当日分享

<a id="n01"></a>

### N01 八种实景光源：把光写到人物脸上

适用方向：人物光影、提示词组织｜分别描述光源位置、受光面和阴影侧

设计思路：实景光源、明暗分工｜先确定光的位置，再描述人物受光与暗面

**作者与原文**　archiprompts · [八种实景光源：把光写到人物脸上](https://civitai.com/articles/40930)；Civitai，12 月 25 日 02:00 发布；文章创建于 12 月 9 日。

**作者分享**　作者以相同角色、服饰和构图测试蜡烛、霓虹等八种光源；仅写灯具时脸部仍常保持均匀照明。建议写清光源远近、颜色落在哪侧脸和肩膀、阴影以及其他光源。角色 LoRA 可能影响照明是作者的解释，未证明因果。文章含付费工具和角色资源推广。

**读取与验证状态**　已读文章正文及作者描述，未核看配图、逐图种子或完整配置；文章示范不等于本库复现。

<a id="n02"></a>

### N02 Veya Universe：Krea 2 与 MOSS 的四段提示

适用方向：人物插画、提示词组织｜按身份、动作、服装和环境分块写角色提示

设计思路：角色与镜头分工｜用身份触发词固定角色，再组织姿态、服装和光线

**作者与原文**　hardicksingh · [Veya Universe：Krea 2 与 MOSS 的四段提示](https://civitai.com/articles/42129)；Civitai，12 月 24 日 02:05 发布。

**作者分享**　作者介绍四个角色在 Krea 2 与 MOSS Image 的各自 LoRA 版本，将提示拆成触发词与身份、偏轴姿态和动作、服装材质、地点光线与镜头四块；远景小脸与极端侧脸可能产生身份漂移。Saki 和 Yasmin 为各模型 v3，Amari v2，Svea v1。

**公开配置与条件**　作者称教程示例 LoRA 强度均为 0.9；Krea 2 示例 Euler/simple、12 步、CFG 1.5；MOSS 示例 ER-SDE/simple、25 步、CFG 2.5。分别为该作者示范条件，非所有模型通用值。模型和示例详见原文链接。

**读取与验证状态**　已读文章全文文字、四组提示与作者配置；未查看作品图或模型版本页评论，也未验证人物稳定性。

<a id="n03"></a>

### N03 AutoCast：Anima 人物提示与参考分配

适用方向：多主体关系、构图控制｜按人物位置分配提示、区域 LoRA 和参考图

设计思路：位置与身份分工｜把人物落点和各自特征写开，再用共享提示描述场景

**作者与原文**　asugonomi · [AutoCast：Anima 人物提示与参考分配](https://github.com/asugonomi/ComfyUI-AutoCast/blob/489864c0880f97a7daf090fb005e344cef3a2c42/README.md)；GitHub，12 月 24 日 22:38 提交。

**作者分享**　实验性 ComfyUI 节点面向 28 层 Anima Base 静态图，将 1–4 个主体的文字、位置、可选区域 LoRA 与参考图组合；坐标建议放在脸附近，共享场景提示需说明人数。作者提醒位置只是软约束，衣服、身份和饰品仍可能串扰。

**公开配置与条件**　单帧、batch 1，尺寸可被 16 整除；参考图功能另需指定的 SnapRef v3 上游版本、CUDA fused attention 和 BF16，同一路径只用一个 Apply，勿另加 SnapRef 节点。图片与权重须自行按各自许可准备。

**读取与验证状态**　已读固定提交 README 与示例入口；未安装节点、运行工作流、查看示范图或验证分区效果。

<a id="n04"></a>

### N04 Anima Native 2K：28 层与 52 层分版

适用方向：人物插画、采样精修｜按 Anima 底模层数选择高分辨率适配器

设计思路：高分辨率细节｜按作者的同提示、种子与画幅对照检查建筑和人物细节

**作者与原文**　Mike832 · [Anima Native 2K：28 层与 52 层分版](https://huggingface.co/Mike832/anima-native-2k-dpo/blob/d308aee500f4bfd784a3c34efbf652c7443a1ba1/README.md)；Hugging Face，12 月 25 日 03:40 更新。

**作者分享**　作者提供两份不可互换的 2–4.82 MP 单次采样 LoRA：28L 面向 Anima Base／WAI-Anima v1，52L 面向 Anima-Gem-3.8B v1；建议尺寸为 64 的倍数，约 1 MP 时关闭或大幅降低强度。该资源声明非商业许可，使用前查看完整条款。

**公开配置与条件**　作者建议 28L 默认强度 1、DPM++ 2M SDE/simple、25 步；52L 强度 0.8–1、Euler/beta、28 步；两者 CFG 3.5–4。以上是模型卡建议，并非本库测试结果。

**本库观察**　本库看图：仅查看 [28L 一组 1792×2688 对照](https://huggingface.co/Mike832/anima-native-2k-dpo/blob/d308aee500f4bfd784a3c34efbf652c7443a1ba1/assets/comparisons/28l_01_base_vs_native2k.png)。图中长发二次元人物站在蓝金教堂内；右图玫瑰窗和建筑轮廓更清晰。两张人物姿态与构图也有变化，不能据此判断全部场景收益。

**读取与验证状态**　已读模型卡、作者建议及这一组对照；未加载或生成。

<a id="n05"></a>

### N05 MOSS-Image-360 epoch 6：全景接缝再检查

适用方向：全景环境、场景构图｜用 2:1 全景生成与边缘接缝对照检查空间

设计思路：环形构图、接缝｜把画面左右相邻处作为同一段景物检查

**作者与原文**　jimmycarter · [MOSS-Image-360 epoch 6：全景接缝再检查](https://huggingface.co/jimmycarter/moss-image-360/blob/687b64ccb23dee3eb5d0b5bd14aa9d2cce24831b/README.md)；Hugging Face，12 月 24 日 22:58 更新。

**作者分享**　在 [12 月 17 日 epoch 5](../2026-12-17/README.md#n10) 基础上，作者发布 epoch 6、step 27022；面向 2048×1024 或 4096×2048 等距柱状全景，需配套 MOSS360Pipeline。作者的 16 组配对中，4K 接缝指标中位数从基础模型 5.89 到新版 1.25；新版还使用循环 RoPE、32 像素重叠与环绕 VAE，不能把差异只归因于权重，作者亦称 4K 接缝尚未解决。

**公开配置与条件**　作者对照公开 50 步、CFG 3、shift 5、负分支 layer skip 22，基础与新版的提示、种子和去噪条件相同；新版另有上述管线差异。

**本库观察**　本库仅查看一张 [极光雪岭示例](https://huggingface.co/jimmycarter/moss-image-360/blob/687b64ccb23dee3eb5d0b5bd14aa9d2cce24831b/images/epoch-6-step-27022/2048x1024/thumb_ft_13.jpg)：冷蓝雪岭与绿色极光下，橙色帐篷和登山者构成小面积暖色焦点；并未独立测量拼缝。

**读取与验证状态**　已读模型卡和一张示例缩略图；未下载权重、复跑或查看全景交互。

<a id="n06"></a>

### N06 真人照片转水彩角色设定稿

适用方向：人物插画、角色设定｜用参考人物组织多视图水彩设定页面

设计思路：角色锁定、版面留白｜先写人物不变特征，再分别描述纸张、光线和排版

**作者与原文**　北哥爱学习 · [真人照片转水彩角色设定稿](https://www.bilibili.com/video/BV1YhUXzkE2e/)；bilibili，12 月 23 日 22:45 发布。

**作者分享**　作者在简介中分享 ComfyUI 图生图与 Qwen Image 2.1 的设定稿思路：先约束参考人的面部结构、发型、年龄感与服装，再描述版面、纸光、画风和留白；称测试 12 张，前面多为四视图输入，最后一张为单人照片。作者未测试换装。

**公开配置与条件**　简介称 25 步、1600×900；完整提示词、节点参数及每张设置未取得。

**读取与验证状态**　已读完整简介和分 P；字幕需登录，媒体主地址 403、同 SDK 备用地址 567，未看到画面，也未 OCR 或复跑。

<a id="n07"></a>

### N07 MOSS 17 NFE 与 Guide LoRA 加速

适用方向：采样精修、自动化工作流｜了解少步采样与引导 LoRA 的组合及取舍

**作者与原文**　课秋雨；项目 lepetitprince716-prog、kefallrain 等 · [MOSS 17 NFE 与 Guide LoRA 加速](https://www.bilibili.com/video/BV1uxSnzSEb8/)；bilibili，12 月 24 日 05:32 发布。

**作者分享**　作者介绍 MOSS Image 17 NFE 加 Guide LoRA：前四步保留 CFG，其余引导由 149 MB LoRA 承担。简介注明同种子构图与原版不同，手部仍可能出错。这是 [11 月 26 日双阶段工作流](../2026-11-26/README.md#n04) 之外的少步方案。

**公开配置与条件**　作者报告 RTX 5080、MOSS-Image Base INT8、1.0–1.4 MP 下中位采样时间由 16.4 秒降至 2.9 秒；不等于整张图端到端耗时或其他硬件结果。配套 [GitHub README 固定提交](https://github.com/lepetitprince716-prog/comfyui-moss-accel/blob/fab3150c0ccc6e2c4eebef807213bff751a6927e/README.md)。

**读取与验证状态**　已读视频完整简介和项目 README；平台字幕需登录，抽样媒体不可用，未见视频画面、运行工作流或验证速度。

<a id="n08"></a>

### N08 SnapRef Moss 的低显存卸载实践

适用方向：兼容排错、参考图｜检查 MOSS 参考适配器的显存卸载与版本条件

**作者与原文**　BetaDoggo；上游 SnapRef 为 ArcAnima／0ppxnhximxr · [SnapRef Moss 的低显存卸载实践](https://github.com/BetaDoggo/snapref-lowvram/blob/a62b040324dfbf75e7de5005a3901bb7f0858dae/README.md)；GitHub，12 月 24 日 13:37 提交。

**作者分享**　在 [SnapRef Moss v4](../2026-12-23/README.md#n01) 上游 4.0.1 节点基础上，作者在低显存卸载时把适配器矩阵与参考键值留在 CPU，逐块送入 GPU；速度会变慢，参考图编码仍需显存。

**公开配置与条件**　作者称 ComfyUI 0.50.0、RTX 2060 6GB、MOSS Base INT8、Moss v4 FP8、单参考及 --novram 下，上游首步显存不足而此版完成，峰值 3.5 GB。Style、Separate characters、Mix 与 PRE1 未在卸载下测试；仓库基于 4.0.1，不能当作 4.1.0 已验证。作者要求只保留一份同名节点。

**读取与验证状态**　已读固定提交 README 与作者试验范围；未安装、加载或复现。

<a id="n09"></a>

### N09 MOSS Layout：框选角色与深度参考

适用方向：构图控制、多主体关系｜用方框编辑角色描述，再向 Forge Neo 发送布局

设计思路：角色分区、深度参考｜分别填写人物方框与场景，再用深度约束空间

**作者与原文**　SillySilk · [MOSS Layout：框选角色与深度参考](https://github.com/SillySilk/sd-forge-moss-layout/blob/d050a846df11a78d8dd753b83380769c216e45b5/README.md)；GitHub，12 月 25 日 03:06 提交。

**作者分享**　作者基于 Forge Neo JSON Builder 制作画布编辑器，可为角色、物体和文字框分别填写 caption、tags，并发送到 txt2img／img2img。此次提交加入由参考图构造深度图并发送到 txt2img 的入口。

**公开配置与条件**　需要支持 MOSS 的 Forge Neo 2.31 及以上；深度入口另需 MOSS depth control LoRA 和 Depth Anything V2 ViTL，发送时会替换 ImageStitch 中的图片；部分 img2img 与 LoRA 文件夹功能还依赖额外接口。作者描述形状、姿态与位置可由深度约束，实际结果未验证。

**读取与验证状态**　已读固定提交 README，未看图、安装扩展、运行深度节点或验证结果。

<a id="n10"></a>

### N10 NaiAnime V2：公园绿植与少女提示词

适用方向：人物插画、提示词组织｜参考 SD1.5 的人物、服装与环境词组合

设计思路：人物与背景组织｜将发型校服、砖墙藤蔓与柔和阳光写进同一提示

**作者与原文**　Fenixes231 · [NaiAnime V2：公园绿植与少女提示词](https://tieba.baidu.com/p/11329168904)；stablediffusion 吧，12 月 24 日 15:30 发布。

**作者分享**　作者分享《绿意盎然的公园与少女》，首楼写明 NaiAnime V2（SD1.5）与英文正向提示，包含栗棕色齐肩水母发、西式校服、爬藤红砖墙、茂密绿叶、柔和阳光及电影光。两条回复分别表达复古观感和喜爱，是个别社区反馈。

**公开配置与条件**　已取得作者首楼正向提示；负向词、采样器、步数、尺寸、种子及图片元数据未知。

**读取与验证状态**　aiotieba 读取首楼与当页两条回复的文字；未取得或观察成图，未根据提示词推断实际画风。


## 来源覆盖与检索记录

| 来源 | 本次实际范围与结果 |
|---|---|
| 百度 stablediffusion 吧 | aiotieba 4.8.2 游客态按 CREATE 检查两页共 60 条；另通过全站类别词搜索并读取候选首楼。收录 [N10](#n10)。输入“stable diffusion”的别名列表实际返回 **stable 吧**，不是目标吧，已排除；目标按实际返回的 stablediffusion 吧记录。列表分页只是本次覆盖，不代表全站无遗漏。 |
| 百度 comfyui 吧 | 同工具按 CREATE 检查两页共 46 条，并以全站最新搜索交叉查找模型、工作流与教程；未选出新的高价值原帖。这里只说明已查范围，不代表全吧无新增。 |
| bilibili | 使用 bilibili-api-python 17.4.2 游客态按 pubdate 进行中文分类词搜索，34 页去重 615 个 BV，其中 232 个发布时间落在 12 月 23 日 04:00 之后；取得六个候选的完整简介和分 P。六个字幕请求均需已配置登录会话；六条必要媒体抽样失败（含主地址 403 与 SDK 备用地址 567），未取得画面或 OCR。Sena404 UID 无关键词投稿接口返回最新 30 条，最新仍为 12 月 21 日的 [第 44 期](https://www.bilibili.com/video/BV1t3UfzSE71/)，已见 [12 月 22 日归档](../2026-12-22/README.md)；带关键词投稿查询失败，不当作无命中。此前 36–44 期画面和权重仍待核。 |
| Reddit r/StableDiffusion | 新旧页面及具体候选访问仅返回空壳／拒绝，无法读取原帖。另查公开索引与 GitHub 转引，转引不能算原站覆盖；自此前成功读取后的缺口继续保留。 |
| Reddit r/comfyui | 同样分别检查新旧入口和候选，页面返回空壳／拒绝；GitHub 引用只作线索，例如 [ROCm 使用记录中的原帖链接](https://github.com/OrsoEric/HOWTO-ComfyUI-7900XTX-Windows/blob/4deab25df98bc0a0262f2534167cea0daa6d33f3/logs/2026-11-29%20ROCm%2010.md)，不据此声称已读原帖或推进原站水位。 |
| Hugging Face | 通过公开模型列表检索 Anima、Illustrious、NoobAI、Krea 2、MOSS、ControlNet、LoKr、Qwen 等类别，读取候选模型卡；一个候选返回 401。收录 N04、N05，固定模型卡修订并分别标记图像观察。 |
| GitHub | 使用连接器检索近两日 ComfyUI 工作流、提示词、Anima LoRA、MOSS、Krea 2、Illustrious／LoKr、NoobAI 等提交，取得 52 个候选并读取相关固定提交 README；部分其他查询受限，不能声称完整覆盖。收录 N03、N07、N08、N09。 |
| Civitai | 读取近期文章列表与多篇文章正文，按模型及 LoRA 分页至第 25／19 页；作品流检查到第 10 页。收录 N01、N02；作品流仍有此前历史缺口，部分版本评论及附件未取得。文章和模型列表可读不等于所有社区讨论或作品配方已读。 |
| 其他线索 | 对照原作者 GitHub 和 Hugging Face 模型卡；未将搜索摘要、转引或简介冒充完整教程。 |

## 后续关注

1. Reddit 两板块恢复原帖后按各自上次成功水位补查，保留转引出处，不以本次空壳响应推进时间窗。
2. B 站媒体与已配置字幕恢复后，再核对本次教程画面、完整提示和 Sena404 第 36–44 期画师词与权重。
3. Civitai 从作品流尚未覆盖时段继续分页；查看模型精确版本讨论与示例配方。
4. 对 N03／N04／N05／N08／N09 的兼容、收益与配方仅保留作者声明，后续如需运行另按授权和许可执行。
