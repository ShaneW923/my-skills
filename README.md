# My Skills

我在日常产品工作中沉淀的 [Claude Skills](https://docs.claude.com/en/docs/claude-code/skills) 合集。每个 Skill 都是一套可复用的工作方法，装好之后 Claude 会在合适的场景自动调用。

## Skills 列表

| Skill | 说明 |
|---|---|
| [competitor-analysis](skills/competitor-analysis/) | 竞品分析六步法：明确目标 → 划定竞品范围 → 多源取证（官网 / 文档 / 发布信息 / 真实用户反馈）→ 统一维度拆解（AI 产品额外拆 Agent / Tool / Memory / Skill / Context / Multi-Agent）→ 分析方法提炼 → 输出"做对了什么 / 做错了什么 / 对我们的启示" |

## 安装

### 方式一：Claude Code 插件市场（推荐）

在 Claude Code 中运行：

```
/plugin marketplace add ShaneW923/my-skills
/plugin install competitor-analysis@my-skills
```

### 方式二：手动复制

把需要的 Skill 文件夹复制到 `~/.claude/skills/`（对所有项目生效），或者复制到项目的 `.claude/skills/`（只对该项目生效）：

```bash
git clone https://github.com/ShaneW923/my-skills.git
cp -R my-skills/skills/competitor-analysis ~/.claude/skills/
```

### 方式三：Claude.ai

把 Skill 文件夹打包成 zip，在 Claude.ai 的 设置 → Capabilities → Skills 中上传。

## 目录结构

```
my-skills/
├── .claude-plugin/
│   └── marketplace.json   # 插件市场清单
└── skills/
    └── <skill-name>/
        ├── SKILL.md       # 主流程（必需）
        ├── references/    # 按需加载的参考资料
        └── assets/        # 模板等输出用素材
```

## 新增 Skill

1. 在 `skills/` 下新建文件夹，写好 `SKILL.md`（frontmatter 需包含 `name` 和 `description`）
2. 在 `.claude-plugin/marketplace.json` 的 `plugins` 里加一条
3. 更新本 README 的 Skills 列表
