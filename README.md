# Matte Ember theme

A low-distraction dark theme for [Omarchy Linux](https://omarchy.org/),
designed to be sleek and modern with a matte black aesthetic.

This is the bold edition: matte-black foundations (`#121212` / `#bebebe`)
with a molten-red accent and a semantically mapped matte ANSI palette —
real moss green, amber yellow, steel blue — instead of the legacy mapping
where amber played green and dark red played yellow.

![Matte Ember on workspace 5 — Neovim and btop](./images/workspace.png)

## Color palette

![Color palette](./images/omarchy-matte-black-pallette.webp)

| Role | Color |
| --- | --- |
| Background | `#121212` |
| Foreground | `#bebebe` |
| Accent (molten red) | `#e0483a` |
| Selection (ember charcoal) | `#2d1b18` |
| Red | `#d35f5f` |
| Yellow (amber) | `#ffc107` |
| Orange | `#e68e0d` |
| Green (moss) | `#7ba05b` |
| Cyan (teal) | `#63a69c` |
| Blue (steel) | `#7490b5` |
| Magenta (plum) | `#9d6fae` |
| Brown | `#9c7a5c` |

The full palette lives in [`colors.toml`](./colors.toml), verified against
the table above.

Verified on Omarchy 4.6.0: applying this theme regenerates the Omarchy
shell and bar (including the spaces plugin's active-workspace accent,
which derives from `accent`), Hyprland borders, Foot terminal colors, and
the btop theme from `colors.toml`, and redraws the Papercraft launcher
app icons in the accent color. Claims beyond that setup are intentionally
omitted — they were not tested on the development system.

## Installation

Omarchy bundles an earlier Matte Black by default (orange accent
`#e68e0d`, legacy ANSI mapping). Matte Ember is a separate theme with a
molten-red accent, semantic ANSI colors, and its own wallpapers, so both
entries can live in the theme picker side by side.

```bash
omarchy theme install https://github.com/IntegerAlex/omarchy-matte-ember-theme
```

It installs as **Matte Ember**. Reapply it any time with:

```bash
omarchy theme set "Matte Ember"
```

Cycle wallpapers with `omarchy theme bg next`. With background intros enabled,
selecting the Isuzu D-Max wallpaper plays its [intro](./backgrounds/intros/5-isuzu-dmax-dusk.mp4)
once, then settles on the [still wallpaper](./backgrounds/5-isuzu-dmax-dusk.jpg).

## Neovim

With LazyVim, the dedicated [matteblack.nvim](https://github.com/tahayvr/matteblack.nvim)
colorscheme can be selected with:

```lua
return {
  { "tahayvr/matteblack.nvim", lazy = false, priority = 1000 },
  {
    "LazyVim/LazyVim",
    opts = { colorscheme = "matteblack" },
  },
}
```

Note that matteblack.nvim maintains its own palette, independent of
`colors.toml`: as checked on the development system, its upstream colors
include emerald green `#059669`, bright blue `#3B82F6`, and orange
`#F59E0B` accents, which differ from the matte moss/steel/molten-red
values above. Expect Neovim's greens and blues to differ from the
terminal until the plugin palette is updated.

## Wallpapers

Palette-matched dark coastal photographs sourced via
[Wallhaven](https://wallhaven.cc/), graded with a unified matte pass
(desaturate, crush blacks):

- `2-ember-sunset-water.jpg` — [Wallhaven](https://wallhaven.cc/w/nr99qm)
- `3-ember-void.jpg` — [Wallhaven](https://wallhaven.cc/w/e7y338)
- `4-monochrome-dune.jpg` — [Wallhaven](https://wallhaven.cc/w/0j718y)
- `5-isuzu-dmax-dusk.jpg` — [Pexels](https://www.pexels.com/photo/18699934/)

## License

MIT for the palette and text in this repository (see `LICENSE`). The
wallpapers remain under their respective photographers' terms.

### Acknowledgments

- [Omarchy](https://omarchy.org/) — Opinionated Arch/Hyprland Setup by DHH
