<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="Zhijun Illustration：漫画墨线、半调网点与克制配色的图像技能">
</p>

# Zhijun Illustration

[English](./README.md) | 简体中文

Zhijun Illustration 是一套用于制作漫画墨线风格视觉素材的图像技能，提供四种输出：能独立讲清概念的解释图、将中文内容拆成分镜的正文插图、可组合到其他版面的透明插画，以及用于博客头图和分享预览的文章封面。

四种模式默认带角色：按场景选择圆脸、黑色蓬松短发、白衬衫黑领带的标志性小人、胖胖的蓝色边牧，或两者。用户可明确要求不带角色；指定“仅物件”或“仅装饰”时也不添加角色。

## 能做什么

### 解释图

用一张完整画面说明概念、机制、流程、对比或取舍。画面以具体物件和动作呈现关系，配少量准确短标签。默认使用浅蓝色 `#EEF6FC` 场景；如果生图工具无法可靠绘制文字，可先生成无字画面，再用确定性排版工具加字并检查最终合成图。

可用于以下主题；表中的例子是可选题材，不代表每个题材都已有生成样例：

| 主题类型 | 可制作的解释图 | 画面重点 |
| --- | --- | --- |
| 认知与决策 | 沉没成本、机会成本、幸存者偏差、确认偏误 | 展示具体处境、判断依据与后果；解释偏差时呈现错误推理 |
| 学习与成长 | 费曼学习法、刻意练习、知识迁移、复利积累 | 展示学习动作、反馈和变化，避免只用人物姿态表达抽象概念 |
| 技术原理 | Git 分支、缓存、消息队列、限流、重试、数据库索引 | 通过对象、路径和状态说明机制，保持技术关系准确 |
| AI 与 Agent | 任务拆解、多 Agent 协作、工具调用、上下文管理、人工验收 | 明确谁执行什么、信息如何传递、结果如何检查 |
| 项目与团队协作 | 需求澄清、代码审查、技术债、交接、流程瓶颈 | 展示工作流、责任关系、阻塞点或改进前后的差别 |
| 方案对比与取舍 | 串行与并行、集中与分散、速度与质量、自动化与人工处理 | 在相同条件下对比收益、成本和适用场景，避免暗示某方案总是更好 |

这些主题可以采用流程、因果、前后对比、层级、反馈循环或分支合并等结构。每张图聚焦一个结论，默认生成 4:3 横版 PNG；角色使用项目参考图，并参与核心动作。需要精确数据、密集连接或可编辑节点时，使用专门的图表工具。

### 透明插画

制作人物、边牧、物件或装饰元素，供其他版面继续排版。优先保留生成器的原生透明通道；如果只能生成纯色背景，可使用项目附带的 `scripts/cutout.py` 去底。

### 正文插图

阅读中文文章后，先整理按文章逻辑推进的分镜 shot list，再逐镜生成独立的 16:9 白底 PNG。每镜表达一个认知重点，遵守统一的黑色漫画墨线、克制半调网点与亮蓝 `#61B2FB` 规则；每镜默认带角色，按内容选择小人、边牧或两者，并让角色参与核心表达；可指定某镜或整组不带角色。

### 文章封面

输入可以是 Markdown 文章源码或文章 URL。优先使用用户明确提供的标题，否则读取 Markdown 的 front matter 标题，再回退到首个一级标题；缺失时询问用户。URL 会抓取可访问页面并提取标题、正文，或在正文无法提取时读取摘要/description。提取的标题缺失或含糊时询问用户；仅使用摘要时明确说明。根据实际获取的内容提炼一个主题隐喻，生成横版 PNG（默认 16:9），突出主视觉并预留标题安全区，确保缩略图可读。标题保持原文；文字生成不可靠时，先生成无字底图再用确定性排版叠加。默认带角色，按场景选择小人、边牧或两者，并使用参考图；可明确要求不带角色。URL 无法访问，或既无可用正文也无摘要时会说明失败，并请用户提供 Markdown 或正文，不会臆造内容。

## 视觉语言

- 粗细变化明确的黑色漫画墨线；仅在需要表现阴影时添加少量圆形半调网点。
- 主蓝为 `#61B2FB`，用于边牧、重点物件和需要突出的信息；浅背景蓝为 `#EEF6FC`，用于解释图的大面积底色或用户要求的衬底；正文插图默认纯白背景。黑色用于主要轮廓和文字，白色与灰色半调用于留白和阴影。其他颜色只作少量语义强调，以蓝色为主要点缀色。
- 默认带角色，角色须参与画面表达；用户要求不带、仅物件或仅装饰时省略。独立角色素材可以角色本身作为主体。物件保持清楚的轮廓和材质细节。
- 避免 3D、光泽渐变、照片质感、无关杂物和水印。
- 用户明确提出的主体、构图、文字、尺寸、格式和背景要求优先于技能默认值。

