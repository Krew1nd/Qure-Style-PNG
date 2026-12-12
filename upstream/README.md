# Qure-Style-SVG

[English](README_en.md) · [简体中文](README.md)

Qure 风格的 SVG 图标集，包含 **3034 个 SVG**：**2221 个通用图标**、**271 个矩形旗帜**、**271 个方形旗帜**、**271 个圆形旗帜**，统一为 **144 × 144** 画布，全库圆角均采用 G2 连续曲率贝塞尔曲线绘制。另附同款 **3034 张 288 × 288 PNG**，由 SVG 直接导出。

**[前往图标预览站 →](https://aaandkk.github.io/qure/)**

搜索、预览、下载图标及复制链接，可以访问预览网站快捷处理。

---

## 🔮 图标包订阅

<img src="https://avatars.githubusercontent.com/u/149130188?v=4" width="60" height="60" alt="aaANDkk 的 GitHub 头像" style="border-radius: 80%;">

**Qure-Style-SVG** · 3034 个图标 · 作者：[aaANDkk](https://github.com/aaANDkk)

复制下方订阅链接，添加到支持 JSON 图标集的应用或工具中：

**SVG 版**（矢量，客户端需支持 SVG）

```text
https://raw.githubusercontent.com/aaANDkk/Qure_Style_SVG/main/Other/Qure-Style-SVG.json
```

**PNG 版**（288 × 288，适配仅支持 PNG 的客户端）

```text
https://raw.githubusercontent.com/aaANDkk/Qure_Style_SVG/main/Other/Qure-Style-SVG-PNG.json
```

> [!NOTE]
> 两个清单的图标与顺序完全一致，仅图片格式不同：SVG 版需客户端支持矢量格式，PNG 版可直接用于只认位图的客户端。

---

## 🎨 图标预览

### 通用图标 · 精选 60 个

涵盖网络工具、系统功能、AI、流媒体、社交平台与常用服务。完整图标请前往[图标预览站](https://aaandkk.github.io/qure/)查看。

[![60 个精选 Qure 风格通用 SVG 图标](docs/assets/common-preview.svg)](https://aaandkk.github.io/qure/)

### 地区旗帜 · 精选 30 个

常用地区的矩形、方形与圆形旗帜预览。完整图标请前往[图标预览站](https://aaandkk.github.io/qure/)查看。

[![30 个精选 Qure 风格地区旗帜 SVG 图标](docs/assets/flags-preview.svg)](https://aaandkk.github.io/qure/)

---

## 📮 图标适配申请指南

如果在[图标预览站](https://aaandkk.github.io/qure/)中没有找到你需要的图标，欢迎 **[提交 Issue](https://github.com/aaANDkk/Qure_Style_SVG/issues/new)** 申请适配。

提交时请写明图标名称，并**至少提供以下内容之一**：

1. **参考图片**：上传清晰度可辨认的 **PNG / JPG** 图片即可（如有透明底高清 PNG 或官方 SVG 更佳）。
2. **品牌链接**：提供官网、应用商店页面、GitHub 仓库等链接（如有官方 Brand Kit / Press Kit 更佳）。
3. **详细说明**：若为自定义概念图标或有特定配色、构图想法，把你的需求描述清楚即可。

> [!NOTE]
> 提交前建议先在[图标预览站](https://aaandkk.github.io/qure/)和 [Issues](https://github.com/aaANDkk/Qure_Style_SVG/issues) 中搜索查重。如果仅丢下一句“求适配 XXX”、未附带任何图片/链接/有效说明，或提交内容过于草率，将不予处理。

---

## 📐 设计铁律（贡献 / PR 必读）

1. **全库 G2 连续曲率贝塞尔圆角（强制铁律）**：本仓库内**所有包含圆角几何的 icon**（不限矩形底板、卡片、房屋、窗格、图形折角等）均必须采用 **G2 连续曲率贝塞尔圆角（零曲率平滑切入，`smoothing = 85%`，`c ... a ... c` 结构）**，**严禁**使用普通 `<rect rx="..." ry="..." />`（胶囊/正圆除外）、纯圆弧 `A` 机械倒角或普通单段 `C`/`Q` 圆形近似圆角。
2. **统一画布与安全边距**：所有 SVG 统一 `viewBox="0 0 144 144" width="144" height="144"`，四周保留 `2px` 安全边距，主体视觉重量居中。
3. **纯矢量跨端零锯齿**：严禁使用 `<mask>`、`<filter>`、`<style>`、`<image>`、`<text>` 等在 Flutter（`flutter_svg` / `vector_graphics`）等引擎中会引发锯齿、发虚或失效的写法。

完整参数、色板与公式详见 [`docs/图标绘画规则.md`](docs/%E5%9B%BE%E6%A0%87%E7%BB%98%E7%94%BB%E8%A7%84%E5%88%99.md)。

---

## 📁 目录结构

| 目录 / 文件 | 说明 |
| :--- | :--- |
| [`icon/svg/common/`](icon/svg/common/) | 通用 SVG 图标源文件 |
| [`icon/svg/flag/`](icon/svg/flag/) | 地区与组织旗帜 SVG 源文件（含矩形、`Square_` 方形与 `Circle_` 圆形三套） |
| [`icon/png/`](icon/png/) | 由 SVG 导出的 PNG（288 × 288，透明底，目录结构与 `icon/svg/` 一致） |
| [`docs/assets/`](docs/assets/) | 精选 SVG 预览图 |
| [`docs/图标绘画规则.md`](docs/%E5%9B%BE%E6%A0%87%E7%BB%98%E7%94%BB%E8%A7%84%E5%88%99.md) | 图标设计规范、连续曲率圆角铁律与 SVG 红线 |
| [`Other/Qure-Style-SVG.json`](Other/Qure-Style-SVG.json) | SVG 版图标包清单 |
| [`Other/Qure-Style-SVG-PNG.json`](Other/Qure-Style-SVG-PNG.json) | PNG 版图标包清单 |
| [`scripts/build_icon_pack.py`](scripts/build_icon_pack.py) | SVG / PNG 两版清单的生成与校验脚本 |
| [`licenses/`](licenses/) | 第三方许可文本 |

> [!TIP]
> `icon/svg/` 是唯一源文件，`icon/png/` 全部由 SVG 直接栅格化导出（288 × 288）。

---

## 💕 鸣谢与使用说明

- [Koolson / Qure](https://github.com/Koolson/Qure)：图标风格与部分图标重绘参考。
- [flag-icons](https://github.com/lipis/flag-icons)、[circle-flags](https://github.com/HatScripts/circle-flags)、[LobeHub Icons](https://github.com/lobehub/lobe-icons)、[Simple Icons](https://github.com/simple-icons/simple-icons) 等：部分几何轮廓与品牌素材来源。

本项目为非官方整理与风格化 SVG 图标集，与 Qure 官方项目无隶属关系。品牌名称与标志归各自权利人所有；相关素材请遵循其原有许可及使用要求。Qure 参考与重绘部分保留原作者署名，按原项目要求用于学习交流，不用于商业盈利。详细来源和许可见 [第三方说明](THIRD_PARTY_NOTICES.md)。
