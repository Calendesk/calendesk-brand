# Calendesk brand guidelines

Version 1.0, July 2026.

Calendesk is an appointment booking platform for service businesses: clinics, salons, coaches, tutors, law firms. This guide covers everything a designer or partner needs to create on-brand work: logo rules, color, typography, component styling, the hero pattern, imagery, and voice. Questions: support@calendesk.com.

The short version of the Calendesk look: light, clean, color does the work. White surfaces, pastel tints, saturated brand accents, hairline borders instead of drop shadows, one signature gradient.

## How this kit is organized

This document covers the shared brand: logo, color, typography, imagery, voice. Each product surface then has its own guide and a working HTML example you can open in a browser:

| Surface | Guide | Example |
|---|---|---|
| Product page (calendesk.com) | [`guidelines/product-page.md`](guidelines/product-page.md) | [`examples/product-page.html`](examples/product-page.html) |
| Admin panel | [`guidelines/admin-panel.md`](guidelines/admin-panel.md) | [`examples/admin-panel.html`](examples/admin-panel.html) |
| Mobile app | [`guidelines/mobile-app.md`](guidelines/mobile-app.md) | [`examples/mobile-app.html`](examples/mobile-app.html) |
| Customer websites | [`guidelines/customer-websites.md`](guidelines/customer-websites.md) | [`examples/customer-website.html`](examples/customer-website.html) |

---

## 1. Logo

All files live in [`assets/logos/`](assets/logos/).

| File | Use |
|---|---|
| `calendesk-logo.svg` | Primary wordmark, light backgrounds |
| `calendesk-logo-white.svg` / `.png` | Dark backgrounds |
| `calendesk-logo-black.svg` / `.png` | Single-color contexts (print, engraving) |
| `calendesk-logo-color.svg` | Full-color variant |
| `calendesk-symbol-1200.png` | Symbol only, square placements (avatars, app icons) |
| `calendesk-symbol-white.svg` | Symbol only, dark backgrounds |
| `calendesk-banner-1200x300.png` | Wide placements (ads, banners) |

The symbol carries the brand gradient from cyan `#00A5B6` to purple `#8900CE`. The wordmark is `#1d1d1d` on light backgrounds and white on dark.

Rules:

- Do not recolor, outline, rotate, or add effects to the logo.
- Do not place the color logo on busy photos or low-contrast backgrounds; use the white or black variant instead.
- Keep clear space around the logo of at least the height of the symbol.
- In running text, Calendesk is written with a capital C, never CalenDesk or calendesk.

---

## 2. Color

### The gradient spectrum

The most recognizable Calendesk visual is a magenta > purple > blue > teal sweep:

```
radial-gradient(circle, #cc0fb9, #7d0fcc 30%, #3b5dc0 69%, #0f92b8)
```

It appears as a 4px accent bar at the top of marketing pages, as text gradients in headlines (`linear-gradient(92deg, #7d0fcc, #3b5dc0)`), and in the logo symbol. Use it as a thin accent or clipped into text, never as a large background fill.

### Core palette

Product UI (admin panel, apps):

| Color | Hex | Role |
|---|---|---|
| Purple | `#7F0CCD` | Primary actions, active states |
| Teal | `#0B99B8` | Supporting actions |
| Blue | `#3B6BE7` | Links, informational CTAs |
| Dark | `#263238` | Body text |
| Error red | `#E52121` | Destructive actions, errors |
| Amber | `#ffb706` | Warnings |
| Green | `#1ED91D` | Success indicators |

Marketing (calendesk.com, ads):

| Color | Hex | Role |
|---|---|---|
| Deep indigo | `#24244f` | Headlines and body text (never true black) |
| Muted indigo | `#545479` | Secondary text |
| Blue | `#3b5dc0` | Primary CTA buttons (hover `#2b448c`) |
| Magenta | `#cc0fb9` | High-contrast campaign CTAs (hover `#b20da2`) |
| Light blue | `#dde3f4` | Borders, button edges |
| Off-white | `#f9fafc` | Light section backgrounds |
| Blue tint | `#ebeff9` | Testimonial and card tints |
| Gold | `#ff9d28` | Rating stars |

Mobile app (deliberately softened variants of the product palette): primary `#9F4FDD`, secondary `#4FBBD6`, dark toolbar `#333741`.

### The signature pattern: pastel background, deep text

Every colored chip, label, status, and calendar event in Calendesk follows one rule: a pale pastel container with a saturated deep tone of the same hue for the text. Examples from the product:

| Meaning | Text | Background |
|---|---|---|
| Approved / success | `#2ECC71` | `#DCFFDB` |
| Awaiting payment | `#8B5000` | `#FFF5DB` |
| Cancelled / error | `#E52121` | `#F8C8C8` |
| Done / info | `#3B6BE7` | `#E0F4FF` |
| Blocked time | `#D688E2` | `#F4E3FF` |
| Person A (sample) | `#163295` | `#E1E8FF` |
| Person B (sample) | `#AC421A` | `#FFE5DB` |

When designing anything with categories, statuses, or people, use this pattern instead of solid saturated fills.

### Soft section washes

Marketing sections sit on soft radial gradients fading to white: lilac `#f2e7fa`, pale teal `#e7f4f8`, blue `#ebeff9`, periwinkle `#d4dfff`. Product screenshots float on gradient panels such as `linear-gradient(144deg, #00a5b6, #c5b8fa 30%)` instead of device frames or drop shadows.

