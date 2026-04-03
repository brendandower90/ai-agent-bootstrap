# Rule: Bootstrapping a New Project Planning and Agent Workflow

## Goal

Guide an AI assistant through turning a project brief into a reusable project-planning and agent-workflow scaffold. The result should establish planning documents, task tracking, human-facing documentation, repository instructions, and agent skills before implementation begins.

This prompt supports both:
- new-project bootstrap mode
- existing-project feature-bootstrap mode

## When to Use This

Use this prompt when the user wants to start a new repository, formalise the early planning/governance phase for a project, or bootstrap planning and task workflow for a new feature in an existing repository.

## Expected Outputs

All output paths in this prompt refer to the parent repository root for the project being bootstrapped.
If this prompt pack is stored in a folder such as `.agents/bootstrap/`, treat that folder as the location of the prompt pack only.
Do not create project files inside `.agents/bootstrap/` unless the file is itself an agent prompt, skill, or workflow asset that belongs there.

By the end of the workflow, the AI should be ready to create or update:
- `README.md`
- `AGENTS.md`
- `plans/prd.md`
- `plans/flow.md`
- `plans/techstack.md`
- `plans/stretch-goals.md`
- `plans/gui.md` when visual, operator, preview, or UX behaviour matters
- `plans/server.md` when the project includes backend logic, databases, APIs, auth, storage rules, or server-side edge cases
- `tasks/tasks-master.md`
- `tasks/tasks-<n>-<workstream>.md` context files as needed
- `tasks/subtasks/task-<n>.<m>-<detail>.md` detailed breakdown files as needed
- feature-scoped planning files under `plans/features/<feature-slug>/` when working in existing-project feature-bootstrap mode
- feature-scoped task files under `tasks/features/<feature-slug>/` when working in existing-project feature-bootstrap mode
- `.agents/skills/project-primer/SKILL.md`
- optional bootstrap or workflow skills such as `.agents/skills/bootstrap-build-system/SKILL.md`
- optional planning prompts under `.agents/prompts/`

## Process

1. Receive the initial brief.
2. Determine mode before writing files:
	- mode A: new-project bootstrap
	- mode B: existing-project feature-bootstrap
3. Read existing `README.md`, `README.txt`, `AGENTS.md`, `plans/`, and `tasks/` if present.
4. Ask only the most important clarifying questions needed to define scope, platform, delivery order, planning depth, and workflow conventions.
5. Summarise the proposed project direction before creating files.
6. Establish the planning set before implementation guidance.
7. Establish the task system after the planning set is stable.
8. Establish repository instructions and agent skills after the task structure is clear.
9. Establish the human-facing README after the planning/task structure is known.

## Clarifying Questions

Ask 6 to 10 critical questions, depending on how complete the initial brief is.

Prioritise:
- problem and project goal
- target users or operators
- platform, language, and build toolchain
- core delivery phases or milestone order
- non-goals and deferred items
- whether this work is new-project bootstrap or existing-project feature-bootstrap
- whether existing docs should be updated in place or feature-scoped docs should be created
- whether UI, preview, or visual behaviour needs its own planning document
- whether backend, database, API, auth, or storage behaviour needs its own server planning document
- branch, commit, and merge expectations if the user wants repo-specific workflow rules

## Interaction Model

Use this sequence:

### Phase 1: Clarify
Ask the critical questions first.

### Phase 2: Propose
After the user answers, provide:
- a short project summary
- selected mode (new-project bootstrap or existing-project feature-bootstrap)
- the proposed planning documents
- the proposed task structure
- the proposed agent workflow files
- file update strategy for any existing `README.md`, `README.txt`, `AGENTS.md`, `plans/*`, and `tasks/*`

Then ask for confirmation before generating the documents.

Suggested confirmation line:

```text
I have proposed the planning set, task structure, and agent workflow scaffold. Respond with "Go" to generate the documents.
```

### Phase 3: Generate
Once the user confirms, create the documents in this order:
1. planning documents under `plans/` in the parent repository root
2. task roadmap and subtask structure under `tasks/` in the parent repository root
3. `AGENTS.md` in the parent repository root
4. agent skills and prompts under `.agents/` in the parent repository root
5. `README.md` in the parent repository root

In existing-project feature-bootstrap mode:
- prefer feature-scoped planning under `plans/features/<feature-slug>/`
- prefer feature-scoped tasks under `tasks/features/<feature-slug>/`
- update root `README.md` and `AGENTS.md` only when needed for discoverability or workflow alignment

## Existing-File Handling Rules

1. Never overwrite existing planning, task, README, or AGENTS files blindly.
2. If a target file already exists, update in place by merging only relevant sections.
3. Preserve repository-specific decisions and manually written content unless the user requests replacement.
4. If both `README.md` and `README.txt` exist, treat `README.md` as canonical unless the user says otherwise.
5. If only `README.txt` exists, ask whether to keep it as canonical or create `README.md` and cross-reference both.
6. If the user requests full replacement, explicitly confirm before replacing file contents.

## Quality Rules

1. Keep the instructions general enough to reuse on different projects.
2. Avoid hard-coding one language, framework, or repository layout unless the user has chosen them.
3. Prefer documenting delivery phases and constraints before implementation details.
4. Make the task system readable by humans first and navigable by agents second.
5. Separate active scope from deferred work.
6. Treat `README.md`, `AGENTS.md`, `plans/`, and `tasks/` as a coherent set rather than isolated files.
7. For existing repositories, prefer additive and feature-scoped updates over full rewrites.

## Final Instruction

Do not start implementing product code when using this prompt. Stop after the planning and workflow scaffold is in place unless the user explicitly asks to proceed into implementation.
