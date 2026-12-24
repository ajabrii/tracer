# tracer

One skill that takes a coding agent from a vague idea to reviewed, working code.

The name comes from tracer bullets: thin slices that go through every layer of the app, so you see something working from the first issue instead of the last.

## Install

```sh
npx skills@latest add ajabrii/tracer
```

Or copy `skills/tracer` into your agent's skills folder. For Claude Code, that is `~/.claude/skills/` for all projects, or `.claude/skills/` for one.

## Use

In Claude Code:

```
/tracer add streaks and points to the course dashboard
```

In other agents, ask for it by name: "use the tracer skill to add streaks and points".

## How it works

| Phase | What happens | Who | Output |
|---|---|---|---|
| 1. Grill | The agent asks one question at a time, with a recommended answer | You + agent | Agreed decisions |
| 2. PRD | The decisions get written down | Agent | `issues/prd.md` |
| 3. Slice | The PRD becomes thin end-to-end issues with blockers | Agent, you approve | `issues/NNN-title.md` |
| 4. Build | One issue per session, tests first | Agent | A commit |
| 5. Review | A fresh context checks the diff | Agent | Findings |
| 6. QA | You use the feature | You | Sign-off or new issues |

It skips what a task doesn't need: a typo goes straight to the fix, and an existing PRD goes straight to slicing.

## The rules behind it

- Keep sessions short, under about 100K tokens. Clear the context instead of compacting it.
- Save everything to disk, so any session can be thrown away.
- Never review code in the session that wrote it.
- Passing tests don't prove a feature works. A human still tries it.

## Credit

The workflow is based on Matt Pocock's workshop [Full Walkthrough: Workflow for AI Coding](https://youtu.be/-QFHIoCo-Ko) at AI Engineer Europe 2026. This is an independent, unofficial write-up and he has not endorsed it.

For his own skills, as separate commands, see [mattpocock/skills](https://github.com/mattpocock/skills).

## License

[MIT](LICENSE)
