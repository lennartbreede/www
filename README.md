# Lennart Breede

Personal website for Lennart Breede.

## Typography

Geist Serif is self-hosted in [`fonts/GeistSerifVF.woff2`](fonts/GeistSerifVF.woff2), sourced unchanged from the [`geist` 1.9.1 package](https://www.npmjs.com/package/geist/v/1.9.1). Its SIL Open Font License and copyright notice are included in [`fonts/Geist-OFL.txt`](fonts/Geist-OFL.txt).

## Color palette

The site uses [Flexoki](https://stephango.com/flexoki) by Steph Ango (MIT licensed) and adapts to the visitor's system color scheme. The palette is defined in [`style.css`](style.css). Bio links match the muted prose and are underlined at rest. Hover and keyboard focus turn them orange and thicken the underline. Social icons stay muted until hovered or focused, and keyboard focus has an orange outline.

| Use | Light mode | Dark mode |
| --- | --- | --- |
| Page background | `#fffcf0` | `#100f0f` |
| Primary text | `#100f0f` | `#cecdc3` |
| Muted text | `#6f6e69` | `#9f9d96` |
| Link text and underline | `#6f6e69` | `#9f9d96` |
| Link hover and focus text | `#bc5215` | `#da702c` |
| Keyboard focus outline | `#bc5215` | `#da702c` |
| Social hover and focus background | `#f2f0e5` | `#1c1b1a` |

### Logo

The hand-drawn logo uses `logo-black.png` as a CSS alpha mask and inherits the heading's text color: ink `#100f0f` in light mode and warm light gray `#cecdc3` in dark mode. Its original color variants remain in `assets/brand/`:

- `logo-red.png`
- `logo-black.png`
- `logo-white.png`
