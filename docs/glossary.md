# Glossary

| Term | Meaning |
|---|---|
| **App Router** | Next.js routing based on folders in `src/app/`; each `page.tsx` is a route |
| **Audit & Feedback** | Weeks 1–3, before Month 1: testing and investigating the real product and system — no code of your own, no access to the real codebase |
| **Board** | Your task list on [doshomikielts.com/dev/board](https://doshomikielts.com/dev/board), where you submit and see reviews |
| **Cascade delete** | A database rule: deleting a parent row deletes its children (a set's words) |
| **Client Component** | A React component marked `"use client"` that runs in the browser |
| **Contributor** | The level reached when all 10 Month 1 tasks are accepted |
| **Defence in depth** | Checking access in several layers (middleware, page, API, service) so one mistake does not expose data |
| **Derived value** | A value computed from stored data when read (XP), instead of stored itself |
| **Design token** | A named CSS variable (`--st-fg`) used instead of raw colours |
| **Distractor** | A wrong option in a multiple-choice question |
| **Dot** | Doshomik's mascot, used in speaking practice |
| **Drift** | Two things that should match but no longer do: a stored counter vs real events, two copies of a rule, migrations vs `schema.prisma` |
| **Fixed window** | A rate limit that counts requests per clock interval and resets at the boundary |
| **Fuzzy match** | Accepting a typed answer with a small spelling mistake (Levenshtein distance) |
| **Idempotent** | Doing it twice has the same effect as doing it once (the seed, the sign-up hook) |
| **IELTS** | International English Language Testing System: Listening, Reading, Writing, Speaking, scored in bands 0–9 |
| **Lab** | Your own `doshomik-lab` repository where you rebuild the platform in Month 1 |
| **Leitner system** | Spaced repetition with boxes: correct answers move a card to a box reviewed less often |
| **Learner route** | A route that needs a signed-in user (`/dashboard`, `/vocabulary/*`) |
| **Middleware** | Code that runs before a request reaches a page (`src/middleware.ts`) |
| **Migration** | A versioned SQL change to the database schema, committed in `prisma/migrations/` |
| **Mock test** | A full, timed, exam-style IELTS practice test |
| **Modular monolith** | One deployable app whose code is split into clear modules |
| **N+1 query** | One query for a list, then one more query per item: slow; use a join or `groupBy` |
| **OAuth** | The protocol that lets learners sign in with Google without giving you their password |
| **Open redirect** | A bug where your site can be made to redirect users to any external site |
| **Optimistic UI** | Updating the screen before the server confirms, to feel instant |
| **Pure function** | Output depends only on inputs; no I/O, no hidden clock or randomness |
| **Rate limiting** | Refusing requests over a limit (`429 Too Many Requests`) |
| **Server action** | An async server function called from a form or client code; still a public endpoint |
| **Server Component** | A React component that renders on the server and can call services directly |
| **Service** | A function in `src/services` holding business logic and database access |
| **Skill Academy** | The section with lessons and practice per IELTS skill (`/skill-academy/<section>/<slug>`) |
| **Spaced repetition** | Reviewing at growing intervals to beat the forgetting curve |
| **State machine** | A fixed set of states and allowed transitions (word progress) |
| **Streak** | Consecutive local days with study |
| **Upsert** | Update the row if it exists, otherwise insert it |
| **Viewport** | The visible browser area — mobile or desktop. Weeks 1–2's QA issues split by viewport, alternating area by area |
| **XSS** | Cross-site scripting: attacker-controlled script running on your page |
| **Zod** | A library that validates and types untrusted input |
