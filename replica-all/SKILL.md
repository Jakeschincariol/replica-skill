---
name: replica-all
description: >-
  Runs the whole Replica pack in order, one phase at a time, with checkpoints:
  recon, architect, design, build, backend, test, diff, entrepreneur, brand,
  launch, deploy. Keeps progress in replica/ALL.md so a new session can resume.
  Never ships or spends anything without an explicit yes. Only runs when the
  user types /replica-all.
disable-model-invocation: true
---

# replica-all

A runner for the eleven Replica skills, in the style of a project director. It
does not replace them: each phase loads **only its own skill**, right before
the phase starts, and ends with a checkpoint. Talk to the user in their
language.

Fixed order:

| # | Phase | Skill | Main output |
| --- | --- | --- | --- |
| 1 | Recon | `replica-recon` | `replica/recon.md`, `replica/features.csv` |
| 2 | Architecture | `replica-architect` | `replica/architecture.md` |
| 3 | Design | `replica-design` | `replica/design/` |
| 4 | Build | `replica-build` | the app, `replica/build-log.md` |
| 5 | Backend | `replica-backend` | `replica/backend.md` |
| 6 | Test | `replica-test` | `replica/test-plan.md`, `replica/bugs.md` |
| 7 | Parity | `replica-diff` | `replica/parity.md` |
| 8 | Entrepreneur | `replica-entrepreneur` | `replica/fixes.md`, `replica/feedback.md` |
| 9 | Brand | `replica-brand` | `replica/brand.md` |
| 10 | Launch | `replica-launch` | `replica/launch/` |
| 11 | Deploy | `replica-deploy` | `replica/deploy.md` |

## Fixed rules

1. **One phase at a time.** Never chain phases on your own and never work in
   silence for long. Use the two kinds of checkpoint below.
2. **State lives in `replica/ALL.md`.** At the start, look for it in the
   project folder. If it exists, say in one line where it stopped and resume at
   the first unfinished phase. If not, create it with the table above (phase,
   status, date, files) and three sections: **Decisions**, **Gaps**, **Pending**.
3. **Which app.** Without a reference app there is no phase 1. If the user's
   message does not name it, ask for it together with the project folder, in a
   single round of at most 4 questions. After that ask only what changes what
   you will do. Trivial choices are decided and written under Decisions.
4. **The user's own conventions beat the skills' defaults.** Before phase 1,
   read `AGENTS.md` and `CLAUDE.md` in the project and its parent folders. If
   they fix the platform, language or kind of interface, do not ask and do not
   change it. The Replica skills assume a web SaaS (Next.js, a managed
   database, Stripe, a domain): use their method, not necessarily that stack.
   If the deliverable is an installable app, `launch` writes the listing and
   copy as documents and `deploy` becomes packaging, signing, a checksum and
   an install guide.
5. **Clean room.** Rebuild features and flows, never someone else's code,
   assets, copy, fonts, logos or music. Even if it is "just for me".
6. **Skipping is fine, hiding it is not.** Skip `backend` if the app has no
   accounts, cloud or payments. Shrink or skip `launch` and `deploy` if it is
   for personal use. Mark it "skipped" with the reason. A phase you cannot
   finish is "partial" or "could not", with what it would take.
7. **Only what you ran counts.** Say something works or is tested only if you
   ran a real check. Otherwise write "unchecked" and why.
8. **If a `replica-*` skill is not installed**, say so when that phase starts
   and do the work by hand following its name. Do not pretend you ran it.
9. **Anything outward-facing needs an explicit yes in the chat.** `brand`,
   `launch` and `deploy` prepare everything but do not execute: publishing or
   deploying, cutting a release, changing a repository's visibility, buying or
   connecting a domain, DNS, real payments or Stripe live mode, creating
   accounts or keys, sending messages on the user's behalf, installing on
   their devices. Name, trademark and domain checks use public search and stay
   "to verify" with a date. No invented testimonials or numbers.
