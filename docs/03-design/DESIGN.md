# DESIGN: AI Deck — Technical Architecture

**Date:** 2026-08-18 (reconciled; originally 2026-06-09 as `docs/SDD.md`)
**Version:** v1.1
**Status:** Reconciled
**Requirements:** docs/02-requirements/REQUIREMENTS.md
**Reconciliation notes:** `.sessions/01-reconciliation/02_reconciliation-report.md`

---

## 1. Overview

### 1.1 Purpose

This document defines the technical architecture for AI Deck — an AI-powered presentation builder that turns Markdown config files into single-file HTML presentations. It covers the command system, config format, template/component architecture, theme system, agentic workflow, and Maestro integration.

### 1.2 Scope

- AI tool command files (the primary interface)
- Optional Python scripts for deterministic assembly
- Config format specification
- Template and component system
- Theme architecture (cosmic default + configurable accent colors)
- Directory structure and file organization
- Maestro integration via `/mae-deck`

### 1.3 Design Principles

1. **Agentic-first, deterministic-optional** — the AI tool is the primary runtime; Python scripts are an optimization for users who have Python installed
2. **Single-file output** — every presentation is one self-contained HTML file with all CSS, JS, and assets inlined
3. **Composable components** — backgrounds, separators, layouts, and navigation are discrete files that combine at build time
4. **Theme = color + assets** — switching themes changes colors, logos, and typography; structural components stay the same
5. **Zero dependencies** — no pip, no npm, no build tools; just files that an AI tool reads and assembles

---

## 2. Architecture

### 2.1 System Diagram

```
                        ┌─────────────────────────────────────────┐
                        │            User's AI Tool               │
                        │  (Claude Code / Cursor / Codex / etc.)  │
                        └───────────┬─────────────┬───────────────┘
                                    │             │
                              reads │             │ reads
                                    ▼             ▼
                        ┌───────────────┐  ┌──────────────┐
                        │ deck-build.md │  │ deck-draft.md│
                        │  (command)    │  │  (command)   │
                        └───────┬───────┘  └──────┬───────┘
                                │                  │
                    ┌───────────┴──────────┐       │
                    │  Python available?    │       │
                    │                      │       │
              ┌─────┴─────┐         ┌──────┴────┐  │
              │ YES       │         │ NO        │  │
              │ scripts/  │         │ AI tool   │  │
              │ build.py  │         │ assembles │  │
              └─────┬─────┘         │ directly  │  │
                    │               └─────┬─────┘  │
                    │                     │        │
                    ▼                     ▼        ▼
              ┌─────────────────────────────────────────┐
              │              ai-deck/                    │
              │  ├── themes/cosmic/     (colors, logos)  │
              │  ├── components/        (bg, sep, nav)   │
              │  ├── templates/         (HTML skeleton)  │
              │  └── config/            (user's .md)     │
              └─────────────────┬───────────────────────┘
                                │
                                ▼
                    ┌───────────────────────┐
                    │  output/              │
                    │  YYMMDD-slug.html     │
                    │  (single file, all    │
                    │   CSS/JS/SVG inlined) │
                    └───────────────────────┘
```

### 2.2 Component Overview

| Component | Responsibility | Technology | Notes |
|---|---|---|---|
| **Command files** | Define build/draft/fix workflows for AI tools | Markdown (`.md`) | Tool-agnostic instructions |
| **Config parser** | Extract frontmatter, slides, `%` directives from config | Python (stdlib) or AI tool | YAML frontmatter + custom `%` syntax |
| **Template engine** | HTML skeleton with CSS/JS structure | Static HTML file | Read and used as-is — not a template language |
| **Component injector** | Embed background, separator, nav, layout code | Copy-paste (verbatim) | Components contain `<style>` + HTML + `<script>` |
| **Theme resolver** | Map theme name → colors.css, logos, company.yaml | File path resolution | Checks local overrides first, falls back to built-in |
| **Agentic layer** | Process `@agent` slide instructions | User's AI tool | Generates creative HTML per-slide |
| **Draft engine** | Generate config from source material | User's AI tool | Reads source docs, outputs valid config.md |
| **Python scripts** | Deterministic assembly (optional) | Python 3.10+ stdlib | Auto-detected; fallback is agentic assembly |

