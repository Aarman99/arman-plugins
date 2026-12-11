---
name: arman-design-system
description: Design and build UI with the Nova / Qadam design system (Figma file "Qadam Design System", exam-prep web app for ЕНТ, IELTS and SAT). Use this skill whenever the user asks to design, draw, edit, review or implement any screen, page, component, icon, color, spacing, typography or prototype for Qadam or Nova, to find a component key or node id, to write CSS or code with the design tokens, or to extend the Figma file, even if they do not name the design system. Covers tokens (variables, text and effect styles), the component library with keys and properties, the icon set, layout patterns and the rules for writing to Figma through the MCP.
---

# Nova / Qadam design system

Figma file: **Qadam Design System**, file key `lEQhuF1jy49YvZmJqTSWqO`. Two pages:

- `Components`: 17 components and component sets, all bound to variables and styles.
- `Pages`: 27 screens at 1440 px (landing, auth, onboarding, plans, test, profile, dashboard, empty and loading states), wired as a click-through prototype.

Product: a Russian-language exam-prep site (ЕНТ, IELTS, SAT). UI copy is Russian; the brand tagline on auth screens is Kazakh ("Дайындық — табыстың кілті"). Font: Inter.

## Reference files (read only what the task needs)

| File | Read it when |
|---|---|
| `references/tokens.md` | You need a color, spacing, radius, text style or shadow: names, values, light-mode aliases, keys. |
| `references/keys.md` | You need a component: node id, key, properties and all variant values, variant keys. Also lists all 27 screens with node ids. |
| `references/icons.md` | You need an icon from the Simple Design System pack (25 icons with set keys). The in-file `Icon` component (see below) covers 21 of them. |
| `references/changelog.md` | You need history, or must check what is not done yet (known gaps). |

The references are snapshots. The Figma file is the source of truth. When a task depends on an exact name or value, read it from the file (`use_figma`, read-only) if you can, and trust the file over the reference. See "Known drift" at the end.

## Hard rules

1. **No hard-coded values.** Colors come from the `Color` variables, spacing from `Spacing`, corner radius from `Radius`, fonts from text styles, shadows from effect styles. Bind them (variable binding), do not paste hex values or numbers.
2. **Use semantic variables, never Primitives.** `Primitives` (blue/600, gray/50 ...) are hidden building blocks. Screens and components use `bg/*`, `text/*`, `border/*`.
3. **Reuse before building.** Check `keys.md` for an existing component first. Create a new one only when nothing fits, and then follow the same patterns (variant properties, text properties, bound variables).
4. **Icons:** use the local `Icon` set (`Name` and `Tone` variants). Do not paste raw vectors or emoji.
5. **Real text styles only.** Apply a named text style (for example `Label/Medium`) to every text node. Do not set font size or weight by hand.
6. **Mark invented content.** Testimonials, statistics and sample data that are not from the product must be labeled as examples (the landing uses a `Пример отзывов` badge). Do not present made-up numbers as facts.

Known allowed exceptions (fixed geometry, no matching token): Button vertical padding 10 px (M) and 14 px (L), Badge vertical padding 2 px, page side margin 120 px, fixed widths of components (Input Field 320, Answer Option 480, Choice Card 560, Toast 380).

## Tokens at a glance

Full list with keys is in `references/tokens.md`. CSS names: replace `/` with `-` and prefix: `bg/brand-subtle` → `var(--color-bg-brand-subtle)`, `spacing/xl` → `var(--spacing-xl)`, `radius/lg` → `var(--radius-lg)`.

| Need | Use |
|---|---|
| Page background | `bg/page` |
| Card / panel / header surface | `bg/surface` |
| Subtle fill (tracks, tables header, disabled) | `bg/subtle`, `bg/disabled` |
| Primary action | `bg/brand` (hover `bg/brand-hover`, pressed `bg/brand-strong`) |
| Tinted brand areas | `bg/brand-subtle`, `bg/brand-muted`; dark brand panel `bg/brand-strong` |
| Status fills | `bg/success`, `bg/danger` and `*-subtle` for backgrounds; `bg/warning-subtle`, `bg/info-subtle` |
| Overlay behind modals | `bg/scrim` |
| Headings, key text | `text/strong` |
| Body text | `text/default` |
| Secondary text, captions | `text/muted`; placeholders `text/placeholder`; disabled `text/disabled` |
| Text on brand fill | `text/on-brand` |
| Links, active text | `text/brand`, `text/brand-strong` |
| Status text | `text/success`, `text/danger` |
| Borders | `border/default` (cards), `border/strong` (inputs), `border/brand` (selected), `border/focus`, `border/success`, `border/danger` |

