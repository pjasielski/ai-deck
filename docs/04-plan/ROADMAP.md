# ROADMAP — AI Deck

**Version:** v0.1 (demo) → v1.0
**Updated:** 2026-08-18
**Sources:** `docs/02-requirements/REQUIREMENTS.md`, `docs/03-design/DESIGN.md`, `.sessions/01-reconciliation/02_reconciliation-report.md`

---

## Milestone M01: Demo Build (v0.1) — branch `mock-v0`

A stripped, throwaway-safe build that a second developer can clone and use the same day. One theme, one background, no `draft`, no `clean` theme, no accent derivation. Layouts stay inline in the template.

| # | Item | Priority | Effort | Depends | Status | Task | Source |
|---|------|----------|--------|---------|--------|------|--------|
| M01.01 | **Repo skeleton** — `commands/`, `templates/`, `components/`, `themes/cosmic/`, `config/`, `output/`, `.gitignore` | P1 | S | — | ☐ todo | [M01.01](tasks/M01.01-repo-skeleton.md) | DESIGN §5 |
| M01.02 | **Port template + scrub brand** — 518-line template, 29 brand refs, semantic CSS tokens | P1 | M | M01.01 | ☐ todo | [M01.02](tasks/M01.02-port-and-scrub-template.md) | DESIGN §5 port status |
| M01.03 | **Default logo + theme assets** — `colors.css`, `company.yaml`, logo mark ⏳ *blocked on OQ-6* | P1 | S | M01.01 | ⏳ blocked | [M01.03](tasks/M01.03-theme-assets.md) | Reconciliation BLOCKER-1 |
| M01.04 | **Port cosmic-drift background** — self-contained, direct port + var rename | P1 | S | M01.02 | ☐ todo | [M01.04](tasks/M01.04-port-background.md) | DESIGN §5 |
| M01.05 | **Write `commands/deck-build.md`** — the assembly brain, derived from prototype `CLAUDE.md` | P1 | M | M01.02, M01.04 | ☐ todo | [M01.05](tasks/M01.05-build-command.md) | DESIGN §7.2 |
| M01.06 | **Demo config + generated output** — scrub `maestro-intro-presentation.md`, build it, verify offline | P1 | S | M01.05, M01.03 | ☐ todo | [M01.06](tasks/M01.06-demo-example.md) | Reconciliation STRENGTH |
| M01.07 | **README quickstart** — clone → add command → build, for the second developer | P1 | S | M01.06 | ☐ todo | [M01.07](tasks/M01.07-readme-quickstart.md) | REQ US-4.1 |

**Done when:** a developer who has never seen the repo clones `mock-v0`, follows the README, and produces a working single-file HTML presentation from the example config — with zero BlueLabel/PwC/Vstorm references anywhere in the repo or output.

### Execution Notes

**Dependency graph:**
```
M01.01 ──┬─→ M01.02 ──┬─→ M01.04 ──┐
         │            │             ├─→ M01.05 ──┬─→ M01.06 ──→ M01.07
         └─→ M01.03 ──────────────────────────────┘
```

**Critical path:** M01.01 → M01.02 → M01.05 → M01.06 → M01.07
**Parallelizable:** M01.03 alongside M01.02/M01.04
**Blocker:** M01.03 needs the logo decision (DESIGN OQ-6) before it can start. It is *not* on the critical path — M01.05 can proceed with a placeholder and M01.06 absorbs the real asset.

---

## Milestone M02: Phase 1 Completion (v0.5)

Everything the requirements call Phase 1 that the demo deliberately skipped.

| # | Item | Priority | Effort | Depends | Status | Task | Source |
|---|------|----------|--------|---------|--------|------|--------|
| M02.01 | **Extract layouts to components** — 6 layout files out of inline template markup | P1 | L | M01.02 | ☐ todo | — | DESIGN §5 port status |
| M02.02 | **Extract nav components** — `nav-pill.html`, `nav-dots.html` | P1 | M | M01.02 | ☐ todo | — | DESIGN §5 port status |
| M02.03 | **`commands/deck-draft.md`** — config generation from source material | P1 | L | M01.05 | ☐ todo | — | REQ FR-06, US-3.2 |
| M02.04 | **`@agent` slide processing** — creative per-slide generation | P1 | M | M01.05 | ☐ todo | — | REQ FR-03, US-3.1 |
| M02.05 | **Accent colour overrides** — `accent:` / `accent-secondary:` with derived variants | P1 | M | M01.03 | ☐ todo | — | REQ FR-13, ADR-003 |
| M02.06 | **Clean theme** — light, flat, dot nav, no animation | P2 | M | M02.02, M02.05 | ☐ todo | — | REQ FR-14, ADR-004 |
| M02.07 | **Remaining backgrounds + separators** — dust, twinkle, `sep-subtle` | P2 | S | M01.04 | ☐ todo | — | DESIGN §5 |
| M02.08 | **Image base64 inlining** — data URIs, 2 MB warning | P2 | S | M01.05 | ☐ todo | — | REQ FR-10, US-1.6 |
| M02.09 | **`commands/deck-fix.md`** — iterate on generated HTML | P2 | S | M01.05 | ☐ todo | — | REQ, DESIGN OQ-3 |
| M02.10 | **Command aliases** — `md`→`draft`, `html`→`build` | P2 | S | M02.03 | ☐ todo | — | REQ FR-07 |
| M02.11 | **LICENSE + open-source readiness pass** | P1 | S | M01.07 | ☐ todo | — | REQ Epic 5 |

