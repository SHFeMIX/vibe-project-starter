# vibe-project-starter

[English](README.md)

一个给“有想法，但不想一开始就卡在技术选型里”的 vibe coder 使用的 agent skill。

`vibe-project-starter` 会让 AI 编程 agent 在新项目启动阶段更像一个冷静、靠谱的技术搭子：把模糊的产品想法整理成一个可执行的第一版方案，用人话解释为什么这样选，并且在创建文件、安装依赖、修改配置之前先停下来让你确认。

## 为什么需要它

很多项目不是死在实现阶段，而是死在开头。

很多 vibe coding 项目后面维护不下去，并不是因为想法不好，而是因为一开始的技术选型和项目结构埋了坑：技术栈太复杂、目录结构太随意、缺少适合后续迭代的工程化默认配置。第一版看起来能跑，越改越乱，最后 agent 和人都不敢动。

你不需要有任何技术背景才能避开这些坑。你只要告诉 agent 你的需求、用户是谁、想做一个什么项目、第一版要完成什么流程。这个 skill 会帮助 agent 选择更稳定、主流、适合长期维护的起点，在你确认后再创建项目，并推荐相关 skills，让后续迭代更容易接上。

用户明明只想说：“我想做一个能帮小店老板管理预约和付款的网站。”AI 编程 agent 却可能反过来问：“你想用 React 还是 Vue？Supabase 还是 Firebase？要不要 monorepo？”

这些问题对新手并不友好。大多数 vibe coder 知道自己要解决什么问题、给谁用、希望流程长什么样；他们不应该在第一天就被迫扮演架构师。

这个 skill 会提醒 agent：

- 不要把一堆技术选项丢给用户，而是给出一个专业、主流、安全的默认方案
- 先把第一版做小，确保能跑通、能交付、能继续迭代
- 用普通语言解释技术选择，不用术语压人
- 避免一上来就加 Docker、微服务、复杂 CI、复杂数据库或过度抽象
- 在任何会改动本机、仓库或依赖的操作前先明确确认

## 适合谁

当用户这样说时，很适合触发这个 skill：

- “帮我新建项目。”
- “我想做一个 app，但不知道该用什么技术栈。”
- “我不懂技术，你直接帮我决定。”
- “帮我启动一个 AI 工具 / SaaS / 仪表盘 / 手机 app / 浏览器插件。”
- “Build me an app, but choose the stack for me.”
- “Start a project for this idea.”

它特别适合：独立开发者、产品经理、设计师、创作者、小店老板、运营同学，以及任何“能讲清楚想做什么，但不想先研究框架对比”的用户。

## 它会让 agent 做什么

触发后，这个 skill 会引导 agent：

1. 先用人话复述用户想做的产品。
2. 如果需求太模糊，只问 1-2 个真正影响产品方向的问题。
3. 推荐一个主流、稳定、文档多、容易部署和维护的技术栈。
4. 解释为什么这个技术栈适合当前项目，而不是炫技。
5. 把第一版范围控制到可以完成的程度。
6. 给出简单、标准的目录结构。
7. 在确认创建后，默认建议并应用 TypeScript、`.env.example`、README、常用脚本和基础检查等工程化配置。
8. 遇到简历、健康、财务、法律、儿童、付款、身份文件等敏感场景时，主动提醒隐私和存储风险。
9. 在创建文件、运行包管理器、安装依赖或修改配置前，先明确询问用户是否确认。
10. 技术栈确认后，再推荐少量真正相关的 skills，帮助后续 agent 按框架、部署、数据库、UI、测试等最佳实践继续开发。

## 一个典型效果

用户说：

> 我要做一个 AI 简历优化工具，用户上传简历，然后给建议，帮我建一个项目。

用了这个 skill 后，agent 不应该马上执行脚手架命令，也不应该问用户“你想用 React 还是 Vue”。更理想的回答会像这样：

```text
我理解你要做的是：一个网页工具，用户上传简历后，系统读取内容并给出优化建议。

我建议先做的第一版：
- 上传 PDF 简历
- 提取简历文字
- 调用 AI 分析内容
- 在页面上展示优化建议

我暂时不建议加入账号、付费、历史记录和后台管理。因为简历属于隐私文件，第一版默认不长期保存上传文件；只有你明确需要“历史记录”时，再设计账号和存储。

我推荐的技术栈：
- Next.js + React + TypeScript：适合这种“网页 + 后端接口 + AI 调用”的项目。
- Tailwind + shadcn/ui：能快速做出标准、清爽的界面。
- Vercel：以后上线比较简单。
- 暂时不加数据库：先把核心流程跑通。

如果你确认，我会创建项目结构、起始页面、环境变量示例、README 和基础检查脚本。确认创建吗？
```

