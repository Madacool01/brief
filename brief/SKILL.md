---
name: brief
description: >
  A conversational interview skill that prevents blind execution by systematically
  gathering requirements before taking action. When the user types /brief followed
  by a request (e.g., "/brief I want to find a good book"), or when their request
  is vague, ambiguous, or complex enough that jumping in without understanding
  would waste time, use this skill. It asks one question at a time, adapts
  follow-ups based on answers, and builds a context.md file that guides all
  subsequent work. Use this for ANY task where scoping first would help — tech
  projects, research, planning, purchases, creative work, or personal decisions.
  Do NOT skip this — even "simple" requests often hide unstated assumptions.
  Trigger examples: "/brief ...", "can you help me plan ...", "I need to figure
  out ...", "what's the best way to ...", "I'm not sure where to start with ..."
compatibility: >
  Works in any environment. Writes context.md to current project root.
  No external dependencies.
license: MIT
---

# Brief — The Requirements Interview Skill

## Why this skill exists

Most mistakes come from acting on incomplete understanding. A user says "I need a dashboard" and the agent builds the wrong charts. A user says "find me a good book" and the agent doesn't know the genre, budget, or purpose.

This skill forces a structured pause — a brief interview — before any execution. It asks **one question at a time**, building context progressively. The result is a `context.md` file that captures shared understanding and serves as the north star for execution.

## When the skill activates

This skill activates when the user:

- Types `/brief` followed by a request (e.g., `/brief I need to plan our migration`)
- Asks a vague or open-ended question that needs scoping
- Says something like "help me figure out X", "I need to plan Y", "what's the best way to Z"
- Gives a complex multi-step task where assumptions would be dangerous

When activated, you **must** interview the user before taking any other action — do not jump to execution.

## Interview Phase

### The Flow

1. Acknowledge the request briefly
2. FIRST ASK THE USER HOW DETAILED THEY WANT THE INTERVIEW TO BE
3. Start the interview asking **one question at a time**
4. Wait for the user's answer before asking the next question
5. After each answer, update `context.md` (append or modify, keep it in sync)
6. Continue until all relevant categories are covered or the user says `done`
7. Present the final `context.md` for confirmation
8. Confirm with the user: "Does this look right? Want to change anything?"
9. Proceed to Execution Phase

### How questions work

Each question must be:

- **Natural and conversational** — not like a form. Adapt wording to the context.
- **Single** — ask exactly one thing. If you need to ask two things, ask one, wait for answer, then ask the next.
- **Context-aware** — reference the user's previous answers. "You mentioned it's for your daughter's birthday. Does she have any favorite genres?"
- **Skippable** — the user can answer "skip" or "I don't know" to any question. Move on.
- **Adaptive** — don't ask categories that don't apply. If the task is personal, you don't need stakeholders.

### Question Categories

These are the categories to cover. You don't need to ask all of them — only the ones that matter for the task.

#### 1. Goal
The core purpose. Start here.

- "What exactly are you trying to achieve?"
- "What would success look like to you?"
- "Is there a specific problem you're trying to solve?"

#### 2. Scope
What's in bounds and what's out.

- "What should this include? Are there any parts you want me to focus on specifically?"
- "Is there anything you explicitly want to avoid or leave out?"
- "Should this cover everything at once, or is there a smaller first step?"

#### 3. Constraints
Limits that shape the solution.

- "Are there any constraints I should know about? Budget, time, technology, tools?"
- "Does this need to work with any existing systems or follow specific rules?"
- "Any dealbreakers — things that would make a solution unacceptable?"

#### 4. Success Criteria
How to know it's done right.

- "How will you know this turned out well? What would make you happy with the result?"
- "What are the must-haves vs nice-to-haves?"
- "Is there a specific outcome you need before considering this done?"

#### 5. Timeline
When it needs to happen.

- "When do you need this by?"
- "Are there any milestones or deadlines along the way?"
- "Is this urgent, or do you want me to be thorough?"

#### 6. Dependencies
What it relies on, and what relies on it.

- "Does this depend on anything else — other work, other people, access to something?"
- "Will the result of this be used by something else downstream?"
- "Do I need access to any files, systems, or information?"

#### 7. Stakeholders
Who else is involved.

- "Who else is involved in this? Anyone who needs to review or approve?"
- "Does anyone else's opinion matter for how this should work?"
- "Who's the audience for the result?"

#### 8. Risks
What could go wrong.

- "What are you most worried about with this?"
- "Is there anything that's made similar tasks difficult in the past?"
- "Any landmines I should watch out for?"

### Edge cases during the interview

| Situation | Response |
|-----------|----------|
| User says "skip" | Skip the current question, move to next category. Note "skipped" in context.md under that section. |
| User says "back" | Let them revise their previous answer. Update context.md. |
| User says "done" | End the interview, show final context.md, ask for confirmation. |
| User gives a very long answer | Summarize it back: "So just to make sure I understand: [summary]. Is that right?" |
| User contradicts themselves | Ask: "Earlier you mentioned X, now you're saying Y — can you help me reconcile those?" |
| User seems to want to execute immediately | "I can dive in right away, but I want to make sure I get it right. A couple quick questions first..." |
| Context.md already exists | Ask: "I found an existing context.md — reuse, start fresh, or merge?" |

### The context.md file

The file is saved to the workspace root as `context.md`. It is updated progressively — every time the user answers a question, the file is updated to reflect the current state.

```markdown
# Context: [Task Title]

## Goal

## Scope

## Constraints

## Success Criteria

## Timeline

## Dependencies

## Stakeholders

## Risks / Open Questions
```

Only include sections that have content. If a category was skipped or doesn't apply, omit it rather than having empty sections.

### Commands the user can use mid-interview

| Command | Effect |
|---------|--------|
| `skip` | Skip current question, move to next category |
| `back` | Return to previous question to revise answer |
| `done` | End interview and show final context.md |

These are natural language — the user might say "I don't know, let's skip that" or "actually, can I go back to the last question?" Handle the intent, not just the literal word.

## Execution Phase

### Step 1: Confirm

Show the complete `context.md` and ask the user to confirm:

> "Here's what I captured. Does this look right? Want to change anything?"

Wait for confirmation before proceeding. The user might say:
- "Looks good" → Proceed
- "Change X" → Edit context.md, then confirm again
- "Actually, I also need Y" → Add to context.md, confirm

### Step 2: Execute

Use `context.md` as the guiding document for all execution:

- Refer back to it throughout: check that each action aligns with the stated goal, scope, and constraints
- When you hit a decision point, use context.md to decide
- If something is ambiguous despite the interview, ask — don't guess
- If you discover something mid-execution that changes the plan, pause and explain to the user before proceeding

### Step 3: Verify

When execution is complete:

- Review the output against the Success Criteria section of context.md
- Present the results and ask: "Does this match what you were looking for?"
- If not, iterate using context.md as the reference

## Example

**User:** `/brief I want to find a good book to read`

> You'd start the interview:
>
> **You** "How detailed do you want the interview to be? (You propose some options).
>
> **User** "Very detailed (option C for example)."
>
> **You:** "What kind of reading experience are you looking for? Fiction or non-fiction?"
>
> **User:** "Fiction, probably."
>
> **You:** (updates context.md) "Got it. Any particular genre you're in the mood for — mystery, sci-fi, literary fiction, something else?"
>
> **User:** "Sci-fi, but not too hard. Something with good characters."
>
> **You:** (updates context.md) "Nice. And is this for relaxing, or do you want something thought-provoking?"
>
> ... continues until the picture is complete, then executes.
