# Plan: AI Deck M01 — Demo Build

**Date:** 2026-08-18
**Session:** 01-reconciliation
**Command:** mae plan

## Summary

Reconciled three sources into `REQUIREMENTS.md` + `DESIGN.md`, then planned a four-milestone roadmap. M01 is a deliberately narrow demo build on throwaway branch `mock-v0` — 7 tasks, targeting a same-day working artifact for a second developer.

## Output

- `docs/04-plan/ROADMAP.md` — M01 (demo) → M02 (Phase 1) → M03 (scripts) → M04 (Maestro integration) + 8 Future items
- `docs/04-plan/tasks/M01.01–M01.07` — task files for the demo milestone

### M01 sequence

| #      | Item                         | Effort | Depends        |
| ------ | ---------------------------- | ------ | -------------- |
| M01.01 | Repo skeleton                | S      | —             |
| M01.02 | Port template + scrub brand  | M      | M01.01         |
| M01.03 | Theme assets ⏳ blocked      | S      | M01.01         |
| M01.04 | Port cosmic-drift background | S      | M01.02         |
| M01.05 | Write `deck-build.md`      | M      | M01.02, M01.04 |
| M01.06 | Demo config + output         | S      | M01.05, M01.03 |
| M01.07 | README quickstart            | S      | M01.06         |

**Critical path:** M01.01 → M01.02 → M01.05 → M01.06 → M01.07 (≈ 2S + 2M + 1S)
**Parallelizable:** M01.03 alongside M01.02/M01.04

### What M01 deliberately excludes

`deck draft`, `@agent` processing, the `clean` theme, accent-colour derivation, image base64 inlining, `deck fix`, command aliases, extracted layout/nav components, Python scripts, `/mae-deck`. All are scheduled in M02–M04.

## Flags

- ⚠️ **BLOCKER — default logo.** No Maestro logo exists in the prototype; only BlueLabel and PwC assets, all unusable. M01.03 cannot start until DESIGN OQ-6 is answered. Not on the critical path — M01.05 can run against a placeholder.
- ⚠️ **ISSUE — layouts/nav do not exist as components.** `components/slides/` and `components/nav/` are empty on disk despite being documented in the prototype's `CLAUDE.md` and listed in DESIGN §5. They are inline in the 518-line template. Extraction is M02 work; M01 leaves them inline.
- ⚠️ **ISSUE — brand scrub is broader than a variable rename.** 29 references in the template, plus `colors.css` tokens, `company.yaml` real contact data, and tone rules in the prototype spec.
- ✅ **STRENGTH — the config format is production-validated** and `config/maestro-intro-presentation.md` works as both demo input and regression fixture.

## Considerations

**The source lineage was inverted.** The prompt treats the maestro-hq session as newer than this repo's PRD/SDD. It is not — `09_sdd-complete.md` records that the session *produced* both files. Reconciliation was therefore a rename plus a small delta-merge, not arbitration between competing designs. Six genuine conflicts existed; all resolved toward the newer PRD/SDD, matching the user's own later answers on naming, pip, and subscription-vs-API.

**Demo scope vs. requirements scope.** Requirements' Phase 1 is roughly a week. Cutting to M01's 7 tasks trades feature coverage for a same-day artifact — the right trade when the goal is a developer's reaction rather than a release.

**Websites are unscoped.** The prompt raises expanding to websites; no source document covers it. Parked as F.1 rather than absorbed into the demo, since it changes the output contract.

## Next Steps

1. Answer DESIGN OQ-6 (default logo) — unblocks M01.03
2. `/mae-do M01.01` to start the skeleton, or `/mae-do` to run the milestone
3. After the second developer's feedback, revisit M02 scope before committing to it

---

I noticed that command `deck-draft` is in milestone 2. I need both commands for drafting Markdown and building HTML to be working for another developer to test it out. I'm not sure I understand the plan correctly.

either way, I guess it's fine. I'll just run both milestones today if I have enough tokens. then the developer would be able to test it and give me feedback on what needs to be fixed.

also, I noticed that you have weird numbering when it comes to versions. We have version 0.1 and then 0.5 for some reason. Let's make this make sense: 0.1 -> 0.2 etc
