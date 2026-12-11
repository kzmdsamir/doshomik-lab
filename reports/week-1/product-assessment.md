# Product Assessment Report

**Developer:** kzmdsamir

**Week:** 1

**Areas covered:** #14 Landing page (full — mobile), #17 Register & email verification, #18 Login & password recovery (mobile), #21 Dashboard, #22 Vocabulary (mobile — checked, no issues found), #25 Flashcards & study, #26 Vocabulary quiz (mobile — re-tested 11 Dec 2026, the quiz works at /study/vocab-quiz/<setId>), #29 Fundamentals, #30 Mock tests, #33 Practice. All 10 areas covered.

## 1. Product overview
Doshomik IELTS is a site that helps learners get ready for the IELTS exam. It has vocabulary sets and flashcards, grammar lessons, practice quizzes, full mock tests, and a dashboard that tracks your streak, XP and words. It is made for learners in Bangladesh, and most of them will use it on a phone.

## 2. User journeys explored
- Register page (signed out) — looked at the sign-up options. No account made.
- Sign in with Google — landed on the dashboard.
- Dashboard — checked stats, Today's plan, skill links, notifications.
- Fundamentals — browsed all 63 modules, opened vocabulary and grammar lessons, flipped flashcards, answered a quiz question.
- Flashcards — opened /flashcards and module pages, studied words with "Got it" and "Still Learning", shuffled, opened the Word List.
- Practice — did full lessons end to end, answered questions, redid a lesson.
- Mock tests (mobile) — started a Listening full test, answered 19 of 40 questions, saw the results screen.
- Articles lesson and quiz (mobile) — finished a 10-question quiz, score 2/10.
- Landing page (mobile) — full scroll: hero, features, daily practice checklist, score prediction, hiring section, footer.
- Login (mobile) — asked for an email sign-in link (confirmation shown), signed in with Google.
- Login (mobile) — Facebook, X and Instagram buttons do nothing; no forgot/reset password found.
- Vocabulary (mobile) — kz tested it himself on his phone, 7 Dec 2026 ~01:48: /vocabulary redirects to /fundamentals (Vocabulary filter selected), the modules open, and no broken links, layout problems or missing content were found.
- Vocabulary quiz (mobile) — re-tested 11 Dec 2026: the quiz at /study/vocab-quiz/<setId> loads and starts (Q1 of 15). The bare /study/vocab-quiz address is a 404 by design. The quiz intro has two small text glitches ('Showall the words', 'missedphrases'). See [BUG-26-01](bugs/BUG-26-01.md).
- Flashcards on mobile — studied two vocabulary sets through Fundamentals, flipped cards, used the Word List and study modes.
- Practice lesson on mobile — finished a "Most Misspelled Words" spelling lesson, 5/10 first-try correct.

