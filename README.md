<div align="center">

# Ἑλλάς · Ellada

**Fluid Liquid Glass 2.0 desktop ecosystem — lightweight native software crafted with Rust, Tauri v2, and perceptual OKLCH design.**

[![Era](https://img.shields.io/badge/Era-Olympiad_I_·_Hecatombaeon-7ba7f0?style=flat-square)](CALENDAR.md)
[![Flagship](https://img.shields.io/badge/project__alpha-α_0.0.0.1_«Исток»-2a8cf0?style=flat-square)](https://github.com/Moonishe/project_alpha)
[![License: MIT](https://img.shields.io/badge/license-MIT-52b788?style=flat-square)](https://github.com/Moonishe/project_alpha/blob/main/LICENSE)

**English** · [Русский](README.ru.md) · [Attic Calendar & Versioning](CALENDAR.md)

</div>

---

## Ecosystem Projects

| Project | Role | Era / Version | Stack | Repository |
| :--- | :--- | :--- | :--- | :--- |
| **[`project_alpha`](https://github.com/Moonishe/project_alpha)** | Ultralight Telegram desktop client (~70 MB RAM, ~5 MB in tray) with Fluid Liquid Glass 2.0, Adaptive Gradient 2.0, Ghost Mode, and signed Tauri v2 updates | **α `0.0.0.1` — «Исток»** (`0.0.1-alpha.1`) | Rust · Tauri v2 · Svelte 5 · grammers | [`Moonishe/project_alpha`](https://github.com/Moonishe/project_alpha) |

## Design & Engineering Pillars

- **Fluid Liquid Glass 2.0**: Refractive optical surfaces, specular contours, theme-adaptive glass layers, and strict `reduced-motion` / `eco` / `bg-idle` parity.
- **Adaptive Gradient 2.0 (OKLCH)**: Continuous-backdrop WCAG contrast calibration (`≥ 4.5:1`), automatic dark/light theme partners, and contrast-bounded local backing over arbitrary content.
- **Ellada Visual Heritage**: Articulated ancient-inspired iconography, Greek-to-system-locale Welcome glass morph, and Attic Olympiad release eras ([CALENDAR.md](CALENDAR.md)).
- **Size & RAM First**: Native OS WebView + compact Rust core, bounded optics caches, SQLite statement trimming, and zero bundled Chromium/Electron overhead.

## Cloning with Submodules

```bash
git clone --recurse-submodules https://github.com/Moonishe/Ellada.git
```

To pull the latest `project_alpha` commit inside an existing checkout:

```bash
git submodule update --init --remote project_alpha
```
