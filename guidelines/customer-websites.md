# Customer websites (tenant booking pages)

Every Calendesk customer gets a booking website built with the Calendesk website builder. These pages carry the **customer's brand, not Calendesk's**: the customer's logo, their colors, their photos. Calendesk branding stays out of tenant sites. Working example: [`../examples/customer-website.html`](../examples/customer-website.html).

## What is themable

Each site is themed through six tokens the customer controls:

| Token | Role |
|---|---|
| Primary | Buttons, links, accents |
| Background | Main page background |
| Text | Text on the main background |
| Background 2 | Alternate sections, cards |
| Text 2 | Text on alternate sections |
| Input border | Form field borders |

Typography is Roboto and is not customizable per site, so designs must work with Roboto.

## Starting palettes

Customers pick from 12 curated presets when creating a site (primary / background / text / background 2 / text 2). The default is the first:

| # | Primary | Background | Text | Background 2 | Text 2 |
|---|---|---|---|---|---|
| 1 (default) | `#1687A7` | `#FFFFFF` | `#184C5C` | `#D3E0EA` | `#184C5C` |
| 2 | `#00ADB5` | `#FFFFFF` | `#222831` | `#EEEEEE` | `#222831` |
| 3 | `#B68973` | `#FFFFFF` | `#1E212D` | `#FAF3E0` | `#1E212D` |
| 4 | `#D72323` | `#FFFFFF` | `#35393F` | `#EEEEEE` | `#35393F` |
| 5 | `#FB743E` | `#FFFFFF` | `#383E56` | `#E4F5EE` | `#383E56` |
| 6 | `#CF4647` | `#F5D061` | `#2A363B` | `#2A363B` | `#F5D061` |
| 7 | `#62768F` | `#FFFFFF` | `#41444B` | `#F6F4E6` | `#41444B` |
| 8 | `#CF1B1B` | `#FFFFFF` | `#423144` | `#FFEBE0` | `#900D0D` |
| 9 | `#006A71` | `#FFFFFF` | `#006A71` | `#FFFFDD` | `#006A71` |
| 10 | `#415F9D` | `#FFFFFF` | `#233B6E` | `#EFF0F4` | `#233B6E` |
| 11 | `#837ACF` | `#FFFFFF` | `#655E8A` | `#FFF3E2` | `#655E8A` |
| 12 | `#FC3A52` | `#FFFFFF` | `#0E2431` | `#F9B248` | `#0E2431` |

All presets follow the same logic: a single confident accent, white or near-white ground, deep desaturated text, and one soft tinted section color.

## Fixed colors

Semantic colors are the same on every tenant site regardless of theme: error `#E52121`, info `#4FB8FF` (tint `#e9f7ff`), success `#2ECC71` (tint `#DCFFDB`), warning `#FFC107`, body text on cards `#263238`.

## Design rules for tenant sites

- The customer's brand always wins: their logo in the header, their photos, their colors through the six tokens.
- Keep the booking flow obvious: one primary-colored booking CTA per view.
- Sections alternate between the main background and background 2 for rhythm.
- Follow the same cleanliness rules as the rest of Calendesk: generous whitespace, no drop-shadow stacks, simple cards.
