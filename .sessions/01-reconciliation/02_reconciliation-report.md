# Reconciliation: AI Deck sources → REQUIREMENTS + DESIGN

**Date:** 2026-08-18
**Session:** 01-reconciliation
**Command:** mae reconcile (pre-plan)

## Summary

The three sources are **not in conflict** — they are one lineage. `maestro-hq/.sessions/006-deck-builder` is the *upstream* session that produced this repo's `docs/PRD.md` and `docs/SDD.md` (confirmed by `09_sdd-complete.md`, which names both output paths). Reconciliation is therefore a **rename + delta-merge**, not an arbitration between rival designs.

Two real conflicts exist (naming/distribution, `deck init`), both already resolved in favour of the *newer* PRD/SDD. One material blocker surfaced: **the Maestro logo does not exist** in the prototype.

## Source lineage

| Source                                      | Date                | Role                                             | Verdict                                        |
| ------------------------------------------- | ------------------- | ------------------------------------------------ | ---------------------------------------------- |
| `maestro-hq/.sessions/006-deck-builder/*` | 2026-06-03 → 06-09 | Explore session; Q&A with user; produced PRD+SDD | Working material, superseded                   |
| `ai-deck/docs/PRD.md`                     | 2026-06-09          | Output of that session                           | **Canonical** → becomes REQUIREMENTS.md |
| `ai-deck/docs/SDD.md`                     | 2026-06-09          | Output of that session                           | **Canonical** → becomes DESIGN.md       |
| `/Users/piotr/Projects/Presentations`     | Mar–Jun 2026       | Working prototype + assets                       | **Asset source of truth**                |

The user's framing ("I have a newer version — the maestro-hq session") is inverted: session 006 is *older* than the PRD/SDD it generated. The PRD/SDD already absorb its conclusions. `ok my mistake`

## Conflicts found and resolution

| #  | Conflict      | Session 006 said                                                   | PRD/SDD said                                | Resolution                                                                                                                                                                          |
| -- | ------------- | ------------------------------------------------------------------ | ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| C1 | Product name  | "Presently" (brand) + PyPI package                                 | "AI Deck", repo `ai-deck`, CLI `deck`   | **AI Deck.** `presently` is taken on PyPI (user confirmed in `05_response_to_prd.md`); user created `/Projects/ai-deck` and said "I decided to call it ai-deck for now" |
| C2 | Distribution  | pip package; Maestro `install.sh` runs `pip install presently` | No pip; files only; agentic-first (ADR-001) | **No pip.** User asked "do we really need pip? Maestro isn't pip installable" — PRD/SDD answer is correct and matches Maestro's model                                        |
| C3 | Agentic layer | CLI calls Claude API directly (Option A recommended)               | AI tool command files; user's subscription  | **Command files.** User's Q9 answer explicitly reversed this: "default should be an assumption that the user is using a subscription"                                         |
| C4 | `deck init` | Listed as a command (`08_command-naming`)                        | Dropped (ADR-002)                           | **Dropped.** Later decision wins                                                                                                                                              |
| C5 | Phase 1 scope | Model A (scripts + agentic fallback)                               | Model C (pure agentic) then scripts         | **Pure agentic first.** `07_distribution-analysis.md` §5 already recommends this ordering                                                                                  |
| C6 | Doc naming    | PRD / SDD                                                          | PRD / SDD                                   | **Rename** → `docs/02-requirements/REQUIREMENTS.md`, `docs/03-design/DESIGN.md` per current MAESTRO.md                                                                   |

## Deltas to carry forward from session 006 (not in PRD/SDD)

| Item                                                                                | Source                                 | Why it matters                                                                                                                                   |
| ----------------------------------------------------------------------------------- | -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `/mae-deck` session-aware context (pull session artifacts, DECISIONS.md, git log) | `03_process-and-next-steps.md` §7   | SDD §8.2 mentions it in a code block but never specifies modes; DESIGN.md should state standalone vs session-aware explicitly                   |
| Multi-provider AI support = yes                                                     | `02_architecture-and-handoff.md` Q10 | PRD defers direct API to Phase 4; the*command-file* path is already provider-agnostic, so this is satisfied — record it as resolved, not open |
| Three build modes (deterministic / hybrid / full agentic)                           | `02_architecture...` §1             | Useful framing for DESIGN.md §7; currently implicit                                                                                             |
| "Lego blocks / composability", token-efficiency preference                          | handoff, user profile                  | Design constraint worth keeping visible                                                                                                          |

