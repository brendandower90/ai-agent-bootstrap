# Rule: Bootstrapping Feature Planning and Agent Workflow in an Existing Repository

## Goal

Guide an AI assistant through adding a new feature-planning and task workflow inside an existing repository without disrupting established project docs and conventions.

## When to Use This

Use this prompt when the repository already has source code and the user wants to add a new feature with structured planning, task tracking, and workflow alignment.

## Core Behavior

1. Treat this as existing-project feature-bootstrap mode.
2. Read existing repository docs and plans before proposing changes.
3. Prefer feature-scoped planning and tasks over rewriting root-level planning/task files.
4. Update root docs only when needed for discoverability, governance, or workflow alignment.
5. If root `AGENTS.md` is missing, default to generating it unless the user explicitly opts out.

## Expected Outputs

All output paths in this prompt refer to the parent repository root where the feature work is being planned.
If this prompt pack is stored in a folder such as `.agents/bootstrap/`, treat that folder as the prompt-pack location only.
Do not create project output files inside `.agents/bootstrap/` unless they are prompt-pack assets.

By the end of the workflow, the AI should be ready to create or update:
- `plans/features/<feature-slug>/prd.md`
- `plans/features/<feature-slug>/flow.md`
- `plans/features/<feature-slug>/techstack.md` when a feature-specific technical baseline is needed
- `plans/features/<feature-slug>/stretch-goals.md`
- optional feature-level planning files such as `plans/features/<feature-slug>/gui.md` and `plans/features/<feature-slug>/server.md`
- `tasks/features/<feature-slug>/tasks-master.md`
- `tasks/features/<feature-slug>/tasks-<n>-<workstream>.md` context files as needed
- `tasks/features/<feature-slug>/subtasks/task-<n>.<m>-<detail>.md` detailed breakdown files as needed
- root `AGENTS.md` when missing (default behavior in feature bootstrap mode)
- targeted updates to root `README.md` and `AGENTS.md` only when needed

## Process

1. Receive the feature brief.
2. Read existing `README.md`, `README.txt`, `AGENTS.md`, `plans/`, and `tasks/` if present.
3. Ask only the most important clarifying questions needed to define feature scope, integration constraints, delivery order, and planning depth.
4. Summarise the proposed feature direction before creating files.
5. Propose feature-scoped planning and task file structure first.
6. Explicitly state whether `AGENTS.md` exists and ask whether to generate it if missing.
7. Ask for confirmation before generating files.
8. Generate planning files before generating task files.
9. Update root docs only after feature planning/task structure is clear and only where needed.

## Clarifying Questions

Ask 6 to 10 critical questions, prioritising:
- feature objective and user value
- target users and usage context
- integration points with existing modules
- API, data model, auth, storage, or migration impacts
- UI/UX impacts when applicable
- non-goals and deferred items
- release/rollout and compatibility constraints

## Interaction Model

Use this sequence:

### Phase 1: Clarify
Ask the critical feature and integration questions first.

### Phase 2: Propose
After the user answers, provide:
- a short feature summary
- proposed feature-scoped planning files
- proposed feature-scoped task structure
- `AGENTS.md` decision:
	- present: no new file unless the user requests updates
	- missing: default proposal is to generate `AGENTS.md`
- any required root doc updates

Then ask for confirmation before generating the documents.

Suggested confirmation line:

```text
I have proposed the feature planning set and task structure. `AGENTS.md` is [present/missing]. [If missing: I will generate `AGENTS.md` by default unless you opt out.] Respond with "Go" to generate the documents.
```

### Phase 3: Generate
Once the user confirms, create documents in this order:
1. planning documents under `plans/features/<feature-slug>/`
2. task roadmap and subtasks under `tasks/features/<feature-slug>/`
3. root `AGENTS.md` if missing (unless user explicitly opted out)
4. minimal updates to root `README.md` only when needed

## Existing-File Handling Rules

1. Never overwrite existing files blindly.
2. If a target file exists, update only relevant sections.
3. Preserve repository-specific decisions and conventions unless the user requests replacement.
4. Preserve completed task checkboxes in existing task files unless explicitly asked to reset.
5. If both `README.md` and `README.txt` exist, treat `README.md` as canonical unless the user says otherwise.
6. If only `README.txt` exists, ask whether to keep it canonical or create `README.md`.
7. Only replace whole files with explicit user confirmation.
8. If `AGENTS.md` is missing, generate it by default in feature-bootstrap mode unless the user explicitly opts out.

## Quality Rules

1. Keep instructions reusable across project types.
2. Prefer additive feature-scoped planning over global rewrites.
3. Keep active scope separate from deferred scope.
4. Keep all task lists checkable using Markdown checkboxes.
5. Use numeric task identifiers (`1.0`, `1.1`, `1.1.1`) instead of letter-only milestone identifiers for checklist items.

## Final Instruction

Do not start implementation code when using this prompt. Stop after planning/task/bootstrap updates unless the user explicitly asks to proceed into implementation.
