# Ellada Attic Calendar & Versioning Convention

> **Ολυμπιὰς Αʹ · Ἑκατομβαιών — Версия α `0.0.0.1` («Исток»)**

Ellada combines **symbolic Ancient Greek Attic calendar eras** for human-facing release storytelling with **strict 3-segment SemVer** for Cargo, npm, Git tags, and `tauri-plugin-updater`.

## Dual Version Identity

| Layer | Initial Value | Purpose |
| :--- | :--- | :--- |
| **Display Version** | `α 0.0.0.1` («Исток») | UI badges, Sidebar Updater, «Что нового», release storytelling |
| **Attic Calendar Era** | `Олимпиада I · Гекатомбеон` (`Ὀλυμπιὰς Αʹ · Ἑκατομβαιών`) | Symbolic beginning of the Alpha era (Hecatombaeon is the 1st month of the Attic calendar) |
| **Machine SemVer** | `0.0.1-alpha.1` | `package.json`, `Cargo.toml`, `tauri.conf.json`, Git tag `v0.0.1-alpha.1`, `latest.json` |

## Ordering Guarantee

Standard SemVer guarantees monotonic upgrades across channels:

```text
0.0.1-alpha.1 (α 0.0.0.1) < 0.0.1-alpha.2 (α 0.0.0.2) < 0.0.1-alpha.10 (α 0.0.0.10) < 0.0.1 (Stable)
```

## Attic Calendar Sequence (Olympiad I)

1. **Гекатомбеон** (*Ἑκατομβαιών*) — `α 0.0.0.1` «Исток» (Foundations: Fluid Liquid Glass 2.0, Adaptive Gradient 2.0, Signed Sidebar Updater)
2. **Метагитнион** (*Μεταγειτνιών*) — Upcoming alpha milestones
3. **Боэдромион** (*Βοηδρομιών*) — Upcoming alpha milestones
4. **Пианепсион** (*Πυανεψιών*) — Upcoming alpha milestones
5. **Мемактерион** (*Μαιμακτηριών*) — Upcoming alpha milestones
6. **Посидеон** (*Ποσειδεών*) — Upcoming alpha milestones
7. **Гамелион** (*Γαμηλιών*) — Upcoming beta/stabilization milestones
8. **Антестерион** (*Ἀνθεστηριών*) — Upcoming release candidates
9. **Элафеболион** (*Ἐλαφηβολιών*) — First Olympiad stable release
