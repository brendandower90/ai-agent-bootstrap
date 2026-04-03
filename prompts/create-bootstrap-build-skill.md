# Rule: Generating a Bootstrap Build-System Skill

## Goal

Guide an AI assistant in creating a reusable `.agents/skills/bootstrap-build-system/SKILL.md` file for early repository bring-up work.

## Output

- **Format:** Markdown (`.md`)
- **Location:** `.agents/skills/bootstrap-build-system/` in the parent repository root
- **Filename:** `SKILL.md`

If this prompt pack is stored in a folder such as `.agents/bootstrap/`, treat that as the prompt-pack location only.
Create this skill under the parent project's `.agents/skills/bootstrap-build-system/` directory, not inside `.agents/bootstrap/` unless the parent project intentionally stores its live skills there.

## Purpose of the Skill

This skill should help an agent handle the build/bootstrap phase before runtime features exist.

Typical responsibilities:
- confirm the intended source layout
- create the initial source and test skeleton
- establish the build-system baseline
- establish editor tasks or commands for build/run/test
- validate whether the repository is buildable yet

## Recommended Sections

1. When to use the skill
2. Contract files to read first
3. Bootstrap-state checks
4. Skeleton creation guidance
5. Build configuration guidance
6. Editor task or command setup guidance
7. Validation expectations
8. Completion criteria

## Process

1. Read the planning and task files that define the bootstrap/build work.
2. Determine whether the repo needs initial bring-up or repair/refactor of an existing bootstrap.
3. Write the skill so it can guide a future agent through that bootstrap phase.
4. Save the skill in `.agents/skills/bootstrap-build-system/SKILL.md` in the parent repository root.

## Quality Rules

1. Do not hard-code a particular language or build tool unless the user has already chosen them.
2. Focus on workflow and validation, not on one specific framework.
3. Make it obvious when build/test validation is not yet meaningful.
