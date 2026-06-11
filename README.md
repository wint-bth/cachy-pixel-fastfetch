# cachy-pixel 

A clean, minimal [fastfetch](https://github.com/fastfetch-cli/fastfetch) config for CachyOS featuring the pixel-style CachyOS crystal logo with a teal/cyan color theme.

![Demo](CachyOsDemo.png)

---

## Features

- Pixel-style CachyOS logo via Kitty graphics protocol
- Grouped info sections: **System**, **Hardware**, **Desktop**, **Display**
- Teal/cyan color scheme matching the CachyOS brand
- Clean box-drawing border style

---

## Requirements

- [fastfetch](https://github.com/fastfetch-cli/fastfetch) `>= 2.0`
- A terminal with **Kitty graphics protocol** support:
  - [Ghostty](https://ghostty.org) ✅ (recommended)
  - [WezTerm](https://wezfurlong.org/wezterm)
  - [Kitty](https://sw.kovidgoyal.net/kitty)
- A [Nerd Font](https://www.nerdfonts.com) for icons

---

## Installation

**1. Clone the repo**

```bash
git clone https://github.com/yourusername/cachy-pixel.git
```

**2. Copy config files**

```bash
cp cachy-pixel/config.jsonc ~/.config/fastfetch/config.jsonc
cp cachy-pixel/CachyOsLogo.png ~/.config/fastfetch/CachyOsLogo.png
```

**3. Run**

```bash
fastfetch
```

---