### 2.3 Data Flow — Build

| Step | From | To | Data | Method |
|---|---|---|---|---|
| 1 | User | AI tool | `deck build config.md` | Command invocation |
| 2 | AI tool | Config file | Read `config.md` | File read |
| 3 | AI tool | Theme files | Read `themes/{name}/colors.css`, `company.yaml`, logos | File read (with local override check) |
| 4 | AI tool | Template | Read `templates/presentation.html` | File read |
| 5 | AI tool | Components | Read `components/backgrounds/`, `separators/`, `nav/` | File read |
| 6 | AI tool | Slide content | For each slide: render Markdown → HTML; if `@agent`, generate creative HTML | AI processing (only for @agent slides) |
| 7 | AI tool | Output | Stitch template + components + slides → single HTML file | File write |

### 2.4 Data Flow — Draft

| Step | From | To | Data | Method |
|---|---|---|---|---|
| 1 | User | AI tool | `deck draft source1.md source2.md --title "..."` | Command invocation |
| 2 | AI tool | Source files | Read input documents | File read |
| 3 | AI tool | Config format spec | Read config format reference (from command file or CLAUDE.md) | File read |
| 4 | AI tool | Output | Generate valid `config.md` with frontmatter, slides, `%` directives, `@agent` instructions | AI generation + file write |

---

## 3. Tech Stack

| Category | Choice | Alternatives Considered | Rationale |
|---|---|---|---|
| Command system | Markdown command files | Python CLI (Typer), shell scripts | Tool-agnostic; works with any AI tool; no installation; matches Maestro's model |
| Deterministic scripts | Python 3.10+ (stdlib only) | Node.js, Deno, shell scripts | Python is most likely already installed for target users; stdlib-only means zero dependencies |
| Config format | Markdown + YAML frontmatter + `%` directives | TOML, JSON, pure YAML | Already validated through 4 design iterations; non-technical users can read and edit it |
| Template | Static HTML file | Jinja2, Handlebars, Mustache | No template engine dependency; AI tool or script reads and modifies the HTML directly |
| Output | Single-file HTML | Multi-file, PDF, PPTX | Core differentiator; no server, no vendor, no dependency — just open the file |
| Styling | CSS custom properties | Sass, Tailwind, CSS-in-JS | Inlined in output; custom properties enable theme switching; zero build tools |
| Typography | Inter (Google Fonts CDN) | System fonts, self-hosted | Open-source, professional, widely available; CDN is the only external dependency in output |

### ADRs

**ADR-001: Agentic-first, not script-first**
- **Context:** The hybrid architecture offers deterministic scripts for speed/cost. But not all users have Python, and the AI tool must be capable of full assembly regardless.
- **Decision:** Ship agentic-only in Phase 1. Add Python scripts in Phase 2 as an optimization. The AI tool path is always the primary, complete path.
- **Consequences:** Phase 1 uses more tokens per build. Reproducibility depends on command file quality. But: works for everyone, ships faster, simpler to maintain.

**ADR-002: No `deck init` command**
- **Context:** PRD included a `deck init` scaffolding command. Analysis: it would create a starter config file and optionally copy theme files for customization.
- **Decision:** Drop `deck init` from v1. The `deck draft` command already generates config files from source material — that's the intended entry point. For theme customization, document a manual copy step or add `--eject` to `deck build` later.
- **Consequences:** One less command to build and document. Users who want a blank-slate config can copy the example config. The `draft` command is the onboarding path.

