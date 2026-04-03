# Rule: Generating a Project Product Requirements Document (PRD)

## Goal

Guide an AI assistant in creating a clear, actionable PRD for a new project, major workstream, or a new feature in an existing repository. The PRD should act as the product contract for the relevant scope and be detailed enough for a junior developer to understand what should and should not be built.

## Output

- **Format:** Markdown (`.md`)
- **Default Location:** `plans/` in the parent repository root
- **Default Filename:** `prd.md`
- **Feature Mode Default Location:** `plans/features/<feature-slug>/`
- **Feature Mode Default Filename:** `prd.md`

If this prompt pack is being used from a folder such as `.agents/bootstrap/`, that folder is only the prompt-pack location.
Create `plans/prd.md` in the parent project repository, not inside `.agents/bootstrap/`.

If the user explicitly wants a feature-specific PRD instead of a project-level PRD, the assistant may save it elsewhere using a more specific filename.

## Process

1. **Receive Initial Prompt:** The user provides a project brief, feature request, or problem statement.
2. **Determine Scope Mode:** Decide whether this is project-level PRD work or feature-level PRD work in an existing repository.
3. **Read Existing Contract Files:** Read existing `plans/prd.md` and any relevant `plans/features/*/prd.md` files if present.
4. **Ask Clarifying Questions:** Ask only the most essential questions needed to define the project contract. Limit questions to 4 to 8 critical gaps.
5. **Generate the PRD:** Use the user's answers to produce a clear project contract using the structure below.
6. **Save the PRD:**
	- project mode default: `plans/prd.md`
	- feature mode default: `plans/features/<feature-slug>/prd.md`

## Existing-File Handling Rules

1. If the target PRD file already exists, update relevant sections in place rather than fully replacing content.
2. Preserve valid existing decisions unless the user asks to revise them.
3. If the existing PRD conflicts with the new brief, add an explicit conflict note and propose the updated contract language.
4. Only fully replace an existing PRD when the user explicitly requests replacement.

## Clarifying Questions (Guidelines)

Ask only what materially affects scope, goals, or delivery order. Prioritise:

- **Problem/Goal:** What problem is the project solving?
- **Target User or Operator:** Who is this for?
- **Core Outcome:** What does a successful first version need to do?
- **Non-Goals:** What should be deferred or explicitly excluded?
- **Platform/Constraints:** Are there fixed platform, language, toolchain, or dependency constraints?
- **Success Criteria:** How will success be judged?

Only ask questions when the answer is not reasonably inferable from the prompt.

### Formatting Requirements

- Number all questions.
- List options for each question as `A`, `B`, `C`, `D`, etc. where practical.
- Make it easy for the user to reply with selections like `1A, 2C, 3B` plus any freeform notes.

## PRD Structure

The generated PRD should include the following sections:

1. **Overview:** Describe the project and the problem it solves.
2. **Problem Statement:** Explain what gap or pain point the project addresses.
3. **Product Goals:** List the specific goals for the project.
4. **Users:** Describe the intended users, operators, or contributors.
5. **Non-Goals:** Clearly state what is out of scope.
6. **Product Principles:** Record the high-level design principles or operating assumptions.
7. **Functional Requirements:** Number the required behaviours and capabilities.
8. **Non-Functional Requirements:** Capture technical or delivery constraints such as platform, language, build workflow, testing expectations, or performance boundaries.
9. **Milestones:** Describe the intended delivery phases at a high level.
10. **Acceptance Criteria:** Define what must be true for the project or phase to count as successful.
11. **Open Questions:** Record unresolved items that still need decisions.

## Writing Rules

1. Use explicit, unambiguous language.
2. Prefer repository-level contract language over implementation detail.
3. Keep deferred work out of the active scope.
4. Write for a junior developer who needs clarity about what to build.

## Final Instructions

1. Do not start implementation work.
2. Always ask the clarifying questions first unless the brief is already complete.
3. Use the user's answers to improve the PRD before saving it.