核心就是：一个清晰方案、人话解释、小范围第一版、真正的确认门槛。它应该先规划，不应该在用户明确确认前创建文件、运行包管理器或安装依赖。

## 默认技术栈思路

这个 skill 偏好“无聊但靠谱”的技术：流行、文档多、社区大、容易搜到答案、容易部署，也容易让未来的 agent 或真人开发者接手。

常见默认选择：

| 项目类型 | 常见推荐 |
| --- | --- |
| SaaS、仪表盘、CRUD、AI Web 应用 | Next.js + React + TypeScript + Tailwind + shadcn/ui |
| 以后可能变成应用的落地页 | Next.js + React + TypeScript + Tailwind |
| 纯前端原型 | Vite + React + TypeScript + Tailwind |
| 需要登录、数据库、文件上传 | 真正需要云端数据时，用 Supabase + Postgres |
| 手机 app | Expo + React Native + TypeScript |
| 桌面 app | 默认 Electron；只有体积/性能很重要时再考虑 Tauri |
| 浏览器插件 | Vite + React + TypeScript + WebExtension APIs |
| 本地小工具 | 简单的本地 TypeScript 工具或脚本；默认不加后端和部署 |

这不是说其它选择不好，而是：对新手来说，一个稳妥的默认方案通常比十个“看情况”的选项更有帮助。

## 安全和确认机制

这个 skill 会让 agent 在动手前更谨慎。

agent 应该先确认，再做这些事：

- 创建或覆盖文件
- 运行包管理器
- 安装依赖
- 修改项目配置
- 安装额外 skills
- 为敏感上传文件设计存储方案

这对非技术用户尤其重要，因为他们未必知道某些命令是否容易撤销。

## 安装

以 Claude Code 为例，可以通过 skills CLI 全局安装：

```bash
npx skills add SHFeMIX/vibe-project-starter --skill vibe-project-starter -g
```

也可以通过 GitHub URL 安装：

```bash
npx skills add https://github.com/SHFeMIX/vibe-project-starter --skill vibe-project-starter -g
```

## 验证安装

```bash
npx skills list -g --agent claude-code
```

你应该能看到：

```text
vibe-project-starter
```

## 使用方式

安装到你的 agent 环境后，开启一个新的会话，直接用产品语言描述你想做什么就行，不需要先说框架、数据库或部署平台。

可以这样说：

```text
我想做一个给小店老板用的预约和付款网站。我不懂技术，你直接帮我选技术栈并启动项目。
```

```text
帮我新建一个小红书选题管理工具，我不懂技术，你直接帮我决定技术栈。
```

```text
我想做一个本地小工具，把一堆 CSV 合并并清理字段，不需要上线，帮我建一个项目。
```

好的回答应该先推荐一个方案、解释为什么、控制第一版范围，并在创建任何东西前先问你确认。

## 适用边界

这个 skill 主要用于从零启动新项目。如果用户已经在一个现有仓库里，只是想新增一个功能，agent 应该先查看并遵循当前项目结构，而不是重新推荐一套全新的技术栈。

它也不会替代框架、部署、数据库、UI、测试或 AI 相关的专门 skills。它负责把项目安全地带到一个清晰的起点；等技术栈确认后，后续可以交给更具体的 skills 接力。

## 仓库结构

```text
skills/
└── vibe-project-starter/
    ├── SKILL.md
    ├── evals/
    │   └── evals.json
    └── references/
        └── related-skills.md
```

## 开发说明

skill 主体在 [skills/vibe-project-starter/SKILL.md](skills/vibe-project-starter/SKILL.md)。

测试提示词在 [skills/vibe-project-starter/evals/evals.json](skills/vibe-project-starter/evals/evals.json)，覆盖了常见和边界的新项目启动场景：模糊想法、敏感上传、手机 app、浏览器插件、桌面 app、本地工具、已有仓库、相关 skill 推荐和确认门槛。

相关 skill 推荐维护在 [skills/vibe-project-starter/references/related-skills.md](skills/vibe-project-starter/references/related-skills.md)。把这部分拆出来，是为了让“技术栈到 skill 的映射”可以独立演进，不让主 skill 说明越来越臃肿。

## 它不是什么

这个 skill 不是完整的产品经理、设计师或长期架构流程。它专注解决第一步：把一个想法变成安全、实际、适合新手推进的项目起点。

当用户确认技术栈、项目也创建好之后，后续可以交给框架、部署、UI、测试、数据库或 AI 相关的专门 skills 继续接力。

## 许可证

MIT
