# 06 — Typography

Choosing fonts, sizes, weights, spacing, and alignment so text is easy to read.
Theme: the **Warehouse Management Learning Lab**.

## Files

| File | Level | What it is |
|---|---|---|
| `intermediate/` | Intermediate | A product information sheet that uses each typography property once |
| `advanced/` | Advanced | A long article with a masthead, a heading scale, a pull quote, and a 65ch measure |

Each level folder has its own `index.html` and `style.css`.

## Feature tags

Every feature in the stylesheets has a side comment written as tag: feature. The tags are the module names: `basics`, `selectors`, `box model`, `units`, `colors`, `typography`. A feature from a later module is marked `preview`.

## Features reused from earlier modules

| Module | Features used |
|---|---|
| 01 basics | External stylesheet, comments, inheritance from `body`, element selectors |
| 02 selectors | Element, class, grouping, descendant, child, adjacent sibling, attribute, specificity, and previews of `:hover`, `:focus-visible`, and `:last-child` |
| 03 box model | `border-box` reset, padding, margin, border, `border-radius`, `margin: 0 auto`, margin collapse |
| 04 units | rem, em, ch, vw, px |
| 05 colors | Hex, RGB with alpha, HSL, gradient, a palette, contrast checks |

## Properties

| Property | Values | What it does |
|---|---|---|
| `font-family` | A stack ending in a generic family | The first font the computer has wins |
| `font-size` | rem | Follows the browser's font setting |
| `font-weight` | 400, 700 | Only weights the font has |
| `font-style` | `italic` | Slanted text |
| `line-height` | `1.6`, no unit | Times the font size |
| `letter-spacing` | em | Loosens capitals |
| `text-align` | left, center, right | Horizontal alignment |
| `text-transform` | `uppercase` | Changes capitals without retyping |
| `text-decoration` | `underline dotted` | Lines on text |
| `text-indent` | rem | Indents the first line |
| `text-wrap` | `balance` | Even line breaks in headings |
| `font` | `1.25rem/1.5 Arial, sans-serif` | Shorthand that resets what is left out |

## Font stacks

| Use | Stack |
|---|---|
| Intermediate text | `Arial, Helvetica, sans-serif` |
| Advanced text | `system-ui, "Segoe UI", Roboto, Arial, sans-serif` |
| Headings and quotes | `Georgia, "Times New Roman", serif` |
| Code | `ui-monospace, "Cascadia Code", Consolas, "Courier New", monospace` |

## Intermediate version

**Goal:** use each typography property on a real page.

- A body stack with a generic fallback, in rem, with a unitless line-height
- Headings with a tighter line-height and sizes in rem
- An uppercase label with letter-spacing in em
- A `font` shorthand, a serif quote, a right-aligned price, and a book-style indented paragraph
- Hex colors with an RGB alpha tint, and a contrast ratio recorded for every text color

## Advanced version

**Goal:** a readable article layout.

- A `.measure` class that holds the masthead text and the article at 65ch
- Horizontal padding on the outer wrapper, so the padding does not shrink the measure
- Body text at 1.125rem and a line-height of 1.7, with headings at 1.2
- A heading scale in a serif stack, balanced line breaks, and a spacing rhythm
- An HSL palette and font stacks written once in `:root`
- A gradient masthead, a pull quote, inline `code` and `abbr`, and an underlined mailto link

## What improved from intermediate to advanced

- **Readability:** a controlled line length and a line-height chosen for each role
- **Consistency:** fonts and colors are written once and reused
- **Rhythm:** a spacing scale replaces separate margins
- **Specificity:** two rules were resolved on purpose (`.masthead h1`, `.pull-quote p`)

## What I learned

- A font stack falls back font by font, and must end with a generic family
- Arial has only regular and bold, so `600` looks like `700`
- `line-height` with no unit scales with the element's font size
- The `font` shorthand resets every part that is left out, including `line-height`
- Body text reads best at about 65 characters per line
- `ch` is measured in the element's own font
- With `border-box`, padding inside a `max-width` shortens the text, so the padding goes on an outer wrapper
- Margins between a heading and the paragraph above collapse to the larger one
- `letter-spacing` helps capitals and hurts lowercase text
- `justify` leaves uneven gaps, especially on narrow screens
- A web font is a request to another server, so the page needs a fallback stack

## Known issues / next improvements

- [ ] Style link states properly after module 07
- [ ] Replace the previewed `:hover`, `:focus-visible`, and `:last-child` after modules 07 and 17
- [ ] Style `::marker` and list types after module 08
- [ ] Use `clamp()` for the headline size after module 19
- [ ] Add a smaller layout for phones after module 16
- [ ] Learn custom properties properly and add a dark theme in module 18
- [ ] Try a self-hosted web font with `font-display: swap`
- [ ] Re-check contrast whenever a color changes