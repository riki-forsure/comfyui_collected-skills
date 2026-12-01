# 陆玹玙的 Prompt Craft · MOSS 教程

**适用方向**　MOSS 提示词 · 参考图反推 · 布局与排版

**设计思路**　先决定画面主次、明暗面积与镜头关系，再把光、色、材质写成可见的画面条件。

原作者为 B 站 UP 主陆玹玙（UID 227002703），GitHub 项目为 Luxvanyu 的 `prompt-craft`，采用 MIT 许可。本条于 2026-12-02 整理。B 站空间置顶显示 11 月 21 日，仓库按 2026-11-30 的 main 提交 `ab5bdcc` 阅读，提交说明标为 v10。 [作者置顶动态](https://www.bilibili.com/opus/1273094556447932438) · [作者动态列表](https://space.bilibili.com/227002703/dynamic) · [固定版本](https://github.com/Luxvanyu/prompt-craft/tree/ab5bdccda53512bd263a364469af3395cf01737d) · [MIT 许可](https://github.com/Luxvanyu/prompt-craft/blob/ab5bdccda53512bd263a364469af3395cf01737d/LICENSE)

## MOSS 首读

本生图工作流将这份教程作为 MOSS 画面规划、提示词写作、参考图反推和布局选型的首要指导。使用时先保留本次任务明确的角色、构图、字样和参考图职责，再到本机工作流选定精确模型、编码器、节点与采样。

| 任务 | 作者分享与资料库读法 | 原文 |
|---|---|---|
| 从零写 MOSS 提示词 | 先定一个画面主旨和动作瞬间，再安排明度、光、机位和尺度、颜色、材质、收尾焦点。写到光落在哪、布如何受力、物件沿哪条边对齐。正向先用可见描述，通常省下泛用质量标签和画师串。 | [Skill 入口](https://github.com/Luxvanyu/prompt-craft/blob/ab5bdccda53512bd263a364469af3395cf01737d/SKILL.md) · [起草入口](https://github.com/Luxvanyu/prompt-craft/blob/ab5bdccda53512bd263a364469af3395cf01737d/references/entry.md) |
| 选 Caption 或 Layout | 普通场景、人物或复杂插画从 Caption 纯文本起步。精确位置、独立字块、分格叙事或互相遮挡时选 Layout。全局写共同画面，条目写各区的人、物或字。 | [Layout 规范](https://github.com/Luxvanyu/prompt-craft/blob/ab5bdccda53512bd263a364469af3395cf01737d/references/layout.md) |
| 参考图反推 | 先读主体占幅、机位、遮挡、明度和色块。构图复刻需要坐标时，按目标画幅读框并做 16 像素对齐，预览叠框后再编译。草稿用左上角像素 `abs/xyxy`，编译器输出中心坐标 `abs_centralized/yxyx` 的单行 JSON，宽高另设。 | [反推原文](https://github.com/Luxvanyu/prompt-craft/blob/ab5bdccda53512bd263a364469af3395cf01737d/references/reverse-engineer.md) · [作者编译器](https://github.com/Luxvanyu/prompt-craft/blob/ab5bdccda53512bd263a364469af3395cf01737d/scripts/compile_prompt.py) |
| 多人互动 | 分开写每人的位置、朝向、手、服装、动作和持物。点名动作的接触点与共享物件归属，必要时用同深度场景参照控制大小。 | [多人互动](https://github.com/Luxvanyu/prompt-craft/blob/ab5bdccda53512bd263a364469af3395cf01737d/references/multi-character.md) · [MOSS 实测规则](https://github.com/Luxvanyu/prompt-craft/blob/ab5bdccda53512bd263a364469af3395cf01737d/references/moss-rules.md) |
| 海报及多格页 | 先让主体、阅读顺序与留白成立。不同字号与内容分别放文字框，锁定字面内容。连续页可用共用角色卡和各页构图变体。 | [平面设计](https://github.com/Luxvanyu/prompt-craft/blob/ab5bdccda53512bd263a364469af3395cf01737d/references/graphic-design.md) · [MOSS 分格页](https://github.com/Luxvanyu/prompt-craft/blob/ab5bdccda53512bd263a364469af3395cf01737d/references/moss-pages.md) |
| 按症状改稿 | 角色总是居中或画太大时，先核镜头与尺度、人物段重复、框位置和构图 LoRA。用案例定位变化，保留其他条件以便后续复核。 | [症状索引](https://github.com/Luxvanyu/prompt-craft/blob/ab5bdccda53512bd263a364469af3395cf01737d/references/symptoms.md) · [字数预算](https://github.com/Luxvanyu/prompt-craft/blob/ab5bdccda53512bd263a364469af3395cf01737d/references/word-budget.md) · [案例证据](https://github.com/Luxvanyu/prompt-craft/blob/ab5bdccda53512bd263a364469af3395cf01737d/references/casebook.md) |

作者另外给了 Anima、NovelAI 与 Krea 2 的提示词转译入口，以及光学、色彩、材质、动作、空景和多镜头等专题。这些章节可按任务查阅，输出语法以目标模型为准。 [作者目录和跨模型用法](https://github.com/Luxvanyu/prompt-craft/blob/ab5bdccda53512bd263a364469af3395cf01737d/README.md)

## B 站作者补充

- 置顶动态分享了作者当时的一组 LoRA，按原顺序为 Moss Detail Tweaker `0.60`、Moss Quality Enhance Textslider `0.40`、Moss/Anima 梦幻柔光（NAI5 其五）`0.20`、Moss/Anima 油画湿润厚涂二次元（NAI5 其三）`0.20`、[Moss/Krea2] LzzyHale Style `0.90`。精确文件版本及这组值对应的逐图参数未取得。 [置顶动态原文](https://www.bilibili.com/opus/1273094556447932438)
- 作者在《moss人称小nai 5》的评论中报告原版 BF16，并举例说明较强的构图 LoRA 和互相冲突的提示可能妨碍 BBox。另一例《moss image让我震惊瘫坐（》中，作者明确回复使用 Base。参数应逐图核对。 [构图回复](https://www.bilibili.com/video/BV1ELyxzPELH/?comment_on=1#reply321033023505) · [Base 回复](https://www.bilibili.com/video/BV1uDyVzQEQu/?comment_on=1#reply321037625937)
- 作者在《点进来之前没想过moss image能把氛围感画到这种程度》的评论中说，已分享的示例依靠提示词分别写清人物，未使用角色 LoRA。在《moss image难道也能讲故事吗》的回复中提供了 MOSS 角色目录，适合作为角色覆盖的查询起点。 [多角色回复](https://www.bilibili.com/video/BV1NxySzyEun/?comment_on=1#reply325470601232) · [角色目录回复](https://www.bilibili.com/video/BV1hFyazBEC5/?comment_on=1#reply320890620929) · [MOSS 角色目录](https://huggingface.co/spaces/hide1/MOSS-Image-Character-Catalog)

## 读取与适用范围

已读作者 B 站置顶正文、相关视频简介和上表引用的作者回复。已核对上游 README、Skill、相关专题与编译器。作者的实验数字和适配器权重按对应案例理解。逐图原生 PNG、完整执行图及详细参数待补，本次为教程归档与指导接入，尚未在本机复跑。
