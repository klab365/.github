# klab365 design guide

Use this for klab365 websites, apps, docs and slides. Copy [`tokens.css`](tokens.css) into web projects.

![Overview](overview.png)

## Colours

One accent, blue-green. Everything else is a neutral with a hint of the same hue.

| Token | Light | Dark | Use |
| --- | --- | --- | --- |
| `bg` | `#f4f8fa` | `#091a21` | Page background |
| `panel` | `#e0ecf0` | `#102a34` | Boxes, code blocks |
| `ink` | `#0b2029` | `#e6f1f4` | Text |
| `soft` | `#455c66` | `#9db6bf` | Secondary text |
| `line` | `#bdd0d7` | `#25444f` | Dividers |
| `accent` | `#006a80` | `#45cbd6` | Links, buttons, logo detail |
| `on-accent` | `#ffffff` | `#06171d` | Text on the accent |

Light is the default theme. Offer a switch to dark.

## Type

| Font | Use | Weight |
| --- | --- | --- |
| [JetBrains Mono](https://www.jetbrains.com/lp/mono/) | Headings, navigation, labels, code | 600 |
| [Source Sans 3](https://github.com/adobe-fonts/source-sans) | Body text | 400, 600 for emphasis |

Body text is 18px with a line height of 1.6. Headings are 36px and 24px, 30px for the main heading on phones. Host the fonts yourself.

## Logo

The `a` in klab365 is written as `{}\`, followed by a cursor block.

| File | Use |
| --- | --- |
| [`logo/logo-light.svg`](logo/logo-light.svg) | On light backgrounds |
| [`logo/logo-dark.svg`](logo/logo-dark.svg) | On dark backgrounds |
| [`logo/icon.svg`](logo/icon.svg) | Favicon, avatar, app icon |

- Leave space around the logo, at least the width of the cursor block.
- Below about 100px width, use the icon instead.
- Only the cursor may blink, and not when the user prefers reduced motion.
- Don't recolour, stretch or outline the logo. In text, write **klab365** in lower case.

## Shapes and layout

- Square corners, no shadows, no gradients.
- Separate content with thin lines and space before reaching for boxes.
- Left-align text and keep lines under about 65 characters.
- Buttons are solid accent. One per view, everything else is a link.

## Photos

Natural colours, calm background. The background may get a light blue-green tint, faces stay untouched.

## Words

- Short, concrete sentences. Say what something does.
- Write in the first person: "I build", not "we deliver".
- Tagline: **Full-stack software engineering, from MCU to cloud**
