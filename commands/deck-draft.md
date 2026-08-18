# deck draft — Generate a presentation config from source material

Read source documents and write a Markdown config that `deck build` can turn into a presentation.

**Aliases:** `deck md`
**Usage:** `deck draft <source...> [--title "..."] [--audience "..."] [--purpose "..."] [--slides N]`

---

## 1. Purpose

Turn existing material — a README, a design doc, meeting notes, a changelog, several files at once — into a structured deck config. This is the entry point: users start here, edit the config, then run `deck build`.

The output is a file a human will read and revise. Optimize for that: clear structure, honest content, easy to edit.

---

## 2. Inputs

| # | Source | Why |
|---|---|---|
| 1 | Every file passed as an argument | The content |
| 2 | `commands/deck-build.md` §3 | The exact config format you must emit |
| 3 | `themes/cosmic/company.yaml` | Default company, for frontmatter |

If no source files are given, ask what the presentation is about. Do not invent a topic.

---

## 3. Steps

1. **Read every source file.** All of them, fully, before writing anything.
2. **Find the narrative.** Identify the through-line: what changed, why it matters, what happens next. A deck is an argument, not an outline of the source.
3. **Choose a structure.** Default arc: intro → context/problem → substance → impact → next steps. Adapt to the material; a status update and a proposal want different shapes.
4. **Decide the slide count.** Default 8–12 content slides, or `--slides N`. Fewer, denser slides beat many thin ones.
5. **Write the config** — frontmatter, then one `## Heading` per slide with `%` directives and Markdown body.
6. **Write to `config/{slug}.md`** and report the path plus a one-line outline so the user can see the shape without opening it.

---

## 4. Writing the config

### Frontmatter

Set `title` (with `*accent*` on 1–2 key words), `subtitle`, `date` (today), `presenter` if known, `audience` from `--audience`, and `slug`. Leave `theme`, `background`, and `separator` at their defaults unless the user asks.

Never fabricate a presenter name. Omit the field if you don't know it.

### Slides

- **Headings** carry the message: "Deploys Now Take *4 Minutes*" beats "Deployment". Wrap 1–2 words in `*asterisks*` for the gradient accent.
- **`% section:`** — a short tag grouping related slides (Context, Approach, Results).
- **`% layout:`** — match structure to content:

| Content | Layout |
|---|---|
| Prose, mixed content | *(omit — default)* |
| A list of points | `bullets` |
| Comparison, before/after | `two-column` with `\|\|\|` |
| Numbers, KPIs | `metrics` |
| A single strong statement | `quote` |
| A diagram or screenshot | `image` |

- **`% background: frosted`** on 2–3 slides for rhythm. Leave the rest to alternate.
- **`% closing: true`** on the final slide.

### `@agent` instructions

Add `% @agent:` to roughly a third of the slides — the ones where presentation matters more than structure: headline numbers, the key argument, the call to action.

Write the *intent*, not the markup:
- Good: `% @agent: lead with the 40% number as a callout, then the supporting detail`
- Good: `% @agent: make this feel like an actionable checklist, not a list of wishes`
- Bad: `% @agent: add a div with class callout` — that's the build command's job

Don't put `@agent` on every slide. It slows the build, and slides with plain structure give the deck a baseline the creative ones stand out against.

---

## 5. Rules

- **Emit valid config.** The output must build without hand-repair. Match `commands/deck-build.md` §3 exactly — same field names, same directive syntax.
- **Don't invent facts.** No numbers, quotes, dates, or claims that aren't in the sources. If the material is thin, write fewer slides and say so.
- **Compress, don't pad.** Cut source detail that doesn't serve the argument. A deck is not a summary of everything.
- **Slide bodies are short.** 40–80 words. If a slide needs more, it's two slides.
- **Preserve the source's meaning.** Sharpening language is fine; changing what it claims is not.

---

## 6. Output

- Path: `config/{slug}.md`
- Report: the path, the slide count, and a one-line-per-slide outline.
- Then tell the user: review and edit, then run `deck build config/{slug}.md`.

---

## 7. Verify before reporting done

- [ ] Frontmatter has `title` and `slug` at minimum
- [ ] Every slide starts with `##` and has a body
- [ ] `%` directives use the exact names in `deck-build.md` §3
- [ ] Two-column slides actually contain `|||`
- [ ] Exactly one slide has `% closing: true`
- [ ] No invented facts, names, or numbers
