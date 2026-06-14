# vibe-project-starter

[中文文档](README.zh-CN.md)

A Claude skill for helping non-technical or low-experience vibe coders start new projects safely.

It helps Claude choose a mainstream technology stack, propose a simple directory structure, apply practical engineering defaults, and ask for confirmation before scaffolding or installing dependencies.

## Who this is for

This skill is designed for users who know what they want to build, but do not know which framework, database, hosting platform, or folder structure to choose.

Examples:

- “帮我新建项目”
- “I want to build an app but don’t know what stack to use”
- “Start a project for an AI tool”
- “Help me choose the stack and folder structure”

## What it does

- Recommends one safe mainstream default stack instead of asking users to compare frameworks
- Explains choices in plain language
- Keeps the first version small and practical
- Suggests a simple project structure
- Includes engineering defaults like TypeScript, environment examples, README, and check scripts
- Adds privacy caution for sensitive uploads such as resumes
- Asks for confirmation before creating files, running package managers, or installing dependencies
- After stack confirmation, recommends related Claude skills that help future agents follow framework, deployment, database, UI, and testing best practices

## Install

Install globally for Claude Code:

```bash
npx skills add SHFeMIX/vibe-project-starter --skill vibe-project-starter -g
```

Or install from the GitHub URL:

```bash
npx skills add https://github.com/SHFeMIX/vibe-project-starter --skill vibe-project-starter -g
```

This installs the `vibe-project-starter` skill from the public GitHub repository.

## Verify installation

```bash
npx skills list -g --agent claude-code
```

You should see:

```text
vibe-project-starter
```

## Repository layout

```text
skills/
└── vibe-project-starter/
    ├── SKILL.md
    ├── evals/
    │   └── evals.json
    └── references/
        └── related-skills.md
```

## Development

The skill lives in `skills/vibe-project-starter/SKILL.md`.

The eval prompts in `skills/vibe-project-starter/evals/evals.json` cover common and edge-case project-starting scenarios, including ambiguous ideas, sensitive uploads, mobile apps, browser extensions, local-first tools, existing repositories, related skill recommendations, and confirmation gates.

Related Claude skill recommendations are maintained in `skills/vibe-project-starter/references/related-skills.md` so stack-to-skill mappings can evolve without bloating the main skill instructions.

## License

MIT
