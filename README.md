# Nature News & Views Style — AI Skill & Visual Design System

[![Live Interactive Guide](https://img.shields.io/badge/Live_Guide-wapsyed.github.io-B81D24?style=flat-square)](https://wapsyed.github.io/nature-news-and-views-style/)
[![Vector PDF](https://img.shields.io/badge/Booklet-4--Page_Pure--Vector_PDF-0F2B4C?style=flat-square)](https://wapsyed.github.io/nature-news-and-views-style/assets/Nature_News_and_Views_Design_System.pdf)
[![Skill ZIP](https://img.shields.io/badge/Google_Gemini-Skill_.zip-0072B2?style=flat-square)](https://wapsyed.github.io/nature-news-and-views-style/assets/nature-news-and-views-style-skill.zip)

A publication-grade scientific editorial design system and installable AI Agent Skill (`SKILL.md` + 15 curated visual reference plates) reproducing the restrained, high-clarity visual grammar of *Nature News & Views* and *Nature Graphics*.

**Live Interactive Guide & Nature ColorBrewer:** [https://wapsyed.github.io/nature-news-and-views-style/](https://wapsyed.github.io/nature-news-and-views-style/)

---

## 6 Built-In Workflows

| Code | Workflow | Output & Key Guarantees |
| :--- | :--- | :--- |
| **`W1`** | **Organic Scientific Illustrations & Graphical Abstracts** *(Default)* | Matte airbrush biological art, delicate darker ink outlines, flowing arrows, pure white `#FFFFFF` canvas, zero UI card boxes, zero `©nature` watermarks. Asks on first interaction: `E1` non-editable PNG only *(Recommended)* vs. `E2` PNG + Canva editable bundle (`100% pure-vector .pdf` + `100% ungrouped .pptx`). |
| **`W2`** | **Canva-Ready Editable Bundle (`100% Pure-Vector .pdf` + `100% Ungrouped .pptx`)** | ALWAYS delivers BOTH: (1) **100% pure-vector `.pdf`** with ZERO embedded PNGs/rasters (every text label, arrow, chart, AND biological illustration/shading layer built as native vector paths editable in Canva/Illustrator; verified via `pdfimages -list`); (2) **100% ungrouped `.pptx`** companion (native Arial/Georgia text, shadow-free shapes, 600 DPI individual transparent vector-rendered assets). |
| **`W3`** | **Statistical Data Charts (Python & R)** | 600 DPI PNG (`E1`) or 600 DPI PNG + 100% pure-vector `.pdf` (`pdf.fonttype = 42` / `cairo_pdf`) + 100% ungrouped `.pptx` (`E2`) from real CSV/TSV/RDS data across 9 signature chart archetypes (`C1–C9`). |
| **`W4`** | **4:5 Scientific Outreach Carousels (Instagram / LinkedIn)** | 6 cohesive `4:5` vertical slides on warm cream (`#F5F2EB`) with olive-beige (`#DFDCCB`) accents + ready-to-paste social caption and hashtags; when `E2` is selected, also delivers a 6-page **100% pure-vector `.pdf`** (0 embedded PNGs) + 6-slide **100% ungrouped `4:5` `.pptx`** for Canva. |
| **`W5`** | **Animated Scientific Explainer Videos (`9:16` Shorts & `16:9` Explainers)** | 100% standalone code-driven vector/canvas motion graphics on warm cream (`#F5F2EB`) (never pasted carousel slides), silence-removed narration with subtle ambient bed (`-28 dB`), and dark-navy (`#0F2B4C`) captions with word-by-word Deep Crimson (`#B81D24`) highlight. |
| **`W6`** | **Minimalist *Nature* Editorial Slide Decks (`.pptx` + PDF)** | Widescreen 16:9 archival cream (`#F5F2EB`) interiors + dark navy (`#0F2B4C`) bookends, zero rounded beige boxes & zero generic bullets, pure `#C8C2B4` hairline grids, booktabs tables, `Georgia` + `Arial`, custom 600 DPI `matplotlib` charts, seamlessly feathered illustrations, grounded speaker notes, and post-delivery Canva vectorization offer (`W2`). |

---

## Preferred Editorial Palette (Colorblind-Safe, No Orange)

| Role | Name | HEX |
| :--- | :--- | :--- |
| Primary Focal | Deep Nature Crimson | `#B81D24` / `#961720` |
| 3-Step Blue (1 → 3) | Sky → Ocean → Deep Navy | `#4BA1D4` → `#0072B2` → `#0F2B4C` |
| Tertiary (ncRNAs) | Muted Lavender / Plum | `#AE7EB8` |
| Neutral Baselines | 3-Step Cool Grey | `#DCE2E8` · `#B9C3CE` · `#8A99A8` |
| Surfaces | Pure White / Warm Cream | `#FFFFFF` (manuscripts) · `#F5F2EB` (`W4` carousels, `W5` videos & `W6` slide decks) |
| Structural Ink & Hairlines | Deep Charcoal / Warm Rule | `#1A1A1A` · `#525C68` · `#C8C2B4` |

Evaluate all 8 palettes live across 4 real Python `matplotlib` pure-vector templates (with Deuteranopia / Protanopia / Tritanopia / Grayscale simulation) at the [**Nature ColorBrewer**](https://wapsyed.github.io/nature-news-and-views-style/).

---

## Quick Installation

- **Google Gemini (Zero Download — Recommended):** Copy [`GEMINI_GEM_INSTRUCTIONS.md`](GEMINI_GEM_INSTRUCTIONS.md) (or click **Copy Gemini Gem Prompt** on the [live site](https://wapsyed.github.io/nature-news-and-views-style/)) and paste it once into a new Gemini Gem. The prompt instructs Gemini to load `SKILL.md` and the 15 reference plates straight from this GitHub repository — no `.zip` download required.
- **Antigravity / Claude Code / Codex (`SKILL.md`):** Clone this repository directly into your agent's `skills/` directory:
  ```bash
  git clone https://github.com/wapsyed/nature-news-and-views-style.git ~/.agents/skills/nature-news-and-views-style
  ```
- **Offline Skill Bundle (Optional):** Download [`nature-news-and-views-style-skill.zip`](https://wapsyed.github.io/nature-news-and-views-style/assets/nature-news-and-views-style-skill.zip).
- **Using ChatGPT, Claude, Imagen, or Midjourney without installing a skill:** Open the **Prompt for Any AI** drawer on the [live site](https://wapsyed.github.io/nature-news-and-views-style/) to generate a self-contained prompt for figures, carousels, animated videos, or minimalist editorial slide decks.

---

## Repository Contents

- [`SKILL.md`](SKILL.md) — Complete agent skill specification (Workflows 1–6)
- [`GEMINI_GEM_INSTRUCTIONS.md`](GEMINI_GEM_INSTRUCTIONS.md) — Ready-to-paste Google Gemini Gem prompt with GitHub auto-load & adaptive `grill-me`
- [`references/`](references/) — 15 curated editorial reference plates
- [`index.html`](index.html) — Interactive 3-tab Visual Guide, Nature ColorBrewer & Prompt Builder
- [`assets/Nature_News_and_Views_Design_System.pdf`](assets/Nature_News_and_Views_Design_System.pdf) — 4-page A4 Landscape **100% pure-vector PDF** (0 raster images — editable in Canva & Illustrator)
- [`assets/svg/`](assets/svg/) & [`assets/nature-nv-vector-kit.zip`](assets/nature-nv-vector-kit.zip) — 9 standalone pure-vector chart SVGs (`C1–C9`)
- [`assets/colorbrewer/`](assets/colorbrewer/) — Python `matplotlib` generator script + 4 pure-vector ColorBrewer templates

---

Part of [**wapsyed public projects**](https://wapsyed.github.io/).
