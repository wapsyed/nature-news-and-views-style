---
name: nature-news-and-views-style
<<<<<<< HEAD
description: Generate scientific editorial illustrations, graphical abstracts (organic Nature News and Views biological art), 4:5 warm-cream outreach carousels, animated scientific explainer videos (9:16 Shorts and 16:9 explainers with code-driven animations, silence-removed narration, and captions), minimalist Nature editorial slide decks (.pptx + PDF without boxed cards, custom 600 DPI charts, seamless illustrations), 1-page full-article visual literature briefing PDFs (masthead + DOI, KPI strip, 3-panel graphical abstract, reconstructed vector panels, verbatim abstract), publication-grade data charts, and Canva-ready editable bundles (100% pure-vector .pdf + 100% ungrouped .pptx with exhaustive 600 DPI icon/mini-icon isolation and layering) in the Nature News and Views style. Use whenever the user asks to create, redraw, restyle, animate, summarize visually, or make editable/vectorize biological diagrams, graphical abstracts, carousels, explainer videos, slide decks, 1-page PDF briefings, or charts.
---
# Nature News and Views Style

Create scientific illustrations, graphical abstracts, **4:5 scientific outreach carousels**, **animated scientific explainer videos (short `9:16` Shorts/Reels and longer `16:9` explainers)**, **minimalist *Nature* editorial slide decks (`.pptx` + PDF)**, **1-page full-article visual literature briefing PDFs**, high-resolution (600 DPI / vector) statistical charts, and **Canva-ready editable bundles (100% pure-vector `.pdf` with zero embedded PNGs + 100% ungrouped `.pptx` built via exhaustive icon/mini-icon isolation, two-track 600 DPI quality enhancement, and strict bottom-to-top layering)** that reproduce the restrained, high-clarity art direction of *Nature News and Views* and *Nature Graphics*, with a pure white background by default and an optional warm cream (`#F5F2EB`) print tint (default for *News & Views* carousels, animated explainer videos, editorial slide decks, 1-page literature briefings, and magazine illustrations).

## Mandatory First-Interaction Question (Editability & Canva Delivery)

Before generating any static figure or carousel deliverable — scientific illustrations, graphical abstracts, conceptual schematics (W1), figure restyling (W2), statistical charts (W3), or 4:5 outreach carousels (W4) — always ask on the very first interaction (unless the user already specified editability in their prompt or replied "use defaults" / "padrão"):

  - **E1 (Recommended — Fastest):** Non-editable final figure only (organic illustration PNG / 600 DPI raster chart / 6-slide PNG carousel).
  - **E2:** Non-editable figure + Canva-ready editable bundle (**100% pure-vector `.pdf` + 100% ungrouped `.pptx`**) — delivers the organic raster artwork plus a 100% pure-vector `.pdf` (ZERO embedded PNGs/rasters; every text, arrow, shape, and biological illustration is a native vector path editable in Canva/Illustrator) and a companion 100% ungrouped `.pptx` where **every single icon and mini-icon is individually isolated at 600 DPI** (using our Two-Track Quality Pipeline) and stacked in strict bottom-to-top layers so the user can drop whichever format they prefer straight into Canva.
  - *(If the user explicitly requests only editable files, use **E3: Editable bundle only** — 100% pure-vector `.pdf` + 100% ungrouped `.pptx`.)*
  - *(Do not ask the E1/E2 editability question for W5 videos, W6 slide decks — which already deliver `.pptx` + PDF with a post-delivery vectorization offer — or W7 1-page full-article visual literature briefings, which are always delivered strictly as a single print-ready non-editable `.pdf`.)*

## Routing Rule: Static Visuals, Canva Editable Bundle, Videos, Decks & 1-Page Briefings

  - **New Graphical Abstracts & Conceptual Biological Illustrations → Workflow 1 (`image_gen:generate_image`):** Generate an organic *Nature News & Views* scientific illustration directly via image generation — with delicate colored outlines, soft matte airbrush shading, anatomical/cellular art, flowing arrows, and generous whitespace (**NOT** boxed PowerPoint cards or *Nature Graphics* infographic grids). When the user selects E2 (or asks for a Canva/editable version afterward), follow immediately with Workflow 2 to isolate every icon/mini-icon from the PNG and deliver the 100% pure-vector `.pdf` + 100% ungrouped `.pptx` bundle.
  - **Editable Canva-Ready Vectorization / PNG-to-Editable / Restyling (E2, E3, or PDF Redraw) → Workflow 2 (Exhaustive Icon Isolation + Two-Track 600 DPI Quality Pipeline → 100% pure-vector `.pdf` + 100% ungrouped `.pptx`):** Always isolate 100% of icons and mini-icons individually (zero fused elements) and deliver both the 100% pure-vector `.pdf` (primary Canva/Illustrator format, zero embedded PNGs) and the 100% ungrouped layered `.pptx` companion so the user can choose which file to open in Canva.
  - **Statistical Data Charts (Python / R) → Workflow 3:** Export 600 DPI PNG; when E2 is selected (or vector export is requested), also deliver the 100% pure-vector `.pdf` (`pdf.fonttype = 42` / `cairo_pdf`) + 100% ungrouped `.pptx`.
  - **Scientific Outreach Carousels (Instagram / LinkedIn) → Workflow 4 (`image_gen:generate_image`, `4:5` portrait, warm cream `#F5F2EB`):** Generate a cohesive 6-slide (`4:5`) *Nature News & Views* magazine carousel in the user's language (Brazilian Portuguese by default when requested in Portuguese) plus a ready-to-paste caption with hashtags. When the user selects E2 (or asks afterward), build the 6-page 100% pure-vector `.pdf` (zero embedded PNGs) + 6-slide 100% ungrouped 4:5 `.pptx` with every icon/mini-icon isolated at 600 DPI via Workflow 2.
  - **Animated Scientific Explainer Videos (Short `9:16` & Long-Form `16:9`) → Workflow 5 (standalone code-driven motion graphics + TTS narration + dynamic captions):** Build a standalone animated `.mp4` video on warm cream (`#F5F2EB`) with custom vector/canvas motion graphics, silence-removed narration, subtle ambient audio, and word-highlighted captions — **never** by pasting static carousel slides into video frames.
  - **Editorial Slide Decks (Minimalist *Nature* Magazine Presentations) → Workflow 6 (editable `.pptx` + PDF, zero beige boxes, pure hairline grids):** Clarify or honor user-specified detail level, slide/figure count, figure treatment (original, palette-adapted, or new conceptual art), and language register (simple vs. technical), then deliver `.pptx` + PDF and offer post-delivery pure-vector PDF + ungrouped `.pptx` vectorization for Canva.
  - **Full-Article 1-Page Visual Literature Briefing PDF → Workflow 7 (strictly 1-page portrait A4/Letter `.pdf`, warm cream `#F5F2EB`, non-editable print-ready):** Synthesize an entire published paper onto a single editorial magazine sheet (masthead + clickable DOI, 4-metric KPI strip, 3-panel organic Graphical Abstract `a–c` with captions, empirically reconstructed vector data panels `d–e` + left-accented implications & critical boundaries callouts, and 2-column Full Verbatim Abstract with citation/license footer). Strictly 1 page, print-ready non-editable `.pdf` (no Canva E2 bundle prompt).
