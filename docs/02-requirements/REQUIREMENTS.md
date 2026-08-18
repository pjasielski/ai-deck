# REQUIREMENTS: AI Deck — AI-Powered Presentation Builder

**Date:** 2026-08-18 (reconciled; originally 2026-06-09 as `docs/PRD.md`)
**Version:** v1.1
**Status:** Reconciled
**Design:** docs/03-design/DESIGN.md
**Sources:** `maestro-hq/.sessions/006-deck-builder/*`, prototype at `/Users/piotr/Projects/Presentations`
**Reconciliation notes:** `.sessions/01-reconciliation/02_reconciliation-report.md`

---

## 1. Problem Statement

### 1.1 Background

Creating polished, client-facing presentations is a time-consuming task for product managers, developers, and architects. Existing tools fall into two camps: traditional slide builders (PowerPoint, Google Slides) that require manual design work, and code-based frameworks (Reveal.js, Marp, Slidev) that produce functional but visually basic output. Neither offers AI-native content generation from source material.

A working prototype already exists — a Markdown-to-HTML presentation system validated through production presentations. It produces single-file HTML output with polished visuals (animated starfield, gradient backgrounds, orbital navigation). The system is ready to be generalized into an open-source framework.

### 1.2 Problem

Technical professionals who need to present their work to clients spend disproportionate time on slide design instead of content. They want to:

- Write content in Markdown (their native format) or have AI draft it from source material
- Get production-quality HTML presentations without manual design
- Direct the AI per-slide ("make this energetic", "add a stat callout") rather than accepting generic output
- Own their output (single-file HTML, no vendor lock-in, no server dependency)

No existing tool combines AI-native content generation, per-slide creative direction, and self-contained HTML output.

### 1.3 Evidence

- The prototype has been used to produce real client presentations, validating the config format and output quality
- The `% @agent:` per-slide instruction pattern emerged from iterating on 4 config format designs
- The `draft` command (generating config from source material) was identified as the highest-value missing feature
- Competitive tools (Marp, Slidev, Reveal.js) focus on rendering, not AI-native content creation

---

## 2. Users & Personas

| Persona | Description | Goals | Pain Points | Usage Frequency |
|---|---|---|---|---|
| Product Manager | PM creating sprint reviews, roadmap presentations, or client updates | Quickly generate status/progress decks from existing project artifacts | Repetitive deck creation from the same data sources each sprint; design tools slow them down | Weekly |
| Developer | Software engineer presenting architecture, demos, or proposals | Produce polished slides from technical docs without leaving the terminal | Design tools are slow; code-based tools look basic; AI tools lack per-slide control | Weekly to monthly |
| Architect | Solutions/enterprise architect creating strategic presentations from analysis work | Turn exploration artifacts, ADRs, and analysis docs into stakeholder-ready decks | Synthesizing complex analysis into visual narratives is manual and time-consuming | Monthly |

**Primary user (marketing):** Product Manager — PMs create presentations most frequently and suffer most from the tooling gap. When AI Deck becomes an app, PMs are the paying customers.

**Primary user (adoption):** Developer — v1 ships as a CLI with AI tool commands; developers adopt first, PMs follow when the app layer exists. The framework should be designed with PMs as the ultimate audience, but developers as the first users.

**Long-term vision:** Anyone who can use an agentic tool. The framework is designed for technical users today but should evolve toward broader accessibility.

---

## 3. Goals & Success Criteria

### 3.1 Product Vision

AI Deck enables users to go from source material to a polished, single-file HTML presentation in minutes — using their existing AI tool (Claude Code, Cursor, Codex, Copilot) for creative work and optional deterministic scripts for structural assembly.

### 3.2 Quality Gates

| # | Goal | Signal |
|---|---|---|
| 1 | Output quality matches the prototype | Presentations are used in real client meetings without manual post-editing |
| 2 | The agentic workflow saves meaningful time | A 10-slide deck takes < 10 minutes end-to-end (draft → build) |
| 3 | Usable by someone other than the author | At least one external user completes the quickstart without assistance |
| 4 | Maestro integration is seamless | `/mae-deck` works after standard Maestro installation with zero additional setup |

---

## 4. Requirements

