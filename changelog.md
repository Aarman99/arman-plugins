# Changelog — Qadam Design System

Figma file: `lEQhuF1jy49YvZmJqTSWqO` (pages: `Components`, `Pages`).
Source of values: original Qadam file (`3w4Tf0nJhPsLOksigMoaO7`, copy `RciQgS5xMUkBhXMZrf8PPw`), which had no variables, styles or components.

## 0.4.0 — 2026-12-09 — Test questions 3–5

### Added
- Screens `Test / Question 3`, `Test / Question 4` and `Test / Question 5` (clean, without the finish modal). Question text for 3 and 4 and the correct answers come from the result screen; answer options and timers (05:26, 03:41) are invented.
- Prototype links for the full test chain: Intro → Q1 → Q2 → Q3 → Q4 → Q5 → Finish modal → Result (66 links).
- Navigator cells 1–5 on all question screens jump to the matching question.

### Changed
- `Test / Finish modal` and `Test / Result` moved right in the row to keep the order.
- Finish modal: "Назад" now goes to Q4, "Вернуться к тесту" goes to Q5.

## 0.3.0 — 2026-12-09 — Prototype

### Added
- Click-through prototype (137 links) across all screens: shared header (Главная, Практика, Тарифы, Профиль, logo, avatar), auth, onboarding, plans and confirm modal, dashboard, test, profile menu.
- Flow starting points: Site: from landing, Sign in, Sign up and onboarding, Take a test, Choose a plan.

### Notes
- Transition: dissolve 0.2 s. Modals are separate screens, not overlays.
- Self-links are skipped (Figma does not allow a node to link to its own frame).
- Inputs and answer options are not interactive.

## 0.2.0 — 2026-12-08 — All screens of the original

### Added
- `Pages` page: 22 screens at 1440 px.
  - Landing (not in the original).
  - Login, Register, Password / Forgot, Password / Check email.
  - Onboarding 1–4 and Onboarding Done.
  - Dashboard.
  - Plans / Default and Plans / Confirm modal.
  - Test / Intro, Question 1, Question 2 (answered and flagged), Finish modal, Result.
  - Profile / Personal data, Notifications, History, Settings.
- Components: Logo, App Header, Public Header, Stat Card, Nav Number (3 states), Choice Card (2), Feature Row (2), Toggle (2), Button Danger.
- Variables `bg/success` and `bg/danger` in the Color collection.

### Changed
- The first draft of `Test` (one question screen) was replaced by the five test screens above. Question 1 no longer has an answer selected, as in the original.
- Landing: cards in "Exam Cards" and "Steps" now have equal height.

### Fixed
- Plans: the last line of each plan's feature list was clipped; the list now hugs its content.

## 0.1.0 — 2026-12-04 — Foundations and base components

### Added
- Variable collections: Primitives (21), Color (30 semantic, mode `Light`), Spacing (6), Radius (6), with scopes and CSS code syntax.
- 13 text styles (Inter): Display, Heading H1–H3, Title Large/Medium, Body Large/Medium, Label Large/Large Medium/Medium/Small, Caption.
- 3 effect styles: Shadow Small, Medium, Large.
- Components on `Components`: Button (Style × Size × State, 12 variants), Input Field (4 states), Nav Link (2), Answer Option (4), Badge (4 tones), Card.
- Reference files: `icons.md` (25 icons from Simple Design System), `tokens.md` (variables and style keys).

## Known gaps

- No dark theme: Color has only the `Light` mode.
- No icons used in components or screens; some glyphs (✓, ✕, ↺, @) replace the emoji of the original.
- Vertical padding of Button (10 and 14 px) and Badge (2 px) is hard-coded: the spacing scale has no such values.
- Question screens 3 and 4 use made-up options; the original had no such frames.
- History empty state is not drawn.
- Variables and styles have no descriptions.
