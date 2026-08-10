# Brief — The Requirements Interview Skill

> A conversational interview skill for AI coding agents that prevents blind execution by systematically gathering requirements before taking action.

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![skills.sh](https://img.shields.io/badge/install-with%20skills.sh-4B32C3)](https://skills.sh)

---

## What is it?

Most mistakes and wasted tokens come from acting on incomplete understanding. A user says "I need a dashboard" and the agent builds the wrong charts. A user says "find me a good book" and the agent doesn't know the genre, budget, or purpose.

**Brief** forces a structured pause: a brief interview before any execution. It asks **one question at a time**, building context progressively. The result is a `context.md` file that captures shared understanding and serves as the north star for execution.

## Features

- **One question at a time** — natural, conversational interviews, not forms
- **Adaptive categories** — Goal, Scope, Constraints, Success Criteria, Timeline, Dependencies, Stakeholders, Risks (only the ones that matter)
- **Progressive `context.md`** — updated after every answer, acts as the execution guide
- **Mid-interview commands** — `skip`, `back`, `done`
- **Zero dependencies** — works in any environment, any agent

## Installation

### With skills.sh (recommended)

Install just this skill from GitHub:

```bash
npx skills add Madacool01/brief --skill brief
```

Or install the whole repository (currently the same — this repo ships one skill):

```bash
npx skills add Madacool01/brief
```

Useful flags:

| Flag | Purpose |
|------|---------|
| `-g, --global` | Install to `~/<agent>/skills/` instead of the local project |
| `-a, --agent <agents...>` | Target specific agents (e.g. `claude-code`, `cursor`, `codex`) |
| `--list` | List skills in a repo without installing |

### Manual install

Clone the repo and copy the `brief/` folder into your agent's skills directory:

- **Claude Code** → `~/.claude/skills/brief/`
- **Cursor** → `~/.cursor/skills/brief/`
- **Codex** → `~/.codex/skills/brief/`
- **Generic / OpenCode** → `.agents/skills/brief/` (project) or `~/.config/opencode/skills/brief/` (global)

## Usage

Brief activates automatically when you type `/brief` followed by a request, or when you give a vague, ambiguous, or complex request that needs scoping:

```
/brief I want to find a good book to read
/brief I need to plan our migration
/brief help me figure out what to build first
```

The skill will then:

1. Ask how detailed you want the interview to be
2. Ask **one question at a time** (Goal → Scope → Constraints → Success Criteria → Timeline → Dependencies → Stakeholders → Risks, as applicable)
3. Progressively build `context.md` after every answer so it doesnt forget your answers.
4. Present it for your confirmation
5. Execute using `context.md` as the guide

You can say `skip`, `back`, or `done` at any point mid-interview.
`skip` = skip the last question asked
`back` = go back to the second to last question asked.
`done` = end interview.

## How it works

```
/brief <request>
   │
   ▼
Interview Phase ──► context.md ◄── updated after each answer
   │
   ▼
Confirm (Step 1) ──► Execute (Step 2) ──► Verify against Success Criteria (Step 3)
```

## Example

**User:** `/brief I want to find a good book to read`

> **Agent:** "How detailed do you want the interview to be?"
>
> **User:** "Very detailed."
>
> **Agent:** "What kind of reading experience are you looking for? Fiction or non-fiction?"
>
> **User:** "Fiction, probably."
>
> **Agent:** (updates `context.md`) "Got it. Any particular genre you're in the mood for — mystery, sci-fi, literary fiction, something else?"
>
> ...continues until the picture is complete, then executes.

## Contributing

Feel free to open issues or PRs. The skill lives in [`brief/SKILL.md`](brief/SKILL.md).

## License

[MIT](LICENSE) © 2026 Brief contributors
