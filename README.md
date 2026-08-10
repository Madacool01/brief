# Brief — The Requirements Interview Skill
> A conversational interview skill for AI coding agents that prevents blind execution by systematically gathering requirements before taking action.

[![MIT License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![skills.sh](https://img.shields.io/badge/install-with%20skills.sh-4B32C3)](https://skills.sh)

---

## What is it?

Most wasted tokens comes from an agent acting on a half-formed idea of what you want. Someone says "I need a dashboard" and gets the wrong charts. Someone says "find me a good book" and the agent has no idea what genre, budget, or mood they're after.

Brief inserts a short interview before execution starts. It asks one question at a time and builds up context as you answer. The output is a `context.md` file that captures what you both agreed on and guides the actual work.

## Features

- One question at a time, not a form
- Picks from Goal, Scope, Constraints, Success Criteria, Timeline, Dependencies, Stakeholders, and Risks, using only the categories that matter for the request
- Updates `context.md` after every answer
- `skip`, `back`, and `done` commands mid-interview
- No dependencies, works in any environment or agent

## Installation

### With skills.sh (recommended)

Install just this skill from GitHub:
```bash
npx skills add Madacool01/brief --skill brief
```

Or install the whole repository (same result right now, since this repo only ships the one skill):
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

Type `/brief` followed by a request, or just give a vague, ambiguous, or complex request. Brief will pick it up on its own:
```
/brief I want to find a good book to read
/brief I need to plan our migration
/brief help me figure out what to build first
```

From there:
1. It asks how detailed you want the interview to be
2. It asks one question at a time (Goal, Scope, Constraints, Success Criteria, Timeline, Dependencies, Stakeholders, Risks, as applicable)
3. It rebuilds `context.md` after every answer, so nothing gets lost
4. It shows you the result to confirm
5. It executes using `context.md` as the guide

You can say `skip`, `back`, or `done` at any point mid-interview:
- `skip` skips the question you were just asked
- `back` goes back two questions
- `done` ends the interview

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

**Agent:** "How detailed do you want the interview to be?"

**User:** "Very detailed."

**Agent:** "What kind of reading experience are you looking for? Fiction or non-fiction?"

**User:** "Fiction, probably."

**Agent:** (updates `context.md`) "Got it. Any particular genre you're in the mood for? Mystery, sci-fi, literary fiction, something else?"

...and so on, until there's enough on the page to actually act on.

## Contributing

Issues and PRs welcome. The skill itself lives in [`brief/SKILL.md`](brief/SKILL.md).

## License

[MIT](LICENSE) © 2026 Brief contributors