=======
description: Generate scientific editorial illustrations, graphical abstracts (organic Nature News and Views biological art), 4:5 warm-cream outreach carousels, animated scientific explainer videos (9:16 Shorts and 16:9 explainers with code-driven animations, silence-removed narration, and captions), minimalist Nature editorial slide decks (.pptx + PDF without boxed cards, with custom 600 DPI charts, seamless illustrations, and selectable depth/language/figures), 1-page full-article visual literature briefing PDFs (masthead + DOI, 4 KPI metrics, 3-panel graphical abstract, empirically reconstructed vector panels + critical study boundaries, and 2-column full verbatim abstract), publication-grade data charts, and Canva-ready editable bundles (100% pure-vector .pdf with zero embedded PNGs + 100% ungrouped .pptx) in the Nature News and Views style. Use whenever the user asks to create, redraw, restyle, animate, summarize visually, or vectorize biological diagrams, graphical abstracts, outreach carousels, explainer videos, scientific slide decks, 1-page full-article PDF briefings/infographics, conceptual schematics, multi-panel figures, or statistical charts in Python, R, PDF/PPTX/SVG, or via image/video generation.
---
# Nature News and Views Style

Create scientific illustrations, graphical abstracts, **4:5 scientific outreach carousels**, **animated scientific explainer videos (short `9:16` Shorts/Reels and longer `16:9` explainers)**, **minimalist *Nature* editorial slide decks (`.pptx` + PDF)**, **1-page full-article visual literature briefing PDFs**, high-resolution (600 DPI / vector) statistical charts, and **Canva-ready editable bundles (`100% pure-vector .pdf` with zero embedded PNGs + `100% ungrouped .pptx`)** that reproduce the restrained, high-clarity art direction of *Nature News and Views* and *Nature Graphics*, with a pure white background by default and an optional warm cream (`#F5F2EB`) print tint (default for *News & Views* carousels, animated explainer videos, editorial slide decks, 1-page literature briefings, and magazine illustrations).

## Mandatory First-Interaction Question (Editability & Canva Delivery)

Before generating any **static figure or carousel deliverable** — scientific illustrations, graphical abstracts, conceptual schematics (`W1`), figure restyling (`W2`), statistical charts (`W3`), or `4:5` outreach carousels (`W4`) — **always ask on the very first interaction** (unless the user already specified editability in their prompt or replied *"use defaults"* / *"padrão"*):

- **`E1` (Recommended — Fastest):** **Non-editable final figure only** (organic illustration PNG / 600 DPI raster chart / 6-slide PNG carousel).
- **`E2`:** **Non-editable figure + Canva-ready editable bundle (`100% pure-vector .pdf` + `100% ungrouped .pptx`)** — delivers the organic raster artwork **plus** a **100% pure-vector `.pdf`** (ZERO embedded PNGs/rasters; every text, arrow, shape, and biological illustration is a native vector path editable in Canva/Illustrator) **and** a companion **100% ungrouped `.pptx`** so the user can drop whichever format they prefer straight into Canva.
- *(If the user explicitly requests only editable files, use **`E3`:** Editable bundle only — `100% pure-vector .pdf` + `100% ungrouped .pptx`.)*
- *(Do **not** ask the `E1/E2` editability question for `W5` videos, `W6` slide decks — which already deliver `.pptx` + PDF with a post-delivery vectorization offer — or **`W7` 1-page full-article visual literature briefings**, which are always delivered strictly as a single print-ready non-editable `.pdf`.)*

## Routing Rule: Static Visuals, Canva Editable Bundle, Videos, Decks & 1-Page Briefings

- **New Graphical Abstracts & Conceptual Biological Illustrations → Workflow 1 (`image_gen:generate_image`):** Generate an **organic *Nature News & Views* scientific illustration** directly via image generation — with delicate colored outlines, soft matte airbrush shading, anatomical/cellular art, flowing arrows, and generous whitespace (**NOT** boxed PowerPoint cards or *Nature Graphics* infographic grids). When the user selects **`E2`** (or asks for a Canva/editable version afterward), follow immediately with **Workflow 2** to deliver the **100% pure-vector `.pdf` + 100% ungrouped `.pptx`** bundle.
- **Editable Canva-Ready Vectorization / Restyling (`E2`, `E3`, or PDF Redraw) → Workflow 2 (`100% pure-vector .pdf` + `100% ungrouped .pptx`):** Always deliver **both** the **100% pure-vector `.pdf`** (primary Canva/Illustrator format, zero embedded PNGs) **and** the **100% ungrouped `.pptx`** companion so the user can choose which file to open in Canva.
- **Statistical Data Charts (Python / R) → Workflow 3:** Export 600 DPI PNG; when **`E2`** is selected (or vector export is requested), also deliver the **100% pure-vector `.pdf`** (`pdf.fonttype = 42` / `cairo_pdf`) + **100% ungrouped `.pptx`**.
- **Scientific Outreach Carousels (Instagram / LinkedIn) → Workflow 4 (`image_gen:generate_image`, `4:5` portrait, warm cream `#F5F2EB`):** Generate a cohesive 6-slide (`4:5`) *Nature News & Views* magazine carousel in the user's language (Brazilian Portuguese by default when requested in Portuguese) plus a ready-to-paste caption with hashtags. When the user selects **`E2`**, also build the 6-page **100% pure-vector `.pdf`** (zero embedded PNGs) + **100% ungrouped `4:5` `.pptx`** for Canva editing via Workflow 2.
- **Animated Scientific Explainer Videos (Short `9:16` & Long-Form `16:9`) → Workflow 5 (standalone code-driven motion graphics + TTS narration + dynamic captions):** Build a standalone animated `.mp4` video on warm cream (`#F5F2EB`) with custom vector/canvas motion graphics, silence-removed narration, subtle ambient audio, and word-highlighted captions — **never** by pasting static carousel slides into video frames.
- **Editorial Slide Decks (Minimalist *Nature* Magazine Presentations) → Workflow 6 (editable `.pptx` + PDF, zero beige boxes, pure hairline grids):** Clarify or honor user-specified detail level, slide/figure count, figure treatment (original, palette-adapted, or new conceptual art), and language register (simple vs. technical), then deliver `.pptx` + PDF and offer post-delivery pure-vector PDF + ungrouped `.pptx` vectorization for Canva.
- **Full-Article 1-Page Visual Literature Briefing PDF → Workflow 7 (strictly 1-page portrait A4/Letter `.pdf`, warm cream `#F5F2EB`, non-editable print-ready):** Synthesize an entire published paper onto a single editorial magazine sheet (masthead + clickable DOI, 4-metric KPI strip, 3-panel organic Graphical Abstract `a–c` with captions, empirically reconstructed vector data panels `d–e` + left-accented implications & critical boundaries callouts, and 2-column **Full Verbatim Abstract** with citation/license footer). Strictly 1 page, print-ready non-editable `.pdf` (no Canva `E2` bundle prompt).
>>>>>>> b4d59694c9d571f0163c7902c8f3d25236676d12

## Core Visual System

Apply these tokens consistently across illustrations, carousels, animated videos, editorial slide decks, editable diagrams, 1-page briefings, and data charts:

### Surface, Resolution, and Background Modes

<<<<<<< HEAD
  - **Default background (white or transparent):** Use pure white `#FFFFFF` by default for manuscript figures, or transparent (`transparent=True` in matplotlib / `fill = NA` in ggplot2) when exporting overlays.
  - **Classic *News & Views* warm cream mode (`#F5F2EB`):** Use warm off-white `#F5F2EB` with subtle warm hairlines (`#C8C2B4`) and optional soft olive-beige accents (`#DFDCCB`) for scientific outreach carousels, animated explainer videos, editorial slide decks, 1-page full-article visual literature briefings (W7), or whenever the user requests the classic *Nature News & Views* print aesthetic.
  - **Pure-vector PDF & ultra-sharp 600 DPI icon isolation rule (MANDATORY for Workflow 2, 3, 6 & 7):**
      - Editable `.pdf` files (W1–W4 with E2/E3) MUST be **100% pure vector (ZERO embedded PNGs/JPEGs/rasters)** — verify with `pdfimages -list output.pdf` (must report 0 embedded raster images). Every biological element, icon, shading layer, arrow, chart, and text label is drawn as clean native vector paths and live editable fonts. **NEVER use blotchy K-means color-quantized auto-tracing** (which produces patchy blobs and broken outlines).
      - Raster charts, W7 embedded graphical-abstract panels, and EVERY individual isolated icon/mini-icon inside companion `.pptx` files MUST be **600 DPI** (`dpi=600`, yielding `~800–1200 px` per icon). Follow the **Two-Track Icon Quality Pipeline** in Workflow 2 — never paste raw low-resolution cropped pixels and never let isolated PNGs lose crispness.
  - **Contextual shading (phase/developmental bands, transition windows):** Soft alternating cool grey `#F2F2F2` (on white) or warm olive-beige `#DFDCCB` (on cream).
