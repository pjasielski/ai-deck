# Do: M01 — Working Demo

**Date:** 2026-08-18
**Session:** 01-reconciliation
**Command:** mae do M01

## Summary

M01 complete — all 8 tasks. `deck draft` and `deck build` both exist as tool-agnostic command files, the cosmic theme is ported and brand-scrubbed, and a worked example is committed. Branch `mock-v0`.

## Output

| File | What |
|---|---|
| `commands/deck-build.md` | Assembly spec incl. `@agent` processing, config format, verify checklist |
| `commands/deck-draft.md` | Config generation from source material |
| `.claude/commands/deck-{build,draft}.md` | Claude Code adapters |
| `templates/presentation.html` | Ported 518-line template, scrubbed, semantic tokens, + slide-content CSS and keyboard nav |
| `components/backgrounds/bg-cosmic-drift.html` | Starfield — JS byte-identical to prototype |
| `components/separators/sep-{gradient,full-gradient}.html` | Ported |
| `themes/cosmic/` | `colors.css`, `company.yaml`, Maestro `mark.svg` + `wordmark.svg` |
| `config/example-presentation.md` | 8-slide Maestro deck, 5 `@agent` slides |
| `output/example-presentation.html` | 36 KB, committed so the result is visible before setup |
| `README.md` | Quickstart, config reference, honest limitations |

## Plan changes applied first

Per your comments on the reconciliation and plan reports:

- **`deck draft` moved M02 → M01** (now M01.06). The draft→build loop is what the developer is evaluating; build alone isn't testable.
- **`@agent` moved M02 → M01**, folded into M01.05. It's the differentiator versus Marp/Slidev and the example config uses it on 5 of 9 slides.
- **Versions renumbered** 0.1 → 0.2 → 0.3 → 0.4 → 1.0, one per milestone (was 0.1 → 0.5 → 0.8 → 1.0).
- **Layout/nav extraction dropped to P2** and a *component authoring guide* added as M02.09, reflecting your point that organizations author their own components and AI Deck ships defaults.
- Old M01.06/07 renumbered to M01.07/08.

## Verification

Ran the build command's own §8 checklist against the output, plus a headless-Chrome render:

- ✅ Single file — only external refs are the two Google Fonts preconnects and the stylesheet
- ✅ 9 sections, unique ids, all with `data-nav`; nav renders all 9
- ✅ Unique SVG gradient ids (`navMk`/`heroMk`/`closeMk`) — the collision the command file warns about
- ✅ Zero brand references across every shipped file
- ✅ Starfield JS diffed byte-identical to the prototype apart from CSS variable names
- ✅ `@agent` slides rendered: 4 callouts, 3 metric cards, two-column resolved
- ✅ Tags balanced (82 div open/close); no placeholders or build comments left in output
- ✅ Visual check: hero (logo, orbit, foil-shine, starfield), two-column slide, metrics slide

## Flags

- ⚠️ **The demo output was assembled by me following my own command file, not by a cold agent run.** That is the actual acceptance test and it hasn't happened. The first genuine signal comes from the other developer running `/deck-draft` on their own docs.
- ⚠️ **`deck draft` is unexercised.** `build` was validated end-to-end; `draft` has only been specified. The round-trip in its §7 checklist is untested.
- ⚠️ **Google Fonts is the one external reference.** Offline it degrades to system sans-serif — acceptable, but "works offline" is qualified, not absolute.
- ✅ The prototype's config format needed no changes. Everything in `deck-build.md` §3 came from the working system.

## Considerations

**Layouts are still inline in the template.** M01 ships `default`, `bullets`, `two-column`, `quote`, `metrics`, and `image` as CSS classes rather than swappable component files. That matches your position that defaults are what AI Deck provides — but it does mean an organization can't yet drop in its own layout without editing the template. That's M02.01 + M02.09.

**One invented syntax caught and removed.** My first draft of the example config used a `% metrics:` YAML block that wasn't in the spec. Replaced with the documented bolded-list convention, and the build command now states how metrics parse.

## Next Steps

1. Hand `mock-v0` to the other developer — README first, no verbal explanation. Every question they ask is a README defect.
2. Have them run `/deck-draft` on their own docs; that exercises the untested half.
3. Revisit M02 scope once their feedback lands, rather than committing to it now.
