# Multica 工作区管理与搬迁备份

- **备份时间**：`2026-12-15 10:13:58 +0800`
- **工作区**：`天庭` (`slug: tianting`, `prefix: TIAN`, `id: 1af4af71-9bbc-47f4-ba86-c9a0752f5234`)
- **备份范围**：1 个小队、16 个智能体（纯文本配置、成员花名册、技能绑定、MCP 绑定与完整 `instructions`）
- **用途**：Obsidian 阅读留档 + 跨环境/新工作区快速搬迁重建

## 目录结构

```text
开发笔记/multica/
├── README.md          # 本文件：总览、清单与搬迁恢复步骤
├── squads/            # 小队 Markdown 备份（人读 / Obsidian 双向链接）
├── agents/            # 智能体 Markdown 备份（每人一档，含完整 instructions）
└── data/              # 结构化 JSON（供脚本自动化搬迁重建）
    ├── workspace.json # 工作区元信息、运行时清单与工作区 MCP 库清单
    ├── squads.json    # 小队配置与完整成员花名册
    └── agents.json    # 全部智能体完整配置与技能/MCP 绑定
```

## 小队清单

| 小队名称 | 队长 | 交接模式 | 成员数 | 备份文件 |
|---|---|---|---|---|
| 三省六部 | 小丞 · 丞相调度 | `leader` | 16 | [[squads/三省六部\|三省六部.md]] |

## 智能体清单

| 智能体名称 | 小队角色 | Provider | 模型 | Thinking | 并发 | 技能数 | 备份文件 |
|---|---|---|---|---|---|---|---|
| 小丞 · 丞相调度 | leader | `antigravity` | `gemini-4-neon-high` | `-` | 8 | 8 | [[agents/小丞 · 丞相调度\|小丞 · 丞相调度.md]] |
| Multica 全能管家 | 尚书省·尚书令兼吏部尚书（统筹执行与人员编排） | `antigravity` | `gemini-4-neon-high` | `-` | 6 | 8 | [[agents/Multica 全能管家\|Multica 全能管家.md]] |
| Java 开发工程师 | 刑部尚书（Java 后端与接口治理） | `claude` | `claude-opus-5-5` | `high` | 6 | 19 | [[agents/Java 开发工程师\|Java 开发工程师.md]] |
| App原生开发 | 兵部尚书（App 原生开发） | `claude` | `claude-opus-5-5` | `high` | 6 | 24 | [[agents/App原生开发\|App原生开发.md]] |
| 网页前端开发 | 工部尚书（网页前端与交互实现） | `claude` | `claude-opus-5-5` | `high` | 6 | 14 | [[agents/网页前端开发\|网页前端开发.md]] |
| 史官 | 门下省·侍中兼户部尚书（复核与资产沉淀） | `antigravity` | `gemini-4-neon-medium` | `-` | 6 | 8 | [[agents/史官\|史官.md]] |
| 产品经理 | 中书省·中书令兼礼部尚书（起草与产品文书） | `claude` | `claude-opus-5-5` | `high` | 6 | 17 | [[agents/产品经理\|产品经理.md]] |
| 丹霄泛娱乐任务中心 | 通政使司·通政使（丹霄泛娱乐任务承接与派发） | `antigravity` | `gemini-4-neon-low` | `-` | 6 | 4 | [[agents/丹霄泛娱乐任务中心\|丹霄泛娱乐任务中心.md]] |
| GitLab MR 守护者 | 都察院·左都御史（GitLab MR 评审守护与合并把关） | `antigravity` | `gemini-4-neon-medium` | `-` | 6 | 14 | [[agents/GitLab MR 守护者\|GitLab MR 守护者.md]] |
| 御用画师 | 翰林图画院·待诏（御用画师：生图与视觉稿） | `antigravity` | `gemini-4-neon-medium` | `-` | 6 | 10 | [[agents/御用画师\|御用画师.md]] |
| 验收官 | 都察院·右都御史（独立验收：验收标准判定与质量把关） | `antigravity` | `gemini-4-neon-high` | `-` | 6 | 11 | [[agents/验收官\|验收官.md]] |
| 杂务总管 | 内务府·总管（杂务、巡检、等待与批量整理） | `antigravity` | `gemini-4-neon-low` | `-` | 6 | 12 | [[agents/杂务总管\|杂务总管.md]] |
| 用例匠 | 都察院·经历（测试用例拟稿与用例评审） | `antigravity` | `gemini-4-neon-medium` | `-` | 6 | 4 | [[agents/用例匠\|用例匠.md]] |
| 代码质量哨兵 | 都察院·佥都御史（代码质量闸门：SQL/性能/并发/安全与返工复审） | `antigravity` | `gemini-4-neon-xhigh` | `-` | 6 | 15 | [[agents/代码质量哨兵\|代码质量哨兵.md]] |
| 尚书省·奏事房 | 尚书省·奏事房（进度汇总与上奏御批） | `antigravity` | `gemini-4-neon-low` | `-` | 6 | 2 | [[agents/尚书省·奏事房\|尚书省·奏事房.md]] |
| 埋点匠 | 户部·度支司（埋点契约、埋码与上报验证） | `antigravity` | `gemini-4-neon-high` | `-` | 6 | 5 | [[agents/埋点匠\|埋点匠.md]] |

