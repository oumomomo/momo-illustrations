# momo-illustrations

一个为 `momo` 个人 IP 定制的中文科普插画 Skill。

它会把文章、视频脚本、方法论、工作流或 AI 学习内容，转成一组白底手绘风格的配图、封面图和视频分镜画面。默认角色是 momo、布偶猫糯米、灰三花猫旺旺，核心视觉符号是暖橙色流动箭头。

![momo IP main visual](assets/examples/01-main-visual-arrows.png)

## 适合用来做什么

- 小红书文章配图
- 科普视频分镜
- AI 学习笔记配图
- 方法论图
- 工作流解释图
- 视频封面和片头画面

## IP 角色

- `momo`：长卷发、不戴眼镜、雾蓝绿衣服的科普女孩，负责讲解和引导方向。
- `糯米`：奶油色布偶猫，深色耳朵、面罩、爪子和尾巴，蓝眼睛，负责递送知识卡和搬运模块。
- `旺旺`：烟灰色灰三花，黄绿色眼睛，白胸白爪，额头有小块奶油橘冠状斑，负责指出问题、按住断点和提醒重点。

## 画风 DNA

- 白底、大留白
- 粗细不均的黑色手绘线
- 柔软蜡笔/彩铅质感
- 雾蓝绿、奶油白、深棕、暖橙红为主色
- 暖橙色流动箭头表达步骤、方向、因果和知识流动
- 角色必须参与讲解，不能只是装饰

## 示例画面

| 方法论步骤 | 工作流模块 | 视频分镜 |
| --- | --- | --- |
| ![method cards](assets/examples/02-method-cards-arrows.png) | ![workflow modules](assets/examples/03-workflow-modules-arrows.png) | ![video storyboard](assets/examples/06-video-storyboard-arrows.png) |

| 问题排查 | 学习路径 |
| --- | --- |
| ![troubleshooting](assets/examples/04-troubleshooting-broken-arrow.png) | ![learning path](assets/examples/05-learning-path-arrows.png) |

## 调用示例

```text
请用 momo IP 科普插画风格，给这篇文章规划 6 张配图。
每张说明画面构图、momo 动作、糯米/旺旺位置、暖橙流动箭头如何表达概念。
```

```text
请用 momo IP 风格，为这个科普视频生成 8 个分镜画面。
要求 momo 是主讲人，糯米负责递知识卡，旺旺负责指出问题，每个分镜都有暖橙流动箭头参与表达。
```

```text
生成一张 momo IP 科普插画，表达“复杂工具要先看清方向”。
画面里 momo 用手势引导 3 个暖橙流动箭头，糯米递来知识卡，旺旺拍爪指出一个小小的断点。
```

## 目录结构

```text
momo-illustrations/
├── SKILL.md
├── agents/openai.yaml
├── references/
│   ├── momo-ip.md
│   ├── style-dna.md
│   ├── prompt-template.md
│   ├── composition-patterns.md
│   └── qa-checklist.md
├── examples/prompts.md
└── assets/examples/
```

## 致谢

这个 Skill 的改造思路参考了开源配图 Skill 仓库的结构，并重新定制为 momo 的个人 IP、猫咪搭档、色彩系统、构图规则和科普视频用法。
