# Admin panel (admin.calendesk.com)

How the Calendesk admin panel looks and behaves. It follows Material Design with Calendesk theming, set in Roboto with Material Design Icons. Working example: [`../examples/admin-panel.html`](../examples/admin-panel.html).

## Color

| Color | Hex | Role |
|---|---|---|
| Purple | `#7F0CCD` | Primary actions, active states |
| Teal | `#0B99B8` | Supporting actions |
| Blue | `#3B6BE7` | Links, informational CTAs |
| Dark | `#263238` | Body text |
| Grey | `#979797` | Hints and captions only (low contrast, never for information) |
| Error red | `#E52121` | Destructive actions, errors |
| Amber | `#ffb706` | Warnings |
| Green | `#1ED91D` | Success indicators |
| Success tint | `#DCFFDB` | Success backgrounds |
| Pink | `#F4E3FF` | Table row hover and selection |
| Snow grey | `#F1F6FA` | Alternative page background |
| Outline grey | `#E6E8EC` | Hairline borders |

## Chrome

- Navigation drawer: 240px expanded, 72px mini, with the brand gradient `linear-gradient(180deg, #8208cd 0%, #0c96b8 100%)`. Items are white at 80% opacity, rising to 100% with a `rgba(255,255,255,0.2)` circle behind the icon when hovered or active.
- App bar: transparent, sitting on the page background, with the page title at 34px regular weight and a thin indeterminate progress bar in purple during loading.
- Below 960px the drawer becomes an overlay and dialogs go fullscreen.

## Typography (Roboto)

| Role | Size / weight |
|---|---|
| Page title | 34px / 400 |
| Dialog title, section heading | 24px / 400 |
| Card heading | 20px / 500 |
| Body, form values | 16px / 400 |
| Secondary body | 14px / 400 |
| Table column headers | 14px / 500, 60% opacity |
| Captions, metadata | 12px / 400 |

## Components

- Buttons: flat filled purple for the primary action (4px radius, no elevation), outlined for secondary, text-only for tertiary, filled red for destructive. Never two primary buttons side by side.
- Cards: elevated shell cards for page content, outlined cards with 16px padding for sections, outlined with 24px padding for feature highlights. Radius 8px, large surfaces 16px.
- Forms: always outlined inputs (never filled), labels on the field, required fields marked with an asterisk. Purple switches and checkboxes.
- Data tables: row hover and selected rows tint pink `#F4E3FF`; column headers 14px medium at 60% opacity; tables collapse to cards below 960px.
- Dialogs: white card with a flat 56px toolbar, round close button top-left, optional outlined action top-right; fullscreen on mobile. Confirmations are compact (max 400px).
- Chips: extra-small status chips always pair a tint background with a readable text color (see the status map below). Filter chips use the pale blue `#D8EFFF` with purple text and a close icon.
- Notifications: success toast on `#DCFFDB` with green text, error on `#F8C8C8` with red text, warnings persistent.
- Icons: Material Design Icons, one consistent set, no emoji in UI.

## Status colors

| Status | Text | Background |
|---|---|---|
| Approved | white | `#1ED91D` |
| Done | `#3B6BE7` | `#E0F4FF` |
| Awaiting payment | `#263238` | `#FFF5DB` |
| Cancelled | `#E52121` | `#F8C8C8` |
| Active subscription | `#263238` | `#DCFFDB` |

## The employee color wheel

Every employee gets a pastel color; their bookings, calendar events, and chips render as that pastel background with a deep same-hue text color. The 27 pairs (text on background):

`#AC421A`/`#FFE5DB` · `#867717`/`#FFFDE8` · `#677813`/`#F9FFDA` · `#2C670F`/`#E7FFDB` · `#115F69`/`#E4FCFF` · `#163295`/`#E1E8FF` · `#72104A`/`#FFD7EE` · `#263238`/`#F8C8C8` · `#E55721`/`#F8D5C8` · `#E59821`/`#F8E5C8` · `#E5D121`/`#F8F4C8` · `#AFCC1F`/`#EBF2C7` · `#83CC1F`/`#E0F2C7` · `#58CC1F`/`#D5F2C7` · `#1FCC49`/`#C7F2D2` · `#1FCC86`/`#C7F2E1` · `#1FCCB8`/`#C7F2ED` · `#1FB8CC`/`#C7EDF2` · `#1FA1CC`/`#C7E8F2` · `#1F89CC`/`#ABD3EC` · `#1F6BCC`/`#ABC7EC` · `#1F46CC`/`#C7D1F2` · `#221FCC`/`#ACABEC` · `#5E1FCC`/`#C3ABEC` · `#831FCC`/`#D1ABEC` · `#AC1FCC`/`#E0ABEC` · `#CC1F85`/`#ECABD1`

Special cases: unavailable/blocked time is `#D688E2` on `#F4E3FF` with a diagonal hatch texture, cancelled bookings are `#E52121` on `#F8C8C8`, events without an assigned color fall back to `#2ECC71` on `#DCFFDB`.

## Calendar

- Today's column tints pale cyan `#ecfbff`; weekends stay untinted.
- Event pills: 6px radius, employee pastel background with the matching deep text.
- Grid chrome is minimal: faint borders, 14px medium column headers at 60% opacity.

## Charts

Categorical palette in fixed slot order: `#7F0CCD`, `#0B99B8`, `#B8820F`, `#E96E4C`, `#3B6BE7`, `#4F8A21`. Sequential ramps run from `#F4E3FF` to `#7F0CCD`; diverging scales run `#3B6BE7` to `#E96E4C` with `#E6E8EC` as the neutral midpoint. Do not use generic Material chart colors.

## Spacing

4px base grid: 4 / 8 / 16 / 24 / 32px steps, with 32px page gutters on desktop.