**ADR-003: Configurable accent colors instead of a second theme**
- **Context:** The cosmic theme is visually distinctive but tightly bound to blue/violet brand colors. Users need to match their company's colors without designing an entire theme from scratch.
- **Decision:** Support user-defined accent colors via config frontmatter that override the theme's defaults. The cosmic theme's structural elements (starfield, gradients, navigation) remain, but colors adapt.
- **Consequences:** One theme covers many brands. Navigation pill, separators, title gradients, and accent elements use the user's colors. Users who want a completely different look still need a custom theme.

**ADR-004: "Clean" theme as a second built-in option**
- **Context:** The cosmic theme is high-impact but polarizing — starfield and animated gradients don't fit every context (e.g., conservative corporate audiences, accessibility needs).
- **Decision:** Ship a second built-in theme called "clean" — flat white/light background, minimal animations, professional typography. Uses the same component architecture and accent color system.
- **Consequences:** Two themes to maintain, but "clean" is dramatically simpler than cosmic (no canvas, no animations). Broadens the user base significantly. The `--no-animation` flag becomes unnecessary with a theme that has none.

---

## 4. Data Model

### 4.1 Config File Structure

```yaml
---
# === Required ===
title: "Presentation Title with *Accent Words*"

# === Optional (with defaults) ===
subtitle: ""                    # Hero subtitle
author: ""                      # Presenter name and title
date: ""                        # Presentation date (auto-filled if blank)
slug: ""                        # Output filename slug (auto-generated from title if blank)
theme: cosmic                   # Theme: cosmic | clean
accent: ""                      # Primary accent color hex (overrides theme default)
accent-secondary: ""            # Secondary accent color hex (overrides theme default)

# === Theme-specific (cosmic) ===
background: cosmic-drift        # cosmic-drift | cosmic-twinkle | cosmic-dust
separator: blue-violet          # blue-violet | full-gradient
logo: mark                      # Logo variant from theme's logo directory
title-gradient: static          # static | foil | animated | split-foil | split-animated
logo-gradient: true             # Animated gradient on hero logo

# === Company (overrides theme defaults) ===
company: ""                     # Company name
website: ""                     # Company website
logo-file: ""                   # Path to custom logo file (overrides theme logo)
---
```

### 4.2 Parsed Slide Structure

Each slide is parsed into:

```
Slide:
  heading: string               # From ## Heading (with *accent* markers)
  content: string               # Markdown body
  directives:                   # From % lines
    section: string             # Logical section name
    background: string          # transparent | frosted | light
    layout: string              # default | two-column | quote | bullets | metrics | image
    closing: boolean            # Is this the closing slide?
    agent: string | null        # @agent instruction (if present)
```

### 4.3 Theme Structure

```
themes/{theme-name}/
├── colors.css                  # CSS custom properties
├── company.yaml                # Default company info (name, website, closing text)
├── logos/                      # Logo variants (SVG preferred)
│   ├── mark.svg                # Default logo mark
│   └── wordmark.svg            # Full wordmark (optional)
└── overrides/                  # Theme-specific component overrides (optional)
```

### 4.4 Color Token Mapping

The prototype uses brand-specific tokens. AI Deck uses semantic tokens:

| Semantic token | Role | Cosmic default | Clean default |
|---|---|---|---|
| `--primary` | Primary accent, links, subtitles | `#2E35FF` (blue) | `#1a1a2e` (dark) |
| `--primary-light` | Hover states, tags | `#5B62FF` | `#2d2d4a` |
| `--primary-deep` | Pressed states | `#1A1FCC` | `#0f0f1f` |
| `--secondary` | Secondary accent, gradients | `#7C3AED` (violet) | `#6366f1` (indigo) |
| `--secondary-light` | Light accents | `#A78BFA` | `#818cf8` |
| `--secondary-deep` | Button gradients | `#5B21B6` | `#4f46e5` |
| `--energy` | Energy accent, gradient endpoints | `#E8FF00` (yellow) | `#10b981` (emerald) |
| `--bg-deep` | Deep background base | `#06061A` | `#ffffff` |
| `--bg-elevated` | Elevated surfaces | `#0C0C28` | `#f8fafc` |
| `--surface` | Panel backgrounds | `#111136` | `#f1f5f9` |
| `--text` | Primary text color | `#ffffff` | `#1e293b` |
| `--text-muted` | Secondary text | `#94a3b8` | `#64748b` |

