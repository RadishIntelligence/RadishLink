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
| 文档编写标准、元数据与 A/B/C 同步 | [docs/STANDARDS.md](docs/STANDARDS.md) |

## 协作与推进规则

- **项目生命周期口径**：以 `docs/status/current.md` frontmatter 的 `projectLifecycle` 为准（`active` 持续迭代、`maintenance` 观察维护且不停止迭代、`paused` 外部阻塞暂缓、`frozen` 整仓只读）。**仅 `frozen` 锁定整仓只读**；`paused` / `maintenance` 期间仓库治理与家族契约同步、文档维护、缺陷修复及所有者明确安排的任务照常推进，且**不得因发布正式版或阶段收口自行切换生命周期**；阻塞项未解除前不擅自新建离线组件、顺手大重构或升级依赖。
- **开工先查脏工作区**：先执行 `git status --short --branch`，并读 `docs/status/current.md` 与 `docs/README.md`，保留用户既有改动，跨仓默认只读。
- **两级方案确认**：在法律、许可与安全停止线内，需求明确且不触及架构、契约、安全、法规、依赖或许可边界时直接实施并验证；遇只读诉求、实质歧义或高风险边界，先只读查证再一次性列出方案与待确认项。
- **带建议提问**：遇到无法确定、需要项目所有者决策的事项时，提出问题的同时须附带推荐方案或建议及简短理由。
- **原子工作流包**：未要求提交时只交付本地差异与验证结果；用户可一次授权“精确提交 → 推 `dev` → PR → 合入 `master` → 快进回流 `dev`”整条流。
- **防 AI 噪音**：已覆盖动作不重复确认；默认不把 push、PR 或部署作为下一步建议反复追问。

## 子代理调度

- 默认由主代理独立完成任务；仅当存在边界清晰、低耦合、可并行或适合独立验证的子问题时，才派发子代理。任务难度本身不是增派子代理的理由，难而耦合紧密的工作由主代理亲自推进。
- 每个子代理只承担一个明确的交付物，派发时说明目标、范围、输出格式和停止条件；需要写文件时，各子代理的写入范围不得重叠。
- 控制规模：简单任务不派；一般任务允许派 1～2 个；确有多个独立子问题时再并行派发 3～4 个，单轮任务最大并发不超过 5 个，如需更大并发可向用户申请增派；非用户明确要求不做多层嵌套。
- 子代理只回传结论、关键证据（文件路径与行号、命令或测试结果）、不确定性和未完成项；不回传原始日志、大段代码和探路过程。
- 主代理负责汇总、决策、写回和最终验收；子代理的结论须核对关键证据后方可采信。

## 操作与授权边界

### 可直接执行

- 本仓只读检索、证据复查、仓库治理与家族契约同步，以及明确范围内的文档与维护修复。
- 无副作用的本地只读治理检查（`./scripts/check-repo.sh`、`git diff --check`）。

### 须事前说明并取得当次授权

> 历史会话授权不沿用，提权不扩大操作范围；执行前须说明精确目标、命令、主要副作用、预计时长与清理/回滚方式。

- L3 外部、固件与硬件操作：射频发射、固件刷写、依赖安装/更新、系统配置、长期服务、桌面应用、浏览器/虚拟机启动。
- 远端与敏感操作：GitHub 设置、`push`/PR/发布/签名，以及真实设备或用户数据操作。

### P0 不可逾越红线

- **严守地区无线电法规**：执行任何无线相关操作前须核对 `docs/status/current.md` 与 `docs/regulatory/radio-compliance.md`，严禁解锁区域、绕过监管域、提高发射功率、加装功放或擅自更换天线。
- **中继零明文与凭据防泄**：中继不得因调试便利接触内容明文；token、私钥、恢复码、设备凭据、私密通信与真实敏感输入严禁进入命令参数、日志、fixture、截图、提交或测试文档。
- **严守阻塞项停止线**：`docs/status/current.md` 标注 `PAUSED` 期间，严禁在未解除硬件/许可阻塞或未获明确指令前擅自新建离线组件、大改架构、升级依赖或重跑探索性/正式实验脚本（正常仓库治理、契约同步与文档维护不受限）。
- **破坏共享历史与越界递归删除**：严禁未经要求自动 `git commit`、以 `rebase` / `reset` / `force push` 改写共享历史，或对仓库根、用户目录、未解析变量、宽泛 glob 执行递归破坏操作。

## 本项目长期边界与领域红线

- **L0–L3 风险分级**：按[风险分级](docs/governance/repository-governance.md#变更风险分层)确定审查与验证深度（L0 文档卫生、L1 局部实现、L2 公共/安全边界、L3 外部与不可逆状态）；风险分级不扩大授权。
- **端到端加密分层**：不自研密码算法；逐跳链路保护不能替代消息与媒体的端到端加密。
- **破坏性操作复核**：删除、覆盖或批量移动前必须解析并复核精确目标路径。
- **指标与实测口径**：距离、速率、时延、功耗须标明条件；PHY 峰值 ≠ 应用吞吐；芯片可调频范围 ≠ 地区合法频段；仅三节点、端到端安全与环境指标实测通过后才改标“已验证”。

## Git、验证与高频命令

- **分支与主线**：常态串行直推 `dev`，不自动建临时分支或 worktree；隔离、并行或 hotfix 统一使用 `agent/<topic>`。`master` 经 PR 晋级并回流 `dev`（细则见 `docs/governance/repository-governance.md` 与 ADR 0003）。
- **工程基线与提交卫生**：采用当前用户身份与 Conventional Commits；提交卫生与 AI 署名由 `.githooks/commit-msg` 强制拦截，格式、UTF-8/LF、体量与链接由检查脚本兜底。
- **同步与交接**：模块、上下游、阶段或验收结论变化时同批更新 `docs/architecture/architecture-map.html`；详细协作与交接见 `docs/governance/agent-collaboration.md`。
- **单文件体量门禁**：单文件源码与文档体量由 `.radish-size/check.sh`（`.radish-size/policy.tsv`）在 Git 钩子与 CI 强制约束（行数、UTF-8 字节数、最长单行与非空行平均字节数四维硬上限；存量超标文件只许缩小或持平，禁止压成长行规避）。
- **目录结构门禁**：仓库目录结构由 `.radish-layout/check.sh`（`.radish-layout/policy.tsv`）在 Git 钩子与 CI 强制检查（`PAUSED` 期间的存量过渡项在 `policy.tsv` 登记有界例外，恢复开发后再迁移）。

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
