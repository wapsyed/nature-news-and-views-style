---
name: nature-news-and-views-style
description: Generate scientific editorial illustrations, graphical abstracts (organic Nature News and Views biological art), 4:5 warm-cream outreach carousels, animated scientific explainer videos (9:16 Shorts and 16:9 explainers with code-driven animations, silence-removed narration, and captions), minimalist Nature editorial slide decks (.pptx + PDF without boxed cards, with custom 600 DPI charts, seamless illustrations, and selectable depth/language/figures), publication-grade data charts, and 100% editable ungrouped Canva-ready .pptx/SVG/PDF figures in the Nature News and Views style. Use whenever the user asks to create, redraw, restyle, animate, or vectorize biological diagrams, graphical abstracts, outreach carousels, explainer videos, scientific slide decks, conceptual schematics, multi-panel figures, or statistical charts in Python, R, PPTX/SVG/PDF, or via image/video generation.
---
# Nature News and Views Style

Create scientific illustrations, graphical abstracts, **4:5 scientific outreach carousels**, **animated scientific explainer videos (short `9:16` Shorts/Reels and longer `16:9` explainers)**, **minimalist *Nature* editorial slide decks (`.pptx` + PDF)**, high-resolution (600 DPI / vector) statistical charts, and **100% editable ungrouped figures (Canva-ready `.pptx` with 600 DPI vector-rendered icons + real high-DPI recolored empirical plots + flat `.svg` + vector `.pdf`)** that reproduce the restrained, high-clarity art direction of *Nature News and Views* and *Nature Graphics*, with a pure white background by default and an optional warm cream (`#F5F2EB`) print tint (default for *News & Views* carousels, animated explainer videos, editorial slide decks, and magazine illustrations).

## Routing Rule: Illustration / Carousel / Video / Deck vs. Editable Canva `.pptx`

- **New Graphical Abstracts & Conceptual Biological Illustrations → Default to Workflow 1 (`image_gen:generate_image`):** Whenever the user asks to create a new Graphical Abstract or biological schematic from scratch (without explicitly requesting `.pptx` or Canva editability), generate an **organic *Nature News & Views* scientific illustration** directly via image generation — with delicate colored outlines, soft matte airbrush shading, anatomical/cellular art, flowing arrows, and generous whitespace (**NOT** boxed PowerPoint cards or *Nature Graphics* infographic grids). Only convert/vectorize into an editable `.pptx` if the user asks afterward.
- **Scientific Outreach Carousels (Instagram / LinkedIn) → Workflow 4 (`image_gen:generate_image`, `4:5` portrait, warm cream `#F5F2EB`):** Generate a cohesive 6-slide (`4:5`) *Nature News & Views* magazine carousel in the user's language (Brazilian Portuguese by default when requested in Portuguese) plus a ready-to-paste caption with hashtags.
- **Animated Scientific Explainer Videos (Short `9:16` & Long-Form `16:9`) → Workflow 5 (standalone code-driven motion graphics + TTS narration + dynamic captions):** Build a standalone animated `.mp4` video on warm cream (`#F5F2EB`) with custom vector/canvas motion graphics, silence-removed narration, subtle ambient audio, and word-highlighted captions — **never** by pasting static carousel slides into video frames.
- **Editorial Slide Decks (Minimalist *Nature* Magazine Presentations) → Workflow 6 (editable `.pptx` + PDF, zero beige boxes, pure hairline grids):** Clarify or honor user-specified detail level, slide/figure count, figure treatment (original, palette-adapted, or new conceptual art), and language register (simple vs. technical), then deliver `.pptx` + PDF and offer post-delivery figure vectorization for Canva.
- **Restyling/Vectorizing Existing PDF Figures or Canva Requests → Workflow 2 (`.pptx` at 600 DPI):** Use programmatic 100% ungrouped `.pptx` assembly when the user explicitly asks for an editable Canva/PowerPoint version, or asks to redraw/restyle existing figures from a manuscript PDF.

## Core Visual System

Apply these tokens consistently across illustrations, carousels, animated videos, editorial slide decks, editable diagrams, and data charts:

### Surface, Resolution, and Background Modes