Spacing scale: xs 4, sm 8, md 12, lg 16, xl 24, 2xl 32. Radius: xs 4, sm 8, md 12, lg 16, xl 20, full 999. Typical use: buttons and inputs `radius/sm`; answer rows `radius/md`; cards `radius/lg`; large panels and modals `radius/xl`; avatars and pills `radius/full`.

Text styles: `Display/Display` 40/48, `Heading/H1` 36/44, `H2` 28/36, `H3` 20/28, `Title/Large` 20/24, `Title/Medium` 18/24, `Body/Large` 16/24, `Body/Medium` 14/20, `Label/Large` 16/24 semibold, `Label/Large Medium`, `Label/Medium` 14/20 semibold, `Label/Small` 12/20, `Caption/Caption` 12/16. Shadows: `Shadow/Small`, `Shadow/Medium` (cards), `Shadow/Large` (modals, floating cards).

## Components at a glance

Details, keys and all values: `references/keys.md`. Property names carry a Figma suffix (`Label#2:12`). Look the exact key up from `componentProperties` by prefix, do not hard-code it.

| Component | Use for | Key properties |
|---|---|---|
| Button | All actions | `Style` Primary / Secondary / Tonal, `Size` M / L, `State` Default / Hover / Pressed / Disabled, text `Label`, boolean `Icon` (trailing arrow) |
| Button Danger | Destructive action (size M) | text `Label` |
| Input Field | Text input | `State` Default / Focus / Error / Disabled / Filled / Success, text `Label`, `Value`, `Helper`, boolean `Search icon` |
| Nav Link | Menu items, sidebar | `State` Default / Active / Hover, text `Label`, boolean `Icon` |
| App Header | Signed-in pages | Set the current Nav Link to `State=Active` |
| Public Header | Landing and auth | Login and Sign up buttons |
| Card | Content card | text `Title`, `Body`, boolean `Icon tile` |
| Stat Card | KPI | text `Label`, `Value`, `Caption`, boolean `Icon tile` |
| Answer Option | Test answers | `State` Default / Selected / Correct / Wrong, text `Letter`, `Text` |
| Nav Number | Question navigator cell | `State` Default / Current / Answered, text `Number` |
| Choice Card | Onboarding choices | `State` Default / Selected, text `Title`, `Subtitle` |
| Badge | Status pills | `Tone` Brand / Success / Danger / Neutral, text `Label` |
| Feature Row | Plan features | `State` Included / Excluded, text `Text` |
| Toggle | Switch | `State` On / Off |
| Toast | Notification | `Tone` Success / Error / Info, text `Title`, `Body` |
| Logo | Brand mark | none |
| Icon | All icons | `Name` (21 icons), `Tone` (9 text colors) |

Icon names: Arrow right, Check, Check circle, Home, Book open, Calendar, Clock, Flag, Bell, User, Users, Mail, Settings, Log out, Bar chart, Trending up, Award, Target, Zap, Star, Search. Tones: Default, Muted, Strong, Brand, BrandStrong, OnBrand, Success, Danger, Disabled. Sizes 16, 20 or 24 (resize the instance). Missing icons (for example a close "X" or an alert): add them to the Icon set following the same pattern, or use a text glyph as a stopgap.

To show an icon inside a component, turn on its boolean (`Icon`, `Icon tile`, `Search icon`) and change the nested icon with `setProperties({ Name: 'Clock' })` on the nested `Icon` instance.

## Layout patterns

All desktop screens are 1440 px wide, background `bg/page`, content margin 120 px, section vertical padding 48 to 64 px, gaps from the Spacing scale.

| Screen type | Pattern |
|---|---|
| Landing | Public Header, hero (text column 580, test preview card with shadow, soft glow behind), alternating `bg/surface` and `bg/page` sections, CTA band in `bg/brand-strong` |
| Auth (login, register, password) | Split: left brand panel (`bg/brand-strong`, decorative shapes, mini cards) and right form column 400 px wide, centered |
| Onboarding | App-less header (Logo and "Пропустить"), centered column 560 px: step label, progress bar, H1, subtitle, Choice Cards or inputs, Back/Next buttons |
| Dashboard | App Header, greeting, search, continue card with ring plus two Stat Cards, charts row, subjects cards |
| Plans | Promo banner, billing switch, 3 equal plan cards (featured has `border/brand` 2 px), comparison table, FAQ |
| Test | Main column (meta badges, progress, question card with 4 Answer Options, actions) plus Navigator card 280 px |
| Profile | Sidebar 260 px (Nav Links with icons) plus content card; one screen per tab |
| Modals | A full copy of the screen with a `Scrim` frame and a centered modal frame (absolute positioned) |

