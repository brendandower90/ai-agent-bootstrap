# Agentic Development Bootstrapper

Agentic Development Bootstrapper is a prompt pack for bootstrapping structured AI-assisted project planning and implementation workflows. It started as a PRD-plus-task-list helper, and now also supports full project bootstrap work: planning documents, repository instructions, task systems, README generation, and agent skills.

It also supports feature bootstrap in existing repositories, including feature-scoped planning and task files plus safe update-in-place behavior for existing docs.

This repository builds on earlier prompt-pack work from SnarkTank. The current pack has been reworked substantially, but it originated from the SnarkTank `ai-dev-tasks` project: https://github.com/snarktank/ai-dev-tasks

## What This Repository Is For

Use these markdown prompt files when you want an AI coding assistant to help you:

1. turn a project brief into a planning set
2. establish a task roadmap before implementation
3. create repository-specific workflow guidance such as `AGENTS.md`
4. create reusable agent skills for future sessions
5. keep humans and agents aligned on scope, structure, and next steps
6. bootstrap a new feature workflow inside an existing codebase without overwriting existing repository docs

The prompts are deliberately editor-agnostic. They can be used from IDE chat tools, terminal agents, or other AI coding workflows.

## Path Rule

All generated project files are relative to the parent repository root of the project being bootstrapped.

If you keep this prompt pack in a folder such as `.agents/bootstrap/`, that folder is only where the prompt pack lives. It is not the default output root for generated files.

That means files such as `plans/prd.md`, `tasks/tasks-master.md`, `AGENTS.md`, and `README.md` should be created in the parent project repository, while prompt-pack assets remain under whatever folder you chose for this pack.

For feature bootstrap in an existing repository, prefer feature-scoped files under paths such as `plans/features/<feature-slug>/` and `tasks/features/<feature-slug>/`.

Example:
- prompt pack location: `.agents/bootstrap/bootstrap-project.md`
- generated project files: `plans/prd.md`, `tasks/tasks-master.md`, `AGENTS.md`, and `README.md` at the parent project root

## Recommended Workflow

Use one of two entry points:
1. `bootstrap-project.md` for new repository bootstrap
2. `bootstrap-feature.md` for feature bootstrap in an existing repository

### 1. Bootstrap a New Project Workflow

Start with the entry-point prompt:

```text
Use @bootstrap-project.md
Here is the brief for the project I want to set up: [describe the project]
Reference these files if helpful: [optional file references]
```

This should drive the initial clarification phase and propose the planning/task/agent-workflow scaffold before documents are created.

### 2. Bootstrap a Feature in an Existing Project

Use this entry-point prompt:

```text
Use @bootstrap-feature.md
I want to add [feature-name] to this existing project.
Reference these files if helpful: [optional file references]
```

In this mode, if root `AGENTS.md` is missing, the workflow should propose generating it before `Go` and generate it by default unless you explicitly opt out.

For reliable behavior in existing repositories, include this line in your initial prompt:

```text
Use existing-project feature-bootstrap mode and avoid replacing existing docs unless needed.
```

## Bootstrap specific components

Each planning and workflow component can be generated or regenerated independently using individual prompts:

### 1. Generate the PRD

If you want to create or refine the product contract directly, use:

```text
Use @prompts/create-prd.md
Here is the project brief: [describe the project]
```

By default this now targets a project-level PRD under `plans/prd.md`.

### 2. Generate the Planning Set

Once the PRD direction is agreed, create the rest of the planning set:

```text
Use @prompts/create-planning-set.md
Use @plans/prd.md as the source contract and generate the remaining planning files.
```

This is intended to produce files such as:
- `plans/flow.md`
- `plans/techstack.md`
- `plans/stretch-goals.md`
- `plans/gui.md` when needed
- `plans/server.md` when backend, database, API, auth, or storage planning is needed

### 3. Generate the Task System

After the planning set is in place, generate the roadmap and subtask structure:

```text
Use @prompts/generate-tasks.md
Use @plans/prd.md and the planning files to generate the project task system.
```

The updated task prompt is designed for:
- `tasks/tasks-master.md`
- numbered workstream context files
- `tasks/subtasks/` breakdown files

### 4. Generate Repository Workflow Files

Use these prompts to create the repository workflow scaffold:

