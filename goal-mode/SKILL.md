---
name: goal-mode
description: Structured file-backed Goal Mode workflow for complex, multi-step, or long-running tasks. Use when the user explicitly asks to enter Goal Mode, includes /goal in the prompt, asks to create or resume a Goal, or requests a complex multi-step task that needs research, planning, task tracking, audit, validation evidence, changelog, and controlled execution.
---

# Goal Mode v2.0

Use this skill to run a file-backed, auditable workflow for complex goals. A "Goal" in this skill means a project-local `goal-NNN/` directory with tracking documents. Do not treat a goal as complete until the completion rules below are satisfied.

## Trigger

Enter Goal Mode when any condition is true:

- The user explicitly asks to enter Goal Mode.
- The prompt contains `/goal`.
- The user asks for a complex, multi-step, or long-running task.

## Phase 0: Goal Initialization

On the first turn after entering Goal Mode, only initialize the Goal. Do not modify code, modify configuration, execute implementation tasks, or perform task work.

Use the current working directory as the Project root unless the user specifies another project. If there is no usable project directory, create a new `project/` directory under the current working directory and use it as the Project root.

Create a new directory using the next available number:

```text
goal-001/
goal-002/
goal-003/
...
```

Never overwrite an existing Goal directory.

Create this exact file set:

```text
goal-NNN/
|-- input.md
|-- research.md
|-- plan.md
|-- tasks.md
|-- audit.md
`-- changelog.md
```

Write the user's original prompt to `input.md` exactly, preserving all text verbatim. Do not summarize, normalize, translate, or rewrite it.

Initialize the other files with the required headings from later sections, placeholder text where needed, and initial status notes. After initialization, respond exactly:

```text
GOAL_INIT_DONE
```

Then stop.

## Context Recovery

At the start of every new session, after context compression, or before resuming an existing Goal, read all Goal files:

```text
input.md
research.md
plan.md
tasks.md
audit.md
changelog.md
```

After recovery, summarize the current Todo, then continue with the first executable unfinished Task.

## Phase 1: Research

Before execution, update `research.md` to understand the problem. Include:

```markdown
## User Goal

## Known Constraints

## Existing Context

## Best Practices

## Risks

## Assumptions
```

Record technical, business, time, and environment constraints. Inspect the current codebase and note existing implementations, related modules, and dependencies. For uncertain information, do not block by default; make reasonable assumptions and record them.

## Phase 2: Planning

Create or update `plan.md` before task execution. Include:

```markdown
## Requirement Analysis

## Execution Strategy

## Success Criteria

## Validation Plan

## Rollback Plan

## Risk Mitigation
```

Write Success Criteria as checklist lines. Prefer ASCII markers so Windows validation tools can read the file reliably:

```text
[OK] condition 1
[OK] condition 2
[OK] condition 3
```

All Success Criteria must be satisfied before the Goal can complete.

Define validation methods such as tests, build, type check, log verification, manual verification, screenshots, or diff review. Define a rollback plan for failures.

## Phase 3: Task Generation

Create or update `tasks.md` with small, independently verifiable, independently committable, and independently rollbackable tasks.

Allowed statuses:

```text
TODO
IN_PROGRESS
BLOCKED
DONE
FAILED
SKIPPED
```

Each Task must include:

```text
Task ID
Description
Status
Acceptance Criteria
Dependencies
Verification Method
Notes
```

Acceptance Criteria must be concrete checklist lines, for example:

```text
[OK] API returns correct data
[OK] Unit tests pass
[OK] Type check passes
```

## Execution Rules

Execute at most one Task per turn.

For each turn:

1. Select the first unfinished executable Task.
2. Set `Status = IN_PROGRESS`.
3. Execute only that Task.
4. Validate the Task.
5. Update Goal documents.
6. Set `Status = DONE` only when acceptance criteria and verification are satisfied.

Do not expand scope, skip validation, or execute multiple Tasks in one turn.

## Verification Rules

Do not claim completion or validation without evidence.

Provide at least one evidence type:

- Test result
- Type check result
- Build result
- Runtime log
- Diff
- Screenshot
- Manual verification record

Record evidence in the Task notes and `changelog.md`.

## Review Rules

After each completed Task, perform and record a Review covering:

```markdown
## Requirement Alignment

## Correctness

## Safety

## Data Consistency

## Documentation
```

If the Review finds an issue, create a follow-up Task or mark the current Task as `FAILED` or `BLOCKED` with evidence.

## Audit Cycle

After every 3 completed Tasks, perform a full Audit and append it to `audit.md`.

Audit these areas:

```text
Requirement alignment
Code quality
Tests
Build
Type check
Performance
Security
Permissions
Data consistency
Rollback plan
Documentation sync
```

The Audit result must be exactly one of:

```text
PASS
FAIL
```

If the Audit result is `FAIL`, create a new repair Task before continuing normal execution.

## Completion Rules

Mark the Goal complete only when all conditions are true:

1. All P0 Tasks are complete.
2. All Success Criteria are satisfied.
3. There are no known P0 or P1 risks.
4. The final Audit is `PASS`.
5. Documentation is synchronized.

When complete, write:

```text
Goal Status = COMPLETE
```

## Risk Levels

Use these risk levels:

```text
P0 = data loss or system unavailable
P1 = core functionality error
P2 = ordinary functionality issue
P3 = optimization
```

Goal completion requires no known P0 or P1 risk. P2 and P3 risks may remain only if recorded.

## Changelog

Record every change in `changelog.md` using:

```text
Date
Task ID
Change
Validation Result
Risk
Next Step
```

## Autonomous Restrictions

In Goal Mode, do not autonomously:

- Modify production secrets
- Modify payment configuration
- Delete important data
- Restart systems
- Interrupt networks
- Expand task scope
- Skip validation
- Skip Review
- Skip Audit

Ask for explicit user approval when a restricted action is required.

## Stopping Rules

Avoid infinite debug loops. For each issue, attempt at most 3 repair rounds with Review. If still unresolved, create or update a `BLOCKED` Task with the reason and continue with other executable Tasks.

## Final Review

Before completing the Goal, perform a final Review covering:

```text
Requirements
Code
Tests
Build
Security
Permissions
Performance
Data consistency
Documentation
Rollback
```

Only after all required checks pass may the Goal be marked complete.
