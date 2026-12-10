# Lennart Breede

Personal website for Lennart Breede.

## Typography

Geist Serif is self-hosted in [`fonts/GeistSerifVF.woff2`](fonts/GeistSerifVF.woff2), sourced unchanged from the [`geist` 1.9.1 package](https://www.npmjs.com/package/geist/v/1.9.1). Its SIL Open Font License and copyright notice are included in [`fonts/Geist-OFL.txt`](fonts/Geist-OFL.txt).

## Color palette

The site uses [Flexoki](https://stephango.com/flexoki) by Steph Ango (MIT licensed) and adapts to the visitor's system color scheme. The palette is defined in [`style.css`](style.css). Bio links are orange and underlined at rest. Hover and keyboard focus shift them one orange step (darker in light mode, lighter in dark mode) and thicken the underline. Social icons stay muted until hovered or focused, and keyboard focus has an orange outline.

| Use | Light mode | Dark mode |
| --- | --- | --- |
| Page background | `#fffcf0` | `#100f0f` |
| Primary text | `#100f0f` | `#cecdc3` |
| Muted text | `#878580` | `#9f9d96` |
| Link text and underline | `#bc5215` | `#da702c` |
| Link hover and focus text | `#9d4310` | `#ec8b49` |
| Keyboard focus outline | `#9d4310` | `#ec8b49` |
| Social hover and focus background | `#f2f0e5` | `#1c1b1a` |

### Logo

The hand-drawn logo uses `logo-black.png` as a CSS alpha mask and inherits the heading's text color: ink `#100f0f` in light mode and warm light gray `#cecdc3` in dark mode. Its original color variants remain in `assets/brand/`:

- `logo-red.png`
- `logo-black.png`
- `logo-white.png`
