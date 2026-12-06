# Doshomik Lab

The Month 1 training environment for the **Doshomik Engineering Onboarding**
programme ([doshomikielts.com/dev](https://doshomikielts.com/dev)).

## What this is, and what it is not

Doshomik Lab is where you build the engineering foundation you need before
touching production: Git and PR workflow, the stack, how to research an
unfamiliar technology, how to test and ship. You do this by rebuilding a
small version of Doshomik IELTS from scratch, in your own repo.

**This is not a request to rebuild the production platform in a month,**
and it is not even where Month 1 starts. What you are building toward — and
what the role actually looks like day to day — is closer to what came up at
your interview: reading unfamiliar code, investigating and reproducing
bugs, researching an approach before writing it, and eventually shipping
small, well-defined changes to a real codebase. So the program starts there
too, in three stages, roughly 6–7 weeks before any production access:

| Weeks | Stage | What you do |
|---|---|---|
| **1–3** | **Audit & Feedback** (Observe) | Use, test and investigate the real **product and system** at [doshomikielts.com](https://doshomikielts.com). No code of your own, and no access to the real codebase yet. |
| **4–7** | **Build your own Lab** (Doshomik Lab, Month 1) | Rebuild a small version of what you just investigated, in your own repo, task by task. |
| **8+** | **Work in the real system** (Contribute) | Supervised, then owned, work in the real production codebase. |

Auditing and giving feedback before building means that by the time you
open Task 1, you've already used the real feature you're about to rebuild
and seen some of the engineering problems behind it — so the Lab tasks
read as "now build the thing you just investigated," not "follow these
instructions blindly."

- **Week by week, one folder each:** [`docs/`](docs/README.md) — everything that week needs, what to do right now
- **Issues, in order:** the three week trackers are [pinned to the top](../../issues), and every issue has a [milestone](../../milestones) for its week — see [finding the right issue](docs/README.md#finding-the-right-issue-in-order)
- **Weeks 1–3, Audit & Feedback:** [the assessment phase](docs/README.md) — two weeks of product QA, then system research
- **Weeks 4–7, Build:** the ten [Lab issues](../../issues) (Task 1 to Task 10, Month 1)
- **Where you are going:** [the roadmap](docs/roadmap/README.md) (Month 0 → Month 3) and [skills by level](docs/roadmap/skills.md)
- **What to learn for each Lab task:** that week's own `learning-path.md`, inside [its week folder](docs/README.md)
- **How the real system is built:** [the system design handbook](docs/system-design/README.md)
- **How to work:** [the developer guide](docs/guide/README.md)
- **For program leads:** [team docs](docs/team/README.md) — communication, assignment and evaluation
- **Everything in one place:** [docs index](docs/README.md) and [glossary](docs/glossary.md)
- **The real system, for reference:** [DoshomikIELTS/intro](https://github.com/DoshomikIELTS/intro)
- **Your board, submissions and reviews:** [doshomikielts.com/dev/board](https://doshomikielts.com/dev/board)

## Weeks 1–3: Audit & Feedback

Before you write a line of your own code, understand what you're rebuilding
and why it's built that way. Two weeks of product QA (40 issues total,
split by viewport between 2 developers — see
[developer assignment](docs/team/developer-assignment.md)), then a week of
system research:

| Week | Assignment | Deliverable |
|---|---|---|
| 1 | [Product QA](docs/week-1/README.md) ([issue #11](../../issues/11), 20 sub-issues) — use the real site, find and document real bugs and usability issues | A product assessment report and your bug reports |
| 2 | [Product QA, second batch](docs/week-2/README.md) ([issue #12](../../issues/12), 20 sub-issues) — the rest of the site | A product assessment report and your bug reports |
| 3 | [System research](docs/week-3/README.md) ([issue #13](../../issues/13)) — read-only access to one real component, trace its architecture and data flow | A technical system assessment and an implementation proposal for a bug you found in Weeks 1–2 |

See [the assessment phase](docs/README.md) for the full
assignments, templates and what reviewers look for. Once this phase is
done, Weeks 4–7 — Doshomik Lab — begins.

## Weeks 4–7: Build (Doshomik Lab, Month 1)

Ten tasks, grouped into four engineering phases. The days are a guide, not a
deadline — some tasks (sign-in, the API layer, the practice player) are
considerably heavier than others, and finishing the acceptance criteria well
beats rushing to Task 10. See [the roadmap](docs/roadmap/README.md) for the
full timeline, including what comes after.

| Phase | Lab week (overall) | Tasks | Goal |
|---|---|---|---|
| **Understand & Build** | 1 (Week 4) | [1](../../issues/1) Design system, [2](../../issues/2) App shell | Understand the product, frontend conventions, Git workflow, responsive design and deployment |
| **Data & Security** | 2 (Week 5) | [3](../../issues/3) Database and vocabulary, [4](../../issues/4) Sign-in, [5](../../issues/5) Route protection | Understand data modelling, authentication, authorisation and testing |
| **Application Logic** | 3 (Week 6) | [6](../../issues/6) API and services, [7](../../issues/7) Flashcard study, [8](../../issues/8) Vocabulary quiz | Build functional features, manage state and implement business logic |
| **Product Integration** | 4 (Week 7) | [9](../../issues/9) Progress dashboard, [10](../../issues/10) Lessons and practice player | Connect components into a coherent application, and explain the architecture |

Besides the ten build tasks, a lead may also open **research**, **bug
investigation** or **code reading** issues (see the
[issue templates](../../issues/new/choose)) at any point, including during
the assessment phase. These exist on purpose: research and reading
unfamiliar code are part of the job, not a detour from it.

## How it works, in one minute

1. Click **Use this template**, then **Create a new repository** under your
   own GitHub account. Name it `doshomik-lab`. This copy is yours.
2. Import it into [Vercel](https://vercel.com/new) once, so every push gets a deploy.
3. Finish Audit & Feedback (above) first: explore the real product and
   system, and file your reports before you touch Doshomik Lab.
4. For each Lab task: understand the issue, research what you don't know,
   plan your approach, build on a branch, test it, open **one pull request
   into your own `main`**, and get a Vercel preview. The full nine-step
   cycle is in [the developer guide](docs/guide/README.md#3-the-development-cycle).
5. Submit the task on your [board](https://doshomikielts.com/dev/board) with the
   repo link, the PR link and the `*.vercel.app` demo link.
6. A reviewer accepts it on the board, or reviews your pull request on GitHub.
   **Connect GitHub on your board** once: when a program reviewer approves your
   task's pull request on GitHub and you merge it, the task clears by itself.
   Merging without an approval does not count.

Task N unlocks when Task N−1 has been submitted. Accepted tasks raise your
level: Recruit → Apprentice (2) → Builder (4) → Engineer (7) → Contributor (10).

## Rules

- Write the code yourself. Read the real system to learn how it works, but
  do not copy files from it. Reviewers will ask you to explain your code.
- Research and ask questions before you build. You can propose a different
  approach from the one the issue describes — discuss it on the issue first.
- One task per pull request. Keep each PR small enough to review.
- Never commit secrets. `.env` stays local; Vercel gets its own env vars.
- If you are blocked for more than an hour, ask for help and say what you
  have already tried.
- Never submit code you cannot explain. A reviewer will ask you to walk
  through it.
- A task is not done because the UI looks right. Functionality, tests and
  deployment all matter.

Questions about the program go to the leads on [the team page](https://doshomikielts.com/dev/team).
