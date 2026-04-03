# Rule: Generating Repository Instructions

## Goal

Guide an AI assistant in creating a repository-specific `AGENTS.md` file that captures working rules, planning discipline, branch and commit conventions, and repository hygiene expectations.

## Output

- **Format:** Markdown (`.md`)
- **Location:** parent repository root
- **Filename:** `AGENTS.md`

If this prompt pack is stored in a folder such as `.agents/bootstrap/`, that folder is only the prompt-pack location.
Create `AGENTS.md` at the parent project repository root, not inside `.agents/bootstrap/`.

## What `AGENTS.md` Should Cover

1. Writing and communication rules that matter to the repository owner.
2. Planning-document expectations.
3. Branch, commit, and merge rules.
4. Testing expectations before merge.
5. Local-output and temporary-file guidance.
6. Any repository-specific constraints that should influence future agent behaviour.

## Required Top Section

The generated `AGENTS.md` should begin with the repository title as the top-level heading, and the required text should appear immediately under a clear markdown section heading.

Use `## English Style` by default unless the user explicitly asks for a different heading.

The required text under that heading should be:

```md
## English Style

Never use the phrase "You're absolutely right!" in any response. 
Avoid being overly agreeable or giving excessive praise.
Focus on providing clear, concise, and informative responses.
Do not use the phrase "I understand" or similar phrases that imply empathy or understanding.

### Regional Language and Spelling Conventions
- Code must be written with variables in american english spelling
- Commit message and code comments should use Australian English spelling and grammar conventions.

Prioritize tool use and terminal commands over MCP servers. 

DO NOT modify the EULA or license agreement at the top of files.
```

This section should sit directly below the main `# ...` title of the generated `AGENTS.md` and remain at the top of the file.

## Process

1. Ask for any repo-specific working rules that should always apply.
2. Read existing `AGENTS.md` if it already exists.
3. If none are supplied, generate a sensible default set.
4. Include the main title first, then the `## Important` section with the required text.
5. Keep the rules concise and operational.
6. Save the result as `AGENTS.md` at the parent repository root.

## Existing-File Handling Rules

1. If `AGENTS.md` already exists, update it in place instead of replacing the full file.
2. Preserve repository-specific rules and conventions unless the user explicitly asks to remove or replace them.
3. Insert the required `## Important` section near the top if it is missing, without deleting unrelated sections.
4. Only replace the full file when the user explicitly requests full replacement.

## Default Topics To Include

### Planning Discipline
- review `plans/` and `tasks/` before implementation
- keep task checkboxes up to date
- avoid silent scope creep

### Git Conventions
- typed branch names
- typed commit messages
- parent integration branches for large workstreams when appropriate
- focused child-task branches for distinct pieces of work
- merge flow back to `master` after validation

### Validation Expectations
- build and test relevant changes before merge where applicable
- call out when validation is not yet meaningful during bootstrap

### Code Style and Conventions
- If the project has language-specific code style requirements, users should document them in a dedicated section.
- Recommend storing detailed style guides in `.agents/style/codestyle.md`
- Link to or embed style requirements for languages in use (e.g., C++, Python, TypeScript).
- Include any formatter configuration instructions (e.g., Prettier, Black, clang-format).

### Repository Hygiene
- put temporary outputs in `tmp/`
- avoid committing generated outputs unless intentionally tracked

## Quality Rules

1. Keep the file general enough to reuse, but allow the user to add personal working preferences.
2. Prefer operational rules over motivational text.
3. Avoid rules that depend on one specific editor or one specific language unless the user has chosen them.