When a user sets `accent:` and `accent-secondary:` in frontmatter, they override `--primary` and `--secondary` (and their light/deep variants are auto-derived by lightening/darkening).

---

## 5. Source Structure

```
ai-deck/
├── commands/                       # AI tool command files
│   ├── deck-build.md               # Build HTML from config
│   ├── deck-draft.md               # Generate config from source material
│   └── deck-fix.md                 # Iterate on generated output
│
├── templates/                      # HTML presentation templates
│   └── presentation.html           # Main template (renamed from prototype)
│
├── components/                     # Reusable visual components
│   ├── backgrounds/                # Full-page background effects
│   │   ├── bg-cosmic-drift.html    # Rotating starfield (default for cosmic)
│   │   ├── bg-cosmic-twinkle.html  # Twinkling starfield variant
│   │   └── bg-cosmic-dust.html     # Dust particle variant
│   ├── separators/                 # Slide dividers
│   │   ├── sep-gradient.html       # Gradient line separator
│   │   └── sep-subtle.html         # Minimal separator (for clean theme)
│   ├── nav/                        # Navigation components
│   │   ├── nav-pill.html           # Floating pill navigation
│   │   └── nav-dots.html           # Minimal dot navigation (for clean theme)
│   └── layouts/                    # Slide layout templates
│       ├── layout-default.html     # Single content block
│       ├── layout-two-column.html  # Side-by-side (||| delimiter)
│       ├── layout-quote.html       # Centered quote with attribution
│       ├── layout-bullets.html     # Styled bullet list
│       ├── layout-metrics.html     # KPI cards / big number callouts
│       └── layout-image.html       # Image with caption
│
├── themes/                         # Visual themes
│   ├── cosmic/                     # Default dark theme
│   │   ├── colors.css              # Semantic color tokens
│   │   ├── company.yaml            # Placeholder company info
│   │   └── logos/                   # Placeholder geometric logo (SVG)
│   │       └── mark.svg
│   └── clean/                      # Light/minimal theme
│       ├── colors.css
│       ├── company.yaml
│       └── logos/
│           └── mark.svg
│
├── scripts/                        # Deterministic Python scripts (Phase 2)
│   └── (empty for Phase 1)
│
├── config/                         # Example configs
│   └── example-presentation.md     # Starter config demonstrating all features
│
├── output/                         # Generated presentations (gitignored)
│
├── docs/                           # Documentation
│   ├── 02-requirements/REQUIREMENTS.md  # Product requirements
│   └── 03-design/DESIGN.md              # This document
│
├── .gitignore
├── LICENSE
└── README.md
```

### Port status of prototype assets

Verified against `/Users/piotr/Projects/Presentations` on 2026-08-18. The inventory above is the *target* structure; not all of it can be copied.

| Asset | Exists in prototype? | Effort |
|---|---|---|
| `bg-cosmic-drift.html` (215 lines) | ✅ Yes, self-contained | Direct port + CSS var rename |
| `bg-cosmic-dust.html` / `bg-cosmic-twinkle.html` | ✅ Yes, self-contained | Direct port + CSS var rename |
| `sep-gradient.html` (from `sep-blue-violet`/`sep-full-gradient`) | ✅ Yes (18 lines each) | Direct port + rename |
| `templates/presentation.html` | ✅ Yes (518 lines) | Port + scrub 29 brand references |
| **`layouts/*.html` (6 files)** | ❌ **No — directory is empty** | **Extract from inline template markup** |
| **`nav/nav-pill.html`, `nav-dots.html`** | ❌ **No — directory is empty** | **Extract `nav{...}` CSS/JS from template** |
| `themes/*/colors.css` | ~ Partial (`assets/brand/colors.css`, brand-named) | Retoken to semantic names |
| `themes/*/company.yaml` | ~ Partial (BlueLabel data) | Replace wholesale |
| **Logo (Maestro default)** | ❌ **No — only BlueLabel/PwC logos exist** | **Must be supplied or generated** |
| Example config | ✅ `config/maestro-intro-presentation.md` | Scrub `logo: vstorm-logo`, reuse as demo + fixture |