=======
- **Default background (white or transparent):** Use pure white `#FFFFFF` by default for manuscript figures, or transparent (`transparent=True` in matplotlib / `fill = NA` in ggplot2) when exporting overlays.
- **Classic *News & Views* warm cream mode (`#F5F2EB`):** Use warm off-white `#F5F2EB` with subtle warm hairlines (`#C8C2B4`) and optional soft olive-beige accents (`#DFDCCB`) for scientific outreach carousels, animated explainer videos, editorial slide decks, 1-page full-article visual literature briefings (`W7`), or whenever the user requests the classic *Nature News & Views* print aesthetic.
- **Pure-vector PDF & ultra-sharp 600 DPI rule (MANDATORY for Workflow 2, 3, 6 & 7):**
  - **Editable `.pdf` files (`W1–W4` with `E2`/`E3`) MUST be 100% pure vector (ZERO embedded PNGs/JPEGs/rasters)** — verify with `pdfimages -list output.pdf` (must report 0 embedded raster images). Every biological element, icon, shading layer, arrow, chart, and text label is drawn as clean native vector paths and live editable fonts.
  - **Raster charts, `W7` embedded graphical-abstract panels, and companion `.pptx` embedded assets MUST be high-resolution (600 DPI)** (`dpi=600`, yielding `~800–1000 px` per icon via `pdftocairo -png -r 600 -transp`, never cropping raw low-resolution pixels).
- **Contextual shading (phase/developmental bands, transition windows):** Soft alternating cool grey `#F2F2F2` (on white) or warm olive-beige `#DFDCCB` (on cream).
>>>>>>> b4d59694c9d571f0163c7902c8f3d25236676d12

### Color Palette (Preferred High-Contrast Editorial, Colorblind-Safe)

