# AI Deck

Turn your documents into polished HTML presentations using the AI tool you already have. Write Markdown — or let the AI draft it from your existing docs — and get a single self-contained `.html` file you can email, host, or open offline.

> **Status: v0.1 — early demo.** Two commands work end to end. See [Limitations](#limitations) before you rely on it.

---

## See it first

Open [`output/example-presentation.html`](output/example-presentation.html) in a browser. That file is committed, so you can look at the result before installing anything. It was produced from [`config/example-presentation.md`](config/example-presentation.md) by the workflow below.

---

## How it works

Two steps, two commands:

```
your docs  ──deck draft──▶  config/deck.md  ──deck build──▶  output/260818-deck.html
             (AI drafts)     (you edit)       (AI assembles)   (single file)
```

1. **`deck draft`** reads your source material and writes a Markdown config — slide structure, headings, content, and creative instructions.
2. **You edit it.** It's plain Markdown. Reorder slides, cut a section, sharpen a headline.
3. **`deck build`** assembles the config into one HTML file with all CSS, JS, and SVG inlined.

There is no install step, no package manager, and no build tool. The commands are Markdown files your AI tool reads.

---

## Quickstart

**Requires:** an AI coding tool (Claude Code, Cursor, Codex, Copilot). Nothing else.

```bash
git clone <this-repo> ai-deck
cd ai-deck
```

### With Claude Code

The commands are already registered in `.claude/commands/`. Just run:

```
/deck-draft docs/my-notes.md --title "Q3 Review"
/deck-build config/q3-review.md
```

### With another AI tool

Point it at the command file and let it follow the instructions:

```
Read commands/deck-draft.md and follow it for docs/my-notes.md
Read commands/deck-build.md and follow it for config/q3-review.md
```

The command files are tool-agnostic — plain Markdown instructions, no tool-specific syntax.

### Try it without your own docs

```
Read commands/deck-build.md and follow it for config/example-presentation.md
```

---

## Config format

A presentation is one Markdown file: YAML frontmatter for global settings, `##` headings for slides, `%` lines for per-slide options.

```markdown
---
title: Introducing *Maestro*          # *asterisks* = gradient accent
subtitle: One line on the purpose
date: 2026-08-18
presenter: Your Name, Role
audience: Engineering Teams
slug: my-deck                          # output filename
theme: cosmic
background: cosmic-drift
separator: gradient                    # gradient | full-gradient
logo: mark                             # mark | wordmark
title-gradient: split-foil             # static | foil | animated | split-foil | split-animated
company: Maestro
---

## Deploys Now Take *4 Minutes*

% section: Results
% background: frosted
% layout: metrics
% @agent: lead with the headline number, then the supporting detail

- **4 min** — median deploy time, down from 22
- **0** — manual steps
```

### Per-slide directives

| Directive | Values | Effect |
|---|---|---|
| `% section:` | free text | Small uppercase tag above the heading |
| `% background:` | `transparent` `frosted` `light` | Slide background (default alternates) |
| `% layout:` | `default` `two-column` `quote` `bullets` `metrics` `image` | Content structure |
| `% closing:` | `true` | Marks the final slide |
| `% @agent:` | free text | Creative instruction — see below |

Other syntax: `|||` on its own line splits a two-column slide. `*asterisks*` in a heading become gradient-accented.

### `% @agent:` — the interesting part

Most tools render your Markdown. `@agent` lets you direct the AI per slide:

```markdown
% @agent: make this feel like an actionable checklist, not a list of wishes
% @agent: lead with the 40% number as a callout
% @agent: this is the key differentiator — give it weight
```

The AI writes that slide's HTML to match the instruction, using the theme's styles. It won't invent facts — the instruction changes presentation, not content.

Use it on roughly a third of your slides. Slides with plain structure give the deck a baseline that the creative ones stand out against.

---

## What's in the box

```
commands/       deck-build.md, deck-draft.md — the instructions your AI tool follows
templates/      presentation.html — the HTML skeleton
components/     backgrounds/, separators/ — self-contained visual pieces
themes/cosmic/  colors.css, company.yaml, logos/
config/         your presentation configs
output/         generated HTML
```

**Make it yours:** edit `themes/cosmic/company.yaml` for your name and links, drop your logo into `themes/cosmic/logos/`, and change the colour tokens in `themes/cosmic/colors.css`. Those three files control the branding.

---

## Limitations

v0.1 is a demo. Known gaps:

- **One theme** (`cosmic`) and **one background** (`cosmic-drift`). The `clean` light theme is planned.
- **No `accent:` override yet** — to change colours, edit `themes/cosmic/colors.css`.
- **Layouts live inside the template**, not as separate component files, so they aren't swappable yet.
- **No `deck fix`** — to revise a built deck, edit the HTML or rebuild from the config.
- **Images aren't inlined** — local image paths are not yet base64-encoded.
- **Google Fonts** is the one external reference in the output. It degrades to a system sans-serif offline.

AI Deck ships sensible defaults, not an exhaustive component library. Organizations are expected to add their own layouts, backgrounds, and themes — the component format is designed for that.

---

## Feedback

This version exists to be tried and criticized. The useful questions: Did `draft` produce something worth editing? Did `build` match what you expected? What did you reach for that wasn't there?
