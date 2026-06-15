# vibe-project-starter

[中文文档](README.zh-CN.md)

An agent skill for people who have a product idea, but do not want to get stuck choosing frameworks, databases, hosting platforms, or folder structures before the project even starts.

`vibe-project-starter` helps an AI coding agent act like a calm technical co-founder at the very beginning of a project: it turns a rough idea into one sensible first-version plan, explains the choices in plain language, and asks for confirmation before creating files or installing dependencies.

## Why this exists

Starting a project is often where non-technical builders lose momentum.

Many vibe coding projects do not become hard to maintain because the idea was bad. They become hard to maintain because the first technical choices were wrong for the project: the stack was too complex, the folder structure was improvised, or the project started without the right guardrails for future iteration.

You should not need a technical background to avoid those traps. Tell the agent what you want to build, who it is for, and what the first version should do. This skill helps the agent choose a stable, mainstream, maintainable starting point, scaffold the project only after confirmation, and recommend related skills that make future iteration easier.

An AI coding agent may ask questions like “React or Vue?”, “Supabase or Firebase?”, or “monorepo or single repo?” — but those are not product questions. A vibe coder usually knows the user problem, the workflow, and the desired outcome. They should not have to become a software architect before they can begin.

This skill nudges the agent to:

- make one professional default recommendation instead of dumping options on the user
- keep the first version small enough to finish
- explain technical choices in normal human language
- avoid overbuilding with Docker, microservices, complex CI, or unnecessary databases
- pause before doing anything that changes the machine, repository, or dependencies

## Who it is for

Use this skill when the user says things like:

- “Help me start a new project.”
- “I want to build an app but don’t know what stack to use.”
- “I’m not technical — just choose the right setup for me.”
- “Start a project for an AI tool / SaaS / dashboard / mobile app / browser extension.”
- “Build me an app, but choose the stack for me.”
- “Start a project for this idea.”

It is especially useful for beginners, solo builders, product people, designers, creators, and small business owners who can describe what they want to build but do not want to debate implementation details.

## What the skill helps an agent do

When triggered, the skill guides the agent to:

1. Restate the product idea in plain language.
2. Ask at most one or two necessary product-shaping questions if the idea is still too vague.
3. Recommend one mainstream, boring, well-supported technology stack.
4. Explain why that stack is a safe default for this specific project.
5. Define a small first version that can actually be completed.
6. Suggest a simple project directory structure.
7. Recommend practical engineering defaults such as TypeScript, `.env.example`, README, useful scripts, and lightweight checks, then apply them only after the user confirms scaffolding.
8. Add privacy caution for sensitive products such as resume uploaders, health tools, finance tools, legal tools, payment flows, or identity-document workflows.
9. Ask for explicit confirmation before scaffolding, running package managers, installing dependencies, or modifying config.
10. After the stack is confirmed, recommend a small set of related skills that can help future agents follow framework, deployment, database, UI, or testing best practices.

## Example interaction

A user might say:

> I want to build an AI resume improvement tool. Users upload a resume and get suggestions. Help me create the project.

With this skill, the agent should not immediately run a scaffolding command or ask the user to choose between frameworks. It should respond more like:

```text
I understand you want to build a web tool where users upload a resume, the app reads the content, and AI gives improvement suggestions.

For the first version, I suggest:
- Upload a PDF resume
- Extract the text
- Send it to an AI model for analysis
- Show clear improvement suggestions on the page

I would not add accounts, payments, resume history, or an admin dashboard yet. Resumes are private files, so the first version should avoid storing uploads long-term unless you explicitly need history.

Recommended stack:
- Next.js + React + TypeScript for the web app and backend API routes
- Tailwind + shadcn/ui for a clean interface
- Vercel for simple deployment later
- No database yet unless you want saved history

If you confirm, I’ll create the project structure, starter pages, environment example, README, and basic check scripts. Confirm?
```

That is the core behavior: one clear recommendation, human explanation, small scope, and a real confirmation gate. The skill plans first; it should not write files, run package managers, or install dependencies until the user explicitly agrees.

## Default stack philosophy

This skill prefers technology that is popular, documented, easy to host, easy to search for, and easy for future agents or human developers to maintain.

Typical defaults include:

| Project type | Usual recommendation |
| --- | --- |
| SaaS, dashboard, CRUD app, AI web app | Next.js + React + TypeScript + Tailwind + shadcn/ui |
| Landing page that may become an app | Next.js + React + TypeScript + Tailwind |
| Frontend-only prototype | Vite + React + TypeScript + Tailwind |
| Auth, database, or file uploads | Supabase with Postgres when cloud data is truly needed |
| Mobile app | Expo + React Native + TypeScript |
| Desktop app | Electron by default; Tauri only when size/performance matters |
| Browser extension | Vite + React + TypeScript + WebExtension APIs |
| Local-only utility | A simple local TypeScript tool or lightweight script; no hosted backend by default |

The point is not that these are the only good choices. The point is that a beginner usually benefits more from one stable default than from a long list of tradeoffs.

## Safety and confirmation behavior

The skill is intentionally conservative before taking action.

The agent should ask before it:

- creates or overwrites files
- runs package managers
- installs dependencies
- changes project configuration
- installs additional skills
- stores or designs storage for sensitive uploads

This makes the project-starting experience safer, especially for users who may not know which commands are reversible.

## Installation

For Claude Code, install globally with the skills CLI:

```bash
npx skills add SHFeMIX/vibe-project-starter --skill vibe-project-starter -g
```

Or install from the GitHub URL:

```bash
npx skills add https://github.com/SHFeMIX/vibe-project-starter --skill vibe-project-starter -g
```

## Verify installation

```bash
npx skills list -g --agent claude-code
```

You should see:

```text
vibe-project-starter
```

## How to use it

After installing the skill in your agent environment, start a new session and describe the project in product terms. You do not need to name a framework or database.

Good prompts sound like:

```text
I want to build a small SaaS for appointment booking and payments. I’m not technical — choose the stack for me and help me start.
```

```text
帮我新建一个小红书选题管理工具，我不懂技术，你直接帮我决定技术栈。
```

```text
I want a local tool that merges a folder of CSV files and cleans up columns. It does not need to be published online. Help me start the project.
```

A good response should first recommend one plan, explain why, keep the first version focused, and ask before creating anything.

## Scope and boundaries

This skill is mainly for starting a new project from scratch. If the user is working inside an existing repository and asks to add a feature, the agent should inspect and follow the existing project structure instead of recommending a brand-new stack.

It also does not replace framework-specific, deployment-specific, database, UI, testing, or AI skills. It gets the project to a safe starting point; specialized skills can take over once the stack is confirmed.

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

## Development notes

The main skill instructions live in [skills/vibe-project-starter/SKILL.md](skills/vibe-project-starter/SKILL.md).

Test prompts live in [skills/vibe-project-starter/evals/evals.json](skills/vibe-project-starter/evals/evals.json). They cover common and edge-case project-starting scenarios: vague ideas, sensitive uploads, mobile apps, browser extensions, desktop apps, local-first tools, existing repositories, related skill recommendations, and confirmation gates.

Related skill recommendations live in [skills/vibe-project-starter/references/related-skills.md](skills/vibe-project-starter/references/related-skills.md). Keeping them separate lets the stack-to-skill mapping evolve without making the main skill instructions too heavy.

## What this skill is not

This skill is not a full product manager, designer, or long-term architecture process. It is meant for the first step: turning an idea into a safe, practical, beginner-friendly project starting point.

Once the user confirms the stack and the project exists, other framework-specific, deployment-specific, UI, testing, database, or AI skills can take over.

## License

MIT
