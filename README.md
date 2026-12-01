<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="Zhijun Illustration：漫画墨线、半调网点与克制配色的图像技能">
</p>

# Zhijun Illustration

Zhijun Illustration 是一套用于制作漫画墨线风格视觉素材的图像技能，提供四种输出：能独立讲清概念的解释图、将中文内容拆成分镜的正文插图、可组合到其他版面的透明插画，以及用于博客头图和分享预览的文章封面。

可选角色是圆脸、黑色蓬松短发、白衬衫黑领带的标志性小人，以及胖胖的蓝色边牧。它们可以单独出现、组合出现或完全不出现；物件与装饰图不需要添加角色来维持风格。

## 能做什么

### 解释图

用一张完整画面说明概念、机制、流程、对比或取舍。画面以具体物件和动作呈现关系，配少量准确短标签。默认使用浅蓝色 `#EEF6FC` 场景；如果生图工具无法可靠绘制文字，可先生成无字画面，再用确定性排版工具加字并检查最终合成图。

### 透明插画

制作人物、边牧、物件或装饰元素，供其他版面继续排版。优先保留生成器的原生透明通道；如果只能生成纯色背景，可使用项目附带的 `scripts/cutout.py` 去底。

### 正文插图

阅读中文文章后，先整理按文章逻辑推进的分镜 shot list，再逐镜生成独立的 16:9 白底 PNG。每镜表达一个认知重点，遵守统一的黑色漫画墨线、克制半调网点与亮蓝 `#61B2FB` 规则；小黑按内容需要出现，不作默认装饰。

### 文章封面

输入可以是 Markdown 文章源码或文章 URL。Markdown 会解析 front matter 标题与正文；URL 会抓取可访问页面并提取标题、正文，或在正文不足时读取摘要/description。根据实际获取的内容提炼一个主题隐喻，生成横版 PNG（默认 16:9），突出主视觉并预留标题安全区，确保缩略图可读。标题保持原文；文字生成不可靠时，先生成无字底图再用确定性排版叠加。角色按场景需要选择，并使用参考图。URL 无法访问或内容抽取不足时会说明失败，并请用户提供 Markdown 或正文，不会臆造内容。

## 视觉语言

- 粗细变化明确的黑色漫画墨线，搭配克制的圆形半调网点。
- 主蓝为 `#61B2FB`，用于边牧、重点物件和需要突出的信息；浅背景蓝为 `#EEF6FC`，用于解释图的大面积底色或轻量衬底。黑色用于主要轮廓和文字，白色与灰色半调用于留白和阴影。其他颜色只作少量语义强调，不取代蓝色主调。
- 角色按内容需要出现，不作为默认装饰；物件保持清楚的轮廓和材质细节。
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

以上两张透明插画只包含物件，没有人物、边牧或文字。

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

技能无需额外配置，但宿主需要具备图像生成能力。检查生成结果最好还具备读图或查看图像元数据的能力；若工具不可用，应说明未能验证的部分。

透明背景去除备用流程需要 Python 和 Pillow。脚本位置为 [`scripts/cutout.py`](./scripts/cutout.py)；运行命令前请确认 Pillow 已在当前环境中可用。提示词和参考图会发送给所选图像生成工具，费用与凭据由该工具决定。

密集正文、精确表格和可编辑图表适合用确定性排版工具制作，不应交给图像生成器绘制。

完整提示词结构、两种模式的操作步骤和交付检查标准见 [`SKILL.md`](./SKILL.md)。

## License

[MIT](./LICENSE)

本项目 forked 自 [oil-oil/oil-visual](https://github.com/oil-oil/oil-visual)。项目插画创作参考了 [helloianneo/ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations/)。

