# Week 2: Product QA, second batch

The same method as [Week 1](../week-1/README.md), applied to the ten
areas Week 1 didn't cover: community, personalisation, identity and
support surfaces. These get less traffic than the core learner journey,
which is exactly why they're more likely to have unnoticed problems.

## The 10 areas, split by viewport across 2 developers

Ten areas, each tested separately on mobile and desktop — 20 sub-issues
under [the Week 2 tracker](https://github.com/DoshomikIELTS/doshomik-lab/issues/12).
Same rule as Week 1: split by viewport, alternating area by area, so
nobody owns both views of the same area and nobody is stuck on one
viewport the whole time. **kzmdsamir** and **mdmonjurulislam2071** each
get 10 more issues here (20 total across both weeks) — the checklist on
[issue #12](https://github.com/DoshomikIELTS/doshomik-lab/issues/12)
says who has which one.

| # | Area | Paths |
|---|---|---|
| 1 | Skill Academy | `/skill-academy`, `/skill-academy/[section]` |
| 2 | Community | `/community`, `/community/[id]` |
| 3 | Profile | `/profile` |
| 4 | Settings | `/settings` |
| 5 | Notifications | `/notifications`, `/notifications/[id]` |
| 6 | Achievements | `/achievements` |
| 7 | Study plan | `/study-plan`, `/path` |
| 8 | Public profile pages | `/u/[handle]` |
| 9 | About & team | `/about`, `/team` |
| 10 | Careers / hiring | `/hiring`, `/hiring/apply` |

## Assignments

Same as Week 1 — product exploration, functional testing, UI/UX
assessment, bug investigation, research — for these ten areas. One
addition worth watching for: shared components (the navbar, auth state,
notification badges) can produce the same bug in more than one place. If
something here looks like a Week 1 bug again, say so in your report — it's
a stronger signal of where the actual root cause lives.

## What to submit

Same two deliverables as Week 1, now covering this week's ten areas:

1. **Bug reports** — [the bug report template](templates/bug-report.md), one per genuine issue.
2. **Product assessment report** — [the template](templates/product-assessment-report.md), covering usability, accessibility, performance, missing feedback states, inconsistency, and feature ideas for these areas.

## Review questions

- Did you find a bug here that's actually the same root cause as a Week 1
  bug, just showing up in a different place? How did you tell?
- Which of your five areas got the fewest obvious issues, and how did you
  decide there was nothing wrong rather than that you didn't look hard
  enough?

## Submission

Follow [the assessment phase's submission guidance](../README.md#submitting):
reports live in your own repo, linked from your board. Once Weeks 1 and 2
are both accepted, [Week 3: System research](../week-3/README.md)
begins.