### 4.1 Functional Requirements

| ID | Requirement | Priority | Acceptance Criteria |
|---|---|---|---|
| FR-01 | Parse Markdown config files with YAML frontmatter and `%` per-slide directives | Must | Config files parse without errors; all slide metadata, content, and directives extracted correctly |
| FR-02 | Assemble single-file HTML presentations from parsed config | Must | Output is a single `.html` file containing all CSS, JS, SVG, and content inline; opens correctly offline |
| FR-03 | Support `% @agent:` creative instructions per slide | Must | Slides with `@agent` directives produce AI-generated HTML via the user's AI tool; slides without produce standard HTML |
| FR-04 | Apply themes (colors, typography, backgrounds, components) | Must | Theme switching changes visual identity; cosmic theme ships as default |
| FR-05 | Provide `deck build` command (HTML assembly) | Must | Assembles presentation from config; works via AI tool command or Python script (when available) |
| FR-06 | Provide `deck draft` command (config generation from source material) | Must | Given input documents, produces a valid Markdown config with slide structure, content, and `@agent` instructions |
| FR-07 | Support command aliases: `md` for `draft`, `html` for `build` | Should | Both `deck md` and `deck draft` produce the same result; same for `html`/`build` |
| FR-08 | Auto-detect Python availability and use deterministic scripts when possible | Should | If `python3` is available, structural assembly uses scripts (zero tokens); otherwise falls back to agentic assembly |
| FR-09 | Support override directory for user customization (eject pattern) | Should | Users can copy and modify templates/components locally; local versions take precedence |
| FR-10 | Base64-encode local images into the HTML output | Should | Local image paths in config resolved and inlined as data URIs; warning if image exceeds 2 MB |
| FR-11 | Generate output filename as `YYMMDD-slug.html` | Should | Output filename follows convention automatically from config metadata |
| FR-12 | Validate config files and report errors clearly | Should | Missing required fields produce actionable error messages |
| FR-13 | Support configurable accent colors via config frontmatter | Must | `accent:` and `accent-secondary:` in frontmatter override theme's primary/secondary colors; navigation, separators, and headings adapt |
| FR-14 | Ship a "clean" theme (light, flat, no animations) | Should | `theme: clean` produces a professional light-background presentation with no starfield or animated gradients |
| FR-15 | Support keyboard navigation (arrow keys, space, escape) | Nice | Presentation responds to standard keyboard nav in the browser |

### 4.2 Non-Functional Requirements

| ID | Category | Requirement | Target |
|---|---|---|---|
| NFR-01 | Performance | Deterministic build (with Python) completes quickly | < 2 seconds for a 20-slide deck |
| NFR-02 | Portability | Output HTML works in modern browsers without network | Chrome, Firefox, Safari — offline-capable |
| NFR-03 | Size | Single-file HTML stays reasonable without embedded images | < 500 KB for a 20-slide text-only deck |
| NFR-04 | Compatibility | Python scripts work on macOS and Linux | Python 3.10+ (when used) |
| NFR-05 | Extensibility | Theme and component system supports third-party additions | Documented format for creating custom themes/components |
| NFR-06 | Tool agnosticism | Works with Claude Code, Cursor, Codex, and Copilot | AI tool command files are tool-agnostic; no tool-specific dependencies |
| NFR-07 | Licensing | No commercial fonts or proprietary assets in the distribution | Inter (Google Fonts) as default; document custom font usage |
| NFR-08 | Zero dependencies | Core framework requires no pip install or package manager | Python stdlib only for scripts; command files have no dependencies |

---

## 5. Scope

### 5.1 In Scope

- AI tool command files (`deck-build.md`, `deck-draft.md`, `deck-fix.md`)
- Optional Python scripts for deterministic assembly (stdlib only, no pip)
- Two built-in themes: cosmic (dark, animated) and clean (light, flat)
- Configurable accent colors via frontmatter (`accent:`, `accent-secondary:`)
- Semantic CSS variables (`--primary`, `--secondary`, `--surface`, etc.)
- Component system: backgrounds (3), separators (2), navigation (2), slide layouts (6)
- Floating pill navigation (cosmic), dot navigation (clean), animated gradients, canvas starfield
- Override/eject directory for user customization
- Maestro integration via `/mae-deck` wrapper command
- Open-source README, quickstart guide, LICENSE
- Short command aliases (`md` for `draft`, `html` for `build`)

