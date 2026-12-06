# Roadmap

Where a student developer goes, from the first day to shipping in the
production codebase.

```mermaid
flowchart LR
  M0[Month 0<br/>Prerequisites] --> A[Assessment phase<br/>Weeks 1-3<br/>Observe]
  A --> M1[Month 1<br/>Doshomik Lab, 10 tasks<br/>Build]
  M1 --> M2[Month 2<br/>Production codebase<br/>guided issues · Contribute]
  M2 --> M3[Month 3<br/>Own a feature<br/>end to end]
  M3 --> C[Core team]
```

The whole programme is one progression: **Observe → Build → Contribute.**
The assessment phase and Month 1 are the first two stages; Months 2–3 are
the third. Onboarding (assessment phase + Month 1) runs 6–7 weeks in total,
not 4 — Month 2 starts once Month 1 is actually done, not on a fixed
calendar date.

| Stage | Goal | You finish with | Level |
|---|---|---|---|
| Month 0 (self-paced) | Fill gaps in the basics | The [prerequisite checklist](../month-0/README.md) ticked | Recruit |
| Assessment phase (Weeks 1–3 — Audit & Feedback) | Understand the real product and one real system component before touching code | Two product assessments with bug reports, and a technical system assessment — see [the assessment phase](../README.md) | Recruit |
| Month 1 (Weeks 4–7 — Build) | Rebuild every core layer of Doshomik IELTS in your own lab | 10 accepted tasks, a live Vercel lab, your own `docs/ARCHITECTURE.md` | Recruit → Contributor |
| Month 2 (Week 8+ — Contribute, supervised) | Work in the real codebase with a mentor | 3–5 merged production PRs (fixes, tests, small features) | Contributor |
| Month 3 (Contribute, owned) | Own one feature from design to deploy | A feature doc in `docs/features/`, the feature live on doshomikielts.com | Contributor → core team |

## Weeks 1–7, day by day

This page is the big picture. For what to actually do each week — the
exact issue, what to read first, what to submit — see
[the docs index](../README.md): one folder per week directly under
`docs/` (`week-1`, `week-2` .. `week-7`), in order.
[Developer assignment](../team/developer-assignment.md) covers how
Weeks 1–2's 40 issues split between 2 developers and how Week 3's
components and the Lab's first tasks get assigned.

## Weekly rhythm

How to pace each type of week — what the issue tells you to build is one
thing, when to do which part of it is another:

| Day | Audit & Feedback (Weeks 1–3) | Build (Weeks 4–7) |
|---|---|---|
| Monday | Read the week's assessment assignment. Weeks 1–2: start testing your assigned viewport. Week 3: read your assigned component's entry point files. | Read the week's learning path and the task issue. Read the real system files it lists. Write a short plan in a draft PR. |
| Tue – Thu | Test, investigate and take notes daily — log bugs as you find them, not all at once at the end. Ask in the team channel after one hour stuck. | Build in small commits. Test as you go. Ask in the team channel after one hour stuck. |
| Friday | Finish the report, present findings in the weekly discussion, submit on the board. | Run `lint`, `test` and `build`, check the preview on a phone and in dark mode, fill in the PR template, submit on the board. |
| Weekend | Read one [system design chapter](../system-design/README.md) relevant to your assigned area. | Review one other student's PR if you're a reviewer; otherwise read one [system design chapter](../system-design/README.md). |

## Levels

Accepted tasks raise your level on the [board](https://doshomikielts.com/dev/board):

| Level | Accepted tasks | What it means |
|---|---|---|
| Recruit | 0 | You have joined and set up your lab |
| Apprentice | 2 | You can build a themed, accessible UI |
| Builder | 4 | You can connect a UI to a database and sign users in |
| Engineer | 7 | You can design APIs, business rules and interactive study screens |
| Contributor | 10 | You understand the whole system and get access to the production codebase |

Task N unlocks once Task N−1 has been submitted, so you can start the next
task while a review is pending. Fix review comments before you go two tasks
ahead.

## After Month 1

### Month 2: production codebase

When you reach Contributor, a lead gives you access to the production
repository and a first issue. Expect:

- Issues labelled `good first issue`, then `help wanted`, picked with your mentor
- The production workflow: `development` branch → CI → PR to `master` → deploy (see the real `AGENTS.md`)
- A required `development_log.md` entry on every push
- Reviews from a lead on every PR; you also start reviewing lab PRs

Good first areas, in rising difficulty:

1. Tests for an untested pure helper in `src/lib/`
2. Accessibility fixes found with Lighthouse or a screen reader
3. A content import (a vocabulary set, a grammar lesson)
4. A small feature behind an existing page (a filter, an empty state)
5. A new API route plus service plus tests

### Month 3: own a feature

You pick (or are given) one feature from the product roadmap and own it:

1. Write a short design doc in `docs/features/<feature>.md` (purpose, architecture, database changes, API contract, risks)
2. Get it reviewed by a lead before writing code
3. Build it in small PRs, with tests and a migration if needed
4. Ship it to production and watch it for a week
5. Present it to the team in 10 minutes

### Where the product is going

The real platform is a modular monolith that grows module by module. Areas
where student developers will be needed after Month 1:

| Area | Examples |
|---|---|
| IELTS modules | Reading and listening question engines, writing submissions, speaking practice with Dot |
| Learning engine | Better spaced repetition, adaptive study plans, readiness score |
| Community | Posts, friends, public profiles, notifications |
| Platform | Performance on low-end Android phones, observability, Redis-backed rate limiting, background jobs |
| AI | Writing and speaking feedback (feedback only, never official band scores) |

## More

- [Skills by level](skills.md): the checklist of what you should be able to do at each level
- [Weeks](../README.md) — each Lab week's own `learning-path.md` is in its folder
- [System design handbook](../system-design/README.md)
