# ROADMAP — AI Deck

**Version:** v0.1 (shipped) → v1.0
**Updated:** 2026-08-18
**Sources:** `docs/02-requirements/REQUIREMENTS.md`, `docs/03-design/DESIGN.md`, `.sessions/01-reconciliation/02_reconciliation-report.md`

---

## Milestone M01: Working Demo (v0.1) — branch `mock-v0` ✅ complete

Both commands working end-to-end, so a second developer can run the full loop: source docs → `draft` → Markdown config → `build` → HTML presentation. One theme, one background, layouts inline. No `clean` theme, no accent derivation, no extracted components.

| # | Item | Priority | Effort | Depends | Status | Task | Source |
|---|------|----------|--------|---------|--------|------|--------|
| M01.01 | **Repo skeleton** — `commands/`, `templates/`, `components/`, `themes/cosmic/`, `config/`, `output/`, `.gitignore` | P1 | S | — | ✅ done | [M01.01](tasks/M01.01-repo-skeleton.md) | DESIGN §5 |
| M01.02 | **Port template + scrub brand** — 518-line template, 29 brand refs, semantic CSS tokens | P1 | M | M01.01 | ✅ done | [M01.02](tasks/M01.02-port-and-scrub-template.md) | DESIGN §5 port status |
| M01.03 | **Default logo + theme assets** — `colors.css`, `company.yaml`, Maestro mark + wordmark | P1 | S | M01.01 | ✅ done | [M01.03](tasks/M01.03-theme-assets.md) | Reconciliation BLOCKER-1 (resolved) |
| M01.04 | **Port cosmic-drift background + separator** — self-contained, direct port + var rename | P1 | S | M01.02 | ✅ done | [M01.04](tasks/M01.04-port-background.md) | DESIGN §5 |
| M01.05 | **Write `commands/deck-build.md`** — the assembly brain, incl. `@agent` processing | P1 | M | M01.02, M01.04 | ✅ done | [M01.05](tasks/M01.05-build-command.md) | DESIGN §7.2, REQ FR-03 |
| M01.06 | **Write `commands/deck-draft.md`** — config generation from source material | P1 | M | M01.05 | ✅ done | [M01.06](tasks/M01.06-draft-command.md) | REQ FR-06, US-3.2 |
| M01.07 | **Demo config + generated output** — scrub `maestro-intro-presentation.md`, build it, verify offline | P1 | S | M01.05, M01.03 | ✅ done | [M01.07](tasks/M01.07-demo-example.md) | Reconciliation STRENGTH |
| M01.08 | **README quickstart** — clone → add commands → draft → build, for the second developer | P1 | S | M01.06, M01.07 | ✅ done | [M01.08](tasks/M01.08-readme-quickstart.md) | REQ US-4.1 |

**Done when:** a developer who has never seen the repo clones `mock-v0`, follows the README, drafts a config from their own docs, builds it, and gets a working single-file HTML presentation — with zero BlueLabel/PwC/Vstorm references anywhere in the repo or output.

### Execution Notes

**Dependency graph:**
```
M01.01 ──┬─→ M01.02 ──→ M01.04 ──→ M01.05 ──┬─→ M01.06 ──┐
         │                             │      │           ├─→ M01.08
         └─→ M01.03 ───────────────────┴─→ M01.07 ────────┘
```

**Critical path:** M01.01 → M01.02 → M01.04 → M01.05 → M01.06 → M01.08
**Parallelizable:** M01.03 alongside M01.02/M01.04; M01.06 and M01.07 both unblock once M01.05 lands

---

## Milestone M02: Polish & Completeness (v0.2)

Everything the requirements call Phase 1 that the demo deliberately skipped. Scope should be revisited after the second developer's feedback.

