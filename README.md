# Celtic Scriptorium for Omarchy

An animated oil-painting theme pack for [Omarchy](https://omarchy.org) set inside an early-medieval Irish island monastery perched above the stormy North Atlantic. Includes **4 cohesive native 4K (`3840×2160`) oil-painting wallpapers** (3 mathematically seamless 4K ambient loops and 1 dramatic 4K lantern-ignition intro) unified under a contrast-verified Book-of-Kells mineral pigment palette.

> **[▶ View all four 4K animations side by side](https://crueber.github.io/omarchy-celtic-scriptorium-theme/)** *(or open [`docs/index.html`](docs/index.html) locally for full-resolution HTML5 playback, synced controls, and a live Omarchy desktop overlay)*

## Animations Side by Side

![All four Celtic Scriptorium 4K animations playing side by side](screenshots/animations-2x2.webp)

## Scenes

Double-click the desktop background (or press `Super + Ctrl + Space` / run `omarchy theme bg next`) to cycle smoothly across all four scenes of the island monastery:

| Wallpaper | Animation |
| --- | --- |
| [1. The Cliffside Scriptorium](backgrounds/1-cliffside-scriptorium.webp) | [Seamless 4K loop: flickering twin beeswax candles beside an open Celtic gospel and stormy emerald surf outside the stone window](backgrounds/loops/1-cliffside-scriptorium.mp4) |
| [2. The Illuminator's Workbench](backgrounds/2-pigment-workbench.webp) | [Seamless 4K loop: candle and carved stone tallow lamp flickering beside mineral pigment shells and Atlantic surf through the lancet arch](backgrounds/loops/2-pigment-workbench.mp4) |
| [3. The Beehive Cell Peat Hearth](backgrounds/3-peat-hearth-cell.webp) | [Seamless 4K loop: glowing peat flames and curling woodsmoke beneath a tripod cauldron with emerald swells past the open plank door](backgrounds/loops/3-peat-hearth-cell.mp4) |
| [4. The Storm-Swept Oratory Arch](backgrounds/4-oratory-lantern-arch.webp) | [4K intro: wrought-iron niche lantern and distant beehive cell doorways igniting warm amber above crashing Atlantic surf](backgrounds/intros/4-oratory-lantern-arch.mp4) |

## Gallery

![All four captioned scenes of Celtic Scriptorium for Omarchy](screenshots/celtic-scriptorium.webp)

## Desktop Preview

![Celtic Scriptorium desktop preview](preview.png)

## Use the theme

Install directly with Omarchy:

```bash
omarchy theme install https://github.com/crueber/omarchy-celtic-scriptorium-theme
omarchy theme set "Celtic Scriptorium"
```

Or install from a local clone:

```bash
git clone https://github.com/crueber/omarchy-celtic-scriptorium-theme.git
cd omarchy-celtic-scriptorium-theme
ln -sT "$PWD" ~/.config/omarchy/themes/celtic-scriptorium
omarchy theme set "Celtic Scriptorium"
```

Cycle scenes anytime by double-clicking the wallpaper, pressing `Super + Ctrl + Space`, or running `omarchy theme bg next`. Ensure animated intros are enabled with `omarchy theme bg intro enable`.

## Palette

The [palette](colors.toml) draws directly from insular illuminated manuscripts and wet Atlantic dry-stone—dark basalt (`#141411`) and calfskin vellum (`#efe3cb`) achieving **14.5:1 AAA** body contrast (**10.1:1** on emerald-moss selection `#22362e`), accented by beeswax & orpiment gold (`#ebb854`), Atlantic crest teal (`#64b8b8`), minium vermilion (`#dc6559`), peat hearth ember (`#e38c4c`), malachite verdigris (`#6fc492`), woad storm blue (`#75a6cf`), and dusk horizon rose (`#c989a8`).

## Disclaimer

Original oil-painting wallpapers, seamless ambient loops, and animated intro generated with AI-assisted media tools. Theme configuration, color palette, and documentation are released under the [MIT License](LICENSE).
