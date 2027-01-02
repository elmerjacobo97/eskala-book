---
version: 1.0.0
name: Eskala Book Design System
description: Dark-default technical editorial system for a personal knowledge base — Eskala "Almagre" palette, semantic status tokens, Geist Pixel / Sans / Mono typography, concentric radii, and hairline border discipline.
---

## Overview

Eskala Book uses a **dark-default technical editorial system** built for long-form reading and fast scanning: a warm near-black canvas (`#141212`), subtle tonal surface elevation (`#1b1918`, `#211e1d`, `#272423`), chalk typography (`#f1ece9`), a single Almagre accent (`#e8563a`), used rarely, and muted status hues (`success`, `danger`, `warning`, `info`) for note levels, callouts, and `// Good` / `// Bad` code diffs.

An explicit light theme (`:root[data-theme='light']`) preserves the same semantic structure, contrast hierarchy, typography, and geometry.

All CSS custom properties and Tailwind CSS v4 `@theme` tokens live in `src/styles/global.css`. Components consume semantic Tailwind utilities (`bg-canvas`, `text-foreground`, `text-secondary`, `text-muted`, `border-rule`, etc.), never raw scale tokens (`--ink-*`, `--chalk-*`, `--almagre-*`, `--sage-*`, `--rose-*`, `--ochre-*`, `--steel-*`).

## Color System

### Semantic tokens (dark default vs light theme)

| Token                    | Dark (`:root`) | Light (`data-theme='light'`) | Role                                              |
| ------------------------ | -------------- | ---------------------------- | ------------------------------------------------- |
| `--color-canvas`         | `#141212`      | `#f7f4f2`                    | Page background                                   |
| `--color-surface-inset`  | `#1b1918`      | `#eee9e6`                    | Cards, sidebar, code blocks, callouts, search     |
| `--color-surface`        | `#211e1d`      | `#e5dfdb`                    | Interactive hover surface, nested containers      |
| `--color-surface-raised` | `#272423`      | `#ffffff`                    | Icon wells, Mermaid nodes, raised states          |
| `--color-rule`           | `#38322f`      | `#dbd4cf`                    | Hairline borders and structural dividers          |
| `--color-rule-strong`    | `#574e4a`      | `#a89d97`                    | Button borders, hover borders, table headers      |
| `--color-foreground`     | `#f1ece9`      | `#1c1817`                    | Primary headings and strong text                  |
| `--color-secondary`      | `#cbc3be`      | `#443d3a`                    | Body prose, lead paragraphs                       |
| `--color-muted`          | `#9d938d`      | `#665d58`                    | Metadata, eyebrows, labels, inactive nav links    |
| `--color-accent`         | `#e8563a`      | `#b23a20`                    | Active nav links, icons, links hover |
| `--color-accent-fill`    | `#e8563a`      | `#b23a20`                    | Primary button fill, text selection fill          |
| `--color-on-accent`      | `#141212`      | `#ffffff`                    | Text on `--color-accent-fill`                     |

### Status tokens

| Token             | Dark      | Light     | Role                                           |
| ----------------- | --------- | --------- | ---------------------------------------------- |
| `--color-success` | `#a3b88c` | `#3f6b35` | `fundamento` level badge, `// Good` code lines |
| `--color-danger`  | `#f08ca0` | `#a02348` | `// Bad` code lines, errors                    |
| `--color-warning` | `#e0b866` | `#785508` | `avanzado` level badge                         |
| `--color-info`    | `#93b4c8` | `#2f5f7a` | `intermedio` level badge                       |

Status tints derive from `--tint-strength` (`12%` in dark, `10%` in light) via `color-mix(in srgb, <tone> var(--tint-strength), ...)`.

### Canvas discipline

- **Page grid:** the canvas carries one square `--spacing-grid-dot` dot every `--spacing-grid-cell`, painted in `--color-foreground` at `--grid-dot-strength` (`7%`). It lives on `html` only: cards, code blocks, popovers, and dialogs stay solid, print output omits it, and it never gets stronger than that.
- No gradients or glows on surfaces, heroes or cards. Hover states change the border or the surface step.
- `--color-danger` is rose, not red, so errors and `// Bad` lines never read as the Almagre accent. Inline code uses the foreground color for the same reason.