| # | Item | Priority | Effort | Depends | Status | Task | Source |
|---|------|----------|--------|---------|--------|------|--------|
| M02.01 | **Extract layouts to components** — 6 layout files out of inline template markup | P2 | L | M01.02 | ☐ todo | — | DESIGN §5 port status |
| M02.02 | **Extract nav components** — `nav-pill.html`, `nav-dots.html` | P2 | M | M01.02 | ☐ todo | — | DESIGN §5 port status |
| M02.03 | **Accent colour overrides** — `accent:` / `accent-secondary:` with derived variants | P1 | M | M01.03 | ☐ todo | — | REQ FR-13, ADR-003 |
| M02.04 | **Clean theme** — light, flat, dot nav, no animation | P2 | M | M02.02, M02.03 | ☐ todo | — | REQ FR-14, ADR-004 |
| M02.05 | **Remaining backgrounds + separators** — dust, twinkle, `sep-subtle` | P2 | S | M01.04 | ☐ todo | — | DESIGN §5 |
| M02.06 | **Image base64 inlining** — data URIs, 2 MB warning | P2 | S | M01.05 | ☐ todo | — | REQ FR-10, US-1.6 |
| M02.07 | **`commands/deck-fix.md`** — iterate on generated HTML | P2 | S | M01.05 | ☐ todo | — | REQ, DESIGN OQ-3 |
| M02.08 | **Command aliases** — `md`→`draft`, `html`→`build` | P2 | S | M01.06 | ☐ todo | — | REQ FR-07 |
| M02.09 | **Custom component authoring guide** — how an organization adds its own layouts/backgrounds | P2 | M | M02.01 | ☐ todo | — | User feedback (reconciliation) |
| M02.10 | **LICENSE + open-source readiness pass** | P1 | S | M01.08 | ☐ todo | — | REQ Epic 5 |

**Done when:** two themes ship, accent colours work, components are extractable and documented, and the repo is publishable.

---

## Milestone M03: Deterministic Scripts (v0.3)

| # | Item | Priority | Effort | Depends | Status | Task | Source |
|---|------|----------|--------|---------|--------|------|--------|
| M03.01 | **`scripts/build.py`** — stdlib-only parser + assembler | P2 | L | M02.01, M02.02 | ☐ todo | — | REQ Phase 2, ADR-001 |
| M03.02 | **Regex frontmatter parser** — avoids the pyyaml dependency | P2 | S | M03.01 | ☐ todo | — | DESIGN §closing note |
| M03.03 | **Python auto-detection in build command** | P2 | S | M03.01 | ☐ todo | — | REQ FR-08 |
| M03.04 | **Config validation + actionable errors** | P2 | S | M03.01 | ☐ todo | — | REQ FR-12 |

**Done when:** builds with no `@agent` directives consume zero tokens on machines with Python 3.10+.

---

## Milestone M04: Maestro Integration (v0.4 → v1.0)

| # | Item | Priority | Effort | Depends | Status | Task | Source |
|---|------|----------|--------|---------|--------|------|--------|
| M04.01 | **`/mae-deck` wrapper command** | P1 | M | M01.06 | ☐ todo | — | DESIGN §8.2 |
| M04.02 | **Session-aware vs standalone context modes** | P2 | M | M04.01 | ☐ todo | — | DESIGN §8.3 |
| M04.03 | **Maestro `install.sh` hook** — copy `ai-deck/` to `~/.maestro/` | P1 | S | M04.01 | ☐ todo | — | REQ US-4.2 |

**Done when:** `/mae-deck` works after a standard Maestro install with no extra setup.

---

## Future (post v1.0)

| # | Item | Priority | Effort | Depends | Status | Source |
|---|------|----------|--------|---------|--------|--------|
| F.1 | **Website output target** — multi-page HTML, routing, site nav | P3 | XL | M02 | ☐ todo | 01-prompt.md; likely lands in Maestro, not this repo |
| F.2 | **Override/eject directory** for user customization | P3 | M | M02.04 | ☐ todo | REQ FR-09, US-2.6 |
| F.3 | **PDF export** via headless Chrome | P3 | M | — | ☐ todo | REQ §5.2 |
| F.4 | **Direct API path** (power users, multi-provider SDK) | P3 | L | M03 | ☐ todo | REQ §5.2 |
| F.5 | **pip / PyPI packaging** if standalone demand justifies | P3 | M | M03 | ☐ todo | REQ §5.2 |
| F.6 | **Theme package format** + community themes | P3 | L | M02.04 | ☐ todo | REQ US-2.5 |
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
- Versions increment 0.1 → 0.2 → 0.3 → 0.4 → 1.0, one per milestone
- `deck draft` and `@agent` processing were moved into M01 (2026-08-18): a developer cannot evaluate the framework without the full draft→build loop, and `@agent` is the differentiator versus Marp/Slidev
- Layout/nav extraction (M02.01–02) is deprioritized to P2 — the user's position is that organizations will author their own components; AI Deck ships defaults, not an exhaustive library
- F.1 (websites) is parked and may land in Maestro rather than this repo