### 5.2 Out of Scope

- **Live presentation feature** — changes product from static tool to networked service; deferred post-v1
- **Web application** — validate CLI/command adoption first
- **Remote asset loading** (Google Docs, team repos) — design architecture only, don't implement
- **Plugin/hook system** — override directory + themes cover v1 use cases
- **Additional themes beyond cosmic** — design for extensibility; community contributes themes
- **PDF export** — worth investigating post-v1 via headless Chrome
- **CI/CD pipeline integration** — future; needs headless generation support
- **pip/PyPI packaging** — may be added in a later phase if standalone adoption justifies it
- **Direct API calls** (Anthropic/OpenAI SDK) — future power-user feature; v1 uses AI tool commands
- **Windows support** — not blocked, but not tested for v1

### 5.3 Assumptions

- Users have access to an AI tool (Claude Code, Cursor, Codex, or Copilot)
- The existing prototype's config format is stable and does not need redesign
- Inter (Google Fonts) is an acceptable default font for open-source distribution
- Users who want deterministic builds have Python 3.10+ installed
- Maestro's `install.sh` can be extended to copy the `ai-deck` directory

### 5.4 Dependencies

| # | Dependency | Owner | Needed By | Risk if Late |
|---|---|---|---|---|
| 1 | Maestro install.sh update | Piotr | Phase 3 | Users install ai-deck manually until then |
| 2 | Brand asset scrub (from prototype) | Piotr | Before first public commit | Cannot publish with proprietary content |

---

## 6. Epics & User Stories

### Epic 1: Core Build Pipeline
**Description:** AI tool commands and optional Python scripts that parse Markdown config and assemble single-file HTML presentations.
**Priority:** 1

| Story ID | User Story | Acceptance Criteria | Priority |
|---|---|---|---|
| US-1.1 | As a developer, I want to run `deck build config.md` so that I get a single HTML presentation file | Command accepts a config file path, parses it, and writes `YYMMDD-slug.html` to the output directory | Must |
| US-1.2 | As a user, I want the config format to use Markdown with YAML frontmatter so that I can write slides in my editor without learning a new syntax | YAML frontmatter parsed for metadata (title, author, theme, slug); `##` headings delimit slides; `% key: value` lines set per-slide properties | Must |
| US-1.3 | As a user, I want the HTML output to be a single self-contained file so that I can share it via email, Slack, or USB without dependencies | All CSS, JS, SVGs, and fonts are inlined; file opens correctly when double-clicked in a browser with no network | Must |
| US-1.4 | As a developer, I want the build to inject components (backgrounds, separators, navigation) from the theme so that output has polished visuals without manual work | Components resolved from the active theme; CSS/JS copied verbatim into output | Must |
| US-1.5 | As a developer, I want the build to use Python scripts when available so that assembly is fast and token-free | If `python3` is detected, structural assembly uses scripts; otherwise AI tool assembles directly | Should |
| US-1.6 | As a user, I want local images referenced in my config to be base64-encoded into the output so that images work offline | Image paths resolved relative to config file; encoded as data URIs; warning if image exceeds 2 MB | Should |
| US-1.7 | As a user, I want to use `deck html` as a shortcut for `deck build` | Both commands produce identical results | Should |

### Epic 2: Theme System
**Description:** Switchable visual themes that control colors, typography, backgrounds, and components.
**Priority:** 1

| Story ID | User Story | Acceptance Criteria | Priority |
|---|---|---|---|
| US-2.1 | As a user, I want to specify a theme in my config frontmatter or via `--theme` flag so that I can switch the visual identity | Theme resolved from frontmatter `theme:` field or CLI flag; flag overrides config | Must |
| US-2.2 | As a user, I want the cosmic theme to ship as the default so that presentations look polished out of the box | Default theme includes: canvas starfield, animated gradients, orbital navigation, semantic color variables | Must |
| US-2.3 | As a user, I want to set `accent:` and `accent-secondary:` in my config so that navigation, separators, and headings match my company's colors | Accent colors override `--primary` and `--secondary` tokens; all themed elements adapt automatically | Must |
| US-2.4 | As a user, I want a "clean" theme option so that I can create professional presentations without animated backgrounds | `theme: clean` produces light background, minimal design, dot navigation, no starfield or gradients | Should |
| US-2.5 | As a contributor, I want a documented theme format so that I can create and share custom themes | Theme = directory with `colors.css`, `company.yaml`, logo files, and component overrides; format documented | Should |
| US-2.6 | As a developer, I want to override specific theme files locally (eject pattern) so that I can customize without forking | Local override directory takes precedence during build; documented copy step | Should |

