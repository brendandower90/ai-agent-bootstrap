# Rule: Generating a Human-Facing Repository README

## Goal

Guide an AI assistant in creating or updating a concise `README.md` for a newly bootstrapped project or for feature bootstrap in an existing project so humans can understand the project direction, planning documents, task system, and contributor workflow.

## Output

- **Format:** Markdown (`.md`)
- **Location:** parent repository root
- **Filename:** `README.md`

If this prompt pack is stored in a folder such as `.agents/bootstrap/`, that folder is only the prompt-pack location.
Create `README.md` at the parent project repository root, not inside `.agents/bootstrap/`.

## Recommended Sections

1. Project name and one-paragraph summary
2. Current status
3. Project goals
4. Key decisions
5. Current planning documents
6. Current task roadmap
7. Planned build workflow
8. Contributor guidance
9. Proposed repository structure
10. Local and generated directories, if relevant
11. Simplified git workflow
12. Near-term milestones

## Process

1. Read `README.md` and `README.txt` if they exist, plus `plans/`, `tasks/`, and `AGENTS.md` when present.
2. Summarise the project or feature scope in a way that is useful to a human contributor.
3. Keep the README high signal and easy to scan.
4. Save the file as `README.md` at the parent repository root.

## Existing-File Handling Rules

1. If `README.md` already exists, update relevant sections in place rather than replacing the full file.
2. Preserve accurate project-specific content and contribution guidance unless the user explicitly asks for replacement.
3. If both `README.md` and `README.txt` exist, treat `README.md` as canonical unless the user says otherwise.
4. If only `README.txt` exists, ask whether to keep it canonical or create `README.md` as the new canonical README.
5. Only replace the full README content when the user explicitly requests replacement.

## Quality Rules

1. Tailor the README.md to human readers, not agents
2. Do not duplicate full planning documents inside the README.
3. Explain where the source-of-truth files live.
4. Keep repo-specific workflow guidance simplified for humans.
5. Distinguish tracked repository structure from generated/local directories when needed.
6. In existing repositories, make additive changes and avoid removing unrelated documentation context.
