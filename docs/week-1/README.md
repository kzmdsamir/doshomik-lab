# Week 1: Product exploration & QA

A black-box assessment. Use [doshomikielts.com](https://doshomikielts.com)
as a learner would, without looking at its source code yet (that's
[Week 3](../week-3/README.md)). Your job is to understand the
product and find real problems, not to hit a quota of bugs.

**Status:** this week's tracker ([#11](https://github.com/DoshomikIELTS/doshomik-lab/issues/11))
and its 20 sub-issues are the only ones open right now. Week 2 and Week 3's
issues are closed as "not planned" until this week is submitted and
accepted - they get reopened then, not before, so don't start them early.

## The 10 areas, split by viewport across 2 developers

Ten core-journey areas, each tested separately on mobile and desktop — 20
sub-issues under [the Week 1 tracker](https://github.com/DoshomikIELTS/doshomik-lab/issues/11).
Split by **viewport, not by area**, so nobody ends up owning both views
of the same area — but who gets which viewport **alternates area by
area**, so each developer ends the week with a genuine mix of both (5
mobile, 5 desktop), not 10 of the same one. **kzmdsamir** and
**mdmonjurulislam2071** each get 10 issues; the checklist on
[issue #11](https://github.com/DoshomikIELTS/doshomik-lab/issues/11)
says who has which one.

The table is ordered **easiest to most complex** — work through it top to
bottom instead of jumping around. Static/view-only pages and single-step
forms come first; multi-step, stateful and timed flows (quizzes, practice
sets, mock tests) come last, once you've already built up context on
shared components and auth state from the earlier areas. Each issue's
title is tagged `[Step N/10]` with this same number, so the order is
visible straight from the GitHub issue list without opening anything.

| Step | Area | Paths |
|---|---|---|
| 1 | Landing page | `/` |
| 2 | Register & email verification | `/register`, `/verify-email` |
| 3 | Login & password recovery | `/login`, `/forgot-password`, `/reset-password` |
| 4 | Dashboard | `/dashboard` |
| 5 | Vocabulary | `/vocabulary`, `/vocabulary/[setId]` |
| 6 | Fundamentals (grammar & vocabulary lessons) | `/fundamentals`, `/fundamentals/grammar`, `/fundamentals/vocabulary` |
| 7 | Flashcards & study | `/flashcards`, `/flashcards/[id]`, `/study/flashcards` |
| 8 | Vocabulary quiz | `/study/vocab-quiz` |
| 9 | Practice | `/practice`, `/practice/[setId]` |
| 10 | Mock tests | `/mock-tests`, `/mock-tests/[mockId]` |

Each area gets its own mobile-view issue and desktop-view issue, assigned
to whichever of you doesn't have the other one for that area — see the
checklist on [issue #11](https://github.com/DoshomikIELTS/doshomik-lab/issues/11)
for the exact issue numbers and names. Compare notes with your teammate
on an area once you're both done with it — a bug that looks mobile-only
or desktop-only sometimes isn't.

## Assignments

| Assignment | What you investigate |
|---|---|
| Product exploration | The website, its navigation and the user journey end to end |
| Functional testing | Every available feature, looking for unexpected behaviour |
| UI/UX assessment | Inconsistent layouts, confusing interactions, responsive issues |
| Bug investigation | Reproducible functional bugs |
| Cross-device testing | Desktop, tablet and mobile |
| Research | Possible solutions to the problems you found |

Work through these roughly in order: you can't meaningfully bug-hunt a
product you haven't explored, and you can't research a fix for a problem
you haven't clearly reproduced.

## What to submit

Two things, kept separate on purpose — they test different skills.

### 1. Bug reports

One per genuine, reproducible issue, using
[the bug report template](templates/bug-report.md). Do not invent bugs to
fill a quota: one well-documented real issue is worth more than ten
superficial observations, and a module that's genuinely solid is a valid
finding too.

### 2. Product assessment report

Everything that isn't a reproducible bug but is still worth flagging, using
[the product assessment template](templates/product-assessment-report.md):
usability problems, accessibility problems, performance concerns, missing
feedback or loading states, inconsistent experiences, and feature ideas.
This half of the assignment is what tells a reviewer whether you're
thinking about the product, not just testing for crashes.

## Review questions

- Pick your best bug report. Walk through exactly how you confirmed it was
  reproducible, and how you ruled out it being expected behaviour.
- What's the difference between something you'd file as a bug and
  something you'd file as a product improvement? Give one example of each.
- What did you test on mobile that you wouldn't have thought to test on
  desktop alone?

## Submission

Follow [the assessment phase's submission guidance](../README.md#submitting):
reports live in your own repo, linked from your board.
