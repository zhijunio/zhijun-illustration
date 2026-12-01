---
name: zhijun-illustration
description: "制作统一漫画墨线风格的解释图与透明插画素材，可单独绘制标志性小人、边牧、两者组合，或同风格的物件与装饰元素。当用户需要概念、机制、流程、对比的完整解释画面，或可复用的排版插图时使用；不用于普通代码图表、照片处理或无关品牌视觉。"
---

# Zhijun Illustration

Create raster visuals in one shared manga-ink language. Choose one output mode before generating; do not mix the production paths.

Follow explicit user requirements for subject, composition, wording, dimensions, format, and background over defaults below. Apply the shared visual language where it does not conflict with those requirements.

## Choose the output mode

### Mode A — explanatory image

Use when the image must explain a concept, mechanism, workflow, comparison, or tradeoff by itself.

- Deliver a complete PNG or WebP with a finished pale-blue scene using `#EEF6FC` as the background color.
- Include every essential title and label in the final bitmap, using the generator when it can render them reliably.
- Make the relation visible through objects, paths, states, or repeated materials; labels identify the evidence but do not replace it.
- If exact text is unreliable in the generator, generate a text-free scene and add exact labels with a deterministic layout tool. Inspect the final composite; never deliver an unlabeled base when labels are essential.

### Mode D — article cover

Use for a blog header image or social sharing preview when one strong editorial image should invite readers into an article. Accept either Markdown article source or an article URL as input. Read the title and body or summary, then distill one central theme into a concrete visual metaphor. Do not turn the cover into an infographic or summarize every section.

- Deliver one horizontal PNG, 16:9 by default. Establish one unmistakable focal visual, a quiet title-safe area, and a clear hierarchy that remains legible as a small thumbnail.
- Reproduce the supplied title verbatim. Never rewrite, shorten, or invent title wording. If the generator cannot render the title reliably, generate a text-free background with deliberate title space, then add the exact title using deterministic typesetting and inspect the composite.
- Decide from the article whether to omit characters, use the person or dog from the reference, or use both. If any character appears, attach `assets/readme/hero-character.png` as the image reference, preserve its design, and make it participate in the visual metaphor.
- Keep the shared manga-ink style and restrained palette, allowing a stronger focal composition than body illustrations. Avoid infographic structures, data panels, and excessive text.
- Check title spelling, safe-area placement, focal hierarchy, thumbnail readability, horizontal dimensions, PNG format, and consistency with the article's central theme.

### Mode D workflow — article input

1. Accept Markdown source or an article URL. For Markdown, parse YAML front matter when present, use its title as the supplied title, and read the Markdown body as the article content. If front matter has no title, use the document's first top-level heading; if neither exists, report that the title is missing and ask for it. Treat any user-supplied explicit title as authoritative.
2. For a URL, fetch the accessible article page and extract its page title plus the main article body. If the body cannot be extracted reliably, use the page's summary or meta description only when available. Do not infer missing article details from the URL or surrounding context.
3. If the URL is inaccessible or neither a usable body nor summary/description can be extracted, explain what failed and ask the user to provide the Markdown source or article text. Do not invent a title, summary, or article content, and do not proceed as if the source was read.
4. Based on the extracted content, identify its central theme and turn it into one concrete cover metaphor. Preserve the source title verbatim in the final cover.

### Mode C — Xiaohei article illustrations

Use when the user wants Chinese article or content turned into a sequence of editorial body illustrations.