### Epic 3: Agentic Content Generation
**Description:** AI-powered slide generation for slides with `% @agent:` creative instructions, and full config drafting from source material.
**Priority:** 1

| Story ID | User Story | Acceptance Criteria | Priority |
|---|---|---|---|
| US-3.1 | As a user, I want slides with `% @agent:` instructions to be processed by my AI tool so that I get creative, context-aware slide HTML | AI tool receives slide content + instruction + layout context; generated HTML replaces the slide section | Must |
| US-3.2 | As a user, I want to run `deck draft source.md` so that a presentation config is generated from my documentation | Given source files, produces a valid Markdown config with slide structure, content, and `@agent` instructions | Must |
| US-3.3 | As a user, I want to use `deck md` as a shortcut for `deck draft` | Both commands produce identical results | Should |
| US-3.4 | As an architect, I want to provide multiple source files so that the draft synthesizes content across documents | `deck draft file1.md file2.md --title "Project Update"` merges content into a coherent slide narrative | Should |
| US-3.5 | As a PM, I want to specify audience and purpose so that the draft tailors tone and structure | `--audience "executive"` and `--purpose "sprint review"` flags influence slide count, depth, and language | Nice |

### Epic 4: Scaffolding & Distribution
**Description:** Project initialization and installation.
**Priority:** 2

| Story ID | User Story | Acceptance Criteria | Priority |
|---|---|---|---|
| US-4.1 | As a developer, I want to clone the repo and immediately have a working `deck` command so that setup is minimal | Cloning the repo + adding commands to AI tool config is the only setup needed; no pip, no build step | Must |
| US-4.2 | As a Maestro user, I want `/mae-deck` to work after Maestro installation without additional setup | Maestro's `install.sh` copies `ai-deck` commands and assets; `/mae-deck draft` and `/mae-deck build` work immediately | Should |

### Epic 5: Content Scrub & Open-Source Readiness
**Description:** Remove all brand-specific content from the prototype, rename variables, replace proprietary assets.
**Priority:** 1

| Story ID | User Story | Acceptance Criteria | Priority |
|---|---|---|---|
| US-5.1 | As a new user, I want the default theme to have no references to any specific company so that I can use it as-is for my own brand | Zero brand-specific references in shipped code, templates, or documentation | Must |
| US-5.2 | As a contributor, I want CSS variables to use semantic names so that the codebase is understandable | All brand-prefixed variables renamed to semantic equivalents (`--primary`, `--accent`, `--surface`, etc.) | Must |
| US-5.3 | As a new user, I want placeholder logos and brand defaults so that the output looks intentional even before customization | Generic geometric SVG logo; neutral company defaults; Inter font via Google Fonts CDN | Must |

---

## 7. Risks

| # | Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|---|
| 1 | `draft` output quality insufficient for adoption | M | H | Iterate on prompt engineering; provide example configs as quality benchmarks; accept manual editing as expected workflow |
| 2 | AI tool landscape shifts (new tools, changed APIs) | M | M | Tool-agnostic command files; no tool-specific dependencies |
| 3 | Single-file HTML becomes too large with embedded images | M | M | Establish size budget guidance; warn on images > 2 MB; document best practices |
| 4 | Pure agentic assembly less reproducible than scripts | M | M | Detailed assembly instructions in command files; Phase 2 adds deterministic scripts as upgrade |
| 5 | Theme contributions don't materialize | M | L | Ship a solid cosmic theme; keep theme format simple; provide theme creation guide |
| 6 | Font licensing issues from prototype | H | H | Already mitigated — Inter (Google Fonts) as default; document custom font usage |
| 7 | Users without Python get higher token costs | L | L | Acceptable trade-off; document Python as recommended for frequent users |