**Consequence:** layouts and navigation are *extraction* work, not porting. For Phase 0 they may remain inline in the template; the extraction is a Phase 1 refactor.

### Key files explained

| File | Purpose | When read |
|---|---|---|
| `commands/deck-build.md` | Full assembly instructions for the AI tool — how to parse config, resolve theme, inject components, generate HTML | Every `deck build` invocation |
| `commands/deck-draft.md` | Instructions for generating a config file from source material — what format to use, how to structure slides, when to add `@agent` directives | Every `deck draft` invocation |
| `templates/presentation.html` | The HTML skeleton — `<head>`, base CSS, JS structure, hero section, slide container, closing section | Every build (structural base) |
| `themes/cosmic/colors.css` | CSS custom properties defining the cosmic theme's color palette | Every build (injected into `<style>`) |
| `components/backgrounds/bg-cosmic-drift.html` | Canvas starfield JS + CSS — the signature cosmic background | When `theme: cosmic` and `background: cosmic-drift` |

---

## 6. Component Architecture

### 6.1 Component File Format

Every component file follows the same structure:

```html
<!-- component: {type}/{name}
     config-key: {what config value triggers this component}
     description: {one-line description}
-->

<style>
  /* Component-scoped CSS */
</style>

<!-- Component HTML -->
<div class="component-name">
  ...
</div>

<script>
  // Component JS (if needed)
</script>
```

The AI tool (or script) reads the file and injects each block into the appropriate section of the template:
- `<style>` → into the template's `<head>` `<style>` block
- HTML → into the template's `<body>` at the designated insertion point
- `<script>` → before the template's closing `</body>`

### 6.2 Theme Color Override Flow

```
User config frontmatter          Theme colors.css         Final CSS
┌─────────────────────┐    ┌──────────────────────┐    ┌──────────────────┐
│ accent: "#E63946"   │───▶│ --primary: #2E35FF   │───▶│ --primary: #E63946│
│ accent-secondary:   │    │ --secondary: #7C3AED │    │ --secondary:      │
│   "#457B9D"         │    │ --energy: #E8FF00    │    │   #457B9D         │
└─────────────────────┘    └──────────────────────┘    │ --energy: #E8FF00 │
                                                        │ (unchanged)       │
                                                        └──────────────────┘
```

When `accent:` is set in frontmatter:
1. `--primary` is overridden with the user's value
2. `--primary-light` and `--primary-deep` are auto-derived (±15% lightness)
3. All components that reference `--primary` automatically use the new color
4. Navigation pill, separators, title gradients, hero accents all adapt

This means a user can write:
```yaml
---
title: "Q1 Results"
theme: cosmic
accent: "#E63946"
---
```
And get the full cosmic starfield experience in their brand's red instead of blue.

### 6.3 Clean Theme Specification

The "clean" theme is a second built-in theme optimized for:
- Conservative corporate audiences
- Accessibility (high contrast, no motion)
- Fast loading (no canvas, no animations)
- Print/PDF readiness

**Visual design:**
- White/light gray background (no starfield, no gradients)
- Clean typography (Inter, generous whitespace)
- Subtle separator lines instead of gradient dividers
- Dot navigation instead of floating pill
- Accent color used for headings, links, and highlight elements
- No animated title gradients — solid color or simple gradient

**Components used:**
- Background: none (flat `--bg-deep` color)
- Separator: `sep-subtle.html` (thin line, accent colored)
- Navigation: `nav-dots.html` (minimal dot indicators)
- Layouts: same layout components as cosmic (structure is theme-independent)

**Accent color override works identically** — `accent: "#E63946"` changes headings, links, separators, and dot navigation to the user's brand color.

---

## 7. AI / Agentic Pipeline

