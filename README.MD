# The Witcher — Omarchy Theme

A dark [Omarchy](https://omarchy.org/) theme inspired by the world of *The Witcher* — Kaer Morhen twilight slate, Wolf School steel, Igni ember gold, and Blood & Wine crimson.

![The Witcher Theme Preview](preview.png)

## Installation

### Via Omarchy CLI

```bash
omarchy theme install https://github.com/roningamer47-dot/omarchy-the-witcher-theme.git
```

Or once listed on [themes.omarchy.org](https://themes.omarchy.org):

```bash
omarchy theme install the-witcher
```

### Manual Installation

```bash
git clone https://github.com/roningamer47-dot/omarchy-the-witcher-theme.git ~/.config/omarchy/themes/the-witcher
omarchy theme set the-witcher
```

## Theme Details

- **Mode:** Dark
- **Icons:** `Yaru-red` (via `icons.theme`)
- **Active Window Border:** 45° gradient from Igni Ember Gold (`#d49b3e`) to Blood & Wine Crimson (`#a63d38`)
- **Wallpapers:** 6 custom dark wallpapers (1376×768) in `backgrounds/` (Geralt, Ciri, Triss, Yennefer, Jaskier)

## Color Palette

| Role | Hex | Inspiration |
|---|---|---|
| `background` | `#13161b` | Kaer Morhen night slate |
| `dark_background` | `#0f1216` | Deep shadow |
| `darker_background` | `#0a0c0f` | Obsidian leather |
| `lighter_background` | `#1d2229` | Weathered stone |
| `foreground` | `#dcd5c9` | Weathered parchment |
| `bright_foreground` | `#efe9dd` | Geralt's silver-ash |
| `dark_foreground` | `#70747d` | Steel ash |
| `accent` | `#d49b3e` | Igni ember gold |
| `selection` | `#323944` | Wolf medallion steel |
| `red` | `#b8433e` | Blood & Wine crimson |
| `orange` | `#cf773b` | Igni flame |
| `yellow` | `#d49b3e` | Quen / Ember gold |
| `green` | `#789962` | Alchemy & Swallow herb |
| `cyan` | `#689ca6` | Aard frost |
| `blue` | `#6484a8` | Yrden / Skellige sea |
| `magenta` | `#9e6b99` | Axii / Yennefer violet |
| `brown` | `#7a5338` | Witcher leather |

## Included Files

- `colors.toml` — Complete Omarchy color palette (used by Omarchy to theme terminals, bar, Neovim, Helix, btop, Chromium, and Hyprland borders)
- `icons.theme` — Icon theme (`Yaru-red`)
- `backgrounds/` — 6 desktop wallpapers:
  - `geralt-kaer-morhen.jpg` — Geralt overlooking Kaer Morhen
  - `geralt-velen-ruins.jpg` — Geralt in rain-slicked Velen ruins
  - `ciri-elder-blood.jpg` — Ciri channeling Elder Blood
  - `triss-novigrad.jpg` — Triss Merigold over Novigrad
  - `yennefer-skellige.jpg` — Yennefer on the cliffs of Skellige
  - `jaskier-oxenfurt.jpg` — Jaskier the bard in Oxenfurt
