# goal-mode-skill

`goal-mode` is a Codex skill for managing complex, multi-step, or long-running work as a file-backed Goal workflow.

It gives the agent a strict operating loop for initialization, research, planning, task execution, validation evidence, reviews, audits, and changelog tracking.

## When It Triggers

Use this skill when:

- The user explicitly asks to enter Goal Mode.
- The prompt contains `/goal`.
- The request is complex enough to need research, planning, task tracking, validation, and recovery across sessions.

## Install

Copy the `goal-mode/` directory into your Codex skills directory:

```text
C:\Users\<you>\.codex\skills\
```

On other systems, use the equivalent Codex skills path, such as:

```text
~/.codex/skills/
```

Restart or start a new Codex session so the skill list can be refreshed.

## Usage

Example prompt:

```text
/goal Refactor the billing module with tests, rollback planning, and audit records.
```

The skill creates a new numbered Goal directory in the current project:

```text
goal-001/
|-- input.md
|-- research.md
|-- plan.md
|-- tasks.md
|-- audit.md
`-- changelog.md
```

The first Goal Mode turn only initializes the Goal and then stops with:

```text
GOAL_INIT_DONE
```

## Workflow

The skill defines these phases:

- Phase 0: Goal initialization
- Phase 1: Research
- Phase 2: Planning
- Phase 3: Task generation
- Execution: one task per turn
- Review: after each completed task
- Audit: after every 3 completed tasks
- Final review before completion

## Execution Rules

Goal Mode is intentionally strict:

- Execute at most one task per turn.
- Do not skip validation.
- Do not silently expand scope.
- Record all meaningful changes in `changelog.md`.
- Provide evidence for completion, such as test output, build output, logs, diffs, screenshots, or manual verification notes.
- Re-read all Goal files when resuming after a new session or context compression.

## Completion Rules

A Goal can be marked complete only when:

- All P0 tasks are done.
- All success criteria are satisfied.
- There are no known P0 or P1 risks.
- The final audit is `PASS`.
- Documentation is synchronized.

## Repository Contents

```text
goal-mode/
|-- SKILL.md
`-- agents/
    `-- openai.yaml
```