- Read the full supplied article (or the provided excerpt) before planning. Extract its thesis, reader's starting assumption, key judgment or turning point, causal/process structure, and ending implication. Select only visualizable cognitive anchors that advance the article; do not assign one image per paragraph or repeat the same point.
- Propose a shot list before generation. Unless the user specifies a count, aim for 4–8 shots for a full article and fewer for a short excerpt. Order shots by the article's reasoning, not by visual variety. For each shot record: number and placement (section/paragraph after which it belongs), anchor/theme, one-sentence takeaway, visual structure (e.g. comparison, workflow, state, layering, route, metaphor), visible action and concrete objects, composition/focal hierarchy, optional exact short Chinese label, and why this image earns a place. Keep labels optional and concise.
- Make each shot communicate one cognitive move through a single readable scene: one main action or relationship, one focal subject, and only supporting objects needed to understand it. Prefer a fresh, concrete physical metaphor when it clarifies an abstract claim; avoid generic card grids, slide layouts, multi-panel summaries, and decorative character posing. Do not turn article prose into image text.
- Generate each approved shot as its own 16:9 PNG on a pure white background: no paper texture, beige, shadows, or gradients. Use fine black hand-drawn linework with slight wobble and generous whitespace; the subject should occupy about 40–60% of the frame. Keep the overall illustration in the project's manga-ink style, with blue as the main color and only a few red, orange, or blue handwritten Chinese annotations for local emphasis, never large areas of fill. Keep labels short, accurate, and sparse; avoid sentences and inspect generated text for misspellings.
- Give each image one core action, structure, state, or metaphor. For each shot, choose the person, the dog, or both according to the article content and scene; do not default to the dog. The selected character or characters from `assets/readme/hero-character.png` must participate in that image's core action, not serve as decoration. Keep the result quirky and inventive but clean, never childish or cutesy. Do not introduce a black cat, other people, or new mascots.
- Whenever a shot includes the person or the Border Collie, attach `assets/readme/hero-character.png` to the image generator as a visual reference and explicitly instruct it to preserve the referenced character design. Never replace or substitute the referenced character with a character recreated from text alone. If the generator cannot accept image references, explain the limitation and do not generate a substitute character.
- Inspect every image against its shot brief. Confirm the single idea reads quickly, sequence order tracks the article logic, visual metaphor is coherent, exact labels (if any) are correct and minimal, no stray text/title/decorations appear, dimensions are 16:9, and the background is pure white. Regenerate only failed shots with a targeted correction, preserving the established visual language.
- Save approved files in a clearly named article-illustration folder when a destination is available. Report the shot list, generated image paths, and any checks that could not be performed.

### Mode B — transparent illustration

Use when a character, object, or decorative illustration will be composed into a hero, document, card, slide, or other layout.

- Request a genuinely transparent PNG when the selected generator supports native alpha. Otherwise use a perfectly uniform chroma-key background that does not occur in the artwork. Default to `#00FF00`; use `#FF00FF` when the subject contains green.
- Do not include explanatory labels unless the user explicitly requests text inside the illustration.
- Preserve native alpha when it is clean. For a chroma-key source, remove the background with the bundled `scripts/cutout.py`. Deliver a transparent PNG in either case.
- Keep the transparent artwork as a reusable visual asset; the surrounding layout supplies the title and explanatory copy.

If the destination is unclear, choose Mode A when one image must explain the idea, Mode C for article body sequences, Mode D for a blog or sharing cover, and Mode B when another layout will carry the explanation.

## Shared visual language

- Draw confident black manga/comic ink outlines with varied line weight and restrained circular halftone screentone.
- Treat the recurring characters as optional subjects, not a required pair. When either character is selected, use `assets/readme/hero-character.png` as the canonical character reference and preserve its design and visual style. The person and blue Border Collie may appear separately or together. Select characters only when requested or when they visibly help explain the claim; never add them merely to signal the style.
- For object-only artwork, carry the same style through clear silhouettes, varied ink line weight, restrained circular halftone, and simple material details. Do not add a person, dog, or face to make an object feel on-brand.
- When characters are present, keep them secondary to the subject's evidence or action unless the character itself is the requested subject.
- Use bright blue `#61B2FB` as the primary blue for the dog, focal objects, and emphasis. Use pale blue `#EEF6FC` as the background for finished explainer scenes and subtle backing areas. Keep black for outlines and text, with white and halftone gray for negative space and shadow. Other colors may appear sparingly as semantic accents, with no more than two muted accent colors; they must not displace blue as the dominant color.
- Keep semantic accents subordinate to blue. When useful, map blue shades to input/content, orange to action/warning/cost, purple to process, and green to successful result.
- Avoid 3D, glossy gradients, photorealism, wobbly sketch lines, generic card grids, dashboards, unrelated clutter, and watermarks. Deliberately requested decorative elements are valid subjects.

## Mode A workflow — explanatory image

### 1. Write the visual brief

```text
viewer_question: what should be understood in 10 seconds?
concrete_claim: one-sentence conclusion
real_objects: visible objects, interfaces, documents, tools, or states
relation: comparison, transformation, causality, sequence, hierarchy, feedback, tradeoff, or pipeline
visual_evidence: what must remain understandable when labels are ignored?
scene: believable setting and 2–4 useful environmental cues
semantic_colors: what each accent color means
labels: exact short strings plus the evidence surface for each label
```

Show the input, action or relation, and result. Keep one dominant focal action and no more than three major visual regions. For multiple steps, use a simple left-to-right or top-to-bottom sequence.

