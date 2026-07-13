# Product page (calendesk.com)

How the Calendesk marketing site looks and behaves. Working example: [`../examples/product-page.html`](../examples/product-page.html).

## Color

| Color | Hex | Role |
|---|---|---|
| Deep indigo | `#24244f` | Headlines and body text (never true black) |
| Muted indigo | `#545479` | Secondary text |
| Blue | `#3b5dc0` | Primary CTA buttons (hover `#2b448c`) |
| Magenta | `#cc0fb9` | High-contrast campaign CTAs (hover `#b20da2`) |
| Light blue | `#dde3f4` | Borders, button 3D edges |
| Off-white | `#f9fafc` | Light section backgrounds |
| Blue tint | `#ebeff9` | Testimonial and card tints |
| Gold | `#ff9d28` | Rating stars |

Gradients are the marketing signature:

- Top accent bar (4px, every page): `radial-gradient(circle, #cc0fb9, #7d0fcc 30%, #3b5dc0 69%, #0f92b8)`
- Headline text: `linear-gradient(92deg, #7d0fcc, #3b5dc0)` clipped to text
- Eyebrow numbers: `linear-gradient(#cc0fb9, #7d0fcc)` clipped to text
- Screenshot panels: `linear-gradient(144deg, #00a5b6, #c5b8fa 30%)` (teal to periwinkle)
- Soft section washes fading to white: lilac `#f2e7fa`, pale teal `#e7f4f8`, blue `#ebeff9`, periwinkle `#d4dfff`

## Typography

System font stack only, no webfonts:

```
system-ui, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, Oxygen,
Ubuntu, Cantarell, Fira Sans, Droid Sans, Helvetica Neue, sans-serif
```

Scale (weight 700 headings, line-height 1.2):

| Element | Desktop | Mobile |
|---|---|---|
| Hero H1 | 4.5rem | 2.75rem |
| H1 | 3.5rem | 2.5rem |
| H2 | 3rem | 2.25rem |
| H3 | 2.5rem | - |
| H4 | 2rem | 1.5rem |
| Lead paragraph | 1.25rem | 1.25rem |
| Body | 1rem, weight 300 | 1rem |
| Eyebrow | 0.625rem, uppercase, 0.05em tracking | - |

## Layout

- Containers: 48rem (small), 64rem (medium), 80rem (large), centered, 5% side gutters.
- Section rhythm: 7rem vertical padding on desktop down to 4rem on mobile; small sections 3rem to 2rem.
- Split sections: two equal columns with a 5rem gap, collapsing to one column under 767px.
- Feature grids: 4 columns, then 2 (under 992px), then 1 (under 767px).
- Breakpoints: 576 / 767 / 992 / 1200px.

## Buttons

- Primary: blue `#3b5dc0` pill (radius 64px), white text, padding 1rem 2rem, 1.25rem, weight 600, hover `#2b448c`, transition `0.3s cubic-bezier(0.19, 1, 0.22, 1)`.
- Hero CTA: primary pill plus a 3D bottom edge (border-width 0 4px 8px in `#24244f` and `#dde3f4`), minimum width 256px, slow 5s scale pulse.
- Secondary: transparent, `#24244f` text, 1px border, hover fill `#d8dff2`.
- Magenta variant: `#cc0fb9` background, hover `#b20da2`.

## The hero pattern

Centered, single column, image-free, under the gradient top bar. Top to bottom:

1. Social-proof eyebrow: muted text line (1.125rem, weight 300), key number clipped in the magenta-to-purple gradient, plus an emoji. Example: "Over **1M+** successful meetings booked 🎉". A text line, not a pill.
2. Headline: H1 at 4.5rem, weight 700, plain `#24244f`. The main headline never gets a gradient.
3. Animated subheadline: cycling audience phrases at 2.5rem, weight 700, purple-to-blue gradient text. Reserve fixed height so the cycling never shifts layout.
4. Description: one 1.25rem paragraph.
5. CTA row: the 3D pill with pulse next to a Capterra rating badge (48px tall).

Subpage heroes swap the eyebrow for a 3rem flat SVG icon above the headline (see [`../assets/illustrations/hero-icons/`](../assets/illustrations/hero-icons/)). Product screenshots never sit inside the hero; they appear in later sections on the teal-to-periwinkle gradient panels.

## Motion

Default transitions 0.3s ease-in-out; buttons use the expo-out curve above. Signature moments: the typing subheadline, the 5s CTA pulse, and a 40s linear partner-logo marquee. One attention-drawing animation per view at most.
