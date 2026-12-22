# SpeakUp English design system (v1)

A small, dependency-free design system. It lives in the `<style>` block at the top of `index.html` (layers: tokens, base and type, shell, components, motion and accessibility) and in the helper functions at the start of the main script. No library, build step or extra file is needed.

## Principles
Modern, intelligent, trustworthy, welcoming. Dark by default, with a light theme. Compact cards, soft shadows, one accent family (blue to purple), gold reserved for Premium.

## Design tokens
Tokens are CSS variables on `:root`. Change a value once and the whole app follows.

| Token | Dark | Light | Use |
|---|---|---|---|
| `--bg` | #0B1424 | #F4F7FD | Page background |
| `--bg2` | #111F35 | #FFFFFF | Header, navigation, menu, inputs |
| `--card` | #172943 | #FFFFFF | Cards |
| `--card2` / `--sf` | #1D3354 / #1E3558 | #F2F6FF / #E8EFFD | Pressed state, soft surfaces, chips, tracks |
| `--ink` / `--mut` | #F5F7FC / #A6B4C8 | #0F1B33 / #52627A | Primary / secondary text |
| `--pri` | #3978F6 | #2F66E0 | Brand blue: focus, progress, accents |
| `--btn1` to `--btn2` | #3170EA to #2A62DF | #2F66E0 to #2557C8 | Button gradient (kept dark enough for white text) |
| `--pri-t` | #8DB4FF | #2456C7 | Blue used as text or icon colour |
| `--sec` | #8667EF | #6B4BD6 | Purple: progress end, gradients |
| `--gold` / `--gold-t` | #F2C66D | #F2C66D / #8A5A00 | Premium fills / gold text |
| `--ok` / `--bad` | #35B98A / #F16B72 | #167A5B / #C8363F | Success / error |
| `--line` | #263E5E | #DCE5F4 | Borders |

Spacing: `--s1` 4, `--s2` 8, `--s3` 12, `--s4` 16, `--s5` 20, `--s6` 24, `--s7` 32 px.
Radii: `--r-sm` 10, `--r-md` 14, `--r-lg` 18, `--r-pill` 999 px.
Shadows: `--sh1` (cards), `--sh2` (hero, menu, dialog), `--shn` (bottom navigation).
Motion: `--ease` cubic-bezier(.2,.7,.2,1), 120 to 280 ms. All animation stops when the phone asks for reduced motion.

All text pairs listed above measure at least 4.5:1 against their usual backgrounds in both themes (checked automatically).

## Typography
Font: Inter (400, 500, 600, 700) loaded from Google Fonts, with Roboto and system fonts as the fallback if offline.

| Role | Size and weight | Where |
|---|---|---|
| Screen title | 24 / 700 | `h2`, hero heading |
| Section title | 18 / 600 | `h3` |
| Card title | 16 / 600 | `.card b` |
| Body | 15 / 400 | default text |
| Caption | 13 / 400 | `small`, `.note` |
| Button | 15 / 600 | `.b` |
| Navigation label | 11 / 600 | `nav button` |

## Components
| Component | Markup or helper | Notes |
|---|---|---|
| Primary button | `<button class='b'>` | Gradient, 46 px high. Variants: `.alt` (secondary), `.ghost`, `.gold` (Premium), `.sm`, `.w` (full width) |
| Icon button | `<button class='ic'>` | 44 px round. Always add `aria-label` |
| Icons | `ico('home', 22)` | Inline SVG, 24-px grid, current text colour. Names are listed in `ICN` |
| Card | `.card`, `.card.tap` | Compact, 14/16 px padding. `.tap` adds the pressed effect |
| Learning list row | `.row`, `.card.tap` | Title on the left, action on the right |
| Feature tile | `.tile` + `.mt` icon tile | Two-column grid on Home |
| Progress bar | `.bar > i` | Blue to purple, animated width |
| Circular progress | `ring(percent, size, bigText, smallText)` | Accessible `role=img` with a percent label |
| Premium banner | `premBanner()` / `.pbn` | Hidden for active members |
| Navigation item | `nav button` with `.ni` | Icon pill shows the active tab |
| Input | `<label><small>Label</small><input></label>` | 16 px text, blue focus ring |
| Chip and segmented control | `.chip`, `.seg button`, `.on` | 44 px high |
| Dialog | `dialog({title,text,ok,cancel,onOk})` | Modal, closes on Esc or outside tap |
| Menu sheet | `.ov` + `.sheet` + `.o.mi` | Slide-in drawer with icon tiles |
| Loading | `loading('Text')` | Spinner, `role=status`. Skeleton: `.sk` |
| Empty state | `empty('icon','Title','Text',buttonHtml)` | |
| Message | `notice('Text')`, `errBox('Text')`, `notice(t,'ok')` | Error, info or success with an icon. Errors use `role=alert` |
| Theme choice | `themeCard()`, `setTheme('dark'/'light'/'auto')` | Stored on the phone under `su_theme` |

## Themes
Dark is the default. Account, then Appearance, offers Dark, Light or Match phone. The choice is stored in `localStorage` (`su_theme`) and the browser bar colour follows it.

## Accessibility
Contrast of at least 4.5:1 for text, 44 px touch targets for buttons, chips and navigation, visible keyboard focus, `aria-label` on icon-only buttons, `role=alert` for errors, reduced-motion support, no layout overflow from 320 to 412 px wide.

## Adding to the system
Add a token before adding a colour. Reuse a component class before writing a new one. Keep colours as `var(--token)` so both themes keep working. Put any new icon path in `ICN`.