Unless the user specifies otherwise, use a 4:3 landscape canvas at the generator's highest practical resolution for Mode A. For Mode B, use a 16:9 canvas with a clean white background. For Mode C, use 16:9 on pure white. For Mode D, use a horizontal 16:9 canvas by default. Prefer PNG for text or transparency; WebP is suitable for opaque images when smaller files matter.

### 2. Design the labels

- Prefer 2–6 labels. Use more only when the explanation truly needs them.
- Keep each label short and concrete: role, action, state, or outcome.
- Place every label on or immediately beside its evidence surface, such as a desk nameplate, task sheet, folder tab, machine, meter, lane, or result document.
- Use modern Chinese sans-serif typography, medium or bold, large enough to read at the intended display size.
- Do not turn body copy, commands, tables, or long paragraphs into image text. Use a deterministic layout method when dense or editable text is required.
- If the generator cannot reliably render exact labels, generate the scene without text and add labels with a deterministic layout tool; inspect the final composited bitmap.

Add this block to the generation prompt:

```text
Text (verbatim): Render these exact labels as part of the bitmap illustration:
"<label 1>", "<label 2>", "<label 3>".
Use each phrase exactly once. Do not translate, paraphrase, misspell, repeat,
or add any other text. Use modern sans-serif medium/bold typography, large
and readable. Place "<label 1>" on <evidence surface>; place "<label 2>" on
<evidence surface>; place "<label 3>" on <evidence surface>.
```

### 3. Build the prompt

Use this order:

1. State the concrete claim and shared task.
2. Describe the real setting, selected subjects, and any action. Include the protagonist or dog only when requested or when they visibly help explain the claim.
3. Describe the evidence objects and their geometry: aligned, nested, connected, split, transformed, repeated, or converging.
4. Assign semantic colors.
5. Quote the exact labels and specify each placement.
6. Add the Mode A style anchor.
7. End with exclusions.

Mode A style anchor:

```text
Professional editorial manga/comic ink illustration. Clean confident black ink outlines with varied line weights, expressive but controlled. Use classic circular halftone screentone for gray and shadow areas. Render only the selected characters and objects; do not add a protagonist or dog automatically. Use a lightly textured real environment with pale-blue #EEF6FC backgrounds. Use bright blue #61B2FB as the primary blue on the dog, focal objects, and emphasis. Keep outlines and text black, with white and halftone gray for negative space and shadows. Typography is modern sans-serif, medium or bold, large and readable. Use at most two muted semantic accent colors, subordinate to blue. No 3D, no glossy gradients, no photorealism, no generic card grid, no dashboard, no unrelated clutter, no tiny text, no long paragraphs, no watermark.
```

### 4. Inspect and retry

1. Inspect the output at original resolution.
2. Compare every label with the brief character by character. Confirm that each appears exactly once and that no stray text was added.
3. Reject missing, duplicated, invented, or misspelled labels.
4. Regenerate with one targeted correction while repeating all scene and style invariants. For text errors, use deterministic layout instead when available.

After two targeted retries still fail, stop generating variants. Preserve the best source, report the remaining defect, and use deterministic text layout for label errors when available. Regenerate a visibly uneven chroma-key source instead of applying increasingly aggressive cutout settings.

Use this retry instruction:

```text
Keep the scene, composition, characters, objects, colors, and all correct labels unchanged.
Change only the incorrect text "<wrong>" to the exact text "<right>".
Do not add, remove, translate, or repeat any other text.
```

## Mode B workflow — transparent illustration asset

### 1. Select the subject

Identify exactly which subjects are requested: the person alone, the dog alone, both together, or an object or decorative element without characters. Describe one clear action when an action is needed, and include only the props needed to establish it. For a standalone object, describe its shape, material, and distinguishing details instead. Leave generous padding around the artwork so the cutout can be composed safely.

### 2. Build the prompt

Describe the selected subjects first. State explicitly that no unrequested person, dog, face, or prop should appear. Then append the fixed style anchor and one background rule below.

```text
Style: professional manga/comic ink illustration. Clean confident ink outlines
with varying line weights, thick for contours and thin for details, not wobbly
or sketchy. Use classic circular halftone screentone dot patterns for gray and
shadow areas. Give characters and objects the same clear silhouette and ink
language. Color usage is extremely restrained: mostly black, white, and gray
halftone. Use bright blue #61B2FB as the primary blue for the dog and focal
details. Preserve the transparent background; use #EEF6FC only for requested
backing shapes.
Keep outlines black and use no more than two muted semantic accent colors,
subordinate to blue. Render only the requested subjects.
Do not let halftone, ink, props, or the subject touch the image border. Keep
generous padding. No text, no watermark. PNG format.
```

