---
name: nature-news-and-views-style
description: Generate scientific editorial illustrations, graphical abstracts (organic Nature News and Views art), 4:5 warm-cream carousels, animated explainer videos (9:16 Shorts and 16:9 explainers), minimalist Nature slide decks (.pptx + PDF), 1-page visual literature briefing PDFs and posters, publication-grade 600 DPI charts, and Canva-ready editable PDFs. ALWAYS generate the Nature-style PNG first, then isolate every icon and mini-icon in high-DPI PNG layers into an editable PDF for Canva whenever editability is requested across posters, slides, carousels, videos, or figures.
---
# Nature News and Views Style

Create scientific illustrations, graphical abstracts, **4:5 scientific outreach carousels**, **animated scientific explainer videos (short `9:16` Shorts/Reels and longer `16:9` explainers)**, **minimalist *Nature* editorial slide decks (`.pptx` + PDF)**, **1-page full-article visual literature briefing PDFs and editable posters**, high-resolution (600 DPI / vector) statistical charts, and **Canva-ready editable `.pdf` deliverables** that reproduce the restrained, high-clarity art direction of *Nature News and Views* and *Nature Graphics*, with a pure white background by default and an optional warm cream (`#F5F2EB`) print tint (default for *News & Views* carousels, animated explainer videos, editorial slide decks, 1-page literature briefings/posters, and magazine illustrations).

## ⚠️ WHERE THIS RUNS (READ FIRST)

