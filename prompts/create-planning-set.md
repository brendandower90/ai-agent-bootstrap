# Rule: Generating a Planning Document Set

## Goal

Guide an AI assistant in creating a coherent planning document set for a new project or a feature initiative inside an existing project. The planning set should define the project or feature contract, delivery flows, technical constraints, and deferred work before implementation begins.

## Output

- **Format:** Markdown (`.md`)
- **Location:** `plans/` in the parent repository root
- **Core Files:**
  - `prd.md`
  - `flow.md`
  - `techstack.md`
  - `stretch-goals.md`
- **Optional Files:**
  - `gui.md` when the project has UI, preview, operator interaction, or visual design concerns
  - `server.md` when the project has backend logic, database schema, API endpoints, auth, storage rules, or important server-side edge cases
- **Feature Mode Location:** `plans/features/<feature-slug>/` in the parent repository root

If this prompt pack is stored in a folder such as `.agents/bootstrap/`, treat that as the prompt-pack location only.
Create planning files under the parent project's `plans/` directory, not inside `.agents/bootstrap/`.

## Process

1. Read the project brief and any existing notes.
2. Determine whether this is project-level planning or feature-level planning for an existing repository.
3. Read or generate the PRD first.
4. Read existing planning files in `plans/` and relevant feature folders under `plans/features/` when present.
5. Derive the remaining planning documents from the PRD and the clarified user requirements.
6. Keep the files aligned with one another.
7. Save each planning file into `plans/` in the parent repository root, or `plans/features/<feature-slug>/` in feature mode.

## Existing-File Handling Rules

1. If a target planning file already exists, update the relevant sections in place instead of replacing the entire file.
2. Preserve stable decisions unless the user explicitly wants to revise them.
3. For existing repositories, prefer feature-scoped planning files under `plans/features/<feature-slug>/` when changes are feature-specific.
4. Only replace full files when the user explicitly requests replacement.

## Document Purposes

### `prd.md`
The product contract. It should define the problem, goals, users, functional requirements, non-goals, and acceptance criteria.

### `flow.md`
The runtime and operational flow reference. It should describe normal startup, shutdown, error, validation, and scale-up flows.

### `techstack.md`
The locked technical baseline. It should cover platform, language, toolchain, build workflow, dependencies, testing approach, and dependency-admission rules.

### `stretch-goals.md`
The deferred-work register. It should list explicitly deferred items and define the rule for promoting them into active scope.

### `gui.md`
The UI and visual-behaviour reference. Use it when the project includes windows, previews, operator UX, or generated visual identity.

### `server.md`
The backend and server-behaviour reference. Use it when the project includes server-side logic, REST or RPC APIs, database schema design, authentication and authorisation rules, storage rules, background jobs, or important server-side edge cases.

## Quality Rules

1. Each file must have a clear purpose and must not duplicate the others unnecessarily.
2. `prd.md` should remain the source-of-truth contract.
3. `stretch-goals.md` should only contain explicitly deferred work.
4. `techstack.md` should lock real constraints, not vague preferences.
5. `flow.md` should describe behaviour, not implementation classes.
6. `gui.md` should be omitted if the project does not need it.
7. `server.md` should be omitted if the project does not have meaningful backend, database, API, auth, or storage complexity.
8. In existing repositories, avoid unnecessary rewrites of root planning documents for feature-only work.

## Final Instruction

Do not write implementation tasks in these files. Keep them at planning-contract level and leave execution detail to the task documents.
