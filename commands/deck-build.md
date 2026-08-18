# deck build — Assemble an HTML presentation from a Markdown config

Turn a presentation config (`.md`) into a single self-contained HTML file.

**Aliases:** `deck html`
**Usage:** `deck build <config.md> [--theme <name>] [--out <path>]`

---

## 1. Purpose

Read a Markdown config, resolve its theme and components, render each slide, and write one HTML file with all CSS, JS, and SVG inlined. The output must open correctly by double-click, with no server and no network.

---

## 2. Inputs — read these, in this order

| # | File | Why |
|---|---|---|
| 1 | The config file passed as an argument | Content and settings |
| 2 | `themes/{theme}/colors.css` | Colour tokens (theme from frontmatter, default `cosmic`) |
| 3 | `themes/{theme}/company.yaml` | Nav wordmark, closing slide, footer defaults |
| 4 | `themes/{theme}/logos/{logo}.svg` | Logo, per frontmatter `logo:` (default `mark`) |
| 5 | `templates/presentation.html` | The HTML skeleton |
| 6 | `components/backgrounds/bg-{background}.html` | Per frontmatter `background:` (default `cosmic-drift`) |
| 7 | `components/separators/sep-{separator}.html` | Per frontmatter `separator:` (default `gradient`) |

If a referenced file is missing, say so and stop. Do not invent a substitute.

---

## 3. Config format

### Frontmatter

```yaml
---
title: Presentation Title with *Accent Words*   # required
subtitle: One line on the deck's purpose
date: 2026-08-18                # defaults to today
presenter: Name, Role
audience: Acme Corp             # shown in hero meta
slug: my-deck                   # defaults to slugified title
theme: cosmic                   # cosmic
background: cosmic-drift        # cosmic-drift
separator: gradient             # gradient | full-gradient
logo: mark                      # mark | wordmark
title-gradient: foil            # static | foil | animated | split-foil | split-animated
company: Maestro                # overrides theme company.yaml
website: https://example.com
---
```

Words wrapped in `*asterisks*` inside `title:` and `## headings` become gradient-accented — wrap them in `<span class="accent">`.

### Slides

- `## Heading` starts a new slide.
- `%` lines immediately after the heading set that slide's config.
- `|||` on its own line splits a two-column layout.
- `---` between slides is a visual divider (already handled by `.slide-divider`).

### Per-slide directives

| Directive | Values | Effect |
|---|---|---|
| `% section:` | free text | Small uppercase tag above the heading |
| `% background:` | `transparent` \| `frosted` \| `light` | Slide background; default alternates transparent/frosted |
| `% layout:` | `default` \| `two-column` \| `quote` \| `bullets` \| `metrics` \| `image` | Content structure |
| `% closing:` | `true` | Marks the closing slide |
| `% @agent:` | free text | Creative instruction — see §5 |

`% key: value` is component config. `% @agent:` is an instruction to you. The `%` prefix avoids colliding with Markdown blockquotes.

---

## 4. Assembly steps

1. **Parse the config** — split frontmatter, then split the body on `##` headings. For each slide capture heading, `%` directives, and Markdown body.
2. **Resolve the theme** — read `colors.css`, `company.yaml`, and the logo SVG. Frontmatter fields override `company.yaml`.
3. **Read the template** — `templates/presentation.html`.
4. **Read components** — the background and separator named in frontmatter.
5. **Inject theme CSS** — replace the template's `:root{...}` block with the theme's `colors.css` contents.
6. **Inject the background** — component `<style>` into `<head>`, its markup at the `BACKGROUND` comment, its `<script>` in place of the template's default starfield block. If the component *is* cosmic-drift, the template's default already matches — leave it.
7. **Inject the logo** — replace the SVG at each of the three `LOGO` comments (nav, hero, closing) with the theme's logo. Give each copy's `<linearGradient>` a unique `id` and update its `fill="url(#...)"` reference, or the three instances will collide.
8. **Build the hero** — title (with `*accent*` spans and the `title-gradient` class), subtitle, separator, and meta line from date / audience / presenter. Omit any element whose field is absent; don't render empty tags.
9. **Render each slide** — see §5.
10. **Build the closing slide** — from the slide marked `% closing: true`, or from `company.yaml`'s `closing:` block if none exists.
11. **Set nav and footer** — wordmark from `company:`, footer copyright and website. `data-nav` on each section drives the nav; keep labels to 1–2 words.
12. **Write the output** — `output/YYMMDD-slug.html`, or `--out` if given. Report the path.