---

## 8. Constraints

| Type | Constraint | Impact on Solution |
|---|---|---|
| Technical | No commercial fonts or proprietary assets | Must use open-source alternatives (Inter, geometric placeholder logos) |
| Technical | Must work without Python installed | Pure agentic path handles all assembly; Python scripts are an optimization, not a requirement |
| Technical | No pip/package manager dependency | Core distribution is files (commands + templates + components); scripts use stdlib only |
| Design | Tool-agnostic | Command files must work across Claude Code, Cursor, Codex, Copilot — no tool-specific APIs |
| Scope | Quality over speed | Don't ship half-finished features; cosmic theme must match prototype quality |

---

## 9. Release Strategy

**MVP definition:** `deck build` and `deck draft` commands that produce single-file HTML presentations from Markdown config, with the cosmic theme, using the user's AI tool for creative work.

**Phasing:**

| Phase | What ships | Key outcome |
|---|---|---|
| **Phase 0: Demo** | `deck build` only, cosmic theme, 3 layouts, 1 background, 1 worked example | A second developer can clone the branch and produce a presentation the same day |
| **Phase 1: Working Pipeline** | `deck build` + `deck draft` + `@agent` slide support + cosmic theme (scrubbed) | Users can go from source material to a polished presentation using their AI tool |
| **Phase 2: Deterministic Optimization** | Python scripts for structural assembly + auto-detection | Developers with Python get faster, cheaper, more reproducible builds |
| **Phase 3: Maestro Integration** | `/mae-deck` wrapper + Maestro install hook | Seamless integration for Maestro users |
| **Phase 4: Ecosystem** | Additional themes, community contributions, theme package format, `deck init --eject` | Growth and extensibility |

**Acceptance testing:** Manual testing of `deck build` against prototype output quality. Config files from the existing presentation library serve as regression tests.

---

## Appendix: Glossary

| Term | Definition |
|---|---|
| Config file | Markdown file with YAML frontmatter and `%` directives that defines a presentation's content and structure |
| `% @agent:` | Per-slide directive that triggers AI processing with a creative instruction (e.g., "make this feel energetic") |
| Component | Reusable visual element (background animation, separator, layout) that ships with a theme |
| Theme | A bundle of colors, typography, components, and brand assets that define a presentation's visual identity |
| Eject | Copy theme files to a local override directory for customization without forking the package |
| Cosmic theme | The default theme — canvas starfield, animated gradients, orbital navigation, dark palette |
| Deterministic build | HTML assembly using Python scripts — zero AI/API calls, pure parsing and template injection |
| Agentic build | HTML assembly performed by the user's AI tool — reads templates and components, assembles directly |
| Hybrid build | Build where structural assembly is deterministic but `@agent` slides are processed by the AI tool |

---

**Notes:**
- Distribution model: phased approach — pure agentic first (Phase 1), deterministic scripts added (Phase 2), optional pip if demand justifies (future)
- The brand scrub requires a separate private checklist (not in this document) with specific find-and-replace instructions from the prototype
- Maestro could potentially adopt `deck` commands directly without the `mae-` prefix — this is an integration design question for DESIGN.md
- Multi-provider direct API support deferred to Phase 4+; v1 is tool-agnostic via command files

**Reconciliation deltas applied 2026-08-18:**
- Renamed from `docs/PRD.md`; Phase 0 (demo) added ahead of Phase 1
- Name resolved to **AI Deck** (not "Presently" — taken on PyPI); CLI verb `deck`
- Distribution: **no pip**. Files + command files only, matching Maestro's install model
- Agentic layer: user's **subscription-based AI tool**, not direct API calls (reverses the session-006 recommendation per the user's Q9 answer)
- Multi-provider support: **resolved, not open** — the command-file interface is inherently provider-agnostic
- `deck init` remains dropped (ADR-002)

**Open items carried into planning:**
- No Maestro logo asset exists in the prototype — required for the default/example theme (see reconciliation report BLOCKER-1)
- Website output (beyond presentations) is unscoped in every source document — parked as Future