### Brand assets

- Logos are files in `public/brand/`, one per theme, never shapes or text written in code. The header logo (`book-logo-dark.svg` / `book-logo-light.svg`) is the mark plus the short name (`Book`); `Header.astro` picks the file and renders it at native size or a whole multiple, keeping `"Eskala Book"` as the accessible label.
- `public/icon.svg` is the only source for the favicon and the PNG icons. The Open Graph image keeps the full `"Eskala Book"` logo (`eskala-book-logo-dark.svg`).
- `EskalaSignature.astro` is the family signature: the plain text "Producido por Eskala", with a link on the name, in the footer and the sidebar footer. Every page with the logo also shows the signature, and it never uses the Eskala logo: inside a product, the only logo is the product's own.

## Typography

Three self-hosted typefaces of one family (`src/styles/fonts.css`), shared across Eskala products. Do not add another one. The rule: **Pixel to look at, Sans to read, Mono for what gets typed or copied.**

- **`--font-pixel`** (`Geist Pixel` Square): titles and standout figures rendered at `24px` or larger (`display`, `h1`, `h2`, `.prose h2`), never smaller. Single weight (`500`), never synthesize bold (`font-synthesis: none` on `html`).
- **`--font-sans`** (`Geist`): everything else, inherited from `<body>` — article prose, `h3` and card titles, sidebar, menus, buttons, forms, tables, labels, badges, metadata, and Mermaid diagram labels. Real weights `400`, `500`, `600` (plus real italic for prose `<em>`).
- **`--font-mono`** (`Geist Mono`): only commands, code (`<pre>`, `<code>`), keys (`<kbd>`), skill IDs, endpoint paths, and things people type or copy. Never use Mono for dates, counts, percentages, or ordinary metadata — use Sans with `tabular-nums` there.
- Labels use sentence case and normal letter spacing: no uppercase text.
- Counts, reading times, dates, and zoom percentages use `font-variant-numeric: tabular-nums` in Sans.
- Share images (`src/lib/og-image.ts`) follow the same rule using static `.woff2` files (`GeistPixel-Square.woff2` for the title, `Geist-Regular.woff2` for eyebrow, description, and footer), since Satori does not interpolate variable font axes.

| Token            | Size                                 | Family / Weight         | Role                                                             |
| ---------------- | ------------------------------------ | ----------------------- | ---------------------------------------------------------------- |
| `--text-display` | `clamp(2.75rem, 7vw, 6rem)`          | Geist Pixel (`500`)     | Home hero `<h1>` (44px–96px)                                     |
| `--text-h1`      | `clamp(2rem, 4vw, 3.25rem)`          | Geist Pixel (`500`)     | Note, Skills, and 404 page `<h1>` (32px–52px)                    |
| `--text-h2`      | `clamp(1.5rem, 2.2vw, 1.875rem)`     | Geist Pixel (`500`)     | Prose `<h2>`, Home and Skills section headings (24px–30px)       |
| `--text-h3`      | `clamp(1.125rem, 1.45vw, 1.375rem)`  | Geist Sans (`600`)      | Section card titles, prose `<h3>`, related notes heading         |
| `--text-lead`    | `clamp(1.0625rem, 1.5vw, 1.3125rem)` | Geist Sans (`400`)      | Taglines and note descriptions                                   |
| `--text-body`    | `clamp(0.9375rem, 1vw, 1.0625rem)`   | Geist Sans (`400`)      | Standard prose (`line-height: 1.65`)                             |
| `--text-meta`    | `0.875rem` (14px)                    | Geist Sans (`400`/`600`)| Buttons, quick links, search titles                              |
| `--text-micro`   | `0.8125rem` (13px)                   | Geist Sans (`400`/`500`)| Labels, badges, dates, footer meta                               |

## Concentric Radius Hierarchy

Corners follow a concentric scale — avoid `9999px` pill radii on buttons, badges, or cards:

| Token          | Value  | Usage                                                            |
| -------------- | ------ | ---------------------------------------------------------------- |
| `--radius-2xl` | `16px` | Major cards, topic panels, prev/next nav cards, unified strips   |
| `--radius-xl`  | `12px` | Nested containers, code blocks, callouts, icon wells, stat rails |
| `--radius-lg`  | `8px`  | Buttons, quick links, nav controls, search inputs                |
| `--radius-md`  | `6px`  | Compact chips, level/tag badges, inline code, `<kbd>`            |

## Border & Surface Discipline

- Separate major bands with a single hairline `1px solid var(--color-rule)` rule.
- Containers own a single `1px solid var(--color-rule)` border without drop shadows.
- Grids of adjacent cells inside a single container (such as stats rails or horizontal strips) use `gap: 1px; background: var(--color-rule)` so internal dividers never double up across responsive breakpoints.

## Layout & Breakpoints

| Token                  | Value                        | Role                                                  |
| ---------------------- | ---------------------------- | ----------------------------------------------------- |
| `--spacing-header`     | `4rem`                       | Sticky top bar (`h-header`, `top-header`)             |
| `--spacing-local-nav`  | `3rem`                       | Mobile bar (`Menú` + `En esta página`) below `lg`     |
| `--spacing-sidebar`    | `20rem`                      | Persistent left navigation sidebar                    |
| `--spacing-toc`        | `15rem`                      | Right "En esta página" TOC aside                      |
| `--container-content`  | `46rem`                      | Maximum reading measure for note prose (`max-w-content`) |
| `--container-page`     | `80rem`                      | Maximum container width on Home/standalone (`max-w-page`) |
| `--spacing-gutter`     | `clamp(1rem, 3.2vw, 2.5rem)` | Horizontal page padding (`px-gutter`)                 |

- `xl` (`>= 80rem`): 3-column note layout (sidebar + prose + TOC aside).
- `lg`–`xl` (`64rem`–`80rem`): 2-column layout (sidebar + prose; TOC hidden from aside).
- `< lg` (`< 64rem`): single-column layout; sidebar becomes a slide-over drawer triggered by `LocalNav`.

## Icons, Code, Diagrams & Search

- **Icons:** Lucide via `@lucide/astro`, imported individually (`@lucide/astro/icons/<name>`) and rendered through `src/components/Icon.astro` (default `size: 18`, `strokeWidth: 1.75` from `src/config/icons.ts`). Never use emoji or Unicode symbols as UI icons. Technology sections use brand logos from `simple-icons` (`siReact`, ...), passed to the same `Icon.astro` and painted in their official color, never in the accent; black logos (Next.js) follow the text color; keep Lucide for generic concepts.
- **Code blocks:** Shiki (`vesper` dark, `github-light` light) on `--color-surface-inset`. Comment lines beginning with `// Bad` or `// Good` are highlighted with `--color-danger` / `--color-success` by `src/lib/shiki-transformers.ts`.
- **Diagrams:** Mermaid (`astro-mermaid`) styled uniformly in `src/styles/global.css` across `flowchart`, `sequenceDiagram` and `stateDiagram-v2` (neutral baseline, subtle accent emphasis on decision diamonds, semantic optional node classes `:::ok`, `:::err`, `:::info`). Prefer `flowchart TD` for chains of 4+ steps so diagrams stay readable inline; `src/components/DiagramZoom.astro` adds a hover-revealed expand button (`Maximize2`) opening a native `<dialog>` lightbox.
- **Search:** Native `<dialog>` modal (`src/components/Search.astro`) styled with Tailwind semantic utilities and powered by Pagefind's headless JS API (`/pagefind/pagefind.js`), with section/level filters (`data-pagefind-filter` in `NoteLayout.astro`), recent searches persisted in `localStorage` and keyboard navigation (`⌘K`, `↑`/`↓`, `↵`, `Esc`).

## Motion

- Easing: `--ease-motion: cubic-bezier(0.22, 1, 0.36, 1)`.
- Fast micro-interactions: `--default-transition-duration: 200ms` (hover borders, links, chevrons, copy state).
- Reduced motion: `@media (prefers-reduced-motion: reduce)` collapses transition durations to `0.001ms`.
