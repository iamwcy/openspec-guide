# openspec-guide — 棕地 Java 项目 OpenSpec 规范模板包

> 面向场景：已有大型 Java 系统（多后端仓库 + 前端）的增量功能开发。
> 本仓库是模板包源头，按下面步骤把文件部署到实际工作区后生效。
> 背景与推导过程见 `/Users/tellurium/obsidian/88-文档/SDD/棕地Java项目功能开发流程方案.md`。

## 包内文件

| 文件 | 部署到哪 | 作用 |
|---|---|---|
| `CLAUDE.md` | worker/ 根（会话根目录） | 工作区宪法：五阶段流程、各阶段硬性规则、沉淀去处、禁止事项。每次会话自动加载，OpenSpec 的工作流同样受约束 |
| `config.yaml` | worker/openspec/config.yaml | 让 OpenSpec 遵守规范的核心：`context` 全局注入、`rules` 按产物注入（proposal/design/specs/tasks）、`operations` 约束 apply/archive |
| `CLAUDE-仓库模板.md` | 各代码仓库根，改名 `CLAUDE.md` | 每仓库的分层约定、构建命令；配合 `.git/info/exclude` 本地忽略 |
| `paths.md` | worker/ 根 | 路径唯一来源，其他文档不另行写死路径 |
| `feature-index.md` | worker/ 根 | 功能索引模板，含"所属仓库"列与回填纪律 |

## 一、一次性部署

### 1. 目录准备

确认实际目录与示意对应（示意：代码在 code/，任务区在 worker/）：

```
workspace/
├── code/               # 已存在：frontend/、defect/、train/ 等
└── worker/             # 新建：本包所有文件落到这里
```

### 2. 复制模板

按上方表格把文件部署到位：`CLAUDE.md` 通读一遍，按实际仓库名改 `../code/` 下的引用；`paths.md` 填全仓库表、构建与测试命令；各仓库用 `CLAUDE-仓库模板.md` 填出各自的 `CLAUDE.md`。

### 3. 各仓库本地忽略（不污染 git）

在**每个**代码仓库根执行：

```bash
echo "CLAUDE.md" >> .git/info/exclude
```

`.git/info/exclude` 是每个克隆自己的忽略文件，不碰 `.gitignore`，同事不可见。

### 4. 安装并初始化 OpenSpec

```bash
cd worker
npm install -g @fission-ai/openspec@latest   # 或 brew install openspec
openspec --version
openspec init --scope project --tools claude
```

init 会在 worker/ 下生成 `openspec/`（含 specs/、changes/）、`.agents/skills/`、`.claude/skills/` 软链。
然后用本包的 `config.yaml` 覆盖 `worker/openspec/config.yaml`（默认配置替换为我们的规范）。

### 5. 重启会话

init 后**重启 Claude Code**（在 worker/ 下启动会话），skills 才会加载。之后忘了下一步做什么，`/openspec` 是路由入口。

### 6. 冷启动 feature-index

第一个任务之前，用 Explore 类 agent 分仓库扫一遍（前端路由表 + 每个后端的 Controller 清单），回填 `feature-index.md`。这一步决定前 N 个任务定位是 10 分钟还是 2 小时，别省。

### 7. 空跑验证

- 用 `openspec --help` 查看本机版本的子命令（含校验/说明类命令，以本机版本为准）
- 随手建一个测试 change，确认两件事：附加 md（需求分析记录、验证报告）能放进 change 目录；`openspec instructions` 输出里能看到 config.yaml 的内容被合并注入
- 验证完删掉测试 change

## 二、日常循环（每个需求一次，一次只跑一个 change）

会话始终从 **worker/** 启动。

| 步骤 | 操作 | 要点 |
|---|---|---|
| ① 需求分析 | 新会话，`/openspec-explore` + 需求描述 | 规范强制：先查索引再探索；产出落到 文件:行号 |
| ① 审核 | 让审核 agent **去代码找反证** | 重点查"幻觉出现有能力"；通过后人工确认 |
| ② 制定方案 | `/openspec-propose <迭代>-<任务名>` | 人工审 proposal / design / tasks / 影响面清单 / 接口契约 |
| ③ 方案落地 | **新开会话**，`/openspec-apply-change` | 子 agent 按 tasks 执行，每任务即编译 |
| ④ 结果审核 | 独立 review（如 `/code-review`）+ 测试 + 影响面对照 | 落地 agent 不自审；结论指回命令输出 |
| ⑤ 任务总结 | `/openspec-archive-change` | 索引回填 + 教训沉淀 + specs 合并进 openspec/specs/ |

阶段②③之间换新会话（别在长上下文里连续跑），进度都在 tasks.md 勾选框里，中断可续。

## 三、维护

- **模板更新**：修改本仓库的模板文件，再同步部署到各工作区；实际工作区的 CLAUDE.md / config.yaml 改动也应回流到本仓库
- **config.yaml 修改**：直接编辑工作区的文件，下一次工作流运行即生效（`openspec instructions` 每次合并注入）。规则保持短，长内容放 CLAUDE.md
- **宪法修改**：CLAUDE.md 即改即生效（每次会话自动加载）；改完检查 config.yaml 是否需要同步
- **升级 OpenSpec**：`openspec update`（会刷新 skills；config.yaml 是你的文件，不会被覆盖）
- **换其他 agent 工具**：若换 Cursor/Codex 等，CLAUDE.md 内容放进对应工具的 AGENTS.md 即可，config.yaml 不用动

## 四、以后统一分析数据

三棵树就是数据源，结构固定、全是 markdown：

| 想分析什么 | 看哪里 |
|---|---|
| 系统现状（有哪些能力） | `openspec/specs/` |
| 历史变更（做过什么、怎么做的） | `openspec/changes/archive/` |
| 功能 → 代码入口映射 | `feature-index.md` |
| 踩坑与解法 | 宪法"经验教训"节 + 各仓库 CLAUDE.md |
