<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="Zhijun Illustration: comic ink, halftone shading, and a restrained palette">
</p>

# Zhijun Illustration

English | [简体中文](./README.zh-CN.md)

Zhijun Illustration is an image-generation skill for visuals in a consistent comic-ink style. It supports four outputs: standalone explainers, sequences of illustrations for Chinese articles, transparent assets for other layouts, and article covers for blog headers and social previews.

All four modes include a character by default: the signature person with a round face, fluffy black hair, white shirt, and black tie; the plump blue Border Collie; or both, depending on the scene. Ask for no characters, objects only, or decorations only to omit them.

## What you can create

### Explainers

Explain a concept, mechanism, process, comparison, or tradeoff in one complete image. Concrete objects and actions show the relationship, supported by a few accurate labels. The default scene uses pale blue `#EEF6FC`. If the image generator cannot render text accurately, generate a scene without lettering, add exact labels with a typesetting tool, and inspect the final composite.

Suitable topics include the following. These are possible subjects, not a claim that every topic already has a generated example:

| Topic | Example subjects | Visual focus |
| --- | --- | --- |
| Reasoning and decisions | Sunk cost, opportunity cost, survivorship bias, confirmation bias | Show the situation, reasoning, and consequence; make flawed reasoning visible when explaining a bias |
| Learning and growth | The Feynman technique, deliberate practice, knowledge transfer, compounding | Show learning actions, feedback, and change instead of relying on character poses to express abstractions |
| Technical concepts | Git branches, caching, message queues, rate limiting, retries, database indexes | Explain mechanisms through objects, paths, and states while preserving technical accuracy |
| AI and agents | Task decomposition, multi-agent collaboration, tool calls, context management, human review | Clarify responsibilities, information flow, and how results are checked |
| Projects and teamwork | Requirements clarification, code review, technical debt, handoffs, workflow bottlenecks | Show workflows, responsibilities, blockers, or the difference before and after a change |
| Comparisons and tradeoffs | Sequential vs. parallel work, centralized vs. distributed work, speed vs. quality, automation vs. manual work | Compare benefits, costs, and suitable conditions without implying one option is always better |

Use a process, causal relationship, before-and-after comparison, hierarchy, feedback loop, or branching structure to suit the topic. Each image focuses on one claim and defaults to a 4:3 landscape PNG. Characters use the project reference image and participate in the main action. Use dedicated diagram tools when you need precise data, dense connections, or editable nodes.

### Transparent assets

Create people, the Border Collie, objects, or decorative elements for use in other layouts. Preserve native transparency when the generator supports it. For images with a uniform background, use the bundled `scripts/cutout.py` to remove it.

### Article illustrations

Read a Chinese article, propose a shot list following its argument, and generate each shot as a separate 16:9 PNG on pure white. Each image conveys one key idea through black comic ink, restrained halftone shading, and bright blue `#61B2FB` accents. Include the person, dog, or both according to the content and make them participate in the scene. You can request no characters for an individual shot or the whole sequence.

### Article covers

Provide Markdown article source or an article URL. Use an explicitly supplied title first; otherwise read the Markdown front-matter title, falling back to its first top-level heading. Ask for a title if none is available. For URLs, retrieve the headline and article body, or use the summary or description when the body is unavailable. Ask if the extracted headline is missing or ambiguous, and disclose when only a summary is available. Distill the available content into one visual metaphor and generate a horizontal PNG, 16:9 by default, with a clear focal image and space for the title.

Preserve the exact article title and ensure the cover reads at thumbnail size. If generated lettering is unreliable, create the background first and typeset the title separately. Include a referenced character by default, or ask for a cover without characters. If the URL cannot be accessed or usable content cannot be extracted, request Markdown or article text instead of inventing content.

## Visual style

- Clear black comic-ink outlines with varied line weight. Add sparse circular halftone only where shading helps.
- Bright blue `#61B2FB` for the dog, focal objects, and emphasis; pale blue `#EEF6FC` for explainer backgrounds or requested backing shapes. Article illustrations default to pure white. Black outlines and text, with white and gray halftone for space and shadow. Other colors provide occasional semantic accents with blue remaining the primary accent color.
- Characters participate in the explanation by default. Omit them when requested or when the subject is explicitly limited to objects or decorations. A standalone character asset may feature the character itself as the subject. Objects retain clear silhouettes and material details.
- Avoid 3D, glossy gradients, photorealism, unrelated clutter, and watermarks.
- Explicit user requirements for subject, composition, text, size, format, and background take precedence over skill defaults.