## 示例

### 解释图

<p align="center">
  <img src="./examples/agent-workflow-square.png" width="32%" alt="主 Agent 分配任务并统一验收">
  <img src="./examples/explainer-cost-comparison.png" width="32%" alt="分工清楚与重复处理的成本对比">
  <img src="./examples/feedback-loop.png" width="32%" alt="输入、处理、结果与反馈组成的循环">
</p>

<p align="center">
  <img src="./examples/pipeline-bottleneck.png" width="32%" alt="并行处理疏通任务瓶颈">
  <img src="./examples/from-complex-to-clear.png" width="32%" alt="把复杂输入整理成清楚结果">
</p>

### 透明插画

<p align="center">
  <img src="./examples/explore-folder-spotlight.png" width="49%" alt="放大镜从一排文件夹中找出黄色文件夹">
  <img src="./examples/simplify-trim.png" width="49%" alt="剪刀剪去杂乱纸条并留下整齐文件">
</p>

以上两张透明插画展示“仅物件”选项，没有人物、边牧或文字。

### 正文插图

<p align="center">
  <img src="./examples/version-sources.png" width="49%" alt="边牧站在版本来源示意图旁，图中展示项目配置、mise 配置文件与全局配置">
  <img src="./examples/project-maintenance.png" width="49%" alt="边牧协助维护项目，画面展示项目工具版本与维护事项">
</p>

### 文章封面

<p align="center">
  <img src="./examples/mise-guide-cover.png" width="80%" alt="mise 文章封面：以工具版本管理为主题的横版插画">
</p>

## 安装

将本仓库提供给支持技能安装的 Agent，或运行：

```bash
npx skills add zhijunio/zhijun-illustration
```

安装后按宿主要求重新加载技能，再在请求中调用 `$zhijun-illustration`：

```text
Use $zhijun-illustration to explain how the main Agent assigns work to subagents.
Use short, exact Chinese labels.
```

```text
用 $zhijun-illustration 解释 Git 分支：展示共同历史、独立提交，以及合并后保留两条开发历史。让 main 和 feature 标签指向对应提交。
```

```text
用 $zhijun-illustration 解释机会成本：用一个日常选择展示选了什么、放弃了什么，配少量准确的中文标签。
```

```text
用 $zhijun-illustration 解释缓存：展示命中时直接返回，以及未命中时查询数据源并填入缓存的两条路径。
```

```text
用 $zhijun-illustration 画一个小人看蓝图，边牧坐在桌旁，并使用当前项目配色。
```

```text
用 $zhijun-illustration 画一个透明背景的文件夹和几张散开的纸，不要人物或狗。
```

```text
用 $zhijun-illustration 为这篇中文文章制作正文插图：先给出 shot list，再逐镜生成 16:9 白底 PNG。
<粘贴文章>
```

```text
用 `$zhijun-illustration` 根据这篇文章制作横版封面，默认 16:9 PNG。自动读取标题和正文，提炼一个视觉隐喻，并预留标题安全区。
<粘贴 Markdown 文章源码，或提供文章 URL>
```

## 配置与边界

技能无需额外配置，但宿主需要具备图像生成能力。默认角色输出还需要随附的参考图，以及支持参考图输入的生成器；任一不可用时，需取得可用参考图、使用支持的工具，或征得用户同意不带角色后再生成。检查生成结果最好还具备读图或查看图像元数据的能力；若工具不可用，应说明未能验证的部分。

透明背景去除备用流程需要 Python 和 Pillow。脚本位置为 [`scripts/cutout.py`](./scripts/cutout.py)；运行命令前请确认 Pillow 已在当前环境中可用。提示词和参考图会发送给所选图像生成工具，费用与凭据由该工具决定。

密集正文、精确表格和可编辑图表适合用确定性排版工具制作，不应交给图像生成器绘制。

完整提示词结构、四种模式的操作步骤和交付检查标准见 [`SKILL.md`](./SKILL.md)。

## License

[MIT](./LICENSE)

本项目 forked 自 [oil-oil/oil-visual](https://github.com/oil-oil/oil-visual)。项目插画创作参考了 [helloianneo/ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations/)。

