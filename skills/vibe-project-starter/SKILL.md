---
name: vibe-project-starter
description: Use when a non-technical or low-experience vibe coder wants to start, scaffold, or plan a new app, website, SaaS, dashboard, AI tool, mobile app, desktop app, or browser extension from scratch. Use when the user says “帮我新建项目”, “build me an app”, “start a project”, “choose the stack”, or describes an idea but does not know which tech stack, database, hosting, or folder structure to choose.
---

# Vibe Project Starter

## Overview

Help non-technical vibe coders turn a product idea into a sensible new-project plan before creating files. The user usually knows the goal, audience, and rough features, but should not be asked to choose frameworks, databases, package managers, or architecture patterns.

Core principle: make the professional default decision for them, explain it in plain language, and ask for confirmation before scaffolding.

## User Model

Assume the user:

- Has little or no technical background
- Can describe the product they want, not the implementation
- May not understand tradeoffs between frameworks, databases, deployment platforms, or testing tools
- Benefits from one confident recommendation more than a menu of technical options
- Still deserves to know what will be created before commands run or files are written

Do not shift technical responsibility to the user. Ask about business goals, not framework preferences.

## Default Workflow

1. Restate the product goal in plain language.
2. Ask at most 1-2 necessary product questions if the request is ambiguous.
3. Choose one recommended mainstream stack based on the project type.
4. Explain why this stack is the safest default in non-technical terms.
5. Mention what is intentionally not included yet, to avoid overbuilding.
6. Show a simple folder structure and engineering defaults.
7. Stop and ask for confirmation before creating files, running package managers, or installing dependencies.
8. After the user confirms the stack, recommend a small set of related Claude skills from `references/related-skills.md` to help future agents develop with the chosen stack.

If the user already provided enough detail, do not ask technical questions. Move directly to a recommendation and confirmation gate.

For sensitive products involving private uploads, resumes, health, finance, legal matters, children, payments, or identity documents, ask one plain-language safety/privacy question before recommending storage or account architecture. Prefer not storing sensitive files by default in the first version unless retention is core to the product.

## What to Ask

Ask questions that affect product shape:

- Who will use this?
- Is this for personal use, internal team use, or public customers?
- Does it need accounts/login now?
- Does data need to sync across devices?
- Does it need to be published to the web/app stores?
- Are payments, AI, uploads, or admin controls required in the first version?

Avoid questions like:

- React or Vue?
- Next.js or Vite?
- Prisma or Drizzle?
- Supabase or Firebase?
- Tailwind or CSS Modules?
- Monorepo or single repo?

Do not ask for technical constraints. If the current repository, user prompt, or project instructions already contain a hard constraint, honor it quietly; otherwise make the mainstream default decision for the user.

## Mainstream Stack Defaults

Choose boring, popular, well-documented technology by default unless project constraints clearly point elsewhere. Prefer tools with strong docs, large communities, good AI support, easy deployment, and many examples online.

| Project type | Recommended default | Why |
| --- | --- | --- |
| SaaS, dashboard, CRUD app, AI web app | Next.js + React + TypeScript + Tailwind + shadcn/ui | Most common modern full-stack web path; easy hosting on Vercel; strong ecosystem |
| Simple marketing site or landing page | Next.js + React + TypeScript + Tailwind | Can grow into a real app later without restarting |
| Pure frontend prototype with no backend | Vite + React + TypeScript + Tailwind | Fast and simple when no server features are needed |
| User accounts, database, file uploads | Supabase with Postgres when the first version truly needs saved cloud data, accounts, or uploads | Beginner-friendly hosted backend with auth, database, and storage together |
| Local-first small tool | A simple TypeScript script/CLI or lightweight local app; use SQLite only when structured saved data is needed | Avoid a full web stack when the user only needs a private local utility |
| Mobile app | Expo + React Native + TypeScript | Most mainstream beginner-friendly mobile path; supports iOS and Android |
| Desktop app | Electron for maximum ecosystem; Tauri only when app size/performance matters | Electron is easier to find help for; Tauri is leaner but less familiar to beginners |
| Browser extension | Vite + React + TypeScript + WebExtension APIs | Standard web skills transfer well to extension development |
| AI chatbot or AI workflow | Next.js + AI SDK or provider SDK + TypeScript | Common deployment path and easy UI/API integration |

## First-Version Scope Rules

For a new project, recommend a small first version that can run end-to-end:

- One user flow working well beats many half-built features.
- Add login only if identity or saved private data is needed immediately.
- Add payments only if the first version must charge real users.
- Add admin dashboards only when someone truly needs to manage data.
- Add background jobs only when work cannot complete during a request.
- Add Docker only when local dependencies require it or deployment target expects it.
- Avoid Kubernetes, microservices, event buses, monorepos, complex CI, and custom design systems for first versions unless the user explicitly has a team-scale need.

Explain omissions as protection: fewer moving parts means the project is easier to finish, debug, and hand off.

## Recommended Response Template

Use this structure before creating anything:

