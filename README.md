# Matte Black theme

A low-distraction dark theme for [Omarchy Linux](https://omarchy.org/),
designed to be sleek and modern with a matte black aesthetic.

This is the bold edition: matte-black foundations (`#121212` / `#bebebe`)
with a molten-red accent and a semantically mapped matte ANSI palette —
real moss green, amber yellow, steel blue — instead of the legacy mapping
where amber played green and dark red played yellow.

![Matte Black on workspace 5 — Neovim and btop](./images/workspace.png)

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

The full palette lives in [`colors.toml`](./colors.toml). Omarchy generates
matching colors for the shell and bar, Hyprland, the lock screen, Foot,
Alacritty, Ghostty and Kitty, btop, Chromium, Helix, Obsidian, VS Code, and
agent tools from that single file when the theme is applied — no per-app
files to maintain. Shell tokens and the launcher/dock app icons derive from
the accent automatically (icons are redrawn in the theme's colors on every
switch), so the whole desktop stays consistent from one palette.

## Installation

Omarchy bundles an earlier Matte Black by default (orange accent, legacy
ANSI mapping). This repository is the bold molten-red edition, with its
own wallpapers. Install it with:

```bash
omarchy theme install https://github.com/IntegerAlex/matte-black-theme
```

It installs as **Matte Black**. Reapply it any time with:

```bash
omarchy theme set "Matte Black"
```

Because it shares the stock theme's name, installing it overlays the
bundled Matte Black: the stock wallpapers remain in the rotation alongside
the four in [`backgrounds/`](./backgrounds/). Cycle them with
`omarchy theme bg next`. Remove `~/.config/omarchy/themes/matte-black`
and reapply to go back to the pure stock theme.

## Editors

Omarchy generates editor and agent themes from `colors.toml` on install
(see above). The dedicated Matte Black editor ports below maintain their
own palettes in their own repositories and may lag the accent/ANSI choices
in `colors.toml`:

- **VS Code:** [Matte Black on the Marketplace](https://marketplace.visualstudio.com/items?itemName=TahaYVR.matteblack)
  (`TahaYVR.matteblack`)
- **Zed:** [matte-black extension](https://zed.dev/extensions/matte-black)
- **Neovim:** [matteblack.nvim](https://github.com/tahayvr/matteblack.nvim) —
  with LazyVim, add:

  ```lua
  return {
    { "tahayvr/matteblack.nvim", lazy = false, priority = 1000 },
    {
      "LazyVim/LazyVim",
      opts = { colorscheme = "matteblack" },
    },
  }
  ```

- **iTerm2:** [iterm2colorschemes.com](https://iterm2colorschemes.com/)

## Wallpapers

- `1-black-waves.jpg` — bundled with the original theme.
- `2-dark-ocean.jpg`, `3-black-dune.jpg`, `4-misty-forest.jpg` — photographs
  sourced via [Wallhaven](https://wallhaven.cc/) ([dark ocean](https://wallhaven.cc/w/3k9ze6),
  [black dune](https://wallhaven.cc/w/kw7r11),
  [misty forest](https://wallhaven.cc/w/8oxdek)).

## License

MIT for the palette and text in this repository (see `LICENSE`). The
wallpapers remain under their respective photographers' terms.

### Acknowledgments

- [Omarchy](https://omarchy.org/) — Opinionated Arch/Hyprland Setup by DHH