## 3. Usability problems
- [Register — Desktop] Terms of Use and Privacy Policy talk about password accounts that do not exist. The register page is Google-only. Confirmed on mobile too — Privacy §5 mentions "hashed passwords".
- [Register — Desktop] The disabled Facebook, X and Instagram buttons give no reason why they do nothing. A learner may keep clicking them.
- [Register — Desktop] The page is very sparse at 1920px — a narrow card with big empty bands down to the footer.
- [Register — Desktop] "Join the hub" in the footer goes to an external Discord invite, with no sign that it leaves the site.
- [Dashboard — Desktop] No onboarding order for a first-time learner. Target band, Exam date and Current level are all "Not set", and the only prompt is "Set your target band".
- [Fundamentals — Desktop] The filter heading and count never update. Click "Vocabulary" and the grid shows 34 cards, but the heading still says "All Modules" and the subtext still says "63 modules".
- [Fundamentals — Desktop] The grammar quiz gives no per-question feedback. You answer, the option highlights, the score just changes. You never find out what you got wrong or why.
- [Fundamentals — Desktop] The hero button "Practise words in short lessons" goes to /practice, not the flashcards on the same page.
- [Fundamentals — Desktop] Card titles and lesson headings disagree. The card says "Nouns and Their Types", the lesson says "Mastering Countable and Uncountable Nouns".
- [Fundamentals — Desktop] Spelling lessons look different from grammar lessons — full-width header, narrower column, no "On this page" sidebar, no quiz, no mark-complete.
- [Fundamentals — Desktop] In the Word List, long English meanings are cut off with "…" and there is no way to expand them in the table.
- [Flashcards — Desktop] /flashcards says "34 modules across all study areas" and "Browse all modules across Fundamentals, Skill Academy, and Mock Tests", but it only lists Fundamentals vocabulary. The All / Vocabulary filter shows the same 34 either way.
- [Flashcards — Desktop] "Got it" is greyed out until you flip the card and check another field. The only hint is the small text on the disabled button, so a first-time learner will wonder why it is greyed out.
- [Flashcards — Desktop] The Word List has no status column. Mastered words look the same as unstudied ones.
- [Flashcards — Desktop] The module order in Previous / Next links does not match the /fundamentals listing order.
- [Practice — Desktop] Quitting a lesson mid-way throws away all your progress, with no warning and no partial credit. One tap on the small ✕ and a nearly finished lesson is gone.
- [Practice — Desktop] The retry loop is not explained. After the 10th question, if any answer was wrong, the lesson silently goes back to the wrong questions. Nothing tells you why you are seeing a question again.
- [Practice — Desktop] Two different "daily goals". The dashboard's is minutes (15 of 30 minutes), /practice's is XP (63/30 XP today). Both are called the daily goal.
- [Practice — Desktop] The lesson page is one narrow column (about 530px) in the middle of a 1920px screen, with big empty space on both sides.
- [Mock tests — Mobile] The "Full test" is really a practice test. Every question has its own "Check answer" button that shows the expected answer while the 30:00 timer runs.
- [Mock tests — Mobile] The answer boxes show the question number inside them (1, 2, 3…), which looks like an answer already filled in.
- [Mock tests — Mobile] The matching questions tell you to use TAB keys to move between options — on a phone.

## 4. Accessibility problems
- [Practice — Desktop] Answer options do not behave like a radio group: arrow keys do nothing, and pressing Enter on an option submits instead of selecting it. Each option is its own focusable button, so Tab + Space can pick any of them. See [BUG-33-01](bugs/BUG-33-01.md).
- [Fundamentals — Desktop] In dark mode, module cards lose their titles from their accessible names. A screen reader hears only "Progress 0/40", 63 times over. See [BUG-29-02](bugs/BUG-29-02.md).
- [Fundamentals — Desktop] Card titles live only inside the card images, so in-page find (Ctrl+F) cannot find a module by name.
- [Register — Desktop] Keyboard focus on "Join the hub" is hard to tell apart from the button's normal outline.
- [Register — Desktop] On /login, the disabled Facebook, X and Instagram buttons look the same as the enabled "Continue with Google" button. Nothing says they are off.
- [Dashboard — Desktop] Header briefly shows "Sign In" on every fresh page load while the session loads, even when signed in. Same on Fundamentals, Flashcards and Practice. A learner cannot tell if they are signed in or not.
- What worked: Tab order is logical and focus is visible on Register (17 stops, disabled buttons skipped), Fundamentals, Flashcards (the whole study flow works by keyboard alone) and Practice.

## 5. Performance concerns
- [Register — Desktop] /login first load: brief blank main area, no loading sign. (Original run: about 8 seconds. Re-tested 11 Dec 2026: the blank main was brief — the page redirected to /dashboard within seconds.)
- [Fundamentals — Desktop] Lesson pages first show grey skeleton bars and an empty image area. The landing hero is mostly empty on first load.
- [Dashboard — Desktop] Client-side navigation takes several seconds. A click looks dead at first.
- [Flashcards — Desktop] Same slow navigation — an in-tab click took about 5 seconds to land on the 404.
- [Practice — Desktop] Same slow navigation, about 5 seconds.
- [Mock tests — Mobile] Load times not recorded. The video did not show them clearly.

