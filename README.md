# Frontend Refactor Skills

<!-- Author: Administrator | Date: 2026-07-05 -->

面向 **React / Vue 2 / Vue 3 / TypeScript** 的前端重构 Agent Skills 套件，遵循 [Agent Skills 开放标准](https://agentskills.io/)。

[![skills.sh](https://skills.sh/b/your-github-username/frontend-refactor-skills)](https://skills.sh/)

## 包含的 Skills

| Skill | 用途 |
|-------|------|
| `behavior-preserving-refactor` | 行为不变的结构重构（重命名、抽 hook/composable、简化 JSX） |
| `extract-and-move` | 拆文件、搬家、修循环依赖，保持 public API 稳定 |
| `strangler-refactor` | 绞杀者式迁移（Vue2→3、Options→Composition、换 UI 库） |

## 安装

### 一键安装（推荐）

```bash
# 安装全部
npx skills add YOUR_GITHUB_USERNAME/frontend-refactor-skills --all -y

# 或只安装某一个
npx skills add YOUR_GITHUB_USERNAME/frontend-refactor-skills --skill behavior-preserving-refactor -y
```

### 手动安装（Cursor）

复制到以下任一目录：

| 范围 | 路径 |
|------|------|
| 全局 | `~/.cursor/skills/` |
| 项目 | `.cursor/skills/` |

每个 skill 是一个文件夹，内含 `SKILL.md`。

## 兼容平台

- Cursor
- Claude Code
- Codex
- Windsurf
- 其他支持 Agent Skills 标准的工具

## 使用示例

```
帮我把这个 800 行的 Vue 组件拆成子组件，不要改行为
```

```
用 feature flag 把 OrderTable 从旧 UI 库迁到新 design system
```

```
只做重命名和抽 composable，保证测试和行为不变
```

## 仓库结构

```
frontend-refactor-skills/
├── README.md
├── LICENSE
└── skills/
    ├── behavior-preserving-refactor/SKILL.md
    ├── extract-and-move/SKILL.md
    └── strangler-refactor/SKILL.md
```

## 发布到 SkillsMP

本仓库设计为可被 [SkillsMP](https://skillsmp.com/zh) 自动索引：

1. 将本仓库推送到 **GitHub 公开仓库**
2. 添加 Topics：`agent-skills`、`claude-skills`、`cursor-skills`、`frontend`、`react`、`vue`
3. 仓库获得 **≥2 stars** 后更容易被 SkillsMP 收录
4. 在 [SkillsMP 搜索](https://skillsmp.com/zh/search) 你的 skill 名称验证

## License

MIT — 见 [LICENSE](./LICENSE)