### 7.1 Command File Design

Each command file (`.md`) contains:

1. **Purpose** — what this command does
2. **Inputs** — what files to read and in what order
3. **Steps** — numbered assembly/generation instructions
4. **Rules** — constraints (e.g., "copy component code verbatim, do not rewrite")
5. **Output** — what to produce and where to save it
6. **Aliases** — alternative invocations (e.g., `deck html` → `deck build`)

The command file is the "brain" of the operation — it tells the AI tool exactly what to do, step by step, with explicit guardrails against hallucination (especially for CSS/JS components).

### 7.1b Build Modes

Carried forward from `maestro-hq/.sessions/006-deck-builder/02_architecture-and-handoff.md` §1. These are outcomes of the same pipeline, not separate code paths:

| Mode | When | AI involvement |
|---|---|---|
| **Deterministic** | Config has no `@agent` directives, Python available (Phase 2+) | None — zero tokens |
| **Hybrid** | Some slides carry `@agent`, Python available (Phase 2+) | Only the `@agent` slides |
| **Full agentic** | No Python, or `deck draft` | Whole assembly / whole draft |

Phase 0 and Phase 1 ship full agentic only. The mode distinction becomes real when Phase 2 adds scripts.

### 7.2 Build Command — Assembly Steps

The `deck-build.md` command instructs the AI tool to:

1. **Parse config** — extract frontmatter + slides + `%` directives
2. **Resolve theme** — find `themes/{theme}/colors.css`, `company.yaml`, logos
3. **Check for accent overrides** — if `accent:` in frontmatter, prepare CSS overrides
4. **Read template** — load `templates/presentation.html`
5. **Read components** — load background, separator, nav based on theme/config
6. **Assemble hero section** — title (with gradient class), subtitle, logo
7. **Process each slide:**
   - If `% @agent:` present → generate creative HTML per the instruction
   - If no `@agent` → convert Markdown to HTML using the specified layout component
8. **Assemble closing slide** — company info from `company.yaml` (or config overrides)
9. **Inject all CSS** — theme colors + component styles + accent overrides into `<head>`
10. **Inject all JS** — component scripts before `</body>`
11. **Write output** — `output/YYMMDD-slug.html`

**Critical rule in the command file:** "Copy component CSS and JS VERBATIM. Do not approximate, simplify, or rewrite any component code — especially starfield JS and gradient CSS."

### 7.3 Draft Command — Generation Steps

The `deck-draft.md` command instructs the AI tool to:

1. **Read source files** — all files passed as arguments
2. **Understand the content** — identify key themes, data points, narrative arc
3. **Generate config** — valid Markdown config with:
   - Frontmatter (title, suggested theme, default settings)
   - 8-12 slides with appropriate layouts
   - `@agent` instructions on slides that benefit from creative treatment
   - Logical flow: intro → context → detail → impact → next steps
4. **Write output** — `config/{slug}.md`

### 7.4 Phase 2: Python Script Integration

When Python scripts are added (Phase 2), the build command file will include:

```markdown
## Step 0: Check for Python (optimization)

If `python3` is available in the user's environment:
→ Run `python3 scripts/build.py {config-file}` and skip to Step 11 (write output)
The script handles Steps 1-10 deterministically.

If Python is not available:
→ Proceed with Steps 1-10 as described below (agentic assembly).
```

The script handles all mechanical assembly. Only `@agent` slides still require the AI tool. The script will output partial HTML with placeholder markers for `@agent` slides, and the command file instructs the AI tool to fill only those gaps.

---

## 8. Maestro Integration

### 8.1 Integration Model

Maestro's `install.sh` copies the `ai-deck/` directory to `~/.maestro/ai-deck/`. The `/mae-deck` command file lives in Maestro's `.claude/commands/` and delegates to AI Deck's command files.

### 8.2 `/mae-deck` Command Structure

