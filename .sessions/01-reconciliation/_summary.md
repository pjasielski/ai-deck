# Session 01: Reconciliation

**Date started:** 2026-08-18
**Status:** Active — M01 planned, ready for `/mae-do`
**Phase:** reconcile → plan

## Decisions

✓ PRD/SDD in this repo are the *newest* artifacts — session 006 produced them, so it is upstream, not newer
✓ Renamed to `docs/02-requirements/REQUIREMENTS.md` and `docs/03-design/DESIGN.md` per current MAESTRO.md
✓ Name stays **AI Deck** (`presently` is taken on PyPI)
✓ No pip — files + command files only, matching Maestro's install model
✓ Agentic layer uses the user's subscription AI tool, not direct API calls (reverses session 006's Option A)
✓ `deck init` stays dropped (ADR-002)
✓ Phase 0 "demo" milestone added ahead of the requirements' Phase 1
✓ Branch `mock-v0` created for the disposable demo build
✓ Layouts/nav stay inline in the template for M01; extraction deferred to M02
⏸ Website output parked as Future F.1 — unscoped in every source document

? **Which logo ships as default** — no Maestro logo exists in the prototype (DESIGN OQ-6, blocks M01.03)
? Should layouts/nav extraction happen earlier than M02 (DESIGN OQ-7 — recommendation recorded)

## Tasks Touched

- M01.01–M01.07 created in `docs/04-plan/tasks/`

## Open Questions (new)

- Default logo asset (blocking M01.03)
- Whether the second developer's feedback should gate M02 scope

## Files Generated

- `02_reconciliation-report.md` — lineage analysis, 6 conflicts resolved, 4 issues flagged
- `03_plan-report.md` — plan report for M01
- `docs/02-requirements/REQUIREMENTS.md` — renamed + reconciled
- `docs/03-design/DESIGN.md` — renamed + reconciled (port status table, context modes, build modes, OQ-6/7)
- `docs/04-plan/ROADMAP.md` — M01–M04 + Future
- `docs/04-plan/tasks/M01.0{1..7}-*.md` — 7 task files

## Flags

- ⚠️ BLOCKER: no Maestro logo in prototype assets; only BlueLabel/PwC exist (both unusable)
- ⚠️ ISSUE: `components/slides/` and `components/nav/` are empty on disk despite being documented — layouts/nav need extraction, not porting
- ⚠️ ISSUE: requirements' Phase 1 is multi-day; demo-today needs ~20% of it, hence M01
- ✅ STRENGTH: config format is production-validated; `maestro-intro-presentation.md` is reusable as demo input and regression fixture