---

## 5. Rendering a slide

Each content slide is a `<section>` following this shape:

```html
<section class="slide slide-a" id="s-{slug}" data-nav="{Nav Label}">
  <div class="ctr">
    <div class="tag rv">{section}</div>
    <h2 class="stitle rv d1">Heading with <span class="accent">accent</span></h2>
    <div class="sbody rv d2">
      <!-- content -->
    </div>
  </div>
</section>
```

Follow each section with `<div class="slide-divider"></div>`.

**Background class:** `slide-a` (transparent), `slide-b` (frosted), `slide-light`. With no `% background:`, alternate `slide-a` / `slide-b`.

**Layouts** — use the classes already defined in the template:

| Layout | Markup |
|---|---|
| `default` | Markdown → HTML inside `.sbody` |
| `bullets` | `<ul>`/`<ol>` inside `.sbody` — list styling is automatic |
| `two-column` | `<div class="two-col">` with two children, split on `\|\|\|` |
| `quote` | `<div class="quote-block"><blockquote>…</blockquote><cite>…</cite></div>` |
| `metrics` | `<div class="metrics">` with `.metric` > `.metric-val` + `.metric-label`. Source is a list where each item leads with a bolded value: `- **40%** — faster deploys` → value `40%`, label `faster deploys` |
| `image` | `<div class="img-block"><img …><div class="img-caption">…</div></div>` |

For emphasis blocks use `<div class="callout">` with an optional `.callout-label`.

Convert Markdown normally: `**bold**` → `<strong>`, `` `code` `` → `<code>`, fenced blocks → `<pre><code>`, links → `<a>`.

### `% @agent:` slides

When a slide carries `% @agent:`, you write that slide's inner HTML yourself, following the instruction — a stat callout, a restructured list, a tighter narrative.

Rules:
- **Stay inside the slide.** Produce only the contents of `.sbody` (or the layout wrapper). Never touch the template, nav, global CSS, or another slide.
- **Use existing classes.** `.callout`, `.metrics`, `.two-col`, `.quote-block` are already styled. If you need a new style, add a small scoped `<style>` inside the section — do not edit `:root` or any global rule.
- **Use theme tokens** (`var(--primary)`, `var(--secondary)`, `var(--energy)`, `var(--text-muted)`). Never hard-code hex values — that breaks theming.
- **Keep the author's content.** The instruction changes presentation, not facts. Don't invent numbers, claims, or quotes.
- **Respect the layout** if `% layout:` is also set.

---

## 6. Rules

- **Copy component CSS and JS verbatim.** Do not approximate, simplify, reformat, or "improve" any component code — especially the starfield JS and gradient CSS. These are tuned; regenerating them degrades the output silently.
- **Single file.** Every asset inlined. The only permitted external reference is the Google Fonts link already in the template.
- **Unique SVG gradient ids.** Repeated logos with duplicate `id`s render wrong in some browsers.
- **No placeholder text in the output.** Every template placeholder is either filled or removed.
- **Don't invent content.** Missing frontmatter → omit that element or ask. Never fabricate a presenter, date, or company.

---

## 7. Output

- Path: `output/YYMMDD-slug.html` (date from `date:`, slug from `slug:` or the title)
- Report: the path, slide count, and any config fields you defaulted or ignored.

---

## 8. Verify before reporting done

- [ ] Output is one file; no `<link>` or `<script src>` beyond the fonts link
- [ ] Every `<section class="slide">` has a unique `id` and a `data-nav` label
- [ ] No `{placeholder}` or template comment text remains in the visible output
- [ ] SVG gradient `id`s are unique
- [ ] Slide count matches the config's `##` heading count, plus hero and closing
