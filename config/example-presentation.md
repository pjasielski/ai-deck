---
title: Introducing *Maestro*
subtitle: An AI-assisted delivery framework that remembers what you decided
date: 2026-08-18
presenter: Piotr Jasielski, AI Solutions Architect
audience: Engineering Teams
slug: example-presentation
theme: cosmic
background: cosmic-drift
separator: gradient
logo: mark
title-gradient: split-foil
company: Maestro
website: https://github.com/pjasielski/maestro
---

## AI Conversations Are *Stateless*

% section: The Problem
% background: frosted
% @agent: make this feel like a shared frustration — every developer has lived it

**Every new chat starts from zero.**

- Context dies between sessions — the agent forgets what was decided and why
- Artifacts scatter across chats, files, wikis, and ticket systems
- No structured handoff — onboarding someone means hours of re-explaining
- Requirements live in one tool, design in another, tasks in a third

The cost isn't the re-typing. It's that decisions get silently re-litigated.

---

## What Is *Maestro*?

% section: The Solution

An AI-assisted delivery framework covering the full project lifecycle — not just the coding part.

- **Session-based** — context persists across conversations through structured handoff
- **Full lifecycle** — exploration through deployment
- **File-first** — everything is Markdown in your repo. Portable, git-tracked, no lock-in
- **Flexible** — phases are tools, not gates. You choose the order
- **Works today** — command files, no build step, no SaaS

---

## The Delivery *Lifecycle*

% section: How It Works
% layout: two-column
% @agent: present the commands as a clean sequence, and make the flexibility point land as the real message

### Delivery Commands

1. `/mae-explore` — build understanding
2. `/mae-req` — formalize requirements
3. `/mae-design` — technical architecture
4. `/mae-plan` — break into tasks
5. `/mae-do` — execute
6. `/mae-review` — review the work

|||

### The Key Principle

**Phases are tools, not gates.**

```
Standard:  explore → req → design → do
PoC-first: explore → do (PoC) → req → do
Fast:      explore → design → do
Iterative: explore → do → explore → do
```

You choose the pathway. Maestro supplies the structure.

---

## Sessions and *Context*

% section: Core Idea
% background: frosted
% @agent: this is the differentiator — give it weight and make the mechanism concrete

**The problem with AI assistants is that they forget.**

Maestro's answer:

- **HANDOFF.md** — single source of truth for project state, carried between conversations
- **`.sessions/`** — each stretch of work gets a folder and a living summary
- **Decision pipeline** — questions become decisions become canonical artifacts
- **Promotion flow** — drafts stay in sessions; confirmed work moves to `docs/`

Every new conversation starts with full context.

---

## Tasks as *Markdown*

% section: Feature
% layout: bullets

Each task is a file. The file **is** the ticket.

- Lives in `docs/04-plan/tasks/M01.03-theme-assets.md`
- One ID — `M01.03` — appears in the roadmap, the filename, and the title
- Status, priority, effort, dependencies, acceptance criteria in one place
- Reviewed in pull requests like any other file
- No sync, no API, no separate tool to keep current

---

## What It Replaces

% section: Impact
% layout: metrics
% @agent: render these three as metric cards — they describe the shape of the change, not measured benchmarks

- **0** — tools to keep in sync; the repo is the source of truth
- **1 file** — to read before picking up someone else's work
- **100%** — of decisions captured with their rationale, in git history

---

## Getting *Started*

% section: Next Steps
% @agent: make this feel like a checklist someone could act on this afternoon

Three steps to try it on a real project:

1. **Install** — copy the framework files into your repo
2. **Run `/mae-init`** — set up the profile and folder structure once
3. **Start with `/mae-explore`** — describe what you're building; let the questions surface what you haven't decided

The framework adapts to the project. A spike uses the PoC track; a client engagement uses the full one.

---

## Build What's *Next*

% closing: true

Maestro is open source and file-first. Fork it, change the commands, make it yours.
