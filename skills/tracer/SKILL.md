---
name: tracer
description: Use when building a feature, app or large refactor with a coding agent - align with the user, write a PRD, slice it into thin end-to-end issues, implement with TDD, review in fresh context, then QA.
---

# Tracer

Humans own the decisions, module interfaces and final QA. Agents own the implementation. Every phase saves its result to disk, so the next phase can start in a clean context.

## Pick the entry point

| Situation | Start at |
|---|---|
| Typo, one-line fix, obvious bug | Just do it: phase 4, no PRD or issue file |
| Small, clear change in one session | Short grill, then phase 4 |
| New feature, vague idea, big refactor | Phase 1 |
| `issues/prd.md` exists, no issue files in `issues/` or `issues/done/` | Phase 3 |
| Any issue in `issues/done/` has `Status: needs-review`, or other committed code is unreviewed | Phase 5 |
| Open issue files exist in `issues/` | Phase 4 |
| Every issue is in `issues/done/` with `Status: reviewed` | Phase 6 |

If several rows match, use the first one. Say which phase you are starting in, in one line.

## Context rules (all phases)

- Aim to keep each session under about 100K tokens, even with a bigger window. This is a rule of thumb, not a hard limit: quality tends to drop as context fills.
- One session does one job: planning, or one issue, or one review.
- Prefer a cleared session over a compacted one. Before stopping, make sure files on disk hold everything the next session needs.
- Send broad codebase exploration to a subagent, if available, and take back only a short summary.
- If a task will not fit in one session, split it.

## Phase 1: Grill (with the human)

Goal: a shared understanding. Do not write production code or a plan yet.

1. Explore the relevant code first.
2. Ask ONE question at a time, and give your recommended answer with it.
3. Never ask what the codebase can answer. Look it up.
4. Settle decisions in dependency order: those that change other decisions come first.
5. Cover: who it is for, exact behavior, edge cases, existing data and migrations, failure states, permissions, what is out of scope, and how we will know it works.
6. If talking cannot settle a question, build a throwaway prototype. For UI, make about 3 clearly different variants to choose from. Never merge prototype code.
7. Stop when no open question would change what gets built. Summarize the decisions and get a yes.

## Phase 2: PRD (the destination)

Write `issues/prd.md`:

```md
# <Feature>
## Problem
## Solution (from the user's point of view)
## User stories (numbered)
## Implementation decisions (modules, interfaces, schema, contracts)
## Testing decisions (which boundaries get tested, and how)
## Out of scope
```

- Record only decisions made in phase 1. List anything unresolved as an open question instead of inventing an answer.
- Leave out file paths and code snippets, since they go stale fast.
- Prefer deep modules: a small interface with a lot of behavior behind it, tested at the interface. Get the human to approve new or changed interfaces.

## Phase 3: Slice into issues (the journey)

Each issue is a tracer bullet: a thin path through every layer it needs (schema, logic, API, UI, tests) that can be verified by itself.

- Bad: "1. all tables, 2. all endpoints, 3. all UI". Nothing works until the end.
- Good: "1. finishing a lesson awards points and shows them on the dashboard".
- The first slice must already show something working end to end.
- Prefer many thin slices to a few thick ones.
- Mark each issue `AFK` (an agent can finish it alone) or `HITL` (needs a human decision, design call or credential).
- List blockers. Issues without open blockers can run in parallel.

Show the human the list (title, type, blockers, stories covered) and get approval. Then write blockers first, as `issues/NNN-short-title.md`:

```md
# NNN <Title>
Type: AFK | HITL
Status: open | needs-review | reviewed
Blocked by: none | NNN, NNN
Stories: 1, 4
## What to build
## Acceptance criteria
- [ ] observable behavior
## Notes
```

New issues start as `Status: open`. List blockers by number, not path, because files move when they are done. A blocker is resolved once its file is in `issues/done/`.

If the project already uses GitHub Issues or another tracker, use that instead, with the same fields.

Stop here. Tell the human to clear the session and start phase 4.

## Phase 4: Implement (one issue per session)

1. Read the open issues and the last 5 commits.
2. Pick ONE unblocked AFK issue, in this order: critical bugs, dev infrastructure (tests, types, scripts), new feature slices, polish, refactors. Never do a HITL issue alone.
3. Explore the code it touches.
4. Work test first, one behavior at a time:
   - Red: write one failing test and see it fail for the right reason.
   - Green: write the least code that passes.
   - Refactor with tests green.

   Do not write all the code and then add tests that merely confirm it.
5. Run the project's own test, typecheck and lint commands. Fix failures. Never weaken, skip or delete a test to get green.
6. If the repo has no working feedback loop, setting one up is the first task.
7. Update the issue file. Done: set `Status: needs-review` and move it to `issues/done/`. Not done: add a progress note and leave it in `issues/`.
8. Commit the code and the issue file together, so a fresh clone or worktree sees the same state. Include: what was done, key decisions, files changed, notes for the next session. Follow the user's rules on committing and branches.
9. Stop. Do not start a second issue in the same session.

If no unblocked AFK issue is left, output `<promise>NO MORE TASKS</promise>` and list what is waiting on a human.

### Running it unattended

Only when the user asks for it.

- First run single iterations with the human watching, and fix the prompt until the results are reliable.
- Then loop: a fresh session each time, with a maximum iteration count, stopping on the NO MORE TASKS marker.
- Run in a sandbox (such as a Docker container) without production credentials.
- To run in parallel: one git worktree and branch per unblocked issue, a review per branch, then one merge step that reruns all checks.

## Phase 5: Review (fresh context)

Never review in the session that wrote the code. Use a cleared session or a subagent, with a stronger model for review than for implementation if there is a choice.

Give the reviewer the diff, the issue, the PRD and the coding standards up front. Implementers look standards up when needed; reviewers get them pushed.

Check:

- Every acceptance criterion is met, and nothing out of scope was added.
- Tests check behavior at module interfaces and would fail if the feature broke.
- Migrations, error paths, permissions and security.
- Standards are followed, and no shallow modules were added.

Report findings by severity with file and line. Fix or file each one as an issue. Then set the reviewed issue to `Status: reviewed` and commit that with any fixes.

## Phase 6: Human QA

Passing tests do not prove the feature works.

- Run the app and use the feature yourself first, if you can.
- Give the human a short QA script: steps, expected result, and what to judge by taste (UI, copy, feel).
- Turn each finding into a new issue and go back to phase 4.
- Do not call the feature finished until the human has signed off.

## Clean up

- Close, archive or delete the finished PRD, so stale docs do not mislead later sessions. Ask before deleting.
- Look for clusters of small, tangled modules that could become one deep module, and suggest them as issues.