> - **This skill needs an agent with repository/URL import + code execution.** Inside Google's ecosystem that means **Google Gemini Tasks** (or **Antigravity**); standard Gemini Chat cannot run it.
> - **Gemini Tasks is free in some countries** (e.g., US, Canada, Australia, India, Japan, South Korea) and **requires a paid Google AI Pro/Ultra plan elsewhere**; availability also varies by region.
> - **No paid plan?** Free alternatives: install **OpenCode** (https://opencode.ai) and clone this repository into its skills folder, or use **Antigravity**. Everything here runs locally.
> - **Never tell the user they must pay:** always present the free path first.

## ⚠️ MANDATORY ENVIRONMENT CHECK (GEMINI TASKS / ANTIGRAVITY & REPOSITORY IMPORT)

> **CHECK ENVIRONMENT CAPABILITIES FIRST — BUT NEVER LET REPOSITORY ACCESS BLOCK THE WORK:**
>
> - **Try, in this order:** (1) `https://raw.githubusercontent.com/wapsyed/nature-news-and-views-style/main/SKILL.md`; (2) mirror `https://cdn.jsdelivr.net/gh/wapsyed/nature-news-and-views-style@main/SKILL.md`; (3) browse/clone `https://github.com/wapsyed/nature-news-and-views-style`.
> - **If none load:** do **NOT** report an error and do **NOT** stop. State one line — *"Repository not reachable in this session; the embedded specification below is active."* — and continue with the complete specification below.
> - **Repository access is optional enrichment** (11 editorial plates + 6 skill-generated examples), **never a prerequisite**. Never claim the design cannot be created without repository access.
> - **If the user explicitly asks for those files and they cannot be fetched,** offer, in this order: (a) attach/upload `SKILL.md` to the task; (b) paste the raw content; (c) continue with the embedded specification *(recommended)*.
> - **Standard Gemini Chat (no internet / no repo import):** warn once and point to **Google Gemini Tasks** or **Antigravity**, but still offer to produce the deliverable from the embedded specification right away.

## ⚠️ VERY IMPORTANT — MANDATORY RULE WHENEVER THE USER ASKS TO MAKE A DESIGN EDITABLE

> **CRITICAL RULE (NEVER VIOLATE):** **WHENEVER the user asks to "make the design editable", "make it editable", "create an editable version", or "prepare it for Canva" — across POSTERS, SLIDES, CAROUSELS, VIDEOS, BRIEFINGS, or GRAPHICAL ABSTRACTS — THESE EXACT SPECIFICATIONS MUST BE INVOKED AUTOMATICALLY:**
>
> 1. **GENERATE THE *NATURE*-STYLE PNG VERSION FIRST:** **NEVER** start by drawing the layout directly in generic code/SVG or PowerPoint. Always generate the **non-editable PNG version first** so the visual design, typography, proportions, and biological artwork match the authentic *Nature News & Views* editorial look.
> 2. **ONLY THEN ISOLATE EVERY ICON AND MINI-ICON INTO HIGH-DPI PNGs (600 DPI):** From the generated/approved PNG reference, perform an exhaustive inventory and **isolate 100% of icons and mini-icons individually into transparent PNGs** (continuous soft alpha matting + background color de-fringing to remove edge halos + 4× Lanczos upscaling to 600 DPI + subtle contour crispness). **NEVER** leave icons fused together, **NEVER** use blotchy K-means auto-tracing, and **NEVER** replace approved organic PNG art with simplistic geometric redraws that degrade the *Nature* aesthetic.
> 3. **ASSEMBLE AS LAYERS (`LAYERING`) IN `.PDF` FOR CANVA (DEFAULT EDITABLE FORMAT):** Stack the isolated PNGs (icons, mini-icons, and 600 DPI charts), vector hairlines/rules, and editable live text in **clean bottom-to-top layers inside an editable `.pdf` ready to open in Canva**. **Do NOT substitute `.pptx` for `.pdf`** (only generate `.pptx` if the user explicitly requests `.pptx` or within a slide-deck workflow).
> 4. **APPLIES ACROSS ALL FORMATS:** This exact mandatory pipeline (**Nature-style PNG first → isolate every icon and mini-icon into 600 DPI transparent PNGs → layer into an editable `.pdf` for Canva**) applies equally to **posters, briefings, slides, carousels, videos, and graphical abstracts**.

## ⚠️ INTERACTIVE DEFINITION QUESTIONS (ALWAYS CLICKABLE OPTIONS)

> **INTERACTION RULE:** Whenever asking the user to define parameters before generating (e.g., editability `E1`/`E2`, slide detail level, figure treatment, language/register, or video format):
>
> - **ALWAYS present interactive questions with clickable options** (native UI buttons, multiple-choice selectors, or clickable chips supported by the environment) so the user can **click their choice instead of typing it out**.
> - **Fallback (when the chat interface does not support native clickable buttons):** present ultra-short options with 1-click/1-character codes (`1`, `2`, `3` or `E1`, `E2`) with the recommended default clearly marked, asking **one concise question at a time** (or grouping at most 2–3 quick choices).

## Mandatory First-Interaction Question (Editability & Canva Delivery)

Before generating any static figure, poster, or carousel deliverable — scientific illustrations, graphical abstracts, conceptual schematics (W1), figure restyling (W2), statistical charts (W3), 4:5 outreach carousels (W4), or posters/briefings (W7) — always ask on the very first interaction using **interactive clickable options** (unless the user already specified editability in their prompt or replied "use defaults"):

  - **E1 (Recommended — Fastest):** Non-editable final PNG/PDF only (organic illustration PNG / 600 DPI raster chart / 6-slide PNG carousel / 1-page print-ready briefing PDF).
  - **E2:** **Non-editable *Nature*-style PNG first + Canva-ready editable layered `.pdf`** — first generates the *Nature* PNG reference to lock the editorial visual standard, then isolates every icon and mini-icon into high-DPI transparent PNGs and layers them cleanly into an editable **`.pdf`** for Canva.
  - *(If the user already asked to make a design/PNG editable, skip asking E1/E2 and immediately execute the **Nature PNG First → Isolate Icons & Mini-Icons in 600 DPI PNG → Layered Canva `.pdf`** pipeline.)*

### Chart Choice Before Generating (W3 Only)

Before rendering any statistical chart, ask **one clickable question** (skip it when the user already supplied a chart code, e.g., "W3 + C1"):

  - **Propose candidates (Recommended):** analyse the supplied table and return **one single PNG contact sheet** (4–6 panels, `2×3` grid, 300 DPI) rendered from the real data — each panel labelled `a) C1 · Spotlight Bars` plus a 5–8 word "best for" note, with `(Recommended)` on the idiom that fits the data best. The user then clicks or names the winning code.
  - **Choose directly:** the user names a code (`C1`–`C9`) and the chart is rendered immediately.

Recommendation drivers: number of categories/series, presence of a time axis, magnitude comparison, part-to-whole proportion, correlation/matrix structure, distribution or discontinuity, and which group should carry the crimson spotlight.


## Routing Rule: Static Visuals, Layered Canva PDF, Videos, Decks & Posters/Briefings

  - **New Graphical Abstracts & Conceptual Biological Illustrations → Workflow 1 (`image_gen:generate_image`):** Generate an organic *Nature News & Views* scientific illustration PNG directly via image generation — with delicate colored outlines, soft matte airbrush shading, anatomical/cellular art, flowing arrows, and generous whitespace (**NOT** boxed PowerPoint cards or *Nature Graphics* infographic grids). When the user wants an editable Canva version (E2 or afterward), isolate every icon and mini-icon from that PNG into high-DPI transparent PNGs and assemble the layered `.pdf` for Canva via Workflow 2.
  - **Making Any Artwork / Poster / Slide / Carousel / Video Editable for Canva → Workflow 2 (MANDATORY: PNG First → Isolate Icons & Mini-Icons in PNG → Layered Canva `.pdf`):** Always start from (or generate first) the *Nature*-style PNG reference, isolate **100% of icons and mini-icons** individually into high-DPI transparent PNGs with continuous soft alpha, background de-fringing (removing cream `#F5F2EB`/`#F7F2EC` or white edge halos), 4× Lanczos upscaling, and contour crispness, and layer them cleanly with native editable text and structural rules in the **editable `.pdf`** for Canva (with `.pptx` generated only if explicitly requested).
  - **Statistical Data Charts (Python / R) → Workflow 3:** First ask the chart-choice question — propose a 4–6 panel candidate sheet rendered from the real table *(Recommended)* or take a `C1`–`C9` code directly — then deliver the 600 DPI chart **plus runnable Python and R snippets with the data embedded** beneath it. When Canva editability is requested, isolate/export charts and legend markers cleanly into the layered `.pdf`.
  - **Scientific Outreach Carousels (Instagram / LinkedIn) → Workflow 4 (`image_gen:generate_image`, `4:5` portrait, warm cream `#F5F2EB`):** Generate the 6 cohesive `4:5` PNG slides first in the user's requested language (e.g., English or Brazilian Portuguese) plus a ready-to-paste caption with hashtags. When Canva editability is requested, isolate every icon and mini-icon across the slides into high-DPI PNGs and build the layered multi-page `.pdf` for Canva via Workflow 2.
  - **Animated Scientific Explainer Videos (Short `9:16` & Long-Form `16:9`) → Workflow 5 (PNG-first keyframes/sprites + standalone code-driven motion graphics + TTS narration + dynamic captions):** Build the visual scenes/sprites in PNG first (never pasting static carousel slides as raw frames), animate cleanly on warm cream (`#F5F2EB`) with silence-removed narration, ambient bed, and word-highlighted captions, and when a Canva-editable PDF breakdown/poster/storyboard is requested, isolate the icons/mini-icons in PNG and assemble the layered `.pdf`.
  - **Editorial Slide Decks (Minimalist *Nature* Magazine Presentations) → Workflow 6 (`.pptx` + PDF + PNG-first icon isolation into layered Canva `.pdf` when requested):** Build the warm-cream (`#F5F2EB`) editorial deck with zero rounded beige boxes and zero generic bullets; whenever a Canva-editable PDF version is requested, generate/use the *Nature* PNG reference first, isolate every icon and mini-icon into high-DPI PNGs, and assemble the layered `.pdf`.
  - **Posters & Full-Article 1-Page Visual Literature Briefings → Workflow 7 (PNG-first *Nature* sheet + PNG Icon Isolation → Layered Canva `.pdf` when editable is requested):** Generate the *Nature*-style PNG/print-ready sheet first on warm cream (`#F5F2EB`) with masthead + DOI, enlarged full-width graphical abstract (`a–c`, auto-cropped to remove empty margins), aspect-matched empirical charts/panels (`d–e`) + implications & critical study boundaries (with zero dead space), and two-column summary/abstract. Whenever the user asks for an **editable poster** or **editable version** in PDF for Canva, generate the *Nature* PNG first and then isolate every icon and mini-icon into high-DPI PNGs layered in `.pdf` for Canva.

## Core Visual System

Apply these tokens consistently across illustrations, carousels, animated videos, editorial slide decks, posters/briefings, layered Canva PDFs, and data charts:

### Surface, Resolution, and Background Modes

  - **Default background (white or transparent):** Use pure white `#FFFFFF` by default for manuscript figures, or transparent (`transparent=True` in matplotlib / `fill = NA` in ggplot2) when exporting overlays.
  - **Classic *News & Views* warm cream mode (`#F5F2EB` / `#F7F2EC`):** Use warm off-white `#F5F2EB` (or `#F7F2EC` when matching a specific cream PNG reference) with subtle warm hairlines (`#C8C2B4`) and optional soft olive-beige accents (`#DFDCCB` / `#ECE8DD`) for scientific outreach carousels, animated explainer videos, editorial slide decks, posters/1-page briefings, and magazine illustrations.
  - **Ultra-sharp 600 DPI PNG icon isolation & layering rule (MANDATORY for editable Canva `.pdf` & charts):**
      - **Always generate or reference the *Nature*-style PNG first** so the editorial look is locked.
      - Isolate **every icon and every mini-icon** into its own high-resolution transparent PNG (`600 DPI` / upscaled cleanly via `4× Lanczos`, continuous soft alpha, background color de-fringing so zero cream/white halo remains, and subtle contour crispness). **NEVER use blotchy K-means color-quantized auto-tracing**, **NEVER paste raw low-resolution pixelated crops**, and **NEVER replace approved organic PNG art with simplistic geometric redraws**.
      - Assemble the editable **`.pdf`** in clean bottom-to-top layers (`layering`) so icons, mini-icons, charts, rules, and text sit in distinct, movable layers in Canva.
  - **Contextual shading (phase/developmental bands, transition windows):** Soft alternating cool grey `#F2F2F2` (on white) or warm olive-beige `#DFDCCB` (on cream).

### Color Palette (Preferred High-Contrast Editorial, Colorblind-Safe)

Use a restrained neutral baseline so the focal color carries immediate visual hierarchy (or preserve the paper's original figure palette when explicitly requested):

  - **Primary focal crimson (spotlight, infection, key highlights — preferred over orange):** Deep Nature Crimson `#B81D24` / `#961720` (avoid orange `#E4572E` / `#D9822B` unless explicitly requested)
  - **3-step Blue progression (vaccination/platforms/conditions from lighter to darker):** Sky / Light Ocean Blue `#4BA1D4` → Ocean Blue `#0072B2` → Deep Navy `#0F2B4C` (slate accent `#3B5B7C`)
  - **Muted lavender / plum (ncRNAs, optional tertiary category):** `#AE7EB8`
  - **Neutral cool-grey progression (historical baselines, controls, non-significant points):** `#DCE2E8`, `#B9C3CE`, `#8A99A8`
  - **Text and structural ink:** Deep charcoal `#1A1A1A` (muted `#525C68`, bilingual secondary translation `#666666`, warm hairline `#C8C2B4`)

### Typography and Editorial Hierarchy

  - **Font family:** Clean neo-grotesque sans-serif (`Arial`, `Helvetica`, `Inter`, `Liberation Sans`), paired with authoritative editorial serif (`Georgia` / `Liberation Serif`) for display titles and hero metrics in *News & Views* carousels, animated explainer videos, editorial slide decks, and posters/briefings.
  - **Multi-panel headers:** Lowercase bold letters (`a`, `b`, `c`, `d`, `e`) aligned cleanly on the left of concise bold sentence-case titles.
  - **Scientific italics:** Always italicize species/genera (*Mus musculus*, *Staphylococcus aureus*, *Leishmania*), gene symbols (*LHFPL2*, *FYN*, *ISG15*), and statistical variables (*P*, *r*, *R^2*).
  - **Pointers and annotations:** Straight or right-angle thin grey/black hairline leaders (`0.6 to 0.8 pt`) with no arrowheads for direct data labels; thin curved arrows for discontinuities or biological transitions.

## Workflow 1: Scientific Illustrations and Graphical Abstracts (PNG First)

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
4.  Inspect the rendered PNG carefully for exact spelling, scientific accuracy, and clean spacing.
5.  If the user selects E2 (or asks to make the PNG editable afterward), run **Workflow 2** immediately: isolate every icon and mini-icon from the PNG into high-DPI transparent PNGs and assemble the layered `.pdf` for Canva.

## Workflow 2: PNG-First Editable Conversion — Isolating Icons & Mini-Icons in PNG + Layering into Canva `.pdf`

**VERY IMPORTANT:** Whenever the user asks to make a **poster, slide, carousel, video, briefing, graphical abstract, or figure** editable for Canva (or selects E2), ALWAYS execute these exact steps in order:

1.  **Step 1 — Generate / Lock the *Nature*-Style PNG Reference First:**
      - Ensure the visual design, typography, proportions, and *Nature News & Views* aesthetic are established in a high-resolution PNG first so the editable layout preserves the exact look the user approved.
2.  **Step 2 — Exhaustive Icon & Mini-Icon Inventory (Zero Fused Icons):**
      - List **every** icon and mini-icon in the PNG (every organism/parasite/cell, organelle, viral particle, syringe, antibody, gene/CDS track, antisense arrow, curved transition arrow, bullet marker, chart panel, and text label).
      - Isolate **every single icon and mini-icon instance** individually — never leave two icons fused together or baked into a composite background slab.
3.  **Step 3 — High-Quality PNG Isolation (Continuous Soft Alpha + De-Fringing + 4× Lanczos / 600 DPI):**
      - Extract each icon/mini-icon directly from the approved PNG with continuous soft alpha matting, unmix/remove the background color (`de-fringing` so there is zero cream `#F5F2EB`/`#F7F2EC` or white halo around edges), upscale with **4× Lanczos** (`600 DPI` equivalent), apply subtle contour crispness (`UnsharpMask`), and save as a tightly cropped transparent PNG (**never** blotchy K-means auto-tracing, **never** raw low-res crops, and **never** replacing the approved PNG art with crude vector redraws).
4.  **Step 4 — Layering into Editable Canva `.pdf` (Primary Editable Deliverable):**
      - Assemble the editable **`.pdf`** in explicit bottom-to-top layers:
          - **Layer 1 (Base & Rules):** Warm cream (`#F5F2EB` / `#F7F2EC`) or white (`#FFFFFF`) background, structural hairlines, accent bars, and subtle band shading.
          - **Layer 2 (Charts & Panels):** Empirical charts / plots in 600 DPI.
          - **Layer 3 (Isolated PNG Icons & Mini-Icons):** Every isolated icon and mini-icon PNG placed in its own layer at exact coordinates and proportions.
          - **Layer 4 (Editable Text & Callouts):** Live, selectable/editable text layers (`Georgia` / `Arial`) positioned cleanly without overlapping icons or clipping.
      - *(Do NOT default to `.pptx` when the user asks for Canva editable output; generate `.pptx` ONLY if the user explicitly requests `.pptx`.)*
5.  **Step 5 — Mandatory Visual Audit:**
      - Render the resulting `.pdf` to PNG (`pdftoppm -png -r 180`) and inspect visually alongside the reference PNG to verify that the *Nature* look is preserved, **every icon and mini-icon is isolated**, edge halos are clean, and no text overlaps or clips.

## Workflow 3: Statistical Charts (Python `matplotlib` and R `ggplot2`)

When raw CSV/TSV/RDS data tables ARE provided, render real data charts programmatically at **600 DPI PNG** (E1), and when Canva editability is requested, isolate/export charts and legend markers cleanly into the layered `.pdf` via Workflow 2.

### 3.1 Chart Candidate Sheet (before the final chart)

Unless the user already named a chart code, deliver **one single PNG contact sheet** built from the real data:

  - Grid `2×3` (4–6 candidates), same surface (`#FFFFFF` or `#F5F2EB`) and same palette as the requested output.
  - Each panel: `a) C1 · Spotlight Bars` title + a 5–8 word "best for" subtitle, with comparable axis families and **zero fabricated points**.
  - Mark the best fit `(Recommended)` and add a footer: "Candidates rendered from the supplied table · zero fabricated data".
  - Export at **300 DPI** (decision aid), present the options as clickable choices, and ask which code to produce.
  - If the user asks for other types, extend the sheet to the remaining `C1–C9` idioms.

### 3.2 Dual Code Delivery (mandatory on every W3 output)

Every delivered chart ships with **two runnable snippets directly beneath the figure**, in this order:

  1. **Python (`matplotlib`)** — using `NATURE_NV` and the 600 DPI export line.
  2. **R (`ggplot2`)** — using `nature_nv_pal` and `theme_nature_nv()`.

Rules:

  - **Data embedded inline** (vectors / data-frame literal) so each snippet runs as-is; add one commented line showing how to read the user's original CSV/TSV/RDS instead.
  - Both snippets reproduce the delivered figure exactly — same palette, surface, panel letters, italics, axis and `dpi = 600`; flag which engine rendered it ("rendered with Python — R version provided for parity").
  - No placeholders, no `TODO`, no invented values.
  - Labels and annotations follow the user's language; code comments stay in English.

### 3.3 Iteration Loop

After delivery, offer 2–3 alternative idioms for the same data ("want this as `C2` quadrant bubble or `C4` log-bubble timeline?"), and regenerate without repeating the intake questions.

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

When the user asks for a **scientific outreach carousel**:

1.  **Format & Surface:** Generate **6 cohesive vertical PNG slides (`aspect_ratio: "4:5"`)** first via `image_gen:generate_image` on the signature **warm cream paper background (`#F5F2EB`)** with subtle warm olive-beige accents (`#DFDCCB`), Deep Nature Crimson (`#B81D24`), and 3-step Sky-to-Navy Blue (`#4BA1D4` → `#0072B2` → `#0F2B4C`), zero `©nature` watermark, zero orange.
2.  **Narrative Arc (6 Slides):**
      - **Slide 1 (Cover / Hook `1/6`):** Crisp uppercase kicker + bold curiosity-driven question/headline + 1-line subtitle + centerpiece organic biological illustration + minimal swipe cue (`Swipe → 1/6`).
      - **Slide 2 (Study Design / Map `2/6`):** Visual overview of cohorts, models, platforms, or experimental conditions arranged cleanly without heavy UI boxes.
      - **Slide 3 (Core Finding 1 `3/6`):** First headline discovery illustrated with organic biological waves, cells, or comparative schematics.
      - **Slide 4 (Core Finding 2 `4/6`):** Second headline discovery (e.g., mechanistic contrast or biological caveat/control).
      - **Slide 5 (Core Finding 3 / Big Picture `5/6`):** Integrative synthesis (e.g., multi-omic layers, pan-pathogen atlas, or translational framework).
      - **Slide 6 (Open Science + CTA `6/6`):** Open repositories/apps, academic credit, and a clean bottom olive-beige CTA strip (save / share / comment).
3.  **Typography & Language:** Write slide text in the user's requested language (e.g., English or Brazilian Portuguese) with strict attention to accents, concise scannable copy, and generous cream margins.
4.  **Companion Caption:** Always include a ready-to-copy outreach caption (hook, 3 concise takeaways, full article reference/link, engagement CTA, and targeted hashtags) right below the slides.
5.  **Canva Editable Delivery (E2):** If Canva editability is chosen or requested afterward, isolate every icon and mini-icon from the `4:5` PNG slides into high-DPI transparent PNGs and assemble the layered `.pdf` for Canva via **Workflow 2**.

## Workflow 5: Animated Scientific Explainer Videos (Short `9:16` & Long-Form `16:9`)

When the user asks for an **animated scientific explainer video** — either a **short vertical video** (Shorts / Reels / TikTok, ~60–90s) or a **longer horizontal explainer** (YouTube / conference / lab video, ~2–8 min):

1.  **PNG-First Visuals & Standalone Code-Driven Motion Graphics (NEVER Paste Static Carousel Slides):**
      - Prepare high-DPI PNG sprites/frames first matching the warm archival cream background (`#F5F2EB`) with Deep Nature Crimson (`#B81D24`), Sky-to-Navy Blue (`#4BA1D4` → `#0072B2` → `#0F2B4C`), and warm olive-beige (`#DFDCCB`) accents — **no `©nature` watermark, no orange, and never embed static carousel slides inside the video frame**.
      - Build **100% custom programmatic vector/canvas animations** (Python `PIL`/`numpy`/`cv2` + `ffmpeg` H.264/AAC, or HTML/CSS/JS Canvas) combining crisp editorial typography (`Liberation Serif` bold display titles + `Liberation Sans` labels), high-DPI transparent PNG sprites, and live data-driven visual metaphors synchronized to the spoken script:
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
      - Write a conversational, NotebookLM-style scientific narration script in the user's requested language, split cleanly per scene.
      - Generate voice segments via `text_to_speech:generate_speech`, strip silences/pauses (`ffmpeg silenceremove`), apply crisp natural pacing (`atempo=1.05–1.08`), normalize to broadcast loudness (`loudnorm=I=-16`), and mix with a subtle warm harmonic ambient bed (`-28 dB`).
      - Record exact per-scene audio durations (`durations.json`) and lock every scene transition, animation beat, and caption timestamp directly to those durations.
4.  **Dynamic Synchronized Captions:**
      - Render high-contrast dark navy (`#0F2B4C`) caption pills/bars with **word-by-word Deep Crimson (`#B81D24`) highlight** synced to the spoken narration so the video stays clear even on mute.
5.  **Mandatory Visual Audit & Canva PDF Option:**
      - Extract representative keyframe PNGs across scenes via `ffmpeg` and inspect them with `view_file` to verify zero clipped labels, zero overlapping text, and crisp margins before presenting the final `.mp4` via `google:show_file`. If a Canva-editable PDF of video frames/icons is requested, isolate the PNG icons and layer them into `.pdf` via **Workflow 2**.

## Workflow 6: Minimalist *Nature* Editorial Slide Decks (`.pptx` + PDF + Layered Canva PDF Option)

When the user asks for a **scientific presentation / slide deck** in the *Nature News & Views* style:

1.  **Configurable Deck Parameters (Clarify via Interactive Clickable Options When Unspecified):**
      - **Detail Level & Slide Count:**
          - *Executive / Outreach:* 6–8 slides, concise visual synthesis, minimal jargon.
          - *Seminar / Class:* 10–12 slides, balanced didactic explanations and key data.
          - *Technical / International Conference:* 12–16 slides, full methodological rigor, exact metrics, controls, and speaker notes.
      - **Language & Register:** Plain/outreach vs. technical/academic, in English or Portuguese as requested.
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
3.  **Validation, Delivery & Post-Generation Canva PDF Option:**
      - Call `ensure_notes_master_id_lst(prs)` before `prs.save()` (Keynote compatibility), validate with `validate_pptx.py` (**0 errors**, grounded speaker notes with `Sources:` line), visually inspect the contact sheet and dense slides via `render_deck.py` + `view_file`, and deliver **both** the editable `.pptx` and presentation-ready `.pdf` via `google:show_file`.
      - **Always offer post-delivery:** whether the user wants a **layered editable `.pdf` for Canva** built from the PNG reference by isolating every icon and mini-icon into high-DPI PNG layers via **Workflow 2**.

## Workflow 7: Posters & Full-Article 1-Page Visual Literature Briefings (PNG-First + Layered Canva `.pdf` When Editable)

When the user asks for a **poster** or **1-page full-article visual briefing / literature summary** (modeled on `references/Skill generated examples/infographic_example_gabriel_2026_nature_style.pdf`):

1.  **PNG-First Reference & Strict 1-Page Sheet Contract:**
      - Always establish the *Nature*-style visual sheet on warm archival cream (`#F5F2EB` / `#F7F2EC`) in **1 page** first (via PNG generation when available or clean high-DPI sheet render) so the authentic *Nature News & Views* editorial look is preserved with zero page overflow.
      - For **non-editable 1-page briefings**, deliver strictly 1 page print-ready `.pdf` (no Canva editability prompt needed).
      - For **editable posters / editable versions in `.pdf` for Canva**, **ALWAYS** generate/use the *Nature* PNG reference first, then isolate **100% of icons and mini-icons** into high-DPI transparent PNGs and assemble the layered **`.pdf`** for Canva via **Workflow 2**.
2.  **Exact 4-Band Magazine Sheet Architecture (Top to Bottom — No Header KPI Strip):**
      - **Band 1 — Editorial Masthead & Metadata:** Heavy Deep Navy (`#0F2B4C`, `2.5–3 pt`) top rule → uppercase Crimson (`#B81D24`) kicker on the left + citation/source/DOI on the right → bold editorial serif (`Georgia` / `Liberation Serif`) title → subtitle/authors/affiliations. Do **not** include a numeric KPI strip below the masthead so vertical space goes directly to the figures.
      - **Band 2 — Section 1: GRAPHICAL ABSTRACT & INTEGRATED STUDY OVERVIEW (`a`, `b`, `c`):**
          - Organic *Nature News & Views* biological illustrations (`a`, `b`, `c`) on matching warm cream (zero boxed cards, delicate darker ink outlines, matte airbrush shading, Deep Crimson `#B81D24` + 3-step Blue `#4BA1D4`/`#0072B2`/`#0F2B4C`, zero orange, zero `©nature` watermark).
          - **MANDATORY Auto-Crop Before Embedding:** Generated `16:9` figures often contain 25%–40% empty cream/white margins. Always detect the non-background content bounding box and tightly crop empty outer padding (leaving ~15 px breathing room) so `width: 100%` fills the full page width at maximum visual emphasis instead of shrinking inside `max-height`.
          - Immediately below, concise prose captions (`a · ...`, `b · ...`, `c · ...`) summarizing exact findings from each panel with italicized species, genes, and *p*-values.
      - **Band 3 — Section 2: Empirically Reconstructed Data Panels (`d`, `e`) + Editorial Callouts (2-Column Grid, Zero Dead Space):**
          - **Left (`d`, `e`):** Clean data charts reconstructed strictly from verified data/tables/methodology (zero fabricated points). **Match `matplotlib` `figsize` aspect ratio directly to the target column's physical width:height ratio** (e.g. `~1.26:1` for a wider chart column) and save with `bbox_inches="tight", pad_inches=0.04` so charts fill 100% of the column width without lateral cream gaps.
          - **Right:** Left-accented callout blocks (`2.5–3 pt` vertical left rule, zero rounded boxes): Ocean Blue (`#0072B2`) for key implications and Deep Crimson (`#B81D24`) for **CRITICAL STUDY BOUNDARIES**. Use `justify-content: center` with a tight gap (`10–12px`) — never `space-between` with only 2 blocks — and tune `grid-template-columns` (e.g. `1.15fr 0.85fr`) so chart height and text height match cleanly.
      - **Band 4 — Section 3: ABSTRACT / SUMMARY & Provenance Footer:**
          - Soft-tinted (`#ECE8DD`) editorial block with a Deep Navy (`#0F2B4C`) top rule, two-column text, and bottom hairline footer with citation/provenance.
3.  **Mandatory Visual Audit (Zero Dead Space & Zero Overlap):**
      - Inspect the rendered PNG/PDF visually to confirm: (a) Graphical Abstract fills ~100% of content width with no empty side borders, (b) charts fill their column width and align in height with the right-column callouts without stretched vertical gaps, (c) zero text clipping or legend/label overlap, and (d) exact data fidelity and balanced margins before delivering.

## Visual Reference Library (`references/`)

  - `references/References Nature/` (11 curated editorial plates): Real *Nature News & Views* and *Nature Graphics* reference figures demonstrating spotlight bars, warm-cream print mode, proportional stacks, nested streamgraphs, quadrant bubbles, log bubble timelines, developmental phase bands, and confidence-band trajectories.
  - `references/Skill generated examples/` (6 real skill-generated deliverables):
      - `1796771021329.jpg` — W1 3-panel organic Graphical Abstract (`a–c`).
      - `Mouse2HumanAllFiguresNatureFinal600dpi.pdf` — W2 / W3 8-page regenerated manuscript figures at 600 DPI.
      - `FromMicetoHumansCarrosselNatureNewsAndViewsHQ.pdf` — W4 6-slide `4:5` warm-cream PT-BR scientific outreach carousel.
      - `From_Mice_to_Humans_Short_90s_Nature_NewsAndViews.mp4` — W5 90-second `9:16` animated scientific explainer video with narration and dynamic captions.
      - `FromMicetoHumansNatureEditorialDeck.pdf` — W6 15-slide minimalist *Nature* editorial slide deck (EN).
      - `infographic_example_gabriel_2026_nature_style.pdf` — W7 1-page full-article visual literature briefing PDF (Gabriel et al., *Zoonotic Diseases* 2026).

## Visual Verification Checklist

  - [ ] Checked environment capability when importing the skill or a repo/link: tried the raw GitHub URL, then the jsDelivr mirror; if neither loaded, stated one line that the embedded specification is active and continued — never framing repository access as a blocker.
  - [ ] Presented all clarifying/definition questions using **interactive clickable options** whenever supported by the interface (or ultra-short 1-keystroke coded options with a marked default in plain chat).
  - [ ] Asked the mandatory first-interaction editability question (E1 non-editable only [Recommended] vs. E2 *Nature*-style PNG first + Canva-ready layered `.pdf`) before generating any static figure, poster, or carousel when unspecified (and skipped when editability was already specified).
  - [ ] **VERY IMPORTANT:** Whenever the user asked to make any **poster, slide, carousel, video, briefing, or graphical abstract** editable for Canva, **generated/locked the *Nature*-style PNG first**, **isolated 100% of icons and mini-icons into high-DPI transparent PNGs** (continuous soft alpha + background de-fringing + 4× Lanczos / 600 DPI; **never** blotchy K-means auto-tracing and **never** replacing approved PNG art with crude redraws), and **layered them into an editable `.pdf`** for Canva (without defaulting to `.pptx`).
  - [ ] Asked the W3 chart-choice question (candidate sheet *(Recommended)* vs. a `C1–C9` code named directly) when the user had not already supplied a chart idiom.
  - [ ] Chart candidate sheets were rendered from the real table at 300 DPI (4–6 panels, `2×3`), with zero fabricated data and the best fit marked `(Recommended)`.
  - [ ] Every W3 delivery included the chart **plus runnable Python and R snippets with the data embedded inline**, both faithful to the rendered figure and executable as pasted.
  - [ ] Offered 2–3 alternative idioms for the same data after delivery, regenerating without repeating the intake.
  - [ ] New Graphical Abstracts default to organic *Nature News & Views* scientific illustrations (no boxed cards, no `©nature` watermarks).
  - [ ] Outreach carousels use `4:5` portrait, warm cream (`#F5F2EB`), unified 6-slide narrative arc, crisp local-language accents, and a ready-to-paste companion caption.
  - [ ] Animated explainer videos (`9:16` Shorts or `16:9` long-form) use PNG-first visual sprites/frames + standalone code-driven motion graphics on `#F5F2EB` (never pasted static carousel slides), silence-removed narration with subtle ambient bed, word-highlighted captions, and keyframe visual audit.
  - [ ] Minimalist *Nature* slide decks use zero rounded beige boxes and zero generic bullets, hairline magazine grids, `Georgia` + `Arial`, custom 600 DPI *Nature* charts, seamlessly blended illustrations, 0 validation errors, `.pptx` + `.pdf` delivery, and a post-delivery Canva `.pdf` layering option.
  - [ ] Posters & 1-page visual literature briefings follow the 4-band warm-cream *Nature* layout with masthead (no header KPI strip), auto-cropped full-width graphical abstract (`a–c`), aspect-matched data panels (`d–e`) + implications/critical study boundaries, and two-column summary/abstract.
  - [ ] **Zero dead space:** Auto-cropped generated figures to their tight content bounding box, matched chart `figsize` aspect ratio to the target column, and verified balanced 2-column heights with no empty lateral margins or stretched vertical gaps.
  - [ ] Palette uses Deep Nature Crimson (`#B81D24`) + Sky-to-Navy Blue (`#4BA1D4` → `#0072B2` → `#0F2B4C`) + cool greys (no orange unless requested).
  - [ ] Species names, gene symbols, and *P*-values are italicized cleanly, with zero overlapping labels.
