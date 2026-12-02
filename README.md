# My Skills

我在日常产品工作中沉淀的 AI Agent Skills 合集。

每个 Skill 都是一套可复用的工作方法：用 Markdown 写成的流程说明，加上参考资料和模板。它不依赖任何特定的模型或平台，可以交给任何能读取指令的大模型或智能体使用。

## Skills 列表

| Skill | 说明 |
|---|---|
| [competitor-analysis](skills/competitor-analysis/) | 竞品分析六步法：明确目标 → 划定竞品范围 → 多源取证（官网 / 文档 / 发布信息 / 真实用户反馈）→ 统一维度拆解（AI 产品额外拆 Agent / Tool / Memory / Skill / Context / Multi-Agent）→ 分析方法提炼 → 输出"做对了什么 / 做错了什么 / 对我们的启示" |
| [design-review](skills/design-review/) | 设计审查：先总结这一次界面改动涉及哪些方面，再从规范一致性、视觉 UI、交互、文案四个维度对照设计规范检查、打分（1～5），给出按优先级排好的修改建议；只审查、不改代码 |
| [ecommerce-image-editing](skills/ecommerce-image-editing/) | 电商生图：智能白底图、元素替换、图片文字编辑、元素添加、元素移除、虚拟模特 6 个场景，每个场景写清需求确认、提示词模板、质量要求和批量处理 |

## Skill 的结构

```
<skill-name>/
├── SKILL.md       # 主流程：开头的 name / description 说明何时使用，正文是具体步骤
├── references/    # 参考资料，执行到相应步骤时再读
└── assets/        # 模板等输出用素材
```

`SKILL.md` 采用通用的 Agent Skills 格式（Markdown + YAML 头信息），本身就是纯文本说明，任何模型都能直接读懂。

## 使用方式

### 1. 支持 Skills 格式的智能体

很多智能体工具可以直接加载 `SKILL.md` 格式的 Skill。把需要的 Skill 文件夹复制到该工具的 skills 目录即可（具体路径见各工具文档）：

```bash
git clone https://github.com/ShaneW923/my-skills.git
cp -R my-skills/skills/competitor-analysis <你的工具的 skills 目录>/
```

装好之后，智能体会根据 `description` 在合适的场景自动调用。

### 2. 其他模型或智能体

不支持 Skills 格式也没关系，Skill 的本质就是一份工作说明：

- 把 `SKILL.md` 的内容作为系统提示词、自定义指令或项目说明
- 把 `references/` 和 `assets/` 下的文件作为知识库文件上传，或在对话中附上
- 也可以在对话开头直接说："请按照下面这份工作方法完成任务"，再粘贴 `SKILL.md`

### 3. 插件市场安装（可选）

仓库根目录的 `.claude-plugin/marketplace.json` 是插件清单，供支持这种插件市场格式的工具使用（如 Claude Code）：

```
/plugin marketplace add ShaneW923/my-skills
/plugin install competitor-analysis@my-skills
```

## 新增 Skill

1. 在 `skills/` 下新建文件夹，写好 `SKILL.md`（头信息需包含 `name` 和 `description`）
2. 在 `.claude-plugin/marketplace.json` 的 `plugins` 里加一条
3. 更新本 README 的 Skills 列表

## 许可证

[MIT](LICENSE)