## ⚠️ Issues flagged

**⚠️ BLOCKER-1: The Maestro logo does not exist.**
`assets/graphics/logos/` in the prototype contains only BlueLabel (`mark-blue`, `primary-blue`, `primary-white`) and PwC files. There is **no Maestro logo**. The `config/maestro-intro-presentation.md` config references `logo: vstorm-logo` — which is also not on disk, and is a company we cannot use.
→ *Impact:* the "use the Maestro logo as default/example" instruction cannot be executed from existing assets. Needs a Maestro SVG supplied, or a generic geometric placeholder generated. **Decision needed.**

`forgot to add it. it's here: /Users/piotr/Projects/maestro/assets -  one version is just the icon, and the other version is the icon with the name of Maestro `

**⚠️ BLOCKER-2: Half the components in the spec do not exist.**
The prototype's `CLAUDE.md` documents `components/slides/` (6 layouts) and `components/nav/` (2 variants). Both directories are **empty on disk**. SDD §5 lists 6 layout files + 2 nav files as if portable. They are not — all of that markup lives inline inside the 518-line template.
→ *Impact:* SDD's component inventory overstates what can be copied. Layouts/nav must be *extracted* from the template, which is real work, not a port.

` I thought most of the components should be available in the presentations folder. This is where I originally developed it - if they are missing, they will need to be created, but it's not a priority. I just need a first working version. additionally, some of the components will have to be created by the user, so each organization will have their own specific components that they will need to utilize in their presentations. What we can provide on our side are just defaults, basics that enable the user to instantly generate something, but at the end of the day they will need to do it themselves as well`

**⚠️ ISSUE-3: Scope vs. "working by today".**
The PRD's Phase 1 is ~5 epics / 25 user stories including a second theme (`clean`), accent-colour derivation, base64 image inlining, and `deck fix`. That is multi-day. A demo-today build needs roughly 20% of it.
→ *Resolution:* this plan splits M01 (demo, today) from M02+ (the real Phase 1). See ROADMAP.

`I just need a very simplified version for now, something that will create a presentation, so two commands: draft to create the MD and be able to create the HTML`

**⚠️ ISSUE-4: Brand scrub is larger than "rename variables".**
29 brand references in the template alone, plus `--bl*` tokens across `colors.css`, `company.yaml` (BlueLabel contact details, real domain, real email), and template filename `007e-bluelabel-...`. The prototype `CLAUDE.md` also encodes BlueLabel *tone rules* ("Clients" not "customers"). None of this can leak into a public repo.

`Yes, this needs to be done.`

**✅ STRENGTH: The prototype config format is genuinely validated.**
`config/maestro-intro-presentation.md` is a real, complete config in the exact format the SDD specifies — usable as the demo input and as a regression fixture on day one.

**✅ STRENGTH: The backgrounds are clean and portable.**
`bg-cosmic-drift/dust/twinkle.html` (215/133/129 lines) are self-contained and contain no brand tokens beyond CSS variable names. Direct port.

## Websites expansion — flagged, deferred

The prompt mentions expanding to websites. Nothing in any source document covers this. It changes the output contract (multi-page, routing, nav) and should not touch the demo.
→ *Recommendation:* park as a Future roadmap item. The single-file-HTML assembly pipeline is a reasonable substrate for it later, but designing for it now would slow the demo with no payoff.

`sure, do not worry about this for now. It's a plan for the future, and it might not be in this repo but directly incorporated into the Maestro framework.`

## Recommendation

1. Rename PRD→REQUIREMENTS, SDD→DESIGN into the current MAESTRO.md folder layout, applying the deltas above. Content is ~90% reusable.
2. Build **M01 (demo)** on branch `mock-v0`: one theme, one background, three layouts, one command file, scrubbed assets, one worked example. Throwaway-safe.
3. Answer the two blockers before M01.03 (assets) starts.

`agreed`

---

**Notes:**

- `.sessions/` in maestro-hq is working material, not canonical — treated as such per MAESTRO.md
- Neither PRD nor SDD is stale in *substance*; only in filename and folder placement
- The prototype's `CLAUDE.md` is the most complete build spec that exists and should be the basis of `commands/deck-build.md`
