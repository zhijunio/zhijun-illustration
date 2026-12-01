---
name: zhijun-illustration
description: "制作以黑色漫画线稿、蓝色点缀和适量半调网点为特色的概念图、中文文章插图、文章封面和透明插画。适合把想法或文章转成插画；不用于普通数据图表、照片处理或无关品牌设计。"
---

# Zhijun Illustration

Create raster illustrations in a consistent manga-ink style. Choose one mode per deliverable. A request may combine deliverables, such as a cover and body illustrations. Follow the user's requested subject, wording, composition, size, format, and background over defaults.

Resolve bundled paths relative to this `SKILL.md`. The script examples below assume that directory as the working directory; otherwise use an absolute script path and absolute input/output paths.

## Choose a mode

- **A — Explainer:** one finished image explains a concept, process, comparison, or tradeoff.
- **B — Transparent asset:** reusable character, object, or decoration for another layout.
- **C — Article illustrations:** a sequence of body images based on Chinese article content.
- **D — Article cover:** one editorial image with the article's exact title.

If unclear, choose A for a standalone explanation, C for article body art, D for a cover, and B when another layout carries the copy.

## Shared style and character rules

- Use clear black comic-ink outlines with varied line weight. Add sparse circular halftone only where shading helps. Keep black, white, and gray as the base, with blue `#61B2FB` as the primary accent. Use pale blue `#EEF6FC` for explainer scenes or requested backing shapes; Mode C stays pure white. Other colors are sparse semantic accents.
- Avoid 3D, glossy gradients, photorealism, clutter, generic card grids, dashboards, and watermarks. Deliberately requested decorative elements are fine.
- Include a canonical character by default in all four modes. Choose the person, blue Border Collie, or both to fit the scene; do not always include the pair. Omit characters when the user requests no characters or explicitly restricts the subject to objects or decorations only. Attach `assets/readme/hero-character.png` whenever a canonical character appears and preserve its design; never substitute a text-only recreation. If the reference file or tool support is unavailable, explain the limitation and obtain a usable reference, supported tool, or the user's agreement to a character-free version before generating that deliverable.
- Selected characters should participate in the scene; for standalone character assets or requested decoration, the character itself may be the subject. Use the canonical person or dog unless the user specifies otherwise. Add no unrelated characters or faces.

## Mode A — explainer

Show one concrete claim through visible evidence: objects, actions, states, or relationships. Use one focal action and at most three major regions. Labels support the evidence; they do not replace it. For abstract biases or fallacies, show the trigger, mistaken reasoning, and consequence. Keep the explanation faithful: sunk cost is past spending that cannot be recovered; the sunk cost fallacy is letting that spending distort a forward-looking choice. Do not imply stopping is always correct.

Default to a 4:3 landscape PNG (WebP is fine when text and transparency are not needed) with a finished `#EEF6FC` scene. Include essential labels in the final image. If generated text is unreliable, make a text-free scene and add exact labels with deterministic typesetting; inspect the composite. Apply the shared default character rule.

Before generation, write a brief covering: viewer question, claim, visible objects, relationship, evidence that reads without labels, scene, color meanings, and exact labels with placements. Use 2–6 short labels when possible. Never ask the generator to invent copy or extra lettering.

## Mode B — transparent asset

Deliver a reusable PNG with no explanatory text unless requested. Request native transparency when supported. Otherwise use a perfectly uniform chroma-key color absent from the artwork: prefer `#00FF00`, or `#FF00FF` if the subject contains green. If both occur in the artwork, choose another contrasting color. Leave generous padding and keep artwork away from the edges.

For chroma-key output, inspect the source, then use the bundled script:

```bash
python3 scripts/cutout.py source.png transparent.png
```

Optional thresholds:

```bash
python3 scripts/cutout.py source.png transparent.png --transparent-threshold 12 --opaque-threshold 220
```

Check that Pillow is available before running. If unavailable, report the dependency and ask before installing it. Keep the source until the transparent result is approved.

## Mode C — article illustrations

Read the full article or supplied excerpt. Identify its thesis, reader's starting point, key judgment, causal structure, and ending implication. Choose only distinct visual ideas that advance the reasoning; do not make one image per paragraph.

Propose a shot list before generation. Aim for 4–8 shots for a full article, fewer for a short excerpt, unless the user specifies otherwise. For each, state placement, theme, takeaway, visual structure, action/objects, composition, optional short label, and why it belongs. If the user requested shot-list approval, wait for it; otherwise proceed after presenting the plan. Generate each shot as a separate 16:9 PNG on pure white. Use fine black hand-drawn lines, generous whitespace, and a subject around 40–60% of the frame. Keep annotations few, local, accurate, and short. Do not turn article prose into image text.

