# Related Skill Recommendations

Use this reference after the user confirms a project stack. Recommend only skills that directly help the confirmed stack or deployment path. Keep recommendations small: usually 2-5 skills.

Do not present this as another technical decision. Explain that these skills help Claude follow best practices for the chosen stack.

## Recommendation rules

- Recommend skills only after the user confirms the stack or asks to proceed.
- Prefer skills already available in the current Claude Code environment when known.
- If a useful skill is not known to be installed, suggest checking with `npx skills find <query>` rather than inventing an install command.
- Do not recommend unrelated skills just because they are popular.
- Do not recommend deployment skills when the project is explicitly local-only.
- Do not auto-install skills. Ask before installing or provide commands.

## Next.js / React / Vercel web app

Use for SaaS, dashboards, AI web apps, CRUD apps, landing pages that may become apps, and Vercel-hosted products.

Recommended:

- `vercel:nextjs` — Next.js routing, rendering, caching, and app structure guidance
- `vercel:react-best-practices` — React component and state patterns
- `vercel:shadcn` — shadcn/ui setup and component usage
- `vercel:deployments-cicd` — Vercel preview/production deployment workflow
- `vercel:env-vars` — environment variable handling on Vercel

Optional when relevant:

- `vercel:ai-sdk` — AI SDK apps, chatbots, streaming, and provider setup
- `claude-api` — Claude API / Anthropic SDK apps and prompt caching
- `vitest` — unit testing with Vite/Vitest-compatible projects

## Vite frontend app

Use for lightweight frontend prototypes and browser-style single page apps without server features.

Recommended:

- `vite` — Vite config, build, plugins, and dev workflow
- `vitest` — lightweight unit/component tests

If React-specific skills are available, recommend them only when known. Otherwise suggest `npx skills find react best practices`.

## Vue / Nuxt app

Use only when Vue/Nuxt is already a hard constraint from the project or the user explicitly asks for it.

Recommended:

- `vue` — Vue 3 Composition API and SFC guidance
- `vue-best-practices` — Vue 3 best practices, TypeScript, vue-tsc
- `vue-router-best-practices` — routing patterns
- `pinia` — state management
- `vite` — Vite build/dev guidance for Vue projects
- `vitest` — Vue/Vite testing support

For Nuxt projects:

- `nuxt` — Nuxt routing, SSR, server routes, and data fetching

## Supabase backend

Use when the confirmed project needs hosted database, auth, storage, realtime, or Postgres with a beginner-friendly managed backend.

Recommended:

- `supabase:supabase` — Supabase project, auth, storage, and client patterns
- `supabase:supabase-postgres-best-practices` — Postgres schema/query best practices

## Mobile app

Use for Expo / React Native mobile apps.

Known local skills may not include Expo or React Native. Do not invent names.

Recommended action:

- Suggest `npx skills find expo`
- Suggest `npx skills find react native`

If a matching skill is already installed or listed by the CLI, recommend it.

## Desktop app

Use for Electron or Tauri desktop apps.

Recommended action:

- Suggest `npx skills find electron`
- Suggest `npx skills find tauri` when Tauri is selected

If a matching skill is already installed or listed by the CLI, recommend it.

## Browser extension

Use for Chrome/Firefox extension projects.

Recommended:

- `vite` — Vite-based extension development

Recommended action:

- Suggest `npx skills find browser extension`
- Suggest `npx skills find webextension`

If a matching skill is already installed or listed by the CLI, recommend it.

## Local-first scripts and private utilities

Use for CSV tools, file cleanup, personal automations, and other local-only utilities.

Recommended:

- Do not recommend Vercel, Supabase, web UI, mobile, or deployment skills by default.
- Recommend language/tool-specific skills only if the chosen implementation clearly needs them.
- If no specific skill applies, say no additional skills are necessary for the first version.

## Example wording

```text
确认这个技术栈后，我建议先安装几个能帮助 Claude 后续开发的 skills：

- vercel:nextjs：让 Claude 更懂 Next.js 项目结构、路由和部署细节。
- vercel:shadcn：帮助 Claude 正确使用 shadcn/ui 组件。
- vercel:env-vars：减少环境变量和部署配置踩坑。

这些不是给你学习的任务，而是给 Claude 的“专业参考资料”。如果你愿意，我可以先检查本地是否已经安装，再只推荐缺失的。
```