- **Default background (white or transparent):** Use pure white `#FFFFFF` by default for manuscript figures, or transparent (`transparent=True` in matplotlib / `fill = NA` in ggplot2) when exporting overlays.
- **Classic *News & Views* warm cream mode (`#F5F2EB`):** Use warm off-white `#F5F2EB` with subtle warm hairlines (`#C8C2B4`) and optional soft olive-beige accents (`#DFDCCB`) for scientific outreach carousels, animated explainer videos, editorial slide decks, or whenever the user requests the classic *Nature News & Views* print aesthetic.
- **Export quality and ultra-sharp 600 DPI rule (MANDATORY for Workflow 2, 3 & 6 charts):** Always export raster charts AND every individual icon/asset embedded inside `.pptx` files at **600 DPI** (`dpi=600`, yielding `~800–1000 px` per icon so elements stay razor-sharp even at 400% zoom in Canva or print). **NEVER crop raw low-resolution JPEG/PNG pixels** directly into a `.pptx` — always vectorize every icon first (pure SVG vector primitives or smooth 4× multi-layer Bézier paths) and render to transparent PNG at **600 DPI** via `pdftocairo -png -r 600 -transp`.
- **Contextual shading (phase/developmental bands, transition windows):** Soft alternating cool grey `#F2F2F2` (on white) or warm olive-beige `#DFDCCB` (on cream).

### Color Palette (Preferred High-Contrast Editorial, Colorblind-Safe)

