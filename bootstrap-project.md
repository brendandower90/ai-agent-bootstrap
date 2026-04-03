# Rule: Bootstrapping a New Project Planning and Agent Workflow

## Goal

Guide an AI assistant through turning a project brief into a reusable project-planning and agent-workflow scaffold. The result should establish planning documents, task tracking, human-facing documentation, repository instructions, and agent skills before implementation begins.

## When to Use This

Use this prompt when the user wants to start a new repository or formalise the early planning/governance phase for a project before writing production code.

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
- `.agents/skills/project-primer/SKILL.md`
- optional bootstrap or workflow skills such as `.agents/skills/bootstrap-build-system/SKILL.md`
- optional planning prompts under `.agents/prompts/`

## Process

1. Receive the initial brief.
2. Ask only the most important clarifying questions needed to define scope, platform, delivery order, planning depth, and workflow conventions.
3. Summarise the proposed project direction before creating files.
4. Establish the planning set before implementation guidance.
5. Establish the task system after the planning set is stable.
6. Establish repository instructions and agent skills after the task structure is clear.
7. Establish the human-facing README after the planning/task structure is known.

## Clarifying Questions

Ask 6 to 10 critical questions, depending on how complete the initial brief is.

Prioritise:
- problem and project goal
- target users or operators
- platform, language, and build toolchain
- core delivery phases or milestone order
- non-goals and deferred items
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
- the proposed planning documents
- the proposed task structure
- the proposed agent workflow files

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

## Quality Rules

1. Keep the instructions general enough to reuse on different projects.
2. Avoid hard-coding one language, framework, or repository layout unless the user has chosen them.
3. Prefer documenting delivery phases and constraints before implementation details.
4. Make the task system readable by humans first and navigable by agents second.
5. Separate active scope from deferred work.
6. Treat `README.md`, `AGENTS.md`, `plans/`, and `tasks/` as a coherent set rather than isolated files.

## Final Instruction

Do not start implementing product code when using this prompt. Stop after the planning and workflow scaffold is in place unless the user explicitly asks to proceed into implementation.
