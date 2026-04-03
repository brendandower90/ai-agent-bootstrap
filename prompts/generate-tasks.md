# Rule: Generating a Project Task Roadmap and Subtask Set

## Goal

Guide an AI assistant in turning a project PRD or planning set into a navigable task system that works for both humans and agents. The result should include one master roadmap, optional workstream context files, and detailed numbered subtask files.

## Output

- **Format:** Markdown (`.md`)
- **Location:** `tasks/` in the parent repository root
- **Required File:** `tasks-master.md`
- **Optional Context Files:** `tasks-<n>-<workstream>.md`
- **Detailed Breakdown Files:** `subtasks/task-<n>.<m>-<detail>.md`

Every generated task list must use Markdown checkboxes (`- [ ]` and `- [x]`) so progress is checkable in editors and repository views.

If this prompt pack is stored in a folder such as `.agents/bootstrap/`, treat that as the prompt-pack location only.
Create the task files under the parent project's `tasks/` directory, not inside `.agents/bootstrap/`.

## Process

1. **Receive Requirements:** The user provides a PRD, planning documents, or a project brief.
2. **Analyse Scope:** Identify the major delivery phases, workstreams, and deferred areas.
3. **Phase 1: Generate Parent Tasks:** Propose the top-level roadmap first. Use numbered parent tasks such as `0.0`, `1.0`, `2.0`, etc. Include workstream context filenames when appropriate, but do not generate all subtasks yet.
4. **Wait for Confirmation:** Pause and wait for the user to reply with `Go`.
5. **Phase 2: Generate Task Files:** Once the user confirms, create the full task system:
   - `tasks/tasks-master.md`
   - any numbered workstream context files needed
   - `tasks/subtasks/` files for detailed numbered breakdowns
6. **Link Everything Clearly:** Ensure the master roadmap points to the context files and detailed subtask files.
7. **Save the Files:** Save everything under `tasks/` in the parent repository root.

## Task-System Rules

1. `tasks-master.md` should be the single checkable roadmap for parent tasks and child tasks unless the user explicitly wants a different model.
2. `tasks-master.md` must include an `## Instructions` section that explicitly tells contributors to check tasks off as they are completed.
3. Parent tasks and child tasks in `tasks-master.md` must be written as Markdown checkboxes.
4. Subtasks in each `tasks/subtasks/` file must be written as Markdown checkboxes.
5. Workstream context files should provide scope notes, relevant files, and links, but should avoid duplicating large checkable lists.
6. Detailed numbered execution work should live in `tasks/subtasks/`.
7. Do not force a `Create feature branch` task into the roadmap unless the user explicitly wants branch creation tracked in tasks.
8. Use the planning documents to separate active scope from deferred work.

## Phase 1 Output Format

Present the high-level roadmap only.

Suggested confirmation line:

```text
I have generated the high-level roadmap and proposed task structure. Ready to generate the workstream context files and detailed subtask files? Respond with "Go" to proceed.
```

## Required `tasks-master.md` Structure

```markdown
# Tasks: [Project Name] Master Roadmap

## Overview
[Explain how the task system is organised.]

## Relevant Planning Files
- [../plans/prd.md](../plans/prd.md)
- [../plans/flow.md](../plans/flow.md)

## Instructions
1. Keep this file committed and up to date.
2. Check tasks off as they are completed.

## Parent Tasks
- [ ] 0.0 Bootstrap and planning
  - [ ] 0.1 ...
- [ ] 1.0 First major workstream ([context](tasks-1-example.md))
  - [ ] 1.1 ...

## Breakdown Index
| Task | Index File | Detailed Breakdown |
| --- | --- | --- |
| 1.0 | [tasks-1-example.md](tasks-1-example.md) | [subtasks/task-1.1-example.md](subtasks/task-1.1-example.md) |
```

## Recommended Workstream Context Structure

```markdown
# Task Context: 1.0 Example Workstream

## Purpose
[What this workstream is for.]

## Scope In Master Roadmap
- 1.0 ...
- 1.1 ...

## Relevant Files
- `src/...`

## Detailed Breakdown Files
- [subtasks/task-1.1-example.md](subtasks/task-1.1-example.md)

## Local Notes
1. This file provides context only. Update task status in `tasks-master.md` and the relevant subtask file.
```

## Required Subtask Structure

```markdown
# Task 1.1: Example Task

## Purpose
[What this task exists to achieve.]

## Subtasks
- [ ] 1.1.1 ...
- [ ] 1.1.2 ...
```

## Final Instructions

1. Keep the task system easy for a junior developer to follow.
2. Keep the roadmap readable at a glance.
3. Put detail where it belongs: high level in `tasks-master.md`, local context in workstream files, execution detail in `tasks/subtasks/`.
4. Ensure every generated task list is checkable via Markdown checkboxes.
5. Ensure `tasks-master.md` includes explicit instruction text telling users to check tasks off as they complete them.
