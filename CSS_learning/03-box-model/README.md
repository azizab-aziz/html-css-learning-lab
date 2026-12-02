# 05 — Box Model

How every element becomes a box, and how its size and spacing are counted.
Theme: the **Warehouse Management Learning Lab**.

## Files

| File | Level | What it is |
|---|---|---|
| `intermediate/` | Intermediate | One product card shown twice, to compare `content-box` and `border-box` |
| `advanced/` | Advanced | A three-card catalog with a spacing scale, a reset, and a margin collapse demo |

Each level folder has its own `index.html` and `style.css`.

## Key properties

| Property | What it does |
|---|---|
| `width` / `max-width` | Sets the content width, or the whole box with `border-box` |
| `padding` | Space inside the border. The background paints it. |
| `border` | A line around the padding (width, style, color) |
| `margin` | Space outside the border. Always transparent. It can collapse vertically. |
| `box-sizing` | Decides what `width` measures |
| `border-radius` | Rounds corners. It never changes the size. |

## The layers

content → padding → border → margin

## box-sizing

| `width: 300px; padding: 24px; border: 1px` | `content-box` (default) | `border-box` |
|---|---|---|
| Content width | 300px | 250px |
| Total width | 350px | 300px |

## Shorthand

| Value | Meaning |
|---|---|
| `padding: 24px` | All four sides |
| `padding: 24px 32px` | Top and bottom, then left and right |
| `padding: 8px 16px 24px 32px` | Top, right, bottom, left (clockwise) |
| `margin: 0 auto` | No vertical margin, and horizontal space split evenly, so a block with a set width is centered |

## Intermediate version

**Goal:** see the four layers, and how `box-sizing` changes the total width.

- One card, shown twice: `.card-content-box` and `.card-border-box`
- Sizes in px so the arithmetic is easy
- Default heading and paragraph margins set on purpose
- `border-radius` rounds the corners without changing the size

## Advanced version

**Goal:** a spacing system that works at any screen width.

- A global `border-box` reset, including `::before` and `::after`
- A `max-width` container centered with `margin: 0 auto`
- Cards with no width set, so they fill the container
- A spacing scale in rem: 0.5, 1, 1.5, 2
- `.card + .card` for the gap between cards, and `.card > :last-child` for the inside
- A margin collapse demonstration

## What improved from intermediate to advanced

- **Width:** from a fixed width to a container that adapts
- **Sizing:** from `box-sizing` set per card to one reset for the whole page
- **Spacing:** from mixed values to a four-step scale
- **Gaps:** from a margin on every card to one sibling selector
- **Understanding:** the advanced page proves each choice with an experiment

## What I learned

- Every element is a box: content, padding, border, margin
- The default `box-sizing` is `content-box`, so padding and border are added to the width
- `border-box` makes the width include them, so sizes are predictable
- Backgrounds paint the padding but never the margin
- Browsers add default margins to `body`, headings, and paragraphs, and I set them on purpose
- `width: 100%` plus padding overflows under `content-box`. An auto width never does.
- Vertical margins between siblings collapse to the larger one
- `margin: 0 auto` centers a block that has a width or max-width
- A margin on every item leaves a trailing gap. A sibling selector avoids it.

## Known issues / next improvements

- [ ] Replace the px values in the intermediate stylesheet once module 04 is done
- [ ] Replace `.card + .card` with `gap` when flexbox and grid are covered (modules 14 and 15)
- [ ] Learn `display` and why `inline-block` was needed on the status badge (module 10)
- [ ] Check colors and contrast after module 03