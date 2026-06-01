# Design System — Priyanshu Sharma Personal Site

## Product Context
- **What this is:** Personal portfolio and about page for Priyanshu Sharma, software engineer
- **Who it's for:** Recruiters, collaborators, anyone who just Googled you
- **Space/industry:** Software engineering personal site
- **Project type:** Single-page personal site

## Memorable Thing
> "I build real things."

Every design decision defers to this. No fluff. Work earns its place by existing.

## Aesthetic Direction
- **Direction:** Honest document — text-forward, utilitarian, zero decoration
- **Decoration level:** Minimal. Typography does all the work.
- **Mood:** Reads like something a serious engineer typed, not assembled in Figma. Confident without trying. The absence of onboarding copy is the design statement.

## Typography
- **Name / section headings:** Fraunces (opsz 9–144, wght 600) — oldstyle serif, unusual in engineer portfolios by design. Warmth and confidence without trendiness.
- **Body / UI text:** Geist (wght 300–500) — clean, startup-pedigreed, excellent at small sizes
- **Dates / metadata / links:** Geist Mono (wght 400–500) — pairs with Geist, used for dates, inline code, URLs, section labels
- **Loading:** Google Fonts CDN
  ```
  https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,600;9..144,700&family=Geist:wght@300;400;500&family=Geist+Mono:wght@400;500&display=swap
  ```
- **Scale:**
  - Name: `clamp(28px, 5vw, 42px)` — Fraunces 600, tracking -0.02em
  - Section labels: `11px` — Geist Mono, uppercase, tracking 0.10em
  - Company name: `14px` — Geist 500
  - Role / body: `12–15px` — Geist 400
  - Dates: `10px` — Geist Mono, muted

## Color
- **Approach:** Restrained. One accent, used only on links and interactive elements.
- **Background:** `#F9F7F4` — warm off-white, paper-like. Not cold white, not dark navy.
- **Surface:** `#F1EDE7` — slightly deeper warm tone for secondary areas
- **Primary text:** `#18181B` — near-black, warm undertone
- **Muted text:** `#71717A` — dates, roles, supporting copy
- **Accent:** `#0F4D92` — Oxford blue. Already the resume brand color. Used only on links.
- **Accent hover:** `#0A3A70`
- **Border:** `#E4DDD5` — warm border, matches the off-white palette
- **Dark mode background:** `#141210`
- **Dark mode surface:** `#1C1917`
- **Dark mode text:** `#E8E3DC`
- **Dark mode muted:** `#79716B`
- **Dark mode accent:** `#4A90D9`
- **Dark mode border:** `#292524`
- **Semantic:** success `#22C55E`, warning `#F59E0B`, error `#EF4444` (standard; used sparingly if at all)

## Spacing
- **Base unit:** 8px
- **Density:** Comfortable — generous enough to breathe, not so loose it loses document feel
- **Scale:** xs(4) sm(8) md(16) lg(24) xl(40) 2xl(64)
- **Line height:** Body 1.65–1.7, notes 1.6, name 1.1

## Layout
- **Approach:** Single column, document-style
- **Max content width:** `640px`, centered
- **Logo column:** `40px` fixed, dates right-aligned in `auto` column
- **Work entry grid:** `40px [logo] | 1fr [content] | auto [date]`
- **Border radius:** logos `7px`, project icons `8px`, inputs `4px`
- **No hero image. No section anchors. No nav.** Reads top to bottom like a letter.

## Page Structure (in order)
1. Name (Fraunces, large)
2. Bio (one paragraph, Geist, full text color)
3. Links (github · email · linkedin — Geist Mono, muted)
4. `EDUCATION` — UWaterloo BCS, 2021–2026
5. `WORK` — reverse chronological, each entry: `[logo] company · role · note | date`
6. `BUILDING` — trypaloma.app (current), snacksync.org
7. Footer — github.com/hydroxyhelium · email

## Company Logos
All logos are small square icons (32×32px, 7px border-radius, 1px warm border):
- **Mercury** — `https://mercury.com/favicon.ico`
- **Amazon** — `https://www.amazon.com/favicon.ico`
- **Manulife** — inline SVG: three green diagonal parallelograms extracted from the 2018 brand mark (`fill: #00ac5b`). viewBox `"67.9 185.1 5.3 6.0"` from the official Wikimedia SVG.
- **BotBuilt** — `https://www.botbuilt.com/favicon.ico`
- **JAM3** — `https://www.jam3.com/favicon.ico`
- **UWaterloo** — `https://uwaterloo.ca/favicon.ico`

## Project Logos
- **Paloma** — `https://trypaloma.app/brand/paloma-mark.svg` (28×28, 8px radius, dark bg built into SVG)
- **SnackSync** — `https://snacksync.org/assets/LogoWhite.svg` (white fill, displayed on `#111` dark badge background, 4px padding)

## Motion
- **Approach:** None. Zero transitions on layout or content.
- **Links:** `border-bottom: 1px solid transparent` → `border-bottom-color: var(--accent)` on hover. That's the entire interaction model.
- **Theme toggle:** `background 0.2s, color 0.2s` on `body` only.

## Bio Copy (exact)
> Software engineer at Mercury. Built snacksync.org, building trypaloma.app — OS-wide autocomplete that learns from your own workflow, entirely on-device. I like hard problems.

## Decisions Log
| Date | Decision | Rationale |
|------|----------|-----------|
| 2026-06-01 | Fraunces serif for name/headings | Engineers almost never use serif — it reads as confident and particular, not trendy. The deliberate departure is the point. |
| 2026-06-01 | Oxford blue `#0F4D92` as sole accent | Already the resume brand color. One accent used sparingly earns its meaning. |
| 2026-06-01 | No project cards | Work earns its place by existing, not by being wrapped in a shiny component. Plain text entries with one honest line. |
| 2026-06-01 | Section labels in Geist Mono uppercase | Cleaner contrast with Fraunces content headings than serif lowercase. |
| 2026-06-01 | Manulife: three green parallelograms only | Horizontal wordmark breaks the logo column rhythm. The brand mark (three diagonal stripes) is still recognizable and fits the 32px square. |
| 2026-06-01 | Merged Mercury intern + FTE into one entry | Sept 2025–present covers both stints cleanly. Avoids two near-identical rows. |
