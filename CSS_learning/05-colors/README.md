# 05 — Colors

Writing colors in every notation, and choosing them so they stay readable.
Theme: the **Warehouse Management Learning Lab**.

## Files

| File | Level | What it is |
|---|---|---|
| `intermediate/` | Intermediate | A color lab: named colors, hex, RGB, HSL, alpha, opacity, and contrast |
| `advanced/` | Advanced | A brand palette page with a gradient hero and status badges |

Each level folder has its own `index.html` and `style.css`.

## Notations

| Notation | Example | Notes |
|---|---|---|
| Named | `navy`, `darkgreen` | About 150 keywords |
| Hex | `#0b57d0` | `#rrggbb`, each pair 00 to ff. `#fff` is short for `#ffffff`. `#rrggbbaa` adds alpha. |
| RGB | `rgb(11, 87, 208)` | Red, green, and blue, each 0 to 255 |
| HSL | `hsl(217, 90%, 43%)` | Hue 0 to 360, saturation and lightness 0 to 100% |
| Alpha | `rgb(11 87 208 / 0.5)` | 0 is invisible and 1 is solid. `rgba()` and `hsla()` are the older names. |
| `currentcolor` | `border: 1px solid currentcolor` | The element's own text color |

`#0b57d0`, `rgb(11, 87, 208)`, and `hsl(217, 90%, 43%)` are the same color.

## Properties

| Property | Colors |
|---|---|
| `color` | The text |
| `background-color` | The fill |
| `border-color` | The border |
| `background-image` | Gradients such as `linear-gradient(135deg, a, b)` |
| `opacity` | Fades the whole element, text included |

## Intermediate version

**Goal:** write one color in every notation, and learn what makes a color readable.

- Named colors for three stock statuses, each also written in words, with a border that follows the text through `currentcolor`
- The same blue in hex, RGB, and HSL
- Five lightness levels of one hue
- Alpha next to opacity, with the second box deliberately wrong
- A low and a high contrast sentence

## Advanced version

**Goal:** one palette, defined once, with every pair checked for contrast.

- Colors written once in `:root`, named by role, and used with `var()`
- Three blues that share a hue and saturation, differing only in lightness
- A hero with a `linear-gradient` and a solid `background-color` fallback
- A status text and background pair for each status, with `currentcolor` borders
- Hover and `:focus-visible` states on the button

### The palette

| Role | Value | Contrast |
|---|---|---|
| Primary | `hsl(217, 90%, 43%)` | White on it: about 6.4:1 |
| Primary dark | `hsl(217, 90%, 25%)` | White on it: about 12:1 |
| Primary light | `hsl(217, 90%, 95%)` | Primary dark on it: about 10:1 |
| Text | `hsl(210, 20%, 15%)` | On the surface: about 15:1 |
| Muted text | `hsl(210, 15%, 35%)` | On the surface: about 6.7:1 |
| Success | `hsl(145, 63%, 22%)` on `hsl(145, 45%, 92%)` | About 7:1 |
| Warning | `hsl(35, 90%, 20%)` on `hsl(40, 95%, 90%)` | About 8.6:1 |
| Danger | `hsl(0, 70%, 30%)` on `hsl(0, 80%, 94%)` | About 8.3:1 |

These are my own calculations, correct within rounding. Confirm them in DevTools.

## What improved from intermediate to advanced

- **One source:** each color is written once, so a change is one line
- **Names:** by role, so they stay true if the look changes
- **Contrast:** every pair is checked, and the ratio is recorded in a comment
- **Fallbacks:** a solid color sits behind the gradient
- **Status:** words come first, and color supports them

## What I learned

- Hex, RGB, and HSL are three ways to write the same color, and DevTools Computed always reports RGB
- HSL is the easiest to reason about: change the lightness for a lighter or darker shade of one color
- Alpha makes only the color see-through, and `opacity` fades the whole element, text included
- `currentcolor` makes a border follow the text color
- Named colors are quick, but many are too light to read as text
- Normal text needs at least 4.5:1 contrast against its background
- On a gradient, check the contrast at the lightest point under the text
- Never show status by color alone. Write it in words.
- Name palette colors by role, not by how they look
- Changing a palette color means checking its contrast again
- A solid `background-color` behind a gradient keeps the text readable if the gradient fails

## Known issues / next improvements

- [ ] Learn custom properties properly (module 18) and add a dark theme with them
- [ ] Replace the previewed `list-style` after module 08 and `display: inline-block` after module 09
- [ ] Style `:hover` and `:focus-visible` in more depth in module 17
- [ ] Add hex equivalents to the palette table
- [ ] Re-check contrast whenever a palette value changes