Screens are named `Section / State` (for example `Test / Question 3`). Keep that convention.

## Writing to Figma through the MCP

1. Load the Figma skills first: `figma-use` is mandatory before `use_figma`; for new screens also `figma-generate-design`, for new components or tokens `figma-generate-library`. Create a session (`create_session`) once per task and pass `sessionId`.
2. Inspect before writing. Read the target page and the component you will reuse. Prefer small, retryable calls, and check for existing nodes by name first so a retry does not duplicate work.
3. Switch pages explicitly (`await figma.setCurrentPageAsync(page)`); components live on `Components`, screens on `Pages`.
4. Load every font style you use before touching text: Inter Regular, Medium, Semi Bold, Bold, Extra Bold.
5. Binding: colors via `figma.variables.setBoundVariableForPaint(...)`, numbers (padding, gap, radius) via `node.setBoundVariable(...)`, text via `setTextStyleIdAsync`, shadows via `setEffectStyleIdAsync`.
6. Auto layout: append a child to its parent first, then set `layoutSizingHorizontal = 'FILL'`. For wrapping text set a width and `textAutoResize = 'HEIGHT'`. Absolute children need `layoutPositioning = 'ABSOLUTE'` set after `appendChild`.
7. Instances: find component properties by key prefix (`Object.keys(inst.componentProperties).find(k => k.startsWith('Label'))`). Nested variants are changed with `setProperties` on the nested instance. Hide parts of an instance with `visible = false` rather than deleting them.
8. Component sets: build variants as components, then `figma.combineAsVariants`. To add a variant to an existing set, `clone()` places the copy outside the set, so move it in with `set.appendChild(clone)` and re-grid the set. Add component properties to the set (`addComponentProperty`) and reference them from child nodes.
9. `appendChild` returns nothing; do not chain on its result.
10. Prototype: set `reactions` with `setReactionsAsync`; navigation to the same frame is not allowed, skip those. Standard transition: dissolve 0.2 s. Set flow starting points on the page.
11. Verify visually: take one screenshot per finished screen or component set (`node.screenshot()` from `use_figma`) and fix clipping, overlap and unequal heights before reporting.
12. Plan limits: the Starter plan allows one mode per variable collection, so a dark theme cannot be added to `Color` without upgrading.

## Writing code (CSS, React, tokens export)

Use CSS variables derived from variable names (rule above). Example:

```css
.card { background: var(--color-bg-surface); border: 1px solid var(--color-border-default);
        border-radius: var(--radius-lg); padding: var(--spacing-xl); }
.btn-primary { background: var(--color-bg-brand); color: var(--color-text-on-brand);
               border-radius: var(--radius-sm); }
.btn-primary:hover { background: var(--color-bg-brand-hover); }
```

Fonts: Inter with the weights listed in the text styles. Map text styles to `font-size` / `line-height` pairs from `tokens.md`. Keep component names and variant names the same in code as in Figma.

## Copy conventions

- UI language: Russian. Short, direct labels ("Начать тест", "Завершить тест", "Сохранить изменения").
- Titles in sentence case. Show numbers with context ("3 из 5", "18 / 20").
- Encouraging, not childish, tone in empty and result states.
- Do not use emoji in UI; use the Icon set or plain symbols that render in Inter.

## Before you finish

- Every fill, stroke, radius, gap and text uses a variable or style.
- Nothing is clipped; repeated cards have equal height; texts fit their containers.
- New components have a description, text properties for editable text and are placed on `Components`.
- New screens are named `Section / State`, sit in the grid on `Pages` and are connected in the prototype.
- If you added or renamed tokens, components or icons, update the matching reference file and add a line to `changelog.md`.

## Known drift (as of the last snapshot)

- `tokens.md` was exported before these additions: variable `bg/brand-hover`, and 13 extra Primitives meant for a dark theme (`gray/800`, `gray/750`, `blue/300`, `blue/400`, `blue/800`, `blue/950`, `green/500`, `green/950`, `red/400`, `red/500`, `red/950`, `orange/950`, `sky/950`). The dark mode itself does not exist yet.
- `keys.md` descriptions for Button, Input Field and Nav Link predate the Hover, Pressed, Filled, Success states and the icon properties.
- Icon variant keys are not listed; import the `Icon` set by key and select the variant by name.
- The Simple Design System icons are only referenced as source geometry; the file does not depend on that library at runtime.
- `changelog.md` ends at 0.4.0 and does not list icons, charts, state variants, Toast, the empty and loading screens, or the landing additions.