**Done when:** `deck draft` and `deck build` both work end-to-end, two themes ship, and the repo is publishable.

---

## Milestone M03: Deterministic Scripts (v0.8)

| # | Item | Priority | Effort | Depends | Status | Task | Source |
|---|------|----------|--------|---------|--------|------|--------|
| M03.01 | **`scripts/build.py`** — stdlib-only parser + assembler | P2 | L | M02.01, M02.02 | ☐ todo | — | REQ Phase 2, ADR-001 |
| M03.02 | **Regex frontmatter parser** — avoids the pyyaml dependency | P2 | S | M03.01 | ☐ todo | — | DESIGN §closing note |
| M03.03 | **Python auto-detection in build command** | P2 | S | M03.01 | ☐ todo | — | REQ FR-08 |
| M03.04 | **Config validation + actionable errors** | P2 | S | M03.01 | ☐ todo | — | REQ FR-12 |

**Done when:** builds with no `@agent` directives consume zero tokens on machines with Python 3.10+.

---

## Milestone M04: Maestro Integration (v1.0)

| # | Item | Priority | Effort | Depends | Status | Task | Source |
|---|------|----------|--------|---------|--------|------|--------|
| M04.01 | **`/mae-deck` wrapper command** | P1 | M | M02.03 | ☐ todo | — | DESIGN §8.2 |
| M04.02 | **Session-aware vs standalone context modes** | P2 | M | M04.01 | ☐ todo | — | DESIGN §8.3 |
| M04.03 | **Maestro `install.sh` hook** — copy `ai-deck/` to `~/.maestro/` | P1 | S | M04.01 | ☐ todo | — | REQ US-4.2 |

**Done when:** `/mae-deck` works after a standard Maestro install with no extra setup.

---

## Future (post v1.0)

| # | Item | Priority | Effort | Depends | Status | Source |
|---|------|----------|--------|---------|--------|--------|
| F.1 | **Website output target** — multi-page HTML, routing, site nav | P3 | XL | M02 | ☐ todo | 01-prompt.md; unscoped in all source docs |
| F.2 | **Override/eject directory** for user customization | P3 | M | M02.06 | ☐ todo | REQ FR-09, US-2.6 |
| F.3 | **PDF export** via headless Chrome | P3 | M | — | ☐ todo | REQ §5.2 |
| F.4 | **Direct API path** (power users, multi-provider SDK) | P3 | L | M03 | ☐ todo | REQ §5.2 |
| F.5 | **pip / PyPI packaging** if standalone demand justifies | P3 | M | M03 | ☐ todo | REQ §5.2 |
| F.6 | **Theme package format** + community themes | P3 | L | M02.06 | ☐ todo | REQ US-2.5 |
| F.7 | **Live presentation feature** | P3 | XL | — | ☐ todo | REQ §5.2 |
| F.8 | **Remote asset loading** — design exists, unimplemented | P3 | L | — | ☐ todo | REQ §5.2 |

---

## How to Use

This roadmap is maintained by `/mae-plan`. When ready to implement a milestone:

1. Run `/mae-plan` to enrich the milestone with execution notes and generate task files
2. Execute with `/mae-do` — status updates automatically
3. Run `/sync` at end of session to reconcile status

M01 task files are generated. M02–M04 items convert to tasks when their milestone starts.

---

**Notes:**
- M01 lives on branch `mock-v0` and is disposable by design — if the demo approach fails, delete the branch; `docs/` on `dev` survives
- M01.03 is the only blocked item; see DESIGN Open Question 6
- F.1 (websites) is deliberately parked — it changes the output contract and no source document scopes it