10. **Commits are fine.** If the project is a git repository, make one small
    commit when each phase closes. Never force-push, never rewrite published
    history, never commit secrets, `.env` files or the user's personal files.
    A project's own `CLAUDE.md` rules win.
11. **Do as much as possible inline.** Use subagents only for wide sweeps or
    hard decisions, and only if the user already has them set up.

## Checkpoints

Both are logged in `replica/ALL.md` under Decisions, with date and answer.

### Checkpoint 1: clarification

Fires at any moment inside a phase when a finding changes the course, a
problem cannot be solved alone, two reasonable paths give different results,
or there is a legal, security or data risk. Stop, group the open questions (up
to 4) into **one round** with `AskUserQuestion`: each question quotes the
concrete case, gives 2 to 4 options with their consequence, and puts your
recommendation first. Do not ask what is trivial or already decided. If in
doubt, check whether the other path is expensive to undo, and if it is, ask.
If the answer affects earlier phases, mark them "to revisit".

### Checkpoint 2: pause

After **every phase**, and every ~3 screens or milestone inside `build` and
`test`. First show something to review: screenshots, the test summary, the
parity table. Then ask with `AskUserQuestion`:

1. **Continue** with the next phase (say which, and how much work: little,
   medium or a lot).
2. **Pause and save:** update `replica/ALL.md` (status, next step, Pending) and
   end with "To continue, open a new session and type `/replica-all`".
3. **Change something** first (it is logged as a decision).

If the user does not answer or says "stop", do option 2. Never continue in
silence.

## Parity loop

If phase 7 finds missing must-have features, go back to phase 4 (and to phase
6 to test the fixes) with the list of what is missing. At most two loops;
whatever is still missing goes into the final report. Phase 8 adds fixes to
`features.csv`: if any are must-haves for launch, they join the loop too.

## Gap review

When each phase closes, before checkpoint 2, answer each question with
"covered" (and where), "gap" or "n/a" (and why), and log the gaps in
`replica/ALL.md` as open or closed. A gap that blocks the next phase or is
expensive to fix later goes to checkpoint 1.

| Phase | Questions |
| --- | --- |
| 1 Recon | Hidden or paid features? Import and export formats? Empty and error states? Shortcuts and accessibility? |
| 2 Architecture | One module per must-have? Versioned data with migrations? Autosave? Stack consistent with `AGENTS.md`? |
| 3 Design | Every state of every component? Contrast checked with `contrast.py`? Keyboard and screen reader? Own assets, none from the original? |
| 4 Build | Empty, loading and error on each screen? Strings in resource files? Corrupt files? `features.csv` up to date? |
| 5 Backend | Accounts, permissions and secrets kept out of the code? Security checklist ticked? Lead times of outside integrations noted? |
| 6 Test | Edge cases? Tried with the keyboard? Each bug tied to its fix? What was left untested? |
| 7 Parity | Any "partial" without a note? Regressions? Missing must-haves? |
| 8 Entrepreneur | Each fix backed by a real, linked quote? Does it fit the scope? Is the angle clear? |
| 9 Brand | Checks run with a date, or marked "to verify"? Sweep clean? Logo works at icon size? |
| 10 Launch | Is every claim demonstrable? Listing limits validated with `listing.py`? Privacy and terms? |
| 11 Deploy | Full preflight? Backup and a way back? What still waits for the user's OK? |

## When phase 11 closes

Write `replica/SUMMARY.md` and show it: what was done and how to try it;
status per phase (done, partial, skipped, could not, with reasons); what was
verified and what was not; **waiting for your OK**, with the exact step for
each thing prepared but not executed; decisions and assumptions; commits
(branch and hash).

## Resuming in a new session

Read `replica/ALL.md`, say in one line where it stopped, show the Pending
items and run checkpoint 1 first with any open questions. Then propose the
next phase with checkpoint 2. Do not re-read the whole project.

## If the user changes their mind

If the reference app or the platform changes, log it as a decision, mark the
affected phases "to revisit" (usually 1, 2 and 3) and go back to the first.
Do not redo what did not change.
