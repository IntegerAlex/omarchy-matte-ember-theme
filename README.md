# Matte Black theme

A low-distraction dark theme for [Omarchy Linux](https://omarchy.org/),
designed to be sleek and modern with a matte black aesthetic.

![Matte Black preview](./preview.png)

## Color palette

![Color palette](./images/omarchy-matte-black-pallette.webp)

| Role | Color |
| --- | --- |
| Background | `#121212` |
| Foreground | `#bebebe` |
| Accent (molten red) | `#e0483a` |
| Red | `#d35f5f` |
| Yellow (amber) | `#ffc107` |
| Orange | `#e68e0d` |
| Green (moss) | `#7ba05b` |
| Cyan (teal) | `#63a69c` |
| Blue (steel) | `#7490b5` |
| Magenta (plum) | `#9d6fae` |

The full palette lives in [`colors.toml`](./colors.toml). Omarchy generates
matching colors for the shell and bar, Hyprland, lock screen, Foot, Alacritty,
Ghostty and Kitty, btop, Chromium, Neovim, VS Code, Helix, Obsidian, and more
from that single file when the theme is applied — no per-app files to maintain.

## Installation

Matte Black is also included with Omarchy by default. To install this
repository's version instead:

```bash
omarchy theme install https://github.com/IntegerAlex/matte-black-theme
```

It installs as **Matte Black**. Reapply it any time with:

```bash
omarchy theme set "Matte Black"
```

Cycle wallpapers with `omarchy theme bg next`. The four bundled wallpapers
are in [`backgrounds/`](./backgrounds/).

## Editors

The theme repo ships no editor plugin files (Omarchy regenerates editor
colors from `colors.toml` on install). For the dedicated Matte Black editor
themes:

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
  [misty forest](https://wallhaven.cc/w/8oxdek)). Rights remain with their
  respective photographers; see `LICENSE` for details.

![Omarchy Matte Black theme](./images/matte-black-omarchy.webp)

### Acknowledgments

- [Omarchy](https://omarchy.org/) — Opinionated Arch/Hyprland Setup by DHH