Use a restrained neutral baseline so the focal color carries immediate visual hierarchy (or preserve the paper's original figure palette when explicitly requested):

  - **Primary focal crimson (spotlight, infection, key highlights — preferred over orange):** Deep Nature Crimson `#B81D24` / `#961720` (avoid orange `#E4572E` / `#D9822B` unless explicitly requested)
  - **3-step Blue progression (vaccination/platforms/conditions from lighter to darker):** Sky / Light Ocean Blue `#4BA1D4` → Ocean Blue `#0072B2` → Deep Navy `#0F2B4C` (slate accent `#3B5B7C`)
  - **Muted lavender / plum (ncRNAs, optional tertiary category):** `#AE7EB8`
  - **Neutral cool-grey progression (historical baselines, controls, non-significant points):** `#DCE2E8`, `#B9C3CE`, `#8A99A8`
  - **Text and structural ink:** Deep charcoal `#1A1A1A` (muted `#525C68`, bilingual secondary translation `#666666`, warm hairline `#C8C2B4`)

### Typography and Editorial Hierarchy

<<<<<<< HEAD
  - **Font family:** Clean neo-grotesque sans-serif (`Arial`, `Helvetica`, `Inter`, `Liberation Sans`), paired with authoritative editorial serif (`Georgia` / `Liberation Serif`) for display titles and hero metrics in *News & Views* carousels, animated explainer videos, editorial slide decks, and 1-page visual literature briefings (W7).
  - **Multi-panel headers:** Lowercase bold letters (`a`, `b`, `c`, `d`, `e`) aligned cleanly on the left of concise bold sentence-case titles.
  - **Scientific italics:** Always italicize species/genera (*Mus musculus*, *Staphylococcus aureus*, *Leishmania*), gene symbols (*LHFPL2*, *FYN*, *ISG15*), and statistical variables (*P*, *r*, *R^2*).
  - **Pointers and annotations:** Straight or right-angle thin grey/black hairline leaders (`0.6 to 0.8 pt`) with no arrowheads for direct data labels; thin curved arrows for discontinuities or biological transitions.
=======
- **Font family:** Clean neo-grotesque sans-serif (`Arial`, `Helvetica`, `Inter`, `Liberation Sans`), paired with authoritative editorial serif (`Georgia` / `Liberation Serif`) for display titles and hero metrics in *News & Views* carousels, animated explainer videos, editorial slide decks, and 1-page visual literature briefings (`W7`).
- **Multi-panel headers:** Lowercase bold letters (`a`, `b`, `c`, `d`, `e`) aligned cleanly on the left of concise bold sentence-case titles.
- **Scientific italics:** Always italicize species/genera (*Mus musculus*, *Staphylococcus aureus*, *Leishmania*), gene symbols (*LHFPL2*, *FYN*, *ISG15*), and statistical variables (*P*, *r*, *R^2*).
- **Pointers and annotations:** Straight or right-angle thin grey/black hairline leaders (`0.6 to 0.8 pt`) with no arrowheads for direct data labels; thin curved arrows for discontinuities or biological transitions.
>>>>>>> b4d59694c9d571f0163c7902c8f3d25236676d12

## Workflow 1: Scientific Illustrations and Graphical Abstracts (Image Generation)

When generating new graphical abstracts or biological illustrations:

1.  Preserve the exact scientific structure, verified counts, marker genes, and biological narrative of the paper or prompt without inventing unrequested concepts.
2.  Choose an authentic *Nature News & Views* composition (avoid boxed infographic cards or dashboard layouts):
      - **Comparative multi-panel (`a`, `b`, `c`):** Side-by-side biological/cellular scenes separated only by clean whitespace or thin `#E5E5E5` hairline dividers (16:9).
      - **Anatomy + molecular zoom inset:** Translucent airbrushed anatomical silhouette with circular cellular/molecular zoom lenses connected by thin straight pointers.
      - **Panoramic biological flow or split-mirror comparison:** Seamless left-to-right biological narrative or top-vs-bottom mechanistic contrast (e.g., vaccination in blue vs. infection in crimson).
3.  Specify the exact visual style in the prompt:
      - Pure white `#FFFFFF` background by default (or `#F5F2EB` warm cream when requested), **no journal watermark** (never add `©nature`).
      - Delicate colored ink outlines (slightly darker shade of each fill) with soft matte airbrush shading, subtle biological/cellular depth, avoiding glossy 3D plastic, cartoon clip-art, or rectangular UI card boxes.
      - Deep Nature Crimson `#B81D24` + Sky-to-Navy Blue `#4BA1D4` / `#0072B2` / `#0F2B4C` (NO orange).
      - Crisp Helvetica-style sans-serif typography, hairline pointers, generous whitespace.
4.  Inspect the rendered image carefully for exact spelling, scientific accuracy, and clean spacing.
5.  If the user selected E2 (or requests an editable version afterward), immediately run **Workflow 2** to decompose the generated PNG into individually isolated 600 DPI icons and deliver the **100% pure-vector `.pdf` + 100% ungrouped layered `.pptx`** Canva bundle faithfully reproducing the figure's layout, labels, and biological forms.

## Workflow 2: Default Editable Conversion — Exhaustive Icon Isolation, Two-Track 600 DPI Quality Pipeline & Dual Canva Export (100% Pure-Vector `.pdf` + 100% Ungrouped `.pptx`)

Whenever the user selects **E2 / E3**, asks to **make any generated PNG/carousel editable**, **vectorize** a figure, **restyle a published PDF figure**, or prepare an asset for **Canva**, execute this pipeline by default and ALWAYS deliver **BOTH** files together:

1.  **Step 1 — Exhaustive Element Inventory (Zero Fused Icons Rule):**
      - Before writing a single layout line, decompose the source PNG/figure into a complete inventory of **every** visual object: every organism (mouse/human bust), organ, viral particle/virion, cell, receptor, protease, ribosome, RNA/DNA/chromatin loop, vesicle, organelle, syringe, antibody, pathogen, flame, schematic badge, curved arrow, plot panel, hairline divider, and text block.
      - **Every icon AND every mini-icon instance** (even repeated or small ones, such as individual antibodies, multiple virions, Golgi blebs, mouse heads, or bacteria) MUST be isolated as its own separate, movable object — **never** leave two icons fused together or baked into a composite background slab.
2.  **Step 2 — Two-Track 600 DPI Icon Quality Pipeline (Preventing Isolation Degradation):**
      - **Track A — Clean Geometric Icons, Mini-Icons & Schematics (Pure SVG Vector → 600 DPI PNG):** For antibodies, schematic organisms (mouse/human busts), virions, receptors, ribosomes, vesicles, bacteria, flames, syringes, DNA/CTCF loops, network nodes, badges, and curved arrows, author **clean pure SVG vector primitives** (crisp uniform strokes, smooth gradients/fills, unique per-icon gradient IDs so combined SVGs never collide, exact proportions and orientation). Use these pure SVG paths directly in the **100% pure-vector `.pdf`**, AND render each instance individually to a tightly cropped **600 DPI transparent PNG** (`weasyprint` + `pdftocairo -png -r 600 -transp`) for the `.pptx`. Result: infinite sharpness, zero posterization, zero pixelation.
      - **Track B — Detailed Organic / Airbrushed PNG Artwork (No Blotchy K-Means Auto-Trace):** When preserving a complex shaded biological illustration directly from a generated PNG (e.g., intricate icosahedral capsids, translucent glass syringes, anatomical airbrush art), **DO NOT** run blotchy K-means color-quantized auto-tracing (which creates patchy blobs and broken outlines) and **DO NOT** paste raw low-resolution crops. Instead:
          - If the isolated source icon is small (`< 500 px` on its longest edge) or loses crispness upon isolation, regenerate a dedicated high-resolution isolated asset on a clean transparent/white background matching the exact palette and linework of the source art.
          - Otherwise, isolate with **continuous soft alpha matting + background color de-fringing** (eliminating 100% of cream `#F5F2EB` or white edge halos cleanly), apply **4× Lanczos upscaling** + light edge-preserving bilateral smoothing + subtle unsharp-mask contour crispness, and save as a **600 DPI transparent PNG** (`>= 900–1200 px` target width/height) for `.pptx` layering (while using clean Track A layered vector primitives in the 100% pure-vector `.pdf`).
3.  **Step 3 — Primary Canva & Print Format: 100% Pure-Vector `.pdf` (ZERO Embedded PNGs/Rasters):**
      - **True 100% vectorization:** Every element — typography, panel letters (`a`, `b`, `c`), arrows, connectors, axes, data charts, AND all biological illustrations, organs, cells, pathogens, and shading layers — is built from clean native SVG/Bézier paths (Track A primitives with unique namespaced gradient IDs). NEVER paste a flattened raster image inside a pure-vector PDF and embed ZERO PNGs/JPEGs.
      - **Live editable text & flat layers for Canva:** Compile clean SVG/HTML (`WeasyPrint` / `Cairo` / `ReportLab` / `matplotlib` with `pdf.fonttype = 42`, `svg.fonttype = 'none'`) to vector PDF. Keep text as real selectable/editable font runs (never convert text to outlines) and avoid deeply nested `<g>` groups so Canva and Illustrator let the user select, recolor, and move every element independently.
      - **Multi-page carousels (W4 + E2):** Export all 6 `4:5` slides as a 6-page 100% pure-vector `.pdf` (0 embedded rasters) so uploading once into Canva creates 6 editable pages.
      - **Mandatory 0-raster check:** Run `pdfimages -list output.pdf` and confirm **0 embedded raster images** before delivering.
4.  **Step 4 — Companion Canva Format (ALWAYS Delivered Alongside `.pdf`): 100% Ungrouped Layered `.pptx` (`python-pptx`):**
      - Delivered in parallel so the user can choose whichever file imports cleanest for their Canva edit workflow (Canva's `.pptx` importer guarantees zero path clustering across every single object).
      - **Slide setup:** Matching aspect ratio (`13.333 × 7.5 in` for 16:9 figures; `8.0 × 10.0 in` for 4:5 carousels; or proportional journal canvas), blank layout, solid `#FFFFFF` (or `#F5F2EB` warm cream for W4).
      - **Strict bottom-to-top z-order layering:**
          1. Background canvas & subtle structural hairlines / phase bands (native shapes, **zero drop shadows**: strip `<a:effectLst/>` in `spPr` AND `<a:effectRef idx="0"/>` inside `<p:style>`).
          2. Real empirical charts / plots (600 DPI recolored crops or native 600 DPI `matplotlib`/`ggplot2` renders).
          3. **Every isolated icon, mini-icon instance, and curved arrow** placed individually via `add_picture` at exact coordinates and proportions using its 600 DPI transparent PNG (Track A or Track B) — zero grouped or fused objects.
          4. Native straight/elbow leader lines, connectors, and geometric callout dots (zero shadows).
          5. Native editable text boxes (`add_textbox`, `Arial` / `Georgia`, `word_wrap = True`, mixed italic runs for species/genes, and smaller italic grey `#666666` for bilingual translations when requested).
5.  **Narrow Exception — Restyling Empirical Published PDF Charts WITHOUT Raw CSV/RDS Data (Zero Placeholders Rule):**
      - **Do NOT leave empty placeholder boxes** and **never fabricate fake synthetic points or slopes**.
      - Only when restyling an existing published PDF figure whose raw CSV/RDS data tables are unavailable: extract the empirical plot panel at high resolution (`pdftoppm -png -r 300–600`, `>= 1800 px` wide), apply **HSV/RGB chroma-preserving recoloring** (`numpy` + `PIL`) into Deep Nature Crimson `#B81D24` / Ocean-to-Navy Blue `#4BA1D4`–`#0F2B4C`, keep all surrounding typography, annotations, schematics, and isolated icons 100% crisp/vector, and explicitly note this exception to the user (offering full vector rebuild if they share the CSV/RDS).
6.  **Optional Companion Format (when requested):** Flat layered `.svg` (Inkscape/Illustrator/Figma).
7.  **Mandatory Dual Visual Audit:** Render the pure-vector `.pdf` (`pdftoppm -png -r 180`) AND inspect the `.pptx` layout/assets alongside the original source PNG; verify `pdfimages -list` reports **0 rasters** on the pure-vector `.pdf`, **100% of icons/mini-icons are isolated**, zero K-means blotches, zero edge halos, zero drop shadows, and exact text alignment before delivering.

## Workflow 3: Statistical Charts (Python `matplotlib` and R `ggplot2`)

When raw CSV/TSV/RDS data tables ARE provided, render real data charts programmatically at **600 DPI PNG** (E1), and when E2 (or editable vector export) is chosen, ALWAYS export **100% pure-vector `.pdf`** (`plt.rcParams["pdf.fonttype"] = 42` / `cairo_pdf`, 0 raster images) + **100% ungrouped `.pptx`** (and `.svg` when requested). When raw tables are NOT provided and the source figure is a PDF, apply Workflow 2 Step 5.

### Python (`matplotlib`) Base Theme (600 DPI)

```python
import matplotlib.pyplot as plt

NATURE_NV = {
    "white": "#FFFFFF",
    "cream": "#F5F2EB",
    "band": "#F2F2F2",
    "crimson": "#B81D24",
    "crimson_dark": "#961720",
    "sky": "#4BA1D4",
    "blue": "#0072B2",
    "navy": "#0F2B4C",
    "slate": "#3B5B7C",
    "lavender": "#AE7EB8",
    "grey_light": "#DCE2E8",
    "grey_mid": "#B9C3CE",
    "grey_dark": "#8A99A8",
    "ink": "#1A1A1A",
}

def setup_nature_nv(bg="white", dpi=600):
    """bg: 'white' (default), 'transparent', or 'cream' (#F5F2EB)."""
    face = "none" if bg == "transparent" else (NATURE_NV["cream"] if bg == "cream" else NATURE_NV["white"])
    plt.rcParams.update({
        "font.family": "sans-serif",
        "font.sans-serif": ["Inter", "Liberation Sans", "Nimbus Sans", "DejaVu Sans"],
        "figure.facecolor": face,
        "axes.facecolor": face,
        "savefig.facecolor": face,
        "savefig.transparent": (bg == "transparent"),
        "axes.edgecolor": NATURE_NV["ink"],
        "axes.linewidth": 1.0,
        "axes.spines.top": False,
        "axes.spines.right": False,
        "xtick.direction": "out",
        "ytick.direction": "out",
        "figure.dpi": 300,
        "savefig.dpi": dpi,
    })
```

### R (`ggplot2`) Base Theme (600 DPI)

```r
library(ggplot2)

nature_nv_pal <- c(
  crimson    = "#B81D24",
  crimson_dk = "#961720",
  sky        = "#4BA1D4",
  blue       = "#0072B2",
  navy       = "#0F2B4C",
  slate      = "#3B5B7C",
  lavender   = "#AE7EB8",
  grey_light = "#DCE2E8",
  grey_mid   = "#B9C3CE",
  grey_dark  = "#8A99A8"
)

theme_nature_nv <- function(base_size = 10, base_family = "sans", bg = c("white", "transparent", "cream")) {
  bg <- match.arg(bg)
  fill_col <- switch(bg, white = "#FFFFFF", transparent = NA, cream = "#F5F2EB")
  theme_minimal(base_size = base_size, base_family = base_family) +
    theme(
      plot.background   = element_rect(fill = fill_col, color = NA),
      panel.background  = element_rect(fill = fill_col, color = NA),
      panel.grid.major  = element_line(color = "#5A5750", linewidth = 0.35, linetype = "dotted"),
      panel.grid.minor  = element_blank(),
      axis.line.x       = element_line(color = "#1A1A1A", linewidth = 0.7),
      axis.line.y       = element_blank(),
      axis.ticks.x      = element_line(color = "#1A1A1A", linewidth = 0.45),
      axis.ticks.y      = element_blank(),
      axis.text         = element_text(color = "#1A1A1A"),
      axis.title        = element_text(color = "#1A1A1A"),
      plot.title        = element_text(face = "bold", size = base_size + 2, hjust = 0),
      plot.subtitle     = element_text(size = base_size - 0.5, hjust = 0, color = "#333333"),
      legend.background = element_blank(),
      legend.key        = element_blank(),
      strip.text        = element_text(face = "bold", color = "#1A1A1A")
    )
}
# Export with: ggsave("figure.png", width = 8, height = 5, dpi = 600, bg = "white")
```

## Workflow 4: Scientific Outreach Carousels (Instagram / LinkedIn, `4:5` Portrait)

When the user asks for a **scientific outreach carousel** (*carrossel de divulgação científica*):

1.  **Format & Surface:** Generate **6 cohesive vertical slides (`aspect_ratio: "4:5"`)** via `image_gen:generate_image` on the signature **warm cream paper background (`#F5F2EB`)** with subtle warm olive-beige accents (`#DFDCCB`), Deep Nature Crimson (`#B81D24`), and 3-step Sky-to-Navy Blue (`#4BA1D4` → `#0072B2` → `#0F2B4C`), zero `©nature` watermark, zero orange.
2.  **Narrative Arc (6 Slides):**
      - **Slide 1 (Cover / Hook `1/6`):** Crisp uppercase kicker + bold curiosity-driven question/headline + 1-line subtitle + centerpiece organic biological illustration + minimal `Deslize → 1/6` cue.
      - **Slide 2 (Study Design / Map `2/6`):** Visual overview of cohorts, models, platforms, or experimental conditions arranged cleanly without heavy UI boxes.
      - **Slide 3 (Core Finding 1 `3/6`):** First headline discovery illustrated with organic biological waves, cells, or comparative schematics.
      - **Slide 4 (Core Finding 2 `4/6`):** Second headline discovery (e.g., mechanistic contrast or biological caveat/control).
      - **Slide 5 (Core Finding 3 / Big Picture `5/6`):** Integrative synthesis (e.g., multi-omic layers, pan-pathogen atlas, or translational framework).
      - **Slide 6 (Open Science + CTA `6/6`):** Open repositories/apps, academic credit, and a clean bottom olive-beige CTA strip (save / share / comment).
3.  **Typography & Language:** Write slide text in the user's requested language (Brazilian Portuguese by default when prompted in Portuguese) with strict attention to accents, concise scannable copy, and generous cream margins.
4.  **Companion Caption:** Always include a ready-to-copy outreach caption (hook, 3 concise takeaways, full article reference/link, engagement CTA, and targeted hashtags) right below the slides.
5.  **Canva Editable Delivery (E2):** If the user chose E2 on the first interaction (or requests Canva editability afterward), also deliver a **6-page 100% pure-vector `.pdf`** (ZERO embedded PNGs/rasters, live editable typography, vectorized biological elements) + a **6-slide 100% ungrouped 4:5 `.pptx`** with every icon and mini-icon isolated at 600 DPI via **Workflow 2**.

## Workflow 5: Animated Scientific Explainer Videos (Short `9:16` & Long-Form `16:9`)

When the user asks for an **animated scientific explainer video** — either a **short vertical video** (Shorts / Reels / TikTok, ~60–90s) or a **longer horizontal explainer** (YouTube / conference / lab video, ~2–8 min):

1.  **Standalone Code-Driven Motion Graphics (NEVER Paste Carousel Slides):**
      - Build **100% custom programmatic vector/canvas animations** (Python `PIL`/`numpy`/`cv2` + `ffmpeg` H.264/AAC, or HTML/CSS/JS Canvas) on the warm archival cream background (`#F5F2EB`) with Deep Nature Crimson (`#B81D24`), Sky-to-Navy Blue (`#4BA1D4` → `#0072B2` → `#0F2B4C`), and warm olive-beige (`#DFDCCB`) accents — **no `©nature` watermark, no orange, and never embed static carousel slides inside the video frame**.
      - Combine crisp editorial typography (`Liberation Serif` bold display titles + `Liberation Sans` labels), **600 DPI transparent vector sprites** (organisms, organs, pathogens, icons), and live data-driven visual metaphors synchronized to the spoken script:
          - Rotating 3D-projected DNA/molecular helices and flowing cell particles
          - Sliding experimental tracks and live biological clocks/timelines
          - Physics-based scatter-to-network cluster morphs and sweeping radial gauges
          - Live multi-wave oscilloscopes contrasting synchronized vs. diverging responses across thresholds
          - Isometric multi-omic layer stacks and animated metric bars / methodological alert reveals
          - Clean open-science repository cards and closing CTA
2.  **Format & Pacing Modes:**
      - **Short Vertical Explainer (`9:16`, `1080×1920`, `30 fps`, ~60–90s):** 5–6 punchy scenes (~10–18s each) following a tight hook → design → 2–3 core findings → open-science CTA arc, with a top crimson progress bar, scene counter (`1/6`), and bottom dark-navy caption pill.
      - **Long-Form Horizontal Explainer (`16:9`, `1920×1080`, `30 fps`, ~2–8 min):** 8–15 deeper chapters (~15–35s each) using two-column magazine layouts (animated schematic/plot on the left or center + clean editorial callouts/takeaways on the right), chapter transition cards, and a clean lower-third caption bar.
3.  **Narration & Audio Engineering Pipeline:**
      - Write a conversational, NotebookLM-style scientific narration script in the user's language (Brazilian Portuguese `pt-BR` by default when requested in Portuguese), split cleanly per scene.
      - Generate voice segments via `text_to_speech:generate_speech`, strip silences/pauses (`ffmpeg silenceremove`), apply crisp natural pacing (`atempo=1.05–1.08`), normalize to broadcast loudness (`loudnorm=I=-16`), and mix with a subtle warm harmonic ambient bed (`-28 dB`).
      - Record exact per-scene audio durations (`durations.json`) and lock every scene transition, animation beat, and caption timestamp directly to those durations.
4.  **Dynamic Synchronized Captions:**
      - Render high-contrast dark navy (`#0F2B4C`) caption pills/bars with **word-by-word Deep Crimson (`#B81D24`) highlight** synced to the spoken narration so the video stays clear even on mute.
5.  **Mandatory Visual Audit Before Delivery:**
      - Extract representative keyframe PNGs across scenes via `ffmpeg` (especially text-dense, multi-layer, or wide-label scenes) and inspect them with `view_file` to verify zero clipped labels, zero overlapping text, and crisp margins before presenting the final `.mp4` via `google:show_file`.

## Workflow 6: Minimalist *Nature* Editorial Slide Decks (`.pptx` + PDF)

When the user asks for a **scientific presentation / slide deck** in the *Nature News & Views* style:

1.  **Configurable Deck Parameters (Clarify When Unspecified):**
      - **Detail Level & Slide Count:**
          - *Executive / Outreach:* 6–8 slides, concise visual synthesis, minimal jargon.
          - *Seminar / Class:* 10–12 slides, balanced didactic explanations and key data.
          - *Technical / International Conference:* 12–16 slides, full methodological rigor, exact metrics, controls, and speaker notes.
      - **Language & Register:** Plain/outreach vs. technical/academic, in Portuguese or English as requested.
      - **Figures & Charts Mode (User-Selectable):**
          - *Mix (Recommended):* Multiple palette-adapted manuscript figures (white background softly tinted to `#F5F2EB`, 100% uncropped) + seamless text-free *Nature News & Views* conceptual illustrations + custom **600 DPI *Nature* `matplotlib` charts** (dumbbell/lollipop, progressive ablation bars, rigor-control bars — replacing generic PowerPoint charts).
          - *Adapted Figures Only:* Palette-recolored empirical figures from the manuscript + custom 600 DPI *Nature* charts and booktabs tables.
          - *Conceptual Only:* Custom *Nature News & Views* organic diagrams and clean visual spreads without dense statistical plots.
          - *Original Figures Intact:* Unmodified manuscript figures placed cleanly onto the warm-cream `#F5F2EB` editorial layout.
2.  **Minimalist *Nature* Magazine Design System (ZERO Boxed Cards, ZERO Generic Bullet Lists):**
      - **Canvas & Bookends:** Widescreen 16:9 (`13.333 × 7.5 in`), warm archival cream (`#F5F2EB`) interior slides with dark archival navy (`#0F2B4C`) cover (full-bleed illustration with soft left gradient scrim), section dividers, closing takeaways, and final references bookend.
      - **Zero rounded beige cards or heavy borders:** Structure every interior slide with thin warm hairline rules (`#C8C2B4`, `0.6–0.75 pt`), crisp `2.5–3 pt` vertical/top accent bars (Deep Crimson `#B81D24`, Ocean Blue `#0072B2`, Deep Navy `#0F2B4C`), academic **booktabs tables** (heavy top/bottom navy rules, thin horizontal hairlines, zero vertical gridlines), and generous cream whitespace.
      - **Zero generic bullet lists:** Replace bullets with numbered editorial blocks (`01`, `02`, `03`), left-accented layer strips, hairline-separated contrast columns, and oversized `Georgia` serif hero stats.
      - **Refined Editorial Typography:** `Georgia` bold for single-line display titles & hero metrics + `Arial` clean neo-grotesque for kickers, body, labels, and footers (minimum `10.5 pt` footer on `13.333 in` canvas; strip all default PowerPoint shadows).
      - **Seamless Unboxed Illustrations:** Feather the outer 6% edge of generated cream illustrations and softly pull near-background pixels to exact `#F5F2EB` so artwork floats directly on the archival paper with zero rectangular cutouts.
3.  **Validation, Delivery & Mandatory Post-Generation Canva Offer:**
      - Call `ensure_notes_master_id_lst(prs)` before `prs.save()` (Keynote compatibility), validate with `validate_pptx.py` (**0 errors**, grounded speaker notes with `Sources:` line), visually inspect the contact sheet and dense slides via `render_deck.py` + `view_file`, and deliver **both** the editable `.pptx` and presentation-ready `.pdf` via `google:show_file`.
      - **Always ask the user after delivering the deck:** whether they would like to vectorize any generated figures/illustrations into the Canva-ready editable bundle (**100% pure-vector `.pdf` with 0 embedded PNGs + 100% ungrouped layered `.pptx`** with all icons/mini-icons isolated at 600 DPI) via Workflow 2.

## Workflow 7: Full-Article 1-Page Visual Literature Briefing PDF (Strictly 1-Page Print-Ready)

When the user asks for a **1-page full-article visual briefing / literature summary PDF** (modeled directly on `references/Skill generated examples/infographic_example_gabriel_2026_nature_style.pdf`):

1.  **Strict Single-Page Non-Editable PDF Contract (No Canva E2 Prompt):**
      - Always deliver **strictly 1 page** (A4 `210 × 297 mm` or US Letter portrait) on the warm archival cream surface (`#F5F2EB`) with zero page overflow and zero second page.
      - This workflow produces a final print-ready non-editable `.pdf` (compile via HTML/CSS + headless Chromium `page.pdf` or WeasyPrint/ReportLab with embedded vector SVG charts and seamlessly cream-blended high-DPI graphical-abstract illustration). Do not prompt for a Canva editable bundle (E2).
2.  **Exact 5-Band Magazine Sheet Architecture (Top to Bottom):**
      - **Band 1 — Editorial Masthead & Metadata:** Heavy Deep Navy (`#0F2B4C`, `2.5–3 pt`) top rule → uppercase Crimson (`#B81D24`) kicker (`VISUAL LITERATURE BRIEFING | DOMAIN | DATE`) on the left + journal citation & clickable Ocean Blue (`#0072B2`) DOI on the right → bold editorial serif (`Georgia` / `Liberation Serif`) full article title → complete author list & institutional affiliations.
      - **Band 2 — 4-Metric KPI Strip:** 4 hairline-separated columns (thin `#C8C2B4` top/bottom/vertical hairlines, zero boxed cards) pairing bold headline metrics in alternating Deep Navy (`#0F2B4C`), Ocean Blue (`#0072B2`), and Deep Crimson (`#B81D24`) (with italic statistical symbols like *p* = 0.001) + concise bold subtitle + exact cohort/table scope note.
      - **Band 3 — Section 1: GRAPHICAL ABSTRACT & INTEGRATED STUDY OVERVIEW (`a`, `b`, `c`):**
          - A 3-panel organic *Nature News & Views* biological illustration (`a`, `b`, `c`) on matching `#F5F2EB` warm cream (zero boxed cards, delicate darker ink outlines, matte airbrush shading, Deep Crimson `#B81D24` + 3-step Blue `#4BA1D4`/`#0072B2`/`#0F2B4C`, zero orange, zero `©nature` watermark).
          - Immediately below, 3 hairline-aligned prose captions (`a · ...`, `b · ...`, `c · ...`) summarizing exact findings from each panel with italicized species, genes, and *p*-values.
      - **Band 4 — Section 2: Empirically Reconstructed Vector Data Panels (`d`, `e`) + Editorial Callouts (2-Column Asymmetric Grid):**
          - **Left (`d`):** Clean native SVG/vector statistical charts reconstructed strictly from verified published tables/text (e.g., horizontal spotlight bars with mean dashed reference line + stacked 100% concordance/breakdown bar with κ/95% CI). Zero fabricated points — cite the exact source table/section in the subtitle.
          - **Right (`e`):** Compact structured alignment/comparison table (academic booktabs hairlines, muted lavender `#AE7EB8` / crimson `#B81D24` highlight cells where informative) plus 2 left-accented callout blocks (`2.5–3 pt` vertical left rule, zero rounded boxes):
              1. Ocean Blue (`#0072B2`) — Key translational / scientific implications & resolution.
              2. Deep Crimson (`#B81D24`) — **CRITICAL STUDY BOUNDARIES** (explicit methodological limits, cohort scope, non-longitudinal caveats, or morphological-only boundaries).
      - **Band 5 — Section 3: ABSTRACT — FULL VERBATIM TEXT & Provenance Footer:**
          - Clean soft-tinted (`#ECE8DD` or `#EFECE3`) editorial abstract block with a heavy Deep Navy (`#0F2B4C`) top rule and left vertical accent bar, header reading `ABSTRACT — FULL VERBATIM TEXT` (left) + `Reproduced unaltered from Author et al., Journal Year (License)` (right), containing the exact, unaltered 2-column verbatim abstract from the published article.
          - Bottom hairline footer listing the full citation, Open Access license, and explicit vector data provenance note (`Panels d–e empirically reconstructed in vector format from published Table X, Fig. Y & Section Z data`).
3.  **Mandatory 1-Page Visual Audit:**
      - Verify exact page count is 1 (`pdfinfo` / `pdftoppm -png -r 150`), inspect the rendered PNG with `view_file`, and confirm zero text clipping, zero overlapping labels, exact verbatim abstract fidelity, and balanced warm-cream margins before delivering.

## Visual Reference Library (`references/`)

  - `references/References Nature/` (11 curated editorial plates): Real *Nature News & Views* and *Nature Graphics* reference figures demonstrating spotlight bars, warm-cream print mode, proportional stacks, nested streamgraphs, quadrant bubbles, log bubble timelines, developmental phase bands, and confidence-band trajectories.
  - `references/Skill generated examples/` (6 real skill-generated deliverables):
      - `1796771021329.jpg` — W1 3-panel organic Graphical Abstract (`a–c`).
      - `Mouse2HumanAllFiguresNatureFinal600dpi.pdf` — W2 / W3 8-page regenerated manuscript figures at 600 DPI.
      - `FromMicetoHumansCarrosselNatureNewsAndViewsHQ.pdf` — W4 6-slide `4:5` warm-cream PT-BR scientific outreach carousel.
      - `From_Mice_to_Humans_Short_90s_Nature_NewsAndViews.mp4` — W5 90-second `9:16` animated scientific explainer video with narration and dynamic captions.
      - `FromMicetoHumansNatureEditorialDeck.pdf` — W6 15-slide minimalist *Nature* editorial slide deck (EN).
      - `infographic_example_gabriel_2026_nature_style.pdf` — W7 1-page full-article visual literature briefing PDF (Gabriel et al., *Zoonotic Diseases* 2026).

## Workflow 7: Full-Article 1-Page Visual Literature Briefing PDF (Strictly 1-Page Print-Ready)

When the user asks for a **1-page full-article visual briefing / literature summary PDF** (modeled directly on `references/Skill generated examples/infographic_example_gabriel_2026_nature_style.pdf`):

1. **Strict Single-Page Non-Editable PDF Contract (No Canva `E2` Prompt):**
   - Always deliver **strictly 1 page** (`A4` `210 × 297 mm` or `US Letter` portrait) on the warm archival cream surface (`#F5F2EB`) with zero page overflow and zero second page.
   - This workflow produces a **final print-ready non-editable `.pdf`** (compile via HTML/CSS + headless Chromium `page.pdf` or WeasyPrint/ReportLab with embedded vector SVG charts and seamlessly cream-blended high-DPI graphical-abstract illustration). Do **not** prompt for a Canva editable bundle (`E2`).
2. **Exact 5-Band Magazine Sheet Architecture (Top to Bottom):**
   - **Band 1 — Editorial Masthead & Metadata:** Heavy Deep Navy (`#0F2B4C`, `2.5–3 pt`) top rule → uppercase Crimson (`#B81D24`) kicker (`VISUAL LITERATURE BRIEFING | DOMAIN | DATE`) on the left + journal citation & clickable Ocean Blue (`#0072B2`) DOI on the right → bold editorial serif (`Georgia` / `Liberation Serif`) full article title → complete author list & institutional affiliations.
   - **Band 2 — 4-Metric KPI Strip:** 4 hairline-separated columns (thin `#C8C2B4` top/bottom/vertical hairlines, zero boxed cards) pairing bold headline metrics in alternating Deep Navy (`#0F2B4C`), Ocean Blue (`#0072B2`), and Deep Crimson (`#B81D24`) (with italic statistical symbols like *p* = 0.001) + concise bold subtitle + exact cohort/table scope note.
   - **Band 3 — Section 1: `GRAPHICAL ABSTRACT & INTEGRATED STUDY OVERVIEW` (`a`, `b`, `c`):**
     - A 3-panel organic *Nature News & Views* biological illustration (`a`, `b`, `c`) on matching `#F5F2EB` warm cream (zero boxed cards, delicate darker ink outlines, matte airbrush shading, Deep Crimson `#B81D24` + 3-step Blue `#4BA1D4`/`#0072B2`/`#0F2B4C`, zero orange, zero `©nature` watermark).
     - Immediately below, 3 hairline-aligned prose captions (`a · ...`, `b · ...`, `c · ...`) summarizing exact findings from each panel with italicized species, genes, and *p*-values.
   - **Band 4 — Section 2: Empirically Reconstructed Vector Data Panels (`d`, `e`) + Editorial Callouts (2-Column Asymmetric Grid):**
     - **Left (`d`):** Clean native SVG/vector statistical charts reconstructed strictly from verified published tables/text (e.g., horizontal spotlight bars with mean dashed reference line + stacked 100% concordance/breakdown bar with κ/95% CI). **Zero fabricated points** — cite the exact source table/section in the subtitle.
     - **Right (`e`):** Compact structured alignment/comparison table (academic booktabs hairlines, muted lavender `#AE7EB8` / crimson `#B81D24` highlight cells where informative) **plus** 2 left-accented callout blocks (`2.5–3 pt` vertical left rule, zero rounded boxes):
       1. **Ocean Blue (`#0072B2`)** — Key translational / scientific implications & resolution.
       2. **Deep Crimson (`#B81D24`)** — `CRITICAL STUDY BOUNDARIES` (explicit methodological limits, cohort scope, non-longitudinal caveats, or morphological-only boundaries).
   - **Band 5 — Section 3: `ABSTRACT — FULL VERBATIM TEXT` & Provenance Footer:**
     - Clean soft-tinted (`#ECE8DD` or `#EFECE3`) editorial abstract block with a heavy Deep Navy (`#0F2B4C`) top rule and left vertical accent bar, header reading `ABSTRACT — FULL VERBATIM TEXT` (left) + `Reproduced unaltered from Author et al., Journal Year (License)` (right), containing the **exact, unaltered 2-column verbatim abstract** from the published article.
     - Bottom hairline footer listing the full citation, Open Access license, and explicit vector data provenance note (`Panels d–e empirically reconstructed in vector format from published Table X, Fig. Y & Section Z data`).
3. **Mandatory 1-Page Visual Audit:**
   - Verify exact page count is **1** (`pdfinfo` / `pdftoppm -png -r 150`), inspect the rendered PNG with `view_file`, and confirm zero text clipping, zero overlapping labels, exact verbatim abstract fidelity, and balanced warm-cream margins before delivering.

## Visual Reference Library (`references/`)

- **`references/References Nature/` (11 curated editorial plates):** Real *Nature News & Views* and *Nature Graphics* reference figures demonstrating spotlight bars, warm-cream print mode, proportional stacks, nested streamgraphs, quadrant bubbles, log bubble timelines, developmental phase bands, and confidence-band trajectories.
- **`references/Skill generated examples/` (6 real skill-generated deliverables):**
  - `1796771021329.jpg` — **`W1`** 3-panel organic Graphical Abstract (`a–c`).
  - `Mouse2HumanAllFiguresNatureFinal600dpi.pdf` — **`W2 / W3`** 8-page regenerated manuscript figures at 600 DPI.
  - `FromMicetoHumansCarrosselNatureNewsAndViewsHQ.pdf` — **`W4`** 6-slide `4:5` warm-cream PT-BR scientific outreach carousel.
  - `From_Mice_to_Humans_Short_90s_Nature_NewsAndViews.mp4` — **`W5`** 90-second `9:16` animated scientific explainer video with narration and dynamic captions.
  - `FromMicetoHumansNatureEditorialDeck.pdf` — **`W6`** 15-slide minimalist *Nature* editorial slide deck (EN).
  - `infographic_example_gabriel_2026_nature_style.pdf` — **`W7`** 1-page full-article visual literature briefing PDF (Gabriel et al., *Zoonotic Diseases* 2026).

## Visual Verification Checklist

<<<<<<< HEAD
  - [ ] Asked the mandatory first-interaction editability question (E1 non-editable only [Recommended] vs. E2 non-editable + Canva-ready 100% pure-vector `.pdf` & 100% ungrouped layered `.pptx`) before generating any static figure or carousel (W1, W2, W3, W4) when unspecified (and skipped it for W5, W6, and W7).
  - [ ] When editable/Canva output is chosen (E2/E3), delivered BOTH a **100% pure-vector `.pdf`** (verified via `pdfimages -list` → 0 embedded raster images, live editable fonts, unique gradient IDs, every biological element vectorized via Track A primitives — **never** blotchy K-means auto-tracing) AND a **100% ungrouped layered `.pptx`** with **100% of icons and mini-icons isolated individually at 600 DPI** (Track A pure SVG→600 DPI PNG; Track B soft alpha matting + background de-fringing + 4× Lanczos/contour crispness or high-res isolated regeneration if `< 500 px`), strict bottom-to-top z-order, and zero drop shadows (`<a:effectLst/>` + `<a:effectRef idx="0"/>`).
  - [ ] New Graphical Abstracts default to organic *Nature News & Views* scientific illustrations (no boxed cards, no `©nature` watermarks).
  - [ ] Outreach carousels use `4:5` portrait, warm cream (`#F5F2EB`), unified 6-slide narrative arc, crisp local-language accents, companion caption, and optional 6-page pure-vector `.pdf` + ungrouped `.pptx` when E2 is chosen.
  - [ ] Animated explainer videos (`9:16` Shorts or `16:9` long-form) use 100% standalone code-driven vector animations on `#F5F2EB` (never pasted carousel slides), silence-removed narration with subtle ambient bed, word-highlighted captions, and keyframe visual audit.
  - [ ] Minimalist *Nature* slide decks use zero rounded beige boxes and zero generic bullets, hairline magazine grids, `Georgia` + `Arial`, custom 600 DPI *Nature* charts, seamlessly blended illustrations, 0 validation errors, `.pptx` + `.pdf` delivery, and a post-delivery Canva vectorization offer.
  - [ ] Full-article 1-page visual literature briefings (W7) fit strictly on 1 portrait page on `#F5F2EB` with masthead + DOI, 4 KPI metrics, 3-panel Graphical Abstract (`a–c`), empirically reconstructed vector panels (`d–e`) + Implications/Critical Study Boundaries callouts, exact 2-column Full Verbatim Abstract, and provenance footer (no Canva E2 prompt).
  - [ ] Palette uses Deep Nature Crimson (`#B81D24`) + Sky-to-Navy Blue (`#4BA1D4` → `#0072B2` → `#0F2B4C`) + cool greys (no orange unless requested).
  - [ ] Species names, gene symbols, and *P*-values are italicized cleanly, with zero overlapping labels.
=======
- [ ] Asked the **mandatory first-interaction editability question** (`E1` non-editable only [Recommended] vs. `E2` non-editable + Canva-ready `100% pure-vector .pdf` & `100% ungrouped .pptx`) before generating any static figure or carousel (`W1`, `W2`, `W3`, `W4`) when unspecified (and skipped it for `W5`, `W6`, and `W7`).
- [ ] When editable/Canva output is chosen (`E2`/`E3`), delivered **BOTH** a **100% pure-vector `.pdf`** (verified via `pdfimages -list` → **0 embedded raster images**, live editable fonts, every biological element vectorized) **AND** a **100% ungrouped `.pptx`** (zero drop shadows: `<a:effectLst/>` + `<a:effectRef idx="0"/>`).
- [ ] New Graphical Abstracts default to **organic *Nature News & Views* scientific illustrations** (no boxed cards, no `©nature` watermarks).
- [ ] Outreach carousels use **4:5 portrait**, **warm cream (`#F5F2EB`)**, unified 6-slide narrative arc, crisp local-language accents, companion caption, and optional 6-page pure-vector `.pdf` + ungrouped `.pptx` when `E2` is chosen.
- [ ] Animated explainer videos (`9:16` Shorts or `16:9` long-form) use **100% standalone code-driven vector animations on `#F5F2EB`** (never pasted carousel slides), silence-removed narration with subtle ambient bed, word-highlighted captions, and keyframe visual audit.
- [ ] Minimalist *Nature* slide decks use **zero rounded beige boxes and zero generic bullets**, hairline magazine grids, `Georgia` + `Arial`, custom 600 DPI *Nature* charts, seamlessly blended illustrations, 0 validation errors, `.pptx` + `.pdf` delivery, and a post-delivery Canva vectorization offer.
- [ ] Full-article 1-page visual literature briefings (`W7`) fit strictly on **1 portrait page** on `#F5F2EB` with masthead + DOI, 4 KPI metrics, 3-panel Graphical Abstract (`a–c`), empirically reconstructed vector panels (`d–e`) + Implications/Critical Study Boundaries callouts, exact **2-column Full Verbatim Abstract**, and provenance footer (no Canva `E2` prompt).
- [ ] Palette uses **Deep Nature Crimson (`#B81D24`)** + **Sky-to-Navy Blue (`#4BA1D4` → `#0072B2` → `#0F2B4C`)** + cool greys (no orange unless requested).
- [ ] Species names, gene symbols, and *P*-values are italicized cleanly, with zero overlapping labels.
>>>>>>> b4d59694c9d571f0163c7902c8f3d25236676d12
