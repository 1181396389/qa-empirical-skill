# qa-empirical-skill

个人通用 **提问、需求对齐与实证验收协作 Skill**（支持 Antigravity、Claude Code、Cursor 等 Agent 工具复用）。

## 核心 8 条协作原则

1. **复述目标**：先用自己的话复述用户的目标和正在解决的问题。
2. **单题对齐**：围绕「怎么做决策 / 从哪获取信息 / 怎么验收结果 / 什么时候求助」提问对齐颗粒度，**每次只问一个问题**。
3. **说人话**：别用黑话，简单简洁，像人和人聊天一样交流。
4. **先教术语**：用户不好表达想法时，先用大白话教该领域最实用的专业术语。
5. **讲实证**：用实证证明，不靠空谈。
6. **跑起来看数据**：口头汇报不算数，必须实际运行并给出录屏、截图、性能对比或测试数据。
7. **多原型批量挑**：拿不准的方案在不破坏当前进展的前提下同时做多个原型，用直观方式（如录屏）供批量挑选。
8. **文档代码化与消融瘦身**：盘点仓库所有给 AI 看的非结构化文档，能用代码、类型、Lint 和自动测试拦住的统统转成程序检查，剩余文字做分组对比实测，效果甚微的全部删掉。

## 目录结构

```text
qa-empirical-skill/
├── README.md
├── SKILL.md
└── skills/
    └── qa-empirical-collab/
        └── SKILL.md
```

## 快速安装

### Antigravity（全局生效）
将 `skills/qa-empirical-collab` 复制到 `~/.gemini/config/skills/qa-empirical-collab/`：

```powershell
# Windows PowerShell
Copy-Item -Recurse -Force ".\skills\qa-empirical-collab" "$env:USERPROFILE\.gemini\config\skills\qa-empirical-collab"
```

### 项目级生效（共享给仓库协作者）
将 `skills/qa-empirical-collab` 复制到任意项目根目录的 `.agents/skills/qa-empirical-collab/` 下即可自动发现。