## 6. Missing feedback or loading states
- [Register — Desktop] The Search button gives no response at all. Same on Dashboard, Fundamentals, Flashcards and Practice.
- [Flashcards — Desktop] "Reset Progress" gives no feedback — re-tested 11 Dec 2026 in a normal browser, no confirmation dialog appeared at all, no toast, nothing changed. See [BUG-25-04](bugs/BUG-25-04.md).
- [Flashcards — Desktop] "Still Learning" shows nothing on screen, but the dashboard count goes up by 1 each time.
- [Fundamentals — Desktop] The grammar quiz gives no correct / incorrect message and no explanation.
- [Practice — Desktop] Quitting a lesson gives no warning that your progress will be lost.
- [Register — Desktop] The disabled social buttons give no tooltip or text saying why they do nothing.
- [Register — Desktop] The hero text fades in from near-invisible and takes about 5 seconds to be fully visible. For a moment the hero looks empty.
- [Mock tests — Mobile] The achievements count shows 0 of 73 while the page loads, then jumps to 5 of 73 once the data arrives.

## 7. Inconsistent experiences
- [Dashboard — Desktop] Lesson counts disagree between pages. Dashboard: Listening 6, Reading 14, Writing 16, Speaking 6. Skill Academy stat boxes: 12, 20, 21, 11 — because those count lessons plus practice exercises.
- [Dashboard — Desktop] Mock-test sections disagree. Dashboard says "Full Mock Test 1 — 3 sections" and "Timed, exam conditions". /mock-tests says "4 OF 4 SECTIONS READY" and also says timed exams "are being built".
- [Dashboard — Desktop] The "THIS WEEK" chart ticks Sunday as "studied" while the streak reads "0 days".
- [Dashboard — Desktop] The landing page shows a generic "0 DAY STREAK / Today's Progress 0%" widget even when signed in, while the dashboard shows 23% for the same day.
- [Practice — Desktop] The dashboard says "Streak 0 days" while /practice says "1 day streak", and the dashboard chart ticks the day as studied. See [BUG-33-03](bugs/BUG-33-03.md).
- [Landing page — Mobile] The landing page's "Today's study checklist" shows "1 DAY STREAK" while the dashboard and profile show "0 days". Same disagreement as [BUG-33-03](bugs/BUG-33-03.md). Not yet confirmed whether the landing checklist is live data or a static demo.
- [Practice — Desktop] Two "daily goals" that measure different things — minutes on the dashboard, XP on /practice. /practice showed 63/30 (210%) with the bar capped at 100. After one more lesson on mobile it showed 83/30 (277%).
- [Flashcards — Desktop] Progress is split across three places that disagree. Hub card: "Education and Learning — Progress 1/40". /practice: the same module at "0/5 lessons" and 0 XP. Landing page Score Prediction: all 0%.
- [Flashcards — Desktop] Flashcard study earns no XP. After 6 words reviewed, 2 mastered and 2 correct quiz answers, /practice still read "0/30 XP today" and "total XP 0". Practice lessons do earn XP.
- [Practice — Desktop] "Words mastered 0" on the lesson-complete screen after a perfect 10/10 lesson. That is expected under the current rules — a word needs several correct answers across lessons before it counts as 'mastered' — but the label does not explain it. See [BUG-33-04](bugs/BUG-33-04.md).
- [Dashboard — Desktop] Vocabulary stats moved with no review activity (Words reviewed 2 → 3, Mastered 0 → 1). Seen once, cause not found. Re-tested 11 Dec 2026: not reproduced — stats were stable over ~5 minutes with no activity. See [BUG-21-03](bugs/BUG-21-03.md).
- [Dashboard — Desktop] The notifications badge fell from 2 unread to 1 unread without opening notifications. Same in the Fundamentals session.
- [Dashboard — Desktop] The dark-mode toggle did nothing on the first click, then worked on a later click. Re-tested 11 Dec 2026: fixed — the first click works at once.
- [Mock tests — Mobile] The timer resets to 30:00 on re-entry, but answers stay. See [BUG-30-02](bugs/BUG-30-02.md) (DRAFT).
- [Mock tests — Mobile] The answer checker accepted "Priya patal" for "Priya Patel". By design — typed answers forgive one small typo on longer words. See [BUG-30-03](bugs/BUG-30-03.md).
- [Mock tests — Mobile] The profile says "GRAMMAR QUIZZES 0 Attempts" after finishing a quiz. Confirmed by live re-test 11 Dec 2026: the attempt is saved server-side, but an already-open Profile page does not refresh until you reload it. See [BUG-30-04](bugs/BUG-30-04.md).
- [Login — Mobile] The Facebook, X and Instagram buttons on /login do nothing. By design — providers are not configured. See [BUG-18-01](bugs/BUG-18-01.md).
- [Login — Mobile] /forgot-password and /reset-password have no pages — both redirect to /login, and /login has no recovery link. By design — with email sign-in off there are no passwords to reset. See [BUG-18-02](bugs/BUG-18-02.md).
- [Vocabulary quiz — Mobile] The quiz at /study/vocab-quiz/<setId> loads and starts. The quiz intro has two small text glitches ('Showall the words', 'missedphrases'). The bare /study/vocab-quiz address is a 404 by design. See [BUG-26-01](bugs/BUG-26-01.md).
- [Vocabulary — Mobile] /vocabulary redirects to /fundamentals, which shows the same modules with the Vocabulary filter selected. The content is reachable; the route itself is not a separate page.

