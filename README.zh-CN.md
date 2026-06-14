# vibe-project-starter

[English](README.md)

一个面向没有技术背景或技术基础较少的 vibe coder 的 Claude skill，用来安全地启动新项目。

它帮助 Claude 根据用户想做的产品目标，选择主流技术栈，给出简单目录结构，应用基础工程化默认配置，并在创建项目或安装依赖前先向用户确认。

## 适合谁

这个 skill 适合知道“想做什么”，但不知道该选什么框架、数据库、部署平台或目录结构的用户。

常见说法：

- “帮我新建项目”
- “我想做一个 app，但不知道用什么技术栈”
- “帮我启动一个 AI 工具项目”
- “帮我选技术栈和目录结构”

## 它会做什么

- 推荐一个安全、主流的默认技术栈，而不是让用户比较框架
- 用普通语言解释为什么这样选
- 控制第一版范围，避免一开始做得太复杂
- 建议简单、标准的项目目录结构
- 包含 TypeScript、环境变量示例、README、检查脚本等工程化默认项
- 对简历等敏感上传文件加入隐私提醒
- 在创建文件、运行包管理器或安装依赖前先确认
- 用户确认技术栈后，推荐相关 Claude skills，帮助后续 agent 按框架、部署、数据库、UI、测试等最佳实践开发

## 安装

为 Claude Code 全局安装：

```bash
npx skills add SHFeMIX/vibe-project-starter --skill vibe-project-starter -g
```

也可以通过 GitHub URL 安装：

```bash
npx skills add https://github.com/SHFeMIX/vibe-project-starter --skill vibe-project-starter -g
```

这会从公开 GitHub 仓库安装 `vibe-project-starter` skill。

## 验证安装

```bash
npx skills list -g --agent claude-code
```

你应该能看到：

```text
vibe-project-starter
```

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

## 开发

skill 主体位于 `skills/vibe-project-starter/SKILL.md`。

测试提示词位于 `skills/vibe-project-starter/evals/evals.json`，覆盖常见和边界的新项目启动场景，包括模糊需求、敏感上传、移动 app、浏览器插件、本地工具、已有仓库、相关 skill 推荐和确认门槛。

相关 Claude skill 推荐维护在 `skills/vibe-project-starter/references/related-skills.md`，这样技术栈到 skill 的映射可以独立演进，不会让主 skill 说明变得臃肿。

## 许可证

MIT
