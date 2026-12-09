<div align="center">

# Ἑλλάς · Эллада (Ellada)

**Экосистема сверхлёгких десктоп-приложений в эстетике Fluid Liquid Glass 2.0 — Rust, Tauri v2 и перцептивный дизайн OKLCH.**

[![Эпоха](https://img.shields.io/badge/Эпоха-Олимпиада_I_·_Гекатомбеон-7ba7f0?style=flat-square)](CALENDAR.md)
[![Флагман](https://img.shields.io/badge/project__alpha-α_0.0.0.1_«Исток»-2a8cf0?style=flat-square)](https://github.com/Moonishe/project_alpha)
[![License: MIT](https://img.shields.io/badge/license-MIT-52b788?style=flat-square)](https://github.com/Moonishe/project_alpha/blob/main/LICENSE)

[English](README.md) · **Русский** · [Аттический календарь версий](CALENDAR.md)

<br>

<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/project_alpha_light.webp">
  <img src="docs/screenshots/project_alpha_dark.webp" alt="project_alpha α 0.0.0.1 — Fluid Liquid Glass 2.0">
</picture>

</div>

---

## Внешний вид — `project_alpha` (`α 0.0.0.1` «Исток»)

<div align="center">
<table>
<tr>
<td><img src="docs/screenshots/project_alpha_lookup.webp" alt="Интерактивная стеклянная панель поиска Wikipedia и GitHub"></td>
<td><img src="docs/screenshots/project_alpha_settings.webp" alt="Настройки приватности и Режим призрака"></td>
</tr>
</table>
</div>

## Проекты экосистемы

| Проект | Назначение | Эпоха / Версия | Стек | Репозиторий |
| :--- | :--- | :--- | :--- | :--- |
| **[`project_alpha`](https://github.com/Moonishe/project_alpha)** | Сверхлёгкий десктоп-клиент Telegram (~70 МБ RAM, ~5 МБ в трее) с Fluid Liquid Glass 2.0, Adaptive Gradient 2.0, «Режимом призрака» и подписанными обновлениями в боковом меню | **α `0.0.0.1` — «Исток»** (`0.0.1-alpha.1`) | Rust · Tauri v2 · Svelte 5 · grammers | [`Moonishe/project_alpha`](https://github.com/Moonishe/project_alpha) |

## Принципы Эллады

- **Fluid Liquid Glass 2.0**: оптические стеклянные поверхности, единый язык анимаций прогресса с коротким завершающим бликом, компактная стеклянная палитра цветов и полный паритет `reduced-motion` / `eco` / `bg-idle`.
- **Adaptive Gradient 2.0 (OKLCH)**: математическая калибровка контраста WCAG (`≥ 4.5:1`) на всей кривой градиента и непрерывных интервалах прозрачного фона, генерация пар под светлую и тёмную темы.
- **Аттический календарь эпох**: символическое летоисчисление релизов от начала альфа-эры — **`Олимпиада I · Гекатомбеон · Версия α 0.0.0.1 — «Исток»`** ([CALENDAR.md](CALENDAR.md)).
- **Минимум RAM**: системный WebView + компактное ядро на Rust без Electron, TDLib и Qt, с активным освобождением памяти в фоне.

## Клонирование вместе с сабмодулями

```bash
git clone --recurse-submodules https://github.com/Moonishe/Ellada.git
```

Чтобы обновить `project_alpha` внутри уже клонированной Эллады:

```bash
git submodule update --init --remote project_alpha
```
