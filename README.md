<p align="center">
  <img src="assets/hero.gif" alt="Pixel art: a glowing tracer round flies through four panels, Schema, API, UI and Tests, lighting up each one" width="100%">
</p>

<p align="center">
  <b>A skill that takes your coding agent from a vague idea to reviewed, working code.</b>
</p>

<p align="center">
  <a href="#install">Install</a> ·
  <a href="#why-slices">Why slices</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="skills/tracer/SKILL.md">Read the skill</a>
</p>

## Install

```sh
npx skills@latest add ajabrii/tracer
```

Then, in Claude Code:

```
/tracer add streaks and points to the course dashboard
```

In other agents, ask for it by name: "use the tracer skill to add streaks and points".

<details>
<summary>Install by hand</summary>

Copy `skills/tracer` into your agent's skills folder. For Claude Code, that is `~/.claude/skills/` for all projects, or `.claude/skills/` for one.

</details>

## Why slices

Left alone, agents tend to build in layers: all the tables, then all the endpoints, then all the UI. Nothing runs until the end, so you find the mistakes at the end.

Tracer makes the agent finish one thin feature through every layer, then start the next.

<p align="center">
  <img src="assets/slices.gif" alt="Animation of the same 12 steps done two ways. Layer by layer, the first feature works at step 10. With tracer, the first feature works at step 4." width="100%">
</p>

Same 12 steps. Layer by layer, the first feature works at step 10. With tracer, it works at step 4.

## How it works

| | Phase | What happens | Who | You get |
|---|---|---|---|---|
| 1 | **Grill** | One question at a time, each with a recommended answer | You + agent | Agreed decisions |
| 2 | **PRD** | The decisions get written down | Agent | `issues/prd.md` |
| 3 | **Slice** | The PRD becomes thin end-to-end issues with blockers | Agent, you approve | `issues/NNN-title.md` |
| 4 | **Build** | One issue per session, tests first | Agent | A commit |
| 5 | **Review** | A fresh context checks the diff | Agent | Findings |
| 6 | **QA** | You use the feature | You | Sign-off, or new issues |

It skips what a task doesn't need. A typo goes straight to the fix, and an existing PRD goes straight to slicing.

### What a slice looks like

```md
# 001 Finishing a lesson awards points
Type: AFK
Blocked by: none
Stories: 1, 2

## What to build
Completing a lesson gives the student 10 points, and the total shows on the dashboard.

## Acceptance criteria
- [ ] Finishing a lesson adds 10 points
- [ ] Finishing the same lesson again adds nothing
- [ ] The dashboard shows the new total
```

`AFK` means the agent can finish it alone. `HITL` means it needs a human in the loop.

## The rules behind it

- **Keep sessions short.** Stay under about 100K tokens, and clear the context instead of compacting it.
- **Save everything to disk.** Any session can be thrown away without losing work.
- **Review in a fresh context.** Never in the session that wrote the code.
- **Try it by hand.** Passing tests don't prove a feature works.

## Credit

- **Workflow:** based on Matt Pocock's workshop [Full Walkthrough: Workflow for AI Coding](https://youtu.be/-QFHIoCo-Ko) at AI Engineer Europe 2026. This is an independent, unofficial write-up and he has not endorsed it. For his own skills, as separate commands, see [mattpocock/skills](https://github.com/mattpocock/skills).
- **Pixel art:** made with [pixelfx](https://github.com/patch-gg/pixelfx) (MIT), which adapts effects by [Hugo Duprez](https://www.spritefusion.com/pixel-art-vfx).

## License

[MIT](LICENSE)