Use a restrained neutral baseline so the focal color carries immediate visual hierarchy (or preserve the paper's original figure palette when explicitly requested):

- **Primary focal crimson (spotlight, infection, key highlights — preferred over orange):** Deep Nature Crimson `#B81D24` / `#961720` (avoid orange `#E4572E` / `#D9822B` unless explicitly requested)
- **3-step Blue progression (vaccination/platforms/conditions from lighter to darker):** Sky / Light Ocean Blue `#4BA1D4` → Ocean Blue `#0072B2` → Deep Navy `#0F2B4C` (slate accent `#3B5B7C`)
- **Muted lavender / plum (ncRNAs, optional tertiary category):** `#AE7EB8`
- **Neutral cool-grey progression (historical baselines, controls, non-significant points):** `#DCE2E8`, `#B9C3CE`, `#8A99A8`
- **Text and structural ink:** Deep charcoal `#1A1A1A` (muted `#525C68`, warm hairline `#C8C2B4`)

### Typography and Editorial Hierarchy

- **Font family:** Clean neo-grotesque sans-serif (`Arial`, `Helvetica`, `Inter`, `Liberation Sans`), paired with authoritative editorial serif (`Georgia` / `Liberation Serif`) for display titles and hero metrics in *News & Views* carousels, animated explainer videos, and editorial slide decks.
- **Multi-panel headers:** Lowercase bold letters (`a`, `b`, `c`, `d`, `e`) aligned cleanly on the left of concise bold sentence-case titles.
- **Scientific italics:** Always italicize species/genera (*Mus musculus*, *Staphylococcus aureus*, *Leishmania*), gene symbols (*LHFPL2*, *FYN*, *ISG15*), and statistical variables (*P*, *r*, *R^2*).
- **Pointers and annotations:** Straight or right-angle thin grey/black hairline leaders (`0.6 to 0.8 pt`) with no arrowheads for direct data labels; thin curved arrows for discontinuities or biological transitions.

## Workflow 1: Scientific Illustrations and Graphical Abstracts (Default via Image Generation)

When generating new graphical abstracts or biological illustrations:

1. Preserve the exact scientific structure, verified counts, marker genes, and biological narrative of the paper or prompt without inventing unrequested concepts.
2. Choose an authentic *Nature News & Views* composition (avoid boxed infographic cards or dashboard layouts):
   - **Comparative multi-panel (`a`, `b`, `c`):** Side-by-side biological/cellular scenes separated only by clean whitespace or thin `#E5E5E5` hairline dividers (16:9).
   - **Anatomy + molecular zoom inset:** Translucent airbrushed anatomical silhouette with circular cellular/molecular zoom lenses connected by thin straight pointers.
   - **Panoramic biological flow or split-mirror comparison:** Seamless left-to-right biological narrative or top-vs-bottom mechanistic contrast (e.g., vaccination in blue vs. infection in crimson).
3. Specify the exact visual style in the prompt:
   - Pure white `#FFFFFF` background by default (or `#F5F2EB` warm cream when requested), **no journal watermark** (never add `©nature`).
   - Delicate colored ink outlines (slightly darker shade of each fill) with soft matte airbrush shading, subtle biological/cellular depth, avoiding glossy 3D plastic, cartoon clip-art, or rectangular UI card boxes.
   - Deep Nature Crimson `#B81D24` + Sky-to-Navy Blue `#4BA1D4` / `#0072B2` / `#0F2B4C` (NO orange).
   - Crisp Helvetica-style sans-serif typography, hairline pointers, generous whitespace.
4. Inspect the rendered image carefully for exact spelling, scientific accuracy, and clean spacing.

## Workflow 2: Complete Vectorization & Canva-Ready Ungrouped Export (`.pptx` at 600 DPI)

Whenever the user asks to **vectorize** a generated figure, **restyle a published PDF figure**, or make a figure **editable in Canva**:

1. **Primary Canva Format — 100% Ungrouped `.pptx` (`python-pptx`):**
   - **Why `.pptx` instead of `.pdf` for Canva:** Canva's PDF importer clusters nearby vector paths into locked blocks even when the PDF has zero internal groups. Uploading a **`.pptx`** preserves **every single text box, vector shape, and image object as 100% separate and ungrouped**.
   - **Slide setup:** Widescreen 16:9 (`13.333 × 7.5 in`), blank layout, pure white `#FFFFFF` background (or proportional portrait/landscape size matching the multi-panel figure).
   - **All typography (`add_textbox`):** Native editable PowerPoint text (`Arial`, `word_wrap = True`, mixed italic runs for species/genes).
   - **All geometric, tabular, and schematic elements (`add_shape` / `add_connector`):** Native `.pptx` vector shapes with PowerPoint's default theme drop shadow stripped (`<a:effectLst/>` in `spPr` AND `<a:effectRef idx="0"/>` inside `<p:style>`).
   - **Organic illustrations, EVERY mini-icon instance, and curved arrows (`add_picture` at 600 DPI):** Vectorize each icon first (pure SVG vector primitives or 4× smooth Bézier paths), render to a tightly cropped **600 DPI transparent PNG** (`pdftocairo -png -r 600 -transp`), and insert each instance individually via `add_picture`.
2. **Restyling Empirical PDF Charts WITHOUT Raw CSV/RDS Data (Zero Placeholders Rule):**
   - **Do NOT leave empty placeholder boxes** and **never fabricate fake synthetic points or slopes**.
   - Extract the real empirical plot panels directly from the source PDF at high resolution (`pdftoppm -png -r 240` to `600`, yielding `>= 1800 px` wide per panel), crop cleanly, and apply **HSV/RGB chroma-preserving programmatic recoloring** (`numpy` + `PIL`) to remap focal hues into Deep Nature Crimson `#B81D24` / Ocean-to-Navy Blue `#4BA1D4`–`#0F2B4C`, keeping `#FFFFFF` backgrounds, confidence ribbons, and `#1A1A1A` axes 100% intact.
3. **Companion Formats (when requested):** Flat layered `.svg` (Inkscape/Illustrator/Figma) or merged vector `.pdf` (`libreoffice --headless --convert-to pdf` + `pypdf.PdfWriter`).
4. **Mandatory Visual Audit:** Convert `.pptx` → PDF → PNG (`pdftoppm -png -r 150`) and inspect visually before delivering to verify zero blurriness, zero drop shadows, zero stray crop edges, and clean text alignment.

## Workflow 3: Statistical Charts (Python `matplotlib` and R `ggplot2`)

When raw CSV/TSV/RDS data tables ARE provided, render real data charts programmatically at **600 DPI** (and vector PDF/SVG when requested). When raw tables are NOT provided and the source figure is a PDF, use Workflow 2 Step 2 (High-DPI Extraction & Chroma-Preserving Recoloring).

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

1. **Format & Surface:** Generate **6 cohesive vertical slides (`aspect_ratio: "4:5"`)** via `image_gen:generate_image` on the signature **warm cream paper background (`#F5F2EB`)** with subtle warm olive-beige accents (`#DFDCCB`), Deep Nature Crimson (`#B81D24`), and 3-step Sky-to-Navy Blue (`#4BA1D4` → `#0072B2` → `#0F2B4C`), zero `©nature` watermark, zero orange.
2. **Narrative Arc (6 Slides):**
   - **Slide 1 (Cover / Hook `1/6`):** Crisp uppercase kicker + bold curiosity-driven question/headline + 1-line subtitle + centerpiece organic biological illustration + minimal `Deslize → 1/6` cue.
   - **Slide 2 (Study Design / Map `2/6`):** Visual overview of cohorts, models, platforms, or experimental conditions arranged cleanly without heavy UI boxes.
   - **Slide 3 (Core Finding 1 `3/6`):** First headline discovery illustrated with organic biological waves, cells, or comparative schematics.
   - **Slide 4 (Core Finding 2 `4/6`):** Second headline discovery (e.g., mechanistic contrast or biological caveat/control).
   - **Slide 5 (Core Finding 3 / Big Picture `5/6`):** Integrative synthesis (e.g., multi-omic layers, pan-pathogen atlas, or translational framework).
   - **Slide 6 (Open Science + CTA `6/6`):** Open repositories/apps, academic credit, and a clean bottom olive-beige CTA strip (save / share / comment).
3. **Typography & Language:** Write slide text in the user's requested language (Brazilian Portuguese by default when prompted in Portuguese) with strict attention to accents, concise scannable copy, and generous cream margins.
4. **Companion Caption:** Always include a ready-to-copy outreach caption (hook, 3 concise takeaways, full article reference/link, engagement CTA, and targeted hashtags) right below the slides.

## Workflow 5: Animated Scientific Explainer Videos (Short `9:16` & Long-Form `16:9`)

When the user asks for an **animated scientific explainer video** — either a **short vertical video** (Shorts / Reels / TikTok, ~60–90s) or a **longer horizontal explainer** (YouTube / conference / lab video, ~2–8 min):

1. **Standalone Code-Driven Motion Graphics (NEVER Paste Carousel Slides):**
   - Build **100% custom programmatic vector/canvas animations** (Python `PIL`/`numpy`/`cv2` + `ffmpeg` H.264/AAC, or HTML/CSS/JS Canvas) on the warm archival cream background (`#F5F2EB`) with Deep Nature Crimson (`#B81D24`), Sky-to-Navy Blue (`#4BA1D4` → `#0072B2` → `#0F2B4C`), and warm olive-beige (`#DFDCCB`) accents — **no `©nature` watermark, no orange, and never embed static carousel slides inside the video frame**.
   - Combine crisp editorial typography (`Liberation Serif` bold display titles + `Liberation Sans` labels), **600 DPI transparent vector sprites** (organisms, organs, pathogens, icons), and live data-driven visual metaphors synchronized to the spoken script:
     - Rotating 3D-projected DNA/molecular helices and flowing cell particles
     - Sliding experimental tracks and live biological clocks/timelines
     - Physics-based scatter-to-network cluster morphs and sweeping radial gauges
     - Live multi-wave oscilloscopes contrasting synchronized vs. diverging responses across thresholds
     - Isometric multi-omic layer stacks and animated metric bars / methodological alert reveals
     - Clean open-science repository cards and closing CTA
2. **Format & Pacing Modes:**
   - **Short Vertical Explainer (`9:16`, `1080×1920`, `30 fps`, ~60–90s):** 5–6 punchy scenes (~10–18s each) following a tight hook → design → 2–3 core findings → open-science CTA arc, with a top crimson progress bar, scene counter (`1/6`), and bottom dark-navy caption pill.
   - **Long-Form Horizontal Explainer (`16:9`, `1920×1080`, `30 fps`, ~2–8 min):** 8–15 deeper chapters (~15–35s each) using two-column magazine layouts (animated schematic/plot on the left or center + clean editorial callouts/takeaways on the right), chapter transition cards, and a clean lower-third caption bar.
3. **Narration & Audio Engineering Pipeline:**
   - Write a conversational, NotebookLM-style scientific narration script in the user's language (Brazilian Portuguese `pt-BR` by default when requested in Portuguese), split cleanly per scene.
   - Generate voice segments via `text_to_speech:generate_speech`, strip silences/pauses (`ffmpeg silenceremove`), apply crisp natural pacing (`atempo=1.05–1.08`), normalize to broadcast loudness (`loudnorm=I=-16`), and mix with a subtle warm harmonic ambient bed (`-28 dB`).
   - Record exact per-scene audio durations (`durations.json`) and lock every scene transition, animation beat, and caption timestamp directly to those durations.
4. **Dynamic Synchronized Captions:**
   - Render high-contrast dark navy (`#0F2B4C`) caption pills/bars with **word-by-word Deep Crimson (`#B81D24`) highlight** synced to the spoken narration so the video stays clear even on mute.
5. **Mandatory Visual Audit Before Delivery:**
   - Extract representative keyframe PNGs across scenes via `ffmpeg` (especially text-dense, multi-layer, or wide-label scenes) and inspect them with `view_file` to verify zero clipped labels, zero overlapping text, and crisp margins before presenting the final `.mp4` via `google:show_file`.

## Workflow 6: Minimalist *Nature* Editorial Slide Decks (`.pptx` + PDF)

When the user asks for a **scientific presentation / slide deck** in the *Nature News & Views* style:

1. **Configurable Deck Parameters (Clarify When Unspecified):**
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
2. **Minimalist *Nature* Magazine Design System (ZERO Boxed Cards, ZERO Generic Bullet Lists):**
   - **Canvas & Bookends:** Widescreen 16:9 (`13.333 × 7.5 in`), warm archival cream (`#F5F2EB`) interior slides with dark archival navy (`#0F2B4C`) cover (full-bleed illustration with soft left gradient scrim), section dividers, closing takeaways, and final references bookend.
   - **Zero rounded beige cards or heavy borders:** Structure every interior slide with thin warm hairline rules (`#C8C2B4`, `0.6–0.75 pt`), crisp `2.5–3 pt` vertical/top accent bars (Deep Crimson `#B81D24`, Ocean Blue `#0072B2`, Deep Navy `#0F2B4C`), academic **booktabs tables** (heavy top/bottom navy rules, thin horizontal hairlines, zero vertical gridlines), and generous cream whitespace.
   - **Zero generic bullet lists:** Replace bullets with numbered editorial blocks (`01`, `02`, `03`), left-accented layer strips, hairline-separated contrast columns, and oversized `Georgia` serif hero stats.
   - **Refined Editorial Typography:** `Georgia` bold for single-line display titles & hero metrics + `Arial` clean neo-grotesque for kickers, body, labels, and footers (minimum `10.5 pt` footer on `13.333 in` canvas; strip all default PowerPoint shadows).
   - **Seamless Unboxed Illustrations:** Feather the outer 6% edge of generated cream illustrations and softly pull near-background pixels to exact `#F5F2EB` so artwork floats directly on the archival paper with zero rectangular cutouts.
3. **Validation, Delivery & Mandatory Post-Generation Canva Offer:**
   - Call `ensure_notes_master_id_lst(prs)` before `prs.save()` (Keynote compatibility), validate with `validate_pptx.py` (**0 errors**, grounded speaker notes with `Sources:` line), visually inspect the contact sheet and dense slides via `render_deck.py` + `view_file`, and deliver **both** the editable `.pptx` and presentation-ready `.pdf` via `google:show_file`.
   - **Always ask the user after delivering the deck:** whether they would like to **vectorize any generated figures/illustrations into 100% editable ungrouped assets (600 DPI `.pptx` / vector `.pdf`) ready to open and edit in Canva** (via Workflow 2).

## Visual Verification Checklist

- [ ] New Graphical Abstracts default to **organic *Nature News & Views* scientific illustrations** (no boxed cards, no `©nature` watermarks) unless editable `.pptx`/Canva is requested.
- [ ] Outreach carousels use **4:5 portrait**, **warm cream (`#F5F2EB`)**, unified 6-slide narrative arc, crisp local-language accents, and a companion ready-to-paste caption.
- [ ] Animated explainer videos (`9:16` Shorts or `16:9` long-form) use **100% standalone code-driven vector animations on `#F5F2EB`** (never pasted carousel slides), silence-removed narration with subtle ambient bed, word-highlighted captions, and keyframe visual audit.
- [ ] Minimalist *Nature* slide decks use **zero rounded beige boxes and zero generic bullets**, hairline magazine grids, `Georgia` + `Arial`, custom 600 DPI *Nature* charts, seamlessly blended illustrations, 0 validation errors, `.pptx` + `.pdf` delivery, and a post-delivery Canva vectorization offer.
- [ ] Palette uses **Deep Nature Crimson (`#B81D24`)** + **Sky-to-Navy Blue (`#4BA1D4` → `#0072B2` → `#0F2B4C`)** + cool greys (no orange unless requested).
- [ ] Editable `.pptx` exports use 600 DPI vector-rendered icons, zero drop shadows (`<a:effectLst/>` AND `<a:effectRef idx="0"/>`), and high-DPI chroma-recolored empirical plots with zero placeholders.
- [ ] Species names, gene symbols, and *P*-values are italicized cleanly, with zero overlapping labels.