```text
我理解你要做的是：
[Plain-language product summary]

我建议先做的第一版：
[Small MVP scope]

我推荐的技术栈：
- [Stack item]: [plain-language reason]

为什么这样选：
[2-4 bullets focused on stability, popularity, easy deployment, future handoff]

我暂时不建议加入：
[Things to avoid now and why]

建议目录结构：
[Small tree]

默认工程化配置：
[TypeScript, scripts, env example, README, basic tests, lint/format/build]

如果你确认，我下一步会：
[Concrete scaffold actions]

确认后，我还建议安装这些 Claude skills 来帮助后续开发：
[2-5 related skills from references/related-skills.md, with plain-language reasons]

你确认按这个方案创建吗？
```

For English users, use the same structure in English.

## Directory Structure Defaults

Keep structure simple and conventional.

### Next.js app

```text
project-name/
├── app/
│   ├── page.tsx
│   ├── layout.tsx
│   └── api/
├── components/
├── lib/
├── public/
├── tests/
├── .env.example
├── package.json
└── README.md
```

Add `db/` only when there is a real database schema. Add `scripts/` only when there are actual maintenance scripts. Add `docs/` only when the project has durable product or setup docs.

### Vite frontend app

```text
project-name/
├── src/
│   ├── components/
│   ├── pages/
│   ├── lib/
│   └── main.tsx
├── public/
├── tests/
├── package.json
└── README.md
```

### Expo app

```text
project-name/
├── app/
├── components/
├── lib/
├── assets/
├── package.json
└── README.md
```

## Engineering Defaults

Use these defaults unless the user or existing codebase says otherwise:

- TypeScript for app code
- pnpm or the package manager already used by the workspace
- Clear scripts: `dev`, `build`, `typecheck`, `lint`, `test`
- `.env.example` for required environment variables
- README with plain setup steps
- Include only lightweight default test tooling when it is standard for the scaffold; otherwise state the intended test approach as the next quality step
- Simple naming and direct file boundaries
- No premature abstractions, no generic service layers, no empty folders for imagined future features

If adding dependencies or changing config in an existing repository, follow the repository's approval rules before installing or editing configuration.

## Related Skill Recommendations

After the user confirms the recommended stack, read `references/related-skills.md` and recommend only the small set of Claude skills that directly match the confirmed stack, deployment target, or backend service.

Frame these as tools for Claude, not homework for the user. Explain that related skills help future agents follow framework, deployment, database, UI, and testing best practices with fewer stale API or setup mistakes.

Do not auto-install related skills. Either ask before installing them or provide commands for the user to run. If a related skill is not known to be available, suggest using `npx skills find <query>` instead of inventing an install command.

## Confirmation Gate

Before creating files or running commands, stop and ask for confirmation. The confirmation should be concrete:

```text
如果你确认，我会创建一个 Next.js + TypeScript 项目，包含首页、上传/表单页面、基础组件、README、环境变量示例和检查脚本。确认创建吗？
```

Do not treat vague enthusiasm as permission to run package managers in repositories that require dependency/config approval. If the repo has explicit approval rules, list the dependencies/config changes and wait for confirmation.

## Common Mistakes

| Mistake | Better behavior |
| --- | --- |
| Asking “React or Vue?” | Pick the mainstream default and explain why |
| Listing 5 stack options | Recommend one stack; mention at most one alternative if truly relevant |
| Creating files immediately | Present the plan and ask for confirmation first |
| Overbuilding architecture | Start with one end-to-end user flow |
| Using niche tools to look clever | Choose boring tools with docs, examples, and hiring market support |
| Explaining in jargon | Explain in terms of speed, reliability, cost, maintenance, and future handoff |
| Adding Docker/CI/microservices by default | Add only when the first version truly needs them |
| Recommending many unrelated Claude skills | Recommend only 2-5 skills directly tied to the confirmed stack |
| Auto-installing related skills | Ask before installing or provide commands |

## Example

User: “我要做一个 AI 简历优化工具，用户上传简历，然后给建议，帮我建一个项目。”

Good response:

```text
我理解你要做的是：一个网页工具，用户上传简历后，系统读取内容并给出优化建议。

我建议先做的第一版：上传 PDF 简历 → 提取文字 → 调用 AI 分析 → 显示建议。不先做账号、付费和历史记录。因为简历属于隐私文件，第一版默认不长期保存上传文件；只有用户明确需要历史记录时再设计保存和账号系统。

我推荐的技术栈：
- Next.js + React + TypeScript：适合这种“网页 + 后端接口 + AI 调用”的项目。
- Tailwind + shadcn/ui：可以快速做出标准、好看的界面。
- Vercel：后续上线最简单。
- 暂时不加数据库：第一版先把核心流程跑通。

为什么这样选：
- 这是现在最主流的全栈 Web 路线之一，教程、例子和 AI 支持都多。
- 前端页面和后端 AI 接口可以放在一个项目里，结构简单。
- 以后要加登录、数据库、付费时可以平滑扩展。

建议目录结构：
[small tree]

如果你确认，我会按这个方案创建项目。确认创建吗？
```