- `@prompts/create-repo-instructions.md` for `AGENTS.md`
- `@prompts/create-readme.md` for `README.md`
- `@prompts/create-project-primer-skill.md` for `.agents/skills/project-primer/SKILL.md`
- `@prompts/create-bootstrap-build-skill.md` for `.agents/skills/bootstrap-build-system/SKILL.md`

## Files in This Repository
- `bootstrap-project.md`: entry-point prompt for turning a project brief into a planning/task/agent bootstrap workflow
- `bootstrap-feature.md`: entry-point prompt for adding a new feature workflow inside an existing repository
- `prompts/create-prd.md`: create a project-level PRD and product contract
- `prompts/create-planning-set.md`: generate the supporting planning documents under `plans/`
- `prompts/generate-tasks.md`: generate a master roadmap, workstream context files, and detailed subtask files
- `prompts/create-repo-instructions.md`: generate `AGENTS.md`
- `prompts/create-readme.md`: generate a human-facing `README.md`
- `prompts/create-project-primer-skill.md`: generate a reusable project-primer skill
- `prompts/create-bootstrap-build-skill.md`: generate a reusable bootstrap/build-system skill

## Repository Standards and Guidelines

When you use this pack to bootstrap `AGENTS.md` for a new repository, the generated file will include two key sections:

### English Style and Communication

The generated `AGENTS.md` includes communication standards for working with AI assistants:
```md
- Never use the phrase "You're absolutely right!" in any response.
- Avoid being overly agreeable or giving excessive praise.
- Focus on providing clear, concise, and informative responses.
- Do not use the phrase "I understand" or similar phrases that imply empathy or understanding.

**Regional Language and Spelling Conventions:**
- Code must be written with variables in American English spelling.
- Commit messages and code comments should use Australian English spelling and grammar conventions.
```

These standards help maintain consistency in how AI assistants interact with your repository.

### Code Style and Conventions

If your project has language-specific code style requirements, include them in your generated `AGENTS.md` using a **Code Style** section. 

For projects with detailed style guides:
- Store comprehensive style guides in `.agents/style/codestyle.md`
- Link to them from the `AGENTS.md` **Code Style** section.
- Include any formatter configuration instructions (Prettier, Black, clang-format, etc.).

Example code style section for a generated `AGENTS.md`:

```md
## Code Style

- C++ and Objective-C code should follow standard conventions documented in `.agents/style/codestyle.md`
- Match Objective-C style to the C++ guide where appropriate.
- Run code through configured formatters before commit.
```

The `@prompts/create-repo-instructions.md` prompt will ask about your project's code style requirements and generate appropriate guidance in `AGENTS.md`.

## Using this prompt pack in a project

You can keep this prompt pack inside another project in a few different ways. A good default location is:

```text
.agents/bootstrap/
```

That keeps the bootstrap prompts close to the rest of your agent workflow files without mixing them into the main source tree.

This location is only a suggestion. You can store the prompt pack somewhere else if that better suits your repository layout.

Regardless of where you store the pack, generated planning and repository files should still be written relative to the parent project root.

### Option 1: Use Git Subtree

Use a subtree if you want the prompt pack committed directly into your repository while still preserving a path to pull future upstream updates.

#### Add It To a New Project

From the root of your project:

```bash
git remote add ai-agent-bootstrap <ai-agent-bootstrap-repo-url>
git fetch ai-agent-bootstrap
git subtree add --prefix=.agents/bootstrap ai-agent-bootstrap main --squash
git commit -m "setup(prompts): add ai-agent-bootstrap via subtree"
```

Replace `<ai-agent-bootstrap-repo-url>` with the repository URL and replace `main` if the upstream default branch is different.

#### Update It Later

From the root of your project:

```bash
git fetch ai-agent-bootstrap
git subtree pull --prefix=.agents/bootstrap ai-agent-bootstrap main --squash
git commit -m "update(prompts): refresh ai-agent-bootstrap subtree"
```

#### When To Use Subtree

- Use subtree if you want the files to live directly in your repo.
- Use subtree if you want contributors to get the prompt pack without managing submodules.
- Use subtree if you may customise the files per project but still want a path to upstream updates.

### Option 2: Use `curl` To Download a Snapshot

Use this when you want a simple copy of the prompt pack with no Git linkage back to the source repository.

#### Download a Snapshot Into Your Project

From the root of your project:

```bash
mkdir -p .agents/bootstrap
curl -L <ai-agent-bootstrap-archive-url> -o ai-agent-bootstrap.zip
tar -xf ai-agent-bootstrap.zip --strip-components=1 -C .agents/bootstrap
```