Use this background rule when the generator supports genuine transparency:

```text
Render on a genuinely transparent background with a clean alpha channel.
No backdrop, floor plane, cast shadow, or opaque pixels outside the artwork.
```

Otherwise replace `<KEY_COLOR>` with the selected hex color and use this rule:

```text
The background must be a perfectly uniform flat <KEY_COLOR> rectangle with zero
gradient, texture, noise, speckles, shadows, floor plane, or lighting variation.
```

### 3. Validate the source

- Inspect the image before removal.
- For native alpha, confirm the image is RGBA, all four corners have alpha `0`, and no opaque background or edge residue remains. Keep the alpha intact; do not run the cutout script.
- For a chroma-key source, confirm all four corners are uniform and visually match the chosen key color. Reject backgrounds with gradients, texture, shadows, speckles, or artwork touching the border.
- Preserve a chroma-key source alongside the transparent result until the output is approved.

### 4. Remove a chroma-key background only

Skip this step for clean native-alpha output. For a uniform chroma-key source, check whether Pillow is available in the active Python environment. If it is missing, report the dependency and ask before installing it. Then run:

```bash
python3 scripts/cutout.py source.png transparent.png
```

Optional tuning:

```bash
python3 scripts/cutout.py source.png transparent.png \
  --transparent-threshold 12 \
  --opaque-threshold 220
```

The script samples the image border, builds a soft alpha matte from color distance, and removes color spill from antialiased edges. It works with any uniform key color, so the key can be chosen to avoid the subject palette.

### 5. Validate the transparent result

- Confirm the output is RGBA and all four corners have alpha `0`.
- Confirm every requested subject remains complete. Check the person's face, hair, shirt, tie, and limbs; check the dog's ears and tail; and check narrow contours or small details on objects.
- Check for a gray fringe at 100% zoom.
- Confirm internal white and halftone areas were not erased.
- Regenerate the source instead of forcing the algorithm when the background is visibly uneven.

## Output handling

- Save approved project assets inside the current project or output directory.
- Do not leave project-referenced images only in the generator's default storage.
- Use versioned filenames instead of overwriting an approved asset unless the user explicitly requests replacement.
- Report the final prompt, output mode, final image path, and the transparency path used. Include the chroma-key source path and any non-default cutout options when cutout was needed.

## Quality gate

Inspect the final output with available image and metadata tools. If those tools are unavailable, perform the checks that are possible and report what could not be verified; never claim an unperformed check passed.

For every output:

- The subject is recognizable in about 3 seconds.
- When the output explains something, the main action or relation is clear in about 10 seconds.
- Only requested characters appear; when present, they serve the subject rather than becoming generic decoration.
- Line work and halftone remain consistent; blue stays dominant and semantic accents remain restrained.

For Mode C:

- The shot list selects distinct cognitive anchors, states each shot's takeaway and placement, and follows the article's reasoning.
- Each PNG has a pure white background with no texture, beige, shadow, or gradient; fine, slightly wobbly black hand-drawn linework; generous whitespace; and a subject occupying about 40–60% of the frame.
- Every image has one core action, structure, state, or metaphor. The person, dog, or both are chosen for that shot based on its article content and scene; confirm each selected character comes from and matches the attached `assets/readme/hero-character.png` reference and participates in the core idea. Do not replace the reference character; no black cat, other people, or new mascots appear.
- Red, orange, and blue handwritten Chinese annotations are few and local. Verify labels are short, accurate, sparse, and free of generated typos; ensure the image feels quirky and inventive but clean, not childish or cutesy.
- Every generated shot is checked against its brief, including sequence fit, legibility, exact labels, dimensions, and background.

For Mode A:

- One claim, one focal action, and no more than three major visual regions.
- The visual evidence still shows the relation when labels are ignored.
- Every required label is exact, appears once, and is integrated into the correct evidence surface.
- All labels remain readable at the intended display size.

For Mode B:

- The output has real transparency, whether supplied natively or produced by clean background removal.
- Thin details and internal halftone regions remain intact.
- No source background, fringe, shadow, or border artifact remains.

For Mode D:

- The article title is reproduced exactly and remains readable at thumbnail size.
- The focal metaphor reflects the article, with a clear title-safe area and no infographic layout.
- Any character uses the attached canonical reference and participates in the scene.
- The deliverable is a horizontal PNG at the requested dimensions.