Each image should communicate one idea through one action or relationship. Include the referenced person, dog, or both in each shot by default; use objects alone when the user opts out of characters for that shot or the whole sequence. Any selected character must participate in its core idea and preserve the canonical design. Keep the result inventive but clean, not childish or cutesy.

Inspect each image against its brief, labels, sequence, dimensions, and background. Fix only failed shots with targeted corrections. Save approved files in a clearly named article-illustration folder when possible. Report the shot list, image paths, and checks you could not perform.

## Mode D — article cover

Read the title and article body or summary, then express one central theme as a concrete visual metaphor. Do not make an infographic or summarize every section. Deliver one horizontal PNG, 16:9 by default, with one clear focal image and a quiet title-safe area.

Reproduce the supplied title verbatim. If exact text generation is unreliable, create a text-free image and add the title with deterministic typesetting. Include a character by default under the shared rule, with the canonical reference and design preserved. Check title accuracy, thumbnail readability, composition, dimensions, format, and fit with the article.

For Markdown, use the front-matter title; otherwise use the first top-level heading. If no title exists, ask for it. A user-supplied title takes precedence. For URLs, retrieve the article headline and body; exclude site-name suffixes from browser title metadata and ask for the title if it is missing or ambiguous; use a summary or meta description only if the body cannot be extracted. If the page is inaccessible or has no usable text, ask for Markdown or article text. Disclose when only a summary was available. Do not invent article content.

## Inspect and deliver

Include required titles in the approved text list. If essential text cannot be generated or typeset accurately, report the blocker and retain a draft; do not deliver an unlabeled image as complete.

Inspect outputs at their intended size and original resolution. If a check cannot be performed, say so; never claim it passed.

- Every image: aim for a subject recognizable at a glance and a main relation understandable in about 10 seconds. Treat these as design goals, not measured results. Keep blue as the primary accent and linework consistent.
- Explainer: one claim and focal action; evidence works without labels; required labels are exact, unique, placed correctly, and readable.
- Transparent asset: verify RGBA and transparent corners, intact fine details, no fringe, and no leftover background. For chroma key, reject uneven backgrounds and regenerate rather than forcing the cutout.
- Article sequence: distinct ideas follow the article's reasoning; each image matches its brief, character reference (if used), annotations, dimensions, and white background.
- Cover: exact title, clear title-safe area, strong focal hierarchy, thumbnail readability, horizontal PNG.

Save approved assets in the project or requested output directory, not only in generator storage. Use versioned filenames unless replacement is requested. Report the final prompt, mode, output path, and transparency/source paths when relevant.

## Reference: prompt details

Use these details when a generation needs tighter control.

### Explainer labels

Give the generator only approved exact strings and placements. For example:

```text
Render only these exact labels, each once: "<label 1>", "<label 2>".
Place "<label 1>" on <evidence surface>; place "<label 2>" on <evidence surface>.
Use large, readable modern sans-serif type. Add no words beyond this list, including titles or captions.
```

If text is wrong or duplicated, remove generated lettering and typeset approved text deterministically when possible. Inspect the final composite. For prompt construction, order details as: claim; setting and subjects; evidence geometry; semantic colors; exact labels and locations; style; exclusions. Use a simple left-to-right or top-to-bottom sequence for multiple steps.

### Explainer style anchor

```text
Professional editorial manga/comic ink illustration. Clean confident black outlines with varied line weight and controlled expression. Use sparse circular halftone only where shading helps. Use pale-blue #EEF6FC surroundings and bright blue #61B2FB as the primary accent. Keep other accents muted and subordinate. Use modern readable sans-serif type. No 3D, glossy gradients, photorealism, generic card grids, dashboards, clutter, tiny text, long paragraphs, or watermark.
```

### Transparent prompt anchor

```text
Professional manga/comic ink illustration: clean confident outlines, varied line weight, optional sparse circular halftone for gray and shadows. Mostly black, white, and gray; use #61B2FB as the primary blue and at most two muted accents. Render the specified subject and the character(s) selected under the shared rule. Omit characters when requested, including objects-only or decorations-only requests. Keep generous padding; nothing touches the border. No text unless requested; no watermark. PNG.
```

For native alpha, request a clean transparent background with no backdrop, floor, or cast shadow. Otherwise request a perfectly flat `<KEY_COLOR>` rectangle with no gradient, texture, noise, speckles, shadows, or lighting variation.

### Cutout checks

For native alpha, verify RGBA, transparent corners, and clean edges; do not run cutout. For chroma key, verify a uniform border-matching color before removal. After removal, check RGBA, transparent corners, complete subjects, narrow contours, internal white/halftone areas, and gray fringe at 100% zoom. Regenerate an uneven source instead of increasing cutout aggressiveness.

### Text recovery

If a label still fails after two targeted retries, stop generating variants. Keep the best source, report the defect, and typeset the label deterministically when possible. A retry should preserve the scene, composition, subjects, colors, and correct labels while changing only the stated defect.
