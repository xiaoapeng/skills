# Skills Repository

This repository is organized as a multi-skill Git repo for AI tools that can install or reuse skills from GitHub.

## Available skills

| Skill | What it does |
| --- | --- |
| [dev-team](skills/dev-team/SKILL.md) | Coordinates development in one chat per goal. Delegates design, implementation, testing and review as needed, choosing models to fit the work and budget. |
| [git-commit-cn-helper](skills/git-commit-cn-helper/SKILL.md) | Drafts a Chinese commit message from staged changes and asks for confirmation before committing. |

## Layout

```text
skills/
  <skill-name>/
    SKILL.md
    agents/openai.yaml
    prompts/
    references/
    scripts/
    assets/
```

## Install

```bash
npx skills add <owner>/<repo> --skill <skill-name>
```

Install either skill individually.

```bash
npx skills add xiaoapeng/skills --skill dev-team
npx skills add xiaoapeng/skills --skill git-commit-cn-helper
```

Keep `SKILL.md` concise and move shared or tool-agnostic procedures into `prompts/` and `references/`.