Machine-readable tokens: [`tokens/colors.json`](tokens/colors.json) and [`tokens/colors.css`](tokens/colors.css).

---

## 3. Typography

Calendesk is sans-serif everywhere. Weight carries the hierarchy, not decoration.

| Surface | Family | Weights |
|---|---|---|
| Marketing site | System font stack (`system-ui, -apple-system, Segoe UI, Roboto, ...`) | 300 body, 500 to 600 buttons, 700 headings |
| Admin panel | Roboto | 300 / 400 / 500 / 700 |
| Mobile app | Inter | 400 body, 500 labels, 600 headings |
| Ads and brand material | Inter | 600 to 800 |

Marketing type scale (line-height 1.2 for headings, weight 700): hero H1 4.5rem, H1 3.5rem, H2 3rem, H3 2.5rem, H4 2rem. Body 1rem at weight 300, lead paragraphs 1.25rem. Eyebrow labels 0.625rem uppercase with 0.05em letter-spacing.

Do not introduce new typefaces, serifs, or decorative fonts in Calendesk materials.

---

## 4. Shape and spacing

| Property | Marketing | Product UI | Mobile |
|---|---|---|---|
| Button radius | 64px (full pill) | 4px (flat) | 12px |
| Card radius | 0 or 16px | 8px or 16px | 16px |
| Hairline borders | `#dde3f4` | `#E6E8EC` | `#E2E2E2` |
| Shadows | almost none | subtle card elevation | subtle card elevation |

Spacing follows a 4px base grid in product UI. Marketing sections breathe: roughly 7rem vertical padding on desktop, 4rem on mobile, with containers at 48/64/80rem.

---

## 5. Buttons

Marketing:

- Primary: blue `#3b5dc0` pill (radius 64px), white text, padding 1rem 2rem, weight 600, hover `#2b448c`.
- Hero CTA: the pill plus a 3D bottom edge (border-width 0 4px 8px, colors `#24244f` and `#dde3f4`), minimum width 256px, and a slow scale pulse (5s cycle).
- Secondary: transparent with a 1px `#24244f` border, hover fill `#d8dff2`.

Product UI: flat filled purple `#7F0CCD` buttons, outlined secondary, filled red for destructive actions. Never place two primary buttons side by side.

A live rendering of the button system is in [`examples/product-page.html`](examples/product-page.html); per-surface button specs are in the surface guides.

---

## 6. The hero pattern

Calendesk marketing heroes are centered, single-column, and image-free, sitting under the 4px gradient top bar. Top to bottom:

1. Social-proof eyebrow: one muted line (1.125rem, weight 300) with the key number clipped in the magenta-to-purple gradient plus an emoji. Example: "Over **1M+** successful meetings booked 🎉". A text line, not a pill.
2. Headline: H1 at 4.5rem, weight 700, plain deep indigo `#24244f`. No gradient on the main headline.
3. Animated subheadline: cycling audience phrases at 2.5rem, weight 700, with purple-to-blue gradient text. Reserve fixed height so the animation never shifts the layout.
4. Description: one 1.25rem paragraph.
5. CTA row: the 3D pill button with pulse, next to a Capterra rating badge (48px tall).

Subpage heroes swap the eyebrow for a 3rem flat SVG icon above the headline. Product screenshots never sit inside the hero; they appear in later sections on teal-to-periwinkle gradient panels.

A working copy of this pattern is in [`examples/product-page.html`](examples/product-page.html), with the full spec in [`guidelines/product-page.md`](guidelines/product-page.md).

---

## 7. Imagery and illustration

- Flat, friendly line-art SVG illustrations with subtle 3D and isometric UI elements. Never photorealism, never stock photos. Reference set in [`assets/illustrations/`](assets/illustrations/): feature illustrations (scheduling, payments, communication, analytics, CRM, invoicing, passes, recurring bookings, video meetings), subpage hero icons in [`assets/illustrations/hero-icons/`](assets/illustrations/hero-icons/), the login illustration, and the empty-state graphic.
- Illustration palette: purple `#7F0CCD`, deep purple `#484EC3`, teal `#0B99B8`, light teal `#8ED8EA`, soft peach `#FFB496`, light blue `#D8EFFF`, pink `#FFB0B0`, lavender `#D6AEF2`, cyan `#7BD1F2`.
- Real product UI beats generic art: prefer actual screenshots in ads and landing sections.
- Motion: subtle and sparse. Default transitions around 0.3s ease-in-out; one attention-drawing animated moment per view at most.

---

## 8. Voice and tone

The persona is the efficient expert. The audience is small service-business owners, not tech people. The customer is the hero; Calendesk is the tool.

- Short, direct, specific: "14 dni za darmo", "Bez karty kredytowej", "Strona WWW w 5 minut".
- Social proof uses real numbers only: "1M+ meetings booked", "Zaufało nam 1000+ firm".
- Sentence case everywhere in Polish; capitalize Ty and Twój. English allows Title Case in headlines only.
- Polish copy is written natively by a Polish speaker, informal "ty" form, never translated word-for-word from English.
- Avoid these words. English: seamless, robust, streamline, leverage, game-changer, revolutionize, cutting-edge, innovative. Polish: kompleksowy, innowacyjny, rewolucyjny, nowoczesne rozwiązanie, zaawansowany system.

---

© Calendesk. Brand assets in this repository are provided for partners, press, and integrations that reference Calendesk. See [LICENSE.md](LICENSE.md).
