# Mobile app (Calendesk for employees)

How the Calendesk mobile app looks and behaves. It follows Material Design 3 with a deliberately softened version of the brand palette, set in Inter. Light theme only. Working example: [`../examples/mobile-app.html`](../examples/mobile-app.html).

## Color

The mobile palette softens the web brand colors on purpose; keep the soft values on mobile and the saturated ones on web.

| Role | Hex | Container |
|---|---|---|
| Primary (soft purple) | `#9F4FDD` | `#F4E3FF` |
| Secondary (soft teal) | `#4FBBD6` | `#E0F7FB` |
| Tertiary (purple-pink) | `#B366B3` | `#FFE8F0` |
| Success | `#4ADB4A` | `#E8F8E8` |
| Error | `#E85A5A` | `#FFEBEB` |
| Warning | `#8B5000` | `#FFDDB3` |
| Info | `#66A3FF` | `#EBF4FF` |

Neutrals: text `#2A2A2A`, secondary text and icons `#5F5F5F`, outlines `#E2E2E2` and `#F0F0F0`, surfaces white, section backgrounds `#F5F5F5`. The one dark element is the toolbar/app bar: `#333741` with white content, matching the splash screen.

## Typography (Inter)

Material 3 type scale with weight overrides only: headlines and titles at 600, labels at 500, body at 400. Line heights 1.2 (tight), 1.5 (normal), 1.8 (loose).

## Shape and spacing

- Radius scale: 4 / 8 / 12 / 16 / 24px, pills at 999. Buttons and inputs 12px, cards and FAB 16px, dialogs 20px.
- Spacing scale: 2 / 4 / 8 / 12 / 16 / 20 / 24 / 32 / 48px.
- Heights: buttons 32 / 40 / 48px, inputs 48px, list items 56px.
- Elevation is subtle: cards 2, dialogs and FAB 6.

## Components

- Buttons: filled primary (12px radius, 48px tall, 16px/600 label), outlined secondary with a 1.5px primary border, text buttons for tertiary actions, filled red for destructive.
- Inputs: always outlined, 12px radius, `#E2E2E2` border, 2px primary border when focused.
- Cards: white, 16px radius, soft shadow.
- App bar: dark `#333741`, centered 20px/600 title, white icons. The calendar home screen uses a pill-shaped date selector in the bar.
- Navigation: calendar-centric single screen with a drawer; no bottom navigation bar. Native back button only.
- Status chips: pastel container with deep same-hue text, 8px radius (approved `#4ADB4A` on `#E8F8E8`, awaiting `#8B5000` on `#FFDDB3`, cancelled `#E85A5A` on `#FFEBEB`, done `#66A3FF` on `#EBF4FF`, blocked time `#D688E2` on `#F4E3FF`).
- Switches: green `#4ADB4A` when on.

## Motion

Durations: 150ms (fast) / 250ms (normal) / 350ms (slow) / 500ms. Screen transitions slide in from the right on both platforms.
