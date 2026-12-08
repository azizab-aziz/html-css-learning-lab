# 04 — Units and Sizes

Choosing the right unit for each measurement: what it is measured against
and what it does when the screen or the user's settings change.
Theme: the **Warehouse Management Learning Lab**.

## Files

| File | Level | What it is |
|---|---|---|
| `intermediate/` | Intermediate | A unit lab with one section each for px, %, em, and rem |
| `advanced/` | Advanced | A deliveries page with a hero, responsive cards, and a rule for each unit |

Each level folder has its own `index.html` and `style.css`.

## Units

| Unit | Measured against | Use it for |
|---|---|---|
| `px` | Nothing: a fixed size | Borders and thin lines |
| `%` | The parent. For `width`, the parent's width. Padding and margin percentages use the parent's **width** too. `height: %` needs a parent with a set height. | Widths inside a container |
| `em` | The element's own font size. For `font-size` itself, the parent's. | Padding that should follow the text size |
| `rem` | The root font size: 16px by default, or the user's setting | Text size, spacing, max-widths |
| `vw` | 1% of the viewport width, including the scrollbar | Side padding |
| `vh` / `dvh` | 1% of the viewport height. `dvh` ignores the phone's address bar. | Section heights |
| `ch` | The width of the "0" character | Line length |

## Intermediate version

**Goal:** see what each unit is measured against.

- A 300px box and two sentences: one in `16px`, one in `1rem`
- A container at `80%`, and a box at `50%` of that container
- Tags with padding in `em`, so they grow with their own text
- Two identical nested lists, one with `1.2em` and one with `1.2rem`, to show compounding
- The `border-box` reset from the box model module
- The root font size left alone

## Advanced version

**Goal:** a layout that adapts to the screen, using each unit for what it does best.

- A hero with `min-height: 60vh` and a `dvh` line after it, and side padding in `vw`
- Text and spacing in `rem`
- Cards with `width: 100%` and `max-width: 24rem`, the same result as `min(100%, 24rem)`
- A status pill with padding in `em`
- A paragraph limited to `60ch`
- A comment block at the top of the stylesheet with the rules

## What improved from intermediate to advanced

- **Purpose:** from showing how units are calculated to choosing the right one for each job
- **Limits:** a capped `max-width` in rem replaces an unlimited percentage
- **Responsive height:** `min-height` in `vh`, with a `dvh` line for phones
- **Accessibility:** text stays in `rem`, so it follows the user's font setting
- **Traps:** `100vw`, `height` against `min-height`, and the phone address bar are tested

## What I learned

- `px` is fixed, and `rem` follows the root font size, which follows the browser setting
- Never set `html { font-size }` in px, because it overrides the user's choice
- `em` compounds when nested, so each level multiplies its parent
- `em` is good for padding that should scale with the element's own text
- A `%` means something different for each property: width uses the parent's width, and padding uses the parent's width too
- `height: 100%` does nothing unless the parent has a height
- `100vw` includes the scrollbar, so it can cause a horizontal scrollbar
- `vh` ignores a phone's address bar, and `dvh` does not
- Use `min-height` for sections, so content is never cut off
- Text sized in `vw` alone does not enlarge when the user zooms
- `ch` is a good unit for line length
- Borders stay in `px`

## Known issues / next improvements

- [ ] Replace `width: 100%` and `max-width` with `min(100%, 24rem)` after module 19
- [ ] Use `clamp()` for the hero title after module 19
- [ ] Replace the previewed `display` after module 09 and `flex` after module 13
- [ ] Replace `.card + .card` with `gap` after modules 13 and 14
- [ ] Check colors and contrast after module 05