If the archive is a `.zip` file on your platform, use an unzip tool instead of `tar`.

Example on PowerShell:

```powershell
New-Item -ItemType Directory -Force .agents/bootstrap
curl.exe -L <ai-agent-bootstrap-archive-url> -o ai-agent-bootstrap.zip
Expand-Archive ai-agent-bootstrap.zip -DestinationPath .agents/bootstrap-temp -Force
Move-Item .agents/bootstrap-temp\* .agents/bootstrap
Remove-Item .agents/bootstrap-temp -Recurse -Force
```

#### Update It Later

Repeat the download process and replace the contents of `.agents/bootstrap/`.

#### When To Use `curl`

- Use this if you want the simplest possible setup.
- Use this if you do not want any Git relationship to the prompt-pack repository.
- Use this if you expect to customise the prompt files heavily inside each project.

### Option 3: Use Git Submodule

Use a submodule if you want to reuse one central prompt-pack repository across many projects while keeping it versioned independently.

#### Add It To a New Project As a Submodule

From the root of your new project:

```bash
git submodule add <ai-agent-bootstrap-repo-url> .agents/bootstrap
git commit -m "setup(prompts): add ai-agent-bootstrap submodule"
```

Replace `<ai-agent-bootstrap-repo-url>` with the URL of this repository or your fork.

This gives you a structure like:

```text
your-project/
├── .agents/
│   └── bootstrap/
├── src/
├── plans/
├── tasks/
└── ...
```

### Clone a Project That Already Uses It

If your main project already includes `ai-agent-bootstrap` as a submodule, clone and initialise it with:

```bash
git clone --recurse-submodules <your-project-repo-url>
```

If you already cloned the main project without submodules:

```bash
git submodule update --init --recursive
```

#### Update the Prompt Pack Later

From the parent project root:

```bash
cd .agents/bootstrap
git fetch
git checkout <tag-or-branch>
git pull
cd ..
cd ..
git add .agents/bootstrap
git commit -m "update(prompts): refresh ai-agent-bootstrap submodule"
```

This records the new submodule commit in the parent project.

### Use It From Your AI Tool

Once the submodule is present in your project, point your AI tool at files inside `.agents/bootstrap/`, for example:

```text
Use @.agents/bootstrap/bootstrap-project.md
Here is the brief for the project I want to set up: [describe the project]
```

The generated planning, task, and repository files should still be written to the parent project root, not to `.agents/bootstrap/`.

The same rule applies when using subtree or a downloaded snapshot.

#### When To Use Submodules

- Use a submodule if you want one central prompt pack that can be updated across multiple repositories.
- Use a submodule if you want each parent project to pin a specific prompt-pack revision.
- Use a submodule if you are comfortable with the extra Git workflow around initialising and updating submodules.

### Choosing Between the Three Options

- Use **git subtree** if you want the files committed directly into the repo with easier contributor onboarding.
- Use **curl download** if you want a one-time copy with no Git coupling.
- Use **git submodule** if you want a clean reusable dependency pinned to a specific upstream revision.

## Suggested Output Structure

These prompts are designed to help create a structure like this:

```text
.
├── .agents/
│   ├── prompts/
│   └── skills/
├── plans/
├── tasks/
│   └── subtasks/
├── src/
├── Tests/
├── AGENTS.md
└── README.md
```

The exact source and build layout should still be driven by the project brief and planning documents.

## Benefits

- Structured project bootstrap before implementation starts
- Clear separation between active scope and deferred work
- Reusable planning workflow across different project types
- Better continuity between human-facing docs and agent-facing workflow files
- Easier onboarding for later agent sessions and human contributors

## Tips for Success

- Start with the project brief, not the implementation details.
- Let the AI ask clarifying questions before generating the documents.
- Confirm the high-level plan before generating the detailed task system.
- Keep the planning documents, task system, README, and `AGENTS.md` aligned.
- Regenerate or revise the prompts if your workflow conventions change.
- In existing repositories, prefer additive updates and feature-scoped files over rewriting root docs.

## Contributing

Contributions are welcome if you want to improve the prompts or add new reusable planning/workflow files.

You can:
- open an issue to suggest improvements
- submit a pull request with new prompt files or workflow refinements

---

Happy AI-assisted planning and building.
