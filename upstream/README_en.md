# Qure-Style-SVG

[English](README_en.md) · [简体中文](README.md)

A Qure-style SVG icon pack containing **3,032 SVGs**: **2,219 common icons**, **271 rectangular flags**, **271 square flags**, and **271 circular flags**, standardized to a **144 × 144** canvas. **All rounded corners across every icon strictly use iOS continuous-curvature squircles (smooth Bézier curvature, `smoothing = 85%`) — plain `<rect rx>` or naive circular-arc corners are strictly forbidden.** Pull requests (**PRs**) following the [Icon Drawing Rules](Other/%E5%9B%BE%E6%A0%87%E7%BB%98%E7%94%BB%E8%A7%84%E5%88%99.md) are welcome.

**[Open the Icon Preview Site →](https://aaandkk.github.io/qure/)**

Search, preview, download, and copy icon links on the preview site.

---

## 🔮 Icon Pack Subscription

<img src="https://avatars.githubusercontent.com/u/149130188?v=4" width="60" height="60" alt="aaANDkk's GitHub Avatar" style="border-radius: 80%;">

**Qure-Style-SVG** · 3,032 icons · Author: [aaANDkk](https://github.com/aaANDkk)

Copy the subscription link below and add it to apps or tools that support JSON icon collections and SVG vector images:

```text
https://raw.githubusercontent.com/aaANDkk/Qure_Style_SVG/main/Other/Qure-Style-SVG.json
```

> [!NOTE]
> All images in the manifest are in SVG vector format; the application must support both JSON icon collections and SVG images. Apps that only support PNG cannot load this icon pack directly.

---

## 🎨 Icon Preview

### Common Icons · 60 Selected Icons

Network utilities, system tools, AI, streaming, social platforms, and everyday services. Browse the full collection on the [preview site](https://aaandkk.github.io/qure/).

[![60 selected Qure-style common SVG icons](docs/assets/common-preview.svg)](https://aaandkk.github.io/qure/)

### Regional Flags · 30 Selected Regions

A preview of commonly used rectangular, square, and circular flags. Browse the full collection on the [preview site](https://aaandkk.github.io/qure/).

[![30 selected Qure-style regional flag SVG icons](docs/assets/flags-preview.svg)](https://aaandkk.github.io/qure/)

---

## 🔗 Using Individual Icons

Find an icon on the [preview site](https://aaandkk.github.io/qure/) and copy its URL, or use the raw file URLs below (filenames are case-sensitive):

- **Common Icon Example**:
  ```text
  https://raw.githubusercontent.com/aaANDkk/Qure_Style_SVG/main/icon/svg/common/ChatGPT.svg
  ```

- **Rectangular Flag Example**:
  ```text
  https://raw.githubusercontent.com/aaANDkk/Qure_Style_SVG/main/icon/svg/flag/Japan.svg
  ```

- **Square Flag Example**:
  ```text
  https://raw.githubusercontent.com/aaANDkk/Qure_Style_SVG/main/icon/svg/flag/Square_Japan.svg
  ```

- **Circular Flag Example**:
  ```text
  https://raw.githubusercontent.com/aaANDkk/Qure_Style_SVG/main/icon/svg/flag/Circle_Japan.svg
  ```

---

## 📁 Directory Structure

| Directory / File | Description |
| :--- | :--- |
| [`icon/svg/common/`](icon/svg/common/) | Common SVG source files |
| [`icon/svg/flag/`](icon/svg/flag/) | Regional & organization flag SVG source files (rectangular, `Square_` square & `Circle_` circular variants) |
| [`docs/assets/`](docs/assets/) | Selected SVG preview images |
| [`Other/Qure-Style-SVG.json`](Other/Qure-Style-SVG.json) | Icon pack manifest |
| [`Other/图标绘画规则.md`](Other/%E5%9B%BE%E6%A0%87%E7%BB%98%E7%94%BB%E8%A7%84%E5%88%99.md) | Icon design rules, continuous-curvature corner iron rule & SVG red lines |
| [`scripts/build_icon_pack.py`](scripts/build_icon_pack.py) | Icon pack JSON manifest generator & validator script |
| [`licenses/`](licenses/) | Third-party license texts |

---

## 📐 Design Iron Rules (Required for PRs)

1. **Universal iOS Continuous-Curvature Rounded Corners (Iron Rule)**: Every rounded corner across **all icons** in this repository (tiles, cards, houses, frames, polygonal corners, etc.) MUST use **iOS continuous-curvature squircle curves (G2 zero-curvature entry, `smoothing = 85%`, `c ... a ... c` construction)**. Plain `<rect rx="..." ry="..." />` (excluding pure pills/circles), naive circular-arc `A` corner fillets, and single-cubic circular approximations (`k ≈ 0.552`) are strictly forbidden.
2. **Standard Canvas & Safe Margin**: Every SVG uses `viewBox="0 0 144 144" width="144" height="144"` with a uniform `2px` safe margin and optically centered visual weight.
3. **Pure Vector, Cross-Engine Anti-Aliasing**: Never use `<mask>`, `<filter>`, `<style>`, `mix-blend-mode`, `<image>`, or `<text>`, ensuring crisp rendering across Flutter (`flutter_svg` / `vector_graphics`) and modern browsers.

See [`Other/图标绘画规则.md`](Other/%E5%9B%BE%E6%A0%87%E7%BB%98%E7%94%BB%E8%A7%84%E5%88%99.md) for exact formulas, palettes, and validation checklists.

> [!TIP]
> All icon source files use SVG. Visit the [preview site](https://aaandkk.github.io/qure/) for the complete collection.

---

## 💕 Acknowledgements & Usage Notes

- [Koolson / Qure](https://github.com/Koolson/Qure): Icon style and vector redraw references for parts of icons.
- [flag-icons](https://github.com/lipis/flag-icons), [circle-flags](https://github.com/HatScripts/circle-flags), [LobeHub Icons](https://github.com/lobehub/lobe-icons), [Simple Icons](https://github.com/simple-icons/simple-icons), etc.: Sources for certain geometric silhouettes and brand materials.

This project is an unofficial curated and stylized SVG icon set and is not affiliated with the official Qure project. Brand names and logos belong to their respective owners; please follow their original licenses and usage requirements. The Qure reference and redrawn portions retain the original author's attribution and are intended for study and exchange as requested by the original project, not for commercial profit. For detailed sources and licenses, see [Third-Party Notices](THIRD_PARTY_NOTICES.md).