```markdown
# /mae-deck — Generate presentations

Delegates to the AI Deck framework at ~/.maestro/ai-deck/.

## Subcommands
- `/mae-deck draft` (alias: `/mae-deck md`) → reads deck-draft.md command
- `/mae-deck build` (alias: `/mae-deck html`) → reads deck-build.md command
- `/mae-deck` (no subcommand) → runs draft then build in sequence

## Maestro Context (when invoked within a session)
If invoked within an active Maestro session, auto-include:
- Session artifacts as source material for /draft
- DECISIONS.md for context
- Recent git log for "what happened this week" style presentations
The user can override with explicit source files.
```

### 8.3 Context Modes

Resolved from `maestro-hq/.sessions/006-deck-builder/03_process-and-next-steps.md` §7:

| Mode | Trigger | Behaviour |
|---|---|---|
| **Session-aware** | Invoked inside an active Maestro session | Auto-populates draft context from session artifacts, `DECISIONS.md`, and recent git activity |
| **Standalone** | Invoked outside a session, or with explicit file arguments | Uses only the source files the user names |

Both modes always accept user overrides — additional instructions, a specific focus ("last week's progress"), or audience targeting. Explicit source files take precedence over auto-detected context.

### 8.4 Future: Direct Command Adoption

If Maestro evolves to support namespaced command discovery, AI Deck commands could be exposed directly as `deck build` / `deck draft` without the `mae-` prefix. This requires Maestro to:
1. Know about installed capabilities (like ai-deck)
2. Route `deck *` commands to `~/.maestro/ai-deck/commands/deck-*.md`

This is a Maestro framework feature, not an AI Deck concern. For now, `/mae-deck` is the wrapper.

---

## 9. Open Questions

| # | Question | Blocks | Owner | Notes |
|---|---|---|---|---|
| 1 | Should `accent:` auto-derive light/deep variants, or should users specify all three? | Theme implementation | Design decision | Recommendation: auto-derive. Less config for users. Power users can override via custom `colors.css` in override directory. |
| 2 | Should the clean theme support a dark variant? | Theme implementation | Piotr | A "clean-dark" mode would be simple to add (swap bg/text tokens). But adds another option to maintain. |
| 3 | How should `deck fix` work? | Command design | Design decision | Recommendation: user opens the generated HTML, describes what to change, AI tool edits the HTML directly. No re-assembly from config. |
| 4 | Should the draft command generate `@agent` instructions automatically, or leave all slides as plain Markdown? | Draft command design | Design decision | Recommendation: auto-generate `@agent` on slides that would benefit (data visualization, key messages). User edits before build. |
| 5 | Logo handling for the clean theme — should it use the same orbital animation, or just a static placement? | Theme implementation | Design decision | Recommendation: static placement for clean. The orbit is a cosmic-specific visual. |
| 6 | **What ships as the default logo?** No Maestro logo exists in the prototype (only BlueLabel/PwC, both unusable). | M01.03 assets | **Piotr** | Options: (a) supply a Maestro SVG, (b) generate a neutral geometric placeholder mark. Recommendation: (b) for the repo default, (a) additionally as the example theme. |
| 7 | Should layouts/nav be extracted into component files for Phase 0, or left inline in the template? | M01 scope | Design decision | Recommendation: leave inline for Phase 0 (demo speed); extract in Phase 1. Extraction is real work, not a port — see §5 port status. |

---

**Notes:**
- The config format is intentionally identical to the prototype's — it's been validated through production use and 4 design iterations
- Component files from the prototype can be ported with minimal changes (CSS variable rename + comment header update)
- The template HTML will need significant editing to remove brand references, but the structural HTML/CSS/JS is proven
- The clean theme is new work but architecturally simple — it reuses the same template with different components and colors
- Phase 2 Python scripts should parse YAML frontmatter with `yaml` from stdlib — wait, `pyyaml` is not stdlib. Options: (a) use regex-based frontmatter parsing (frontmatter is simple key-value), (b) vendor a minimal YAML parser, (c) accept `pyyaml` as the one dependency. Recommendation: regex parsing for the simple frontmatter format used here.