## Examples

### Explainers

<p align="center">
  <img src="./examples/agent-workflow-square.png" width="32%" alt="A main agent assigns tasks and reviews the combined results">
  <img src="./examples/explainer-cost-comparison.png" width="32%" alt="Cost comparison between clear division of work and repeated processing">
  <img src="./examples/feedback-loop.png" width="32%" alt="A loop connecting input, processing, results, and feedback">
</p>

<p align="center">
  <img src="./examples/pipeline-bottleneck.png" width="32%" alt="Parallel processing relieves a task bottleneck">
  <img src="./examples/from-complex-to-clear.png" width="32%" alt="Complex inputs organized into a clear result">
</p>

### Transparent assets

<p align="center">
  <img src="./examples/explore-folder-spotlight.png" width="49%" alt="A magnifying glass finds a yellow folder among a row of folders">
  <img src="./examples/simplify-trim.png" width="49%" alt="Scissors remove scattered paper strips and leave organized documents">
</p>

These two transparent illustrations demonstrate the objects-only option, without people, dogs, or text.

### Article illustrations

<p align="center">
  <img src="./examples/version-sources.png" width="49%" alt="The Border Collie beside a diagram of project, mise, and global configuration sources">
  <img src="./examples/project-maintenance.png" width="49%" alt="The Border Collie helps maintain a project, showing tool versions and maintenance tasks">
</p>

### Article covers

<p align="center">
  <img src="./examples/mise-guide-cover.png" width="80%" alt="A landscape cover for a mise article about tool version management">
</p>

## Installation

Give this repository to an agent that supports skill installation, or run:

```bash
npx skills add zhijunio/zhijun-illustration
```

Reload skills as required by your host, then invoke `$zhijun-illustration` in a request:

```text
Use $zhijun-illustration to explain how the main agent assigns work to subagents.
Use short, exact Chinese labels.
```

```text
Use $zhijun-illustration to explain Git branches: show shared history, independent commits, and a merge that preserves both histories. Point the main and feature labels at their respective commits.
```

```text
Use $zhijun-illustration to explain opportunity cost through an everyday choice: show what is chosen and what is given up, with a few accurate Chinese labels.
```

```text
Use $zhijun-illustration to explain caching: show a cache hit returning directly, and a cache miss querying the data source and filling the cache.
```

```text
Use $zhijun-illustration to draw the person looking at a blueprint with the Border Collie beside the desk. Use the current project's palette.
```

```text
Use $zhijun-illustration to draw a folder and a few loose sheets of paper on a transparent background. No people or dogs.
```

```text
Use $zhijun-illustration to illustrate this Chinese article. Propose a shot list, then generate each shot as a 16:9 PNG on white.
<Paste the article>
```

```text
Use $zhijun-illustration to create a landscape cover for this article, defaulting to a 16:9 PNG. Read the title and body, distill one visual metaphor, and leave space for the title.
<Paste Markdown article source or provide an article URL>
```

## Requirements and limits

The skill needs no additional configuration, but the host must support image generation. Default character output also requires the bundled reference image and a generator that accepts it. If either is unavailable, obtain a usable reference, a supported tool, or agreement to omit characters before generating. Image inspection and metadata tools help verify results. If they are unavailable, report which checks could not be performed.

The background-removal fallback requires Python and Pillow. The script is [`scripts/cutout.py`](./scripts/cutout.py); confirm Pillow is available before running it. Prompts and reference images are sent to the selected image-generation tool, which determines credentials and costs.

Use deterministic layout tools for dense text, precise tables, and editable diagrams instead of asking the image generator to draw them.

See [`SKILL.md`](./SKILL.md) for prompt construction, workflows for all four modes, and delivery checks.

## License

[MIT](./LICENSE)

Forked from [oil-oil/oil-visual](https://github.com/oil-oil/oil-visual). The illustrations draw inspiration from [helloianneo/ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations/).