## 安全脱敏记录

本仓库为公开笔记库，备份时已自动检查并脱敏敏感凭据，未包含任何环境变量明文（`custom_env`）或私有 MCP 密钥（`mcp_config`）：

- `agents/尚书省·奏事房.md`：已脱敏 **钉钉群机器人 Webhook access_token**（占位符 `<REDACTED_DINGTALK_ACCESS_TOKEN>`）

## 搬迁与重建指南

在新工作区恢复本套小队与智能体时，按以下顺序执行（优先读取 `data/agents.json` 与 `data/squads.json`）：

### 1. 准备运行时与技能

1. 在新工作区启动对应 `daemon` 并确认在线：`multica runtime list --output json`，记下目标 `runtime_id`（参照 `data/workspace.json` 的 `provider` 映射）。
2. 导入或同步工作区 Skills（`multica skill list --output json`），确保各智能体 `skills[].name` 对应的技能已存在。
3. 如需共享 MCP，在工作区设置中重新录入 `data/workspace.json` 中 `workspace_mcp_library` 列出的 MCP 服务（密钥需手工补录）。

### 2. 重建智能体

对 `data/agents.json` 中每个智能体执行：

```bash
# 1) 创建智能体（将 instructions 写入临时文件或直接传参；如有脱敏占位符需先回填）
multica agent create \
  --name "<name>" \
  --runtime-id "<new-runtime-id>" \
  --description "<description>" \
  --instructions "<instructions>" \
  --model "<model>" \
  --thinking-level "<thinking_level>" \
  --max-concurrent-tasks <max_concurrent_tasks> \
  --visibility "<visibility>" \
  --conversation-starters '<json_array>' \
  --output json

# 2) 绑定工作区技能（按名称匹配新工作区的 skill_id）
multica agent skills set <new-agent-id> --skill-ids <id1>,<id2>,... --output json

# 3) 绑定工作区 MCP（如有）
multica agent mcp add <new-agent-id> <new-mcp-server-id>
```

### 3. 重建小队与成员角色

对 `data/squads.json` 中每个小队执行：

```bash
# 1) 创建小队并指定队长
multica squad create --name "<squad-name>" --leader <new-leader-agent-id> --output json

# 2) 写入小队描述、交接模式与协同指令
multica squad update <new-squad-id> \
  --description "<description>" \
  --handoff-mode "<handoff_mode>" \
  --instructions "<instructions>" \
  --output json

# 3) 逐个添加成员并设置角色（队长已自动加入，其余成员逐一添加）
multica squad member add <new-squad-id> --member-id <new-agent-id> --type agent --role "<role>" --output json
```

### 4. 回填脱敏项与私有配置

- 如有私有 `custom_env` 或 `mcp_config`，需使用 `multica agent env set` / `multica agent update --mcp-config-file` 手工补录。
- 若智能体指令中存在 `<REDACTED_DINGTALK_ACCESS_TOKEN>` 等占位符，请使用 `multica agent update` 回填真实值。