## 8. Feature ideas
- Add an email sign-up route, or take the dead social buttons off the register page and say so. A learner without Google cannot sign up at all right now.
- Make the Search button work, or take it off the header. It is on every page and does nothing.
- Use one progress number everywhere — same streak, same lesson count, same XP rule on every page.
- Show a loading spinner instead of a blank page on first load.
- Warn before quitting a lesson, or save partial progress.
- Give per-question feedback in grammar quizzes — right or wrong, plus one line why.
- Add a "Go home" link on the 404 pages.
- Make the mock test a real exam mode (no per-question answers) with a separate practice mode.
- Show mastered status in the Word List, so you can see which words you have done.
- Fix the /flashcards links to point at the real set pages.

## 9. Cross-device notes
- Desktop: all 5 areas done — #17 Register, #21 Dashboard, #29 Fundamentals, #25 Flashcards, #33 Practice. Tested at 1920px and 1280px. 1440px was not checked exactly (a 1536px proxy held up, but that is not 1440px). Fundamentals was only seen at 1920px. Register was also checked at about 500px for the mobile menu.
- Mobile: Mock tests tested (#30) on kz's phone, signed in as VERIFY POP ([email removed]), not the Kz Samir account. A second video (7 Dec, 12 min, on the Kz Samir account) covered the landing page in full (#14), Login in part (#18: email link requested, Google sign-in works), Register Terms/Privacy (#17), flashcards through Fundamentals, and a Practice spelling lesson. kz then tested the rest himself on his phone (7 Dec ~01:48): #18 social buttons dead and no forgot/reset password, #26 /study/vocab-quiz is a 404, #22 Vocabulary no issues found. A signed-in browser check the same night confirmed the #26 404 and the missing forgot/reset pages, and that /vocabulary redirects to /fundamentals. Re-tested 11 Dec 2026: the quiz at /study/vocab-quiz/<setId> loads and starts; the bare /study/vocab-quiz address is a 404 by design. All 10 areas are now covered.
- Open questions from the browser check (7 Dec ~01:49): the signed-in dashboard showed "Total XP 1,220", "Band Score 6.5", "Target 7.5", "Exam Date Apr 15, 2027" and "Study Streak 1 day" — but the account was at 83 XP after the video session, and Target/Exam Date were "Not set" on desktop. CLOSED: the 1,220 XP was stale demo data — the real figure was 107 XP. Do not ask Nabil about it again.
- What differed: the keyboard-open card overlap and the timer/answers reset were only seen on mobile. The keyboard radio-group failure was only seen on desktop. The dead Search button, the "Sign In" flash on fresh loads, and the stats disagreeing between pages showed up on both. The streak disagreement showed up again on mobile — and the landing page's checklist agrees with /practice (1 day) against the dashboard (0 days). The Terms/Privacy password-account wording from desktop was confirmed on mobile too. The keyboard-open card overlap from #30 did not appear in this video's typing questions.
- No console access on desktop, so console errors could not be checked. No 375px check was recorded for mobile.


**Re-tested 11 Dec 2026:** 14 items were re-tested live, signed in as kz. Confirmed still open: /study → localhost (BUG-25-03), no hover states (BUG-17-04, BUG-25-08), descriptions cut mid-word (BUG-25-09), stale profile after a quiz (BUG-30-04), no feedback from 'Reset Progress' (BUG-25-04, now with no dialog at all). Fixed since the report: dark-mode toggle first click (BUG-21-05), sticky header see-through (BUG-21-04). Not reproduced: vocab stats drifting (BUG-21-03), decorative rings cutting titles (BUG-29-04), quiz dialog flashing white (BUG-30-05). The quiz area (BUG-26-01) works — the old report is withdrawn and replaced. BUG-30-01 could not be tested without a phone and stays a draft. Test activity from the re-tests (one grammar quiz 10/10, one vocab quiz started at Q1, one mock Reading section opened) was QA testing, not kz's own study.

## Linked bug reports

| Bug ID | Area / Issue | Title | Severity | Status |
|---|---|---|---|
| [BUG-17-01](bugs/BUG-17-01.md) | #17 Register & email verification — Desktop | No registration form — sign-up is Google-only, the other sign-up buttons are dead | Low | Closed — by design |
| [BUG-17-02](bugs/BUG-17-02.md) | #17 Register & email verification — Desktop | Header Search button does nothing, on every page | Medium | Open |
| [BUG-17-03](bugs/BUG-17-03.md) | #17 Register & email verification — Desktop | /login shows a brief blank main area on first load | Medium | Open |
| [BUG-17-04](bugs/BUG-17-04.md) | #17 Register & email verification — Desktop | No visible hover state on the Google button, "Mock Tests" link and "Terms" link | Low | Open |
| [BUG-18-01](bugs/BUG-18-01.md) | #18 Login & password recovery — Mobile | Facebook, X and Instagram buttons on /login do nothing | Low | Closed — by design |
| [BUG-18-02](bugs/BUG-18-02.md) | #18 Login & password recovery — Mobile | /forgot-password and /reset-password have no pages, and /login has no recovery link | Medium | Closed — by design |
| [BUG-21-01](bugs/BUG-21-01.md) | #21 Dashboard — Desktop | Skill deep links show the wrong skill — the section does not follow the URL | Medium | Open |
| [BUG-21-02](bugs/BUG-21-02.md) | #21 Dashboard — Desktop | "Review" in Today's plan goes to the general Fundamentals list, not a review session | Medium | Open |
| [BUG-21-03](bugs/BUG-21-03.md) | #21 Dashboard — Desktop | Vocabulary stats changed with no review activity in the session | Medium | Closed — not reproduced |
| [BUG-21-04](bugs/BUG-21-04.md) | #21 Dashboard — Desktop | Sticky header is see-through — page content shows through it | Low | Closed — not reproduced |
| [BUG-21-05](bugs/BUG-21-05.md) | #21 Dashboard — Desktop | Dark-mode toggle does nothing on the first click | Low | Closed — fixed |
| [BUG-21-06](bugs/BUG-21-06.md) | #21 Dashboard — Desktop | Header briefly shows "Sign In" on every fresh page load, even when signed in | Low | Open |
| [BUG-29-01](bugs/BUG-29-01.md) | #29 Fundamentals — Desktop | /fundamentals/grammar and /fundamentals/vocabulary have no pages, and where they send you changes between visits | High | Closed — not a bug |
| [BUG-29-02](bugs/BUG-29-02.md) | #29 Fundamentals — Desktop | In dark mode, module cards lose their titles from their accessible names | Medium | Open |
| [BUG-29-03](bugs/BUG-29-03.md) | #29 Fundamentals — Desktop | Slow first render with no loading feedback on several pages | Low | Open |
| [BUG-29-04](bugs/BUG-29-04.md) | #29 Fundamentals — Desktop | Decorative rings cut through long card titles | Low | Closed — not reproduced |
| [BUG-25-01](bugs/BUG-25-01.md) | #25 Flashcards & study — Desktop | Every link on /flashcards is a 404 — the set pages do not exist at that address | Critical | Open — Fixed |
| [BUG-25-02](bugs/BUG-25-02.md) | #25 Flashcards & study — Desktop | /study/flashcards is a 404 | Critical | Closed — not a bug |
| [BUG-25-03](bugs/BUG-25-03.md) | #25 Flashcards & study — Desktop | /study redirects to localhost | High | Open |
| [BUG-25-04](bugs/BUG-25-04.md) | #25 Flashcards & study — Desktop | "Reset Progress" gives no feedback — no confirmation dialog, no reset, no message | Medium | Open |
| [BUG-25-05](bugs/BUG-25-05.md) | #25 Flashcards & study — Desktop | "Still Learning" records a review silently — nothing on screen changes | Medium | Open |
| [BUG-25-06](bugs/BUG-25-06.md) | #25 Flashcards & study — Desktop | Spelling-lesson quiz questions are headed "WHAT DOES THIS WORD MEAN?" when they are about spelling | Low | Open |
| [BUG-25-07](bugs/BUG-25-07.md) | #25 Flashcards & study — Desktop | The 404 pages offer no way back — no "Go home" or "Back" link | Low | Open |
| [BUG-25-08](bugs/BUG-25-08.md) | #25 Flashcards & study — Desktop | Set cards on /flashcards show no hover state | Low | Open |
| [BUG-25-09](bugs/BUG-25-09.md) | #25 Flashcards & study — Desktop | Card descriptions on /flashcards cut off mid-word | Low | Open |
| [BUG-26-01](bugs/BUG-26-01.md) | #26 Vocabulary quiz — Mobile | Quiz intro text has missing spaces — "Showall the words" and "missedphrases" | Low | Open — replaced, old report withdrawn |
| [BUG-33-01](bugs/BUG-33-01.md) | #33 Practice — Desktop | Answer options cannot be used by keyboard alone — arrow keys do nothing | Medium | Open |
| [BUG-33-02](bugs/BUG-33-02.md) | #33 Practice — Desktop | XP is given again for redoing a lesson you already finished | Low | Open |
| [BUG-33-03](bugs/BUG-33-03.md) | #33 Practice — Desktop | Dashboard and /practice disagree on the streak | High | Open — partly fixed |
| [BUG-33-04](bugs/BUG-33-04.md) | #33 Practice — Desktop | "Words mastered 0" on the lesson-complete screen after a perfect 10/10 lesson | Low | Open |
| [BUG-30-01](bugs/BUG-30-01.md) | #30 Mock tests — Mobile | Question cards render doubled and overlapping when the on-screen keyboard opens | Medium | Draft |
| [BUG-30-02](bugs/BUG-30-02.md) | #30 Mock tests — Mobile | Timer resets to 30:00 on re-entry, but your answers stay | Medium | Draft |
| [BUG-30-03](bugs/BUG-30-03.md) | #30 Mock tests — Mobile | Answer checker accepted a misspelling — "Priya patal" marked Correct for "Priya Patel" | Low | Closed — by design |
| [BUG-30-04](bugs/BUG-30-04.md) | #30 Mock tests — Mobile | Profile says "GRAMMAR QUIZZES 0 Attempts" after finishing a grammar quiz | Medium | Open |
| [BUG-30-05](bugs/BUG-30-05.md) | #30 Mock tests — Mobile | Practice-quiz dialog flashes white with garbled text when reopened | Low | Closed — not reproduced |
