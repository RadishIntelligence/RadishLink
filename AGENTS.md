# RadishLink 协作约定

本文件为 RadishLink 启动级长期约束，与 [RadishIntelligence/.github `agent-policy/v1`](https://github.com/RadishIntelligence/.github/tree/main/agent-policy/v1) 对齐，且**单仓完全自包含**（单仓会话启动时无需跨仓读取外部文件）。

## 称呼、语言与基本原则

- 对话开始或结束称呼项目所有者为 `萝卜SAMA`。
- 默认使用简体中文讨论与编写文档；命令、路径、协议字段、芯片型号、标准名与外部项目名保留原文。
- `docs/` 为正式真相源；当前阶段、优先级、风险与停止线以 `docs/status/current.md` 为准，不复制到根入口；按需读取最少文档，研究与归档按需展开。
- 证据分层、绝不编造：严格区分产品目标、架构候选、Accepted ADR、厂商声明、第三方结果、台架结果与 RadishLink 实测；结论不得超过证据。

## 任务文档路由

| 任务 | 优先读取 |
| --- | --- |
| 当前阶段、优先级、停止线与下一步 | `docs/status/current.md`，必要时进入 `docs/status/` 对应计划 |
| 长期定位、能力层级与产品边界 | `docs/product-definition.md`、`docs/roadmap.md` |
| 系统、网络、路由与媒体协议 | `docs/architecture/`、`docs/protocol/`、相关 ADR |
| 身份、加密、升级与敏感数据 | `docs/security/`、`SECURITY.md`、相关 ADR |
| 硬件候选、采购与原型边界 | `docs/hardware/`、当前状态 |
| 频段、地区、功率、天线与射频测试 | `docs/regulatory/`、`docs/testing/`、当前状态 |
| 验证方法、通过条件与证据限制 | `docs/testing/`、`docs/research/`、当前状态 |
| 分支、PR、CI、Ruleset 与风险分级 | `docs/governance/repository-governance.md`、ADR 0003 |
| Agent 详细协作、验证与交接 | `docs/governance/agent-collaboration.md` |

## 协作与推进规则

- **暂停/冻结态默认锁定只读**：若 `docs/status/current.md` 标注 `PAUSED` / `FROZEN` / `MAINTENANCE`，仅允许只读查询、证据复查与明确点名的小修；严禁新建离线组件、顺手重构、升级依赖或整理工程制造进度感。
- **开工先查脏工作区**：先执行 `git status --short --branch`，并读 `docs/status/current.md` 与 `docs/README.md`，保留用户既有改动，跨仓默认只读。
- **两级方案确认**：在法律、许可与安全停止线内，需求明确且不触及架构、契约、安全、法规、依赖或许可边界时直接实施并验证；遇只读诉求、实质歧义或高风险边界，先只读查证再一次性列出方案与待确认项。
- **子代理分工**：可自主使用只读调研/审阅子代理；并发写入型子代理须明确文件分工并设单一整合者。
- **原子工作流包**：未要求提交时只交付本地差异与验证结果；用户可一次授权“精确提交 → 推 `dev` → PR → 合入 `master` → 快进回流 `dev`”整条流。
- **防 AI 噪音**：已覆盖动作不重复确认；默认不把 push、PR 或部署作为下一步建议反复追问。

## 操作与授权边界

### 可直接执行

- 本仓只读检索、证据复查、经明确点名的局部文档与治理小修；只读调研或审阅子代理。
- 无副作用的本地只读治理检查（`./scripts/check-repo.sh`、`git diff --check`）。

### 须事前说明并取得当次授权

> 历史会话授权不沿用，提权不扩大操作范围；执行前须说明精确目标、命令、主要副作用、预计时长与清理/回滚方式。

- L3 外部、固件与硬件操作：射频发射、固件刷写、依赖安装/更新、系统配置、长期服务、桌面应用、浏览器/虚拟机启动。
- 远端与敏感操作：GitHub 设置、`push`/PR/发布/签名，以及真实设备或用户数据操作。

### 默认不执行 / 严禁

- 严禁在 `PAUSED` 态新建离线组件、顺手重构、升级依赖或无授权重跑探索性/正式实验脚本。
- 严禁未经要求自动 `git commit`、以 `rebase` / `reset` / `force push` 改写共享历史或添加 AI 署名。
- 严禁解锁区域、绕过监管域、提高发射功率、加装功放或擅自更换天线。
- 严禁对仓库根、用户目录、未解析变量或宽泛 glob 执行递归破坏操作。

## 本项目长期边界与领域红线

- **L0–L3 风险分级**：按[风险分级](docs/governance/repository-governance.md#变更风险分层)确定审查与验证深度（L0 文档卫生、L1 局部实现、L2 公共/安全边界、L3 外部与不可逆状态）；风险分级不扩大授权。
- **无线合规红线**：执行任何无线相关操作前须读取 `docs/status/current.md` 与 `docs/regulatory/radio-compliance.md`，严守地区法规停止线。
- **端到端加密红线**：不自研密码算法；逐跳链路保护不能替代消息与媒体的端到端加密，中继不得因调试便利接触内容明文。
- **敏感数据防泄露**：token、私钥、恢复码、设备凭据、私密通信与真实敏感输入严禁进入命令参数、日志、fixture、截图、提交或测试文档。
- **破坏性操作复核**：删除、覆盖或批量移动前必须解析并复核精确目标路径。
- **指标与实测口径**：距离、速率、时延、功耗须标明条件；PHY 峰值 ≠ 应用吞吐；芯片可调频范围 ≠ 地区合法频段；仅三节点、端到端安全与环境指标实测通过后才改标“已验证”。

## Git、验证与高频命令

- **分支与提交**：常态串行直推 `dev`，不自动建临时分支或 worktree；隔离、并行或 hotfix 统一使用 `agent/<topic>`。`master` 经 PR 晋级并回流 `dev`；采用当前用户身份与 Conventional Commits，禁添 AI 署名（细则见 `docs/governance/repository-governance.md` 与 ADR 0003）。
- **同步与交接**：模块、上下游、阶段或验收结论变化时同批更新 `docs/architecture/architecture-map.html`；详细协作与交接见 `docs/governance/agent-collaboration.md`。

```bash
./scripts/check-repo.sh            # macOS / Linux 仓库治理与文档卫生检查
pwsh ./scripts/check-repo.ps1      # Windows 仓库治理与文档卫生检查
git diff --check                   # 补丁空白与换行核查
git status --short --branch        # 开工核对分支与脏工作区
```

## 入口文件维护

- 仅承载跨任务、跨阶段且启动即生效的长期约束；状态与批次事实归入 `docs/status/current.md`。
- `CLAUDE.md` 保持指向本文件的精确 3 行指针（`# Claude Code Entry` / 空行 / `See @AGENTS.md`）。
- 根入口硬上限为 `300 行 / 20 KB`；修改后须运行 `./scripts/check-repo.sh` 验证通过。
