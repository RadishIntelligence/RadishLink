---
maintenance: living
status: blocked
statusNote: 设计与有限离线验证已有记录，真实安全及运行前置尚未满足
---

# D0/P0 软件工作计划

- `SW-G0` 计划与术语于 2026-08-24 接受，软件阶段尚未通过。
- 本计划维护 D0/P0 的软件决策门、实验范围与证据判定。2026-12-28 复核文档，保留原 SW-G0 接受范围及各批合同。
- [当前状态](current.md)决定暂停与恢复后的顺位。[项目执行计划](project-execution-plan.md#i5-与-hw1p0-的证据依赖)规定 I5 与 HW1 的证据依赖。[专题地图](../topics.md)定位各项设计与验收。
- [ADR 0004](../adr/0004-node-service-foundation.md)已确定产品 Node 的 Rust/SQLite 基线。`tools/t0/` 保留 Go 验证职责。历史实施与运行授权限原批次。

## 目的

本计划纠正“先实现、后补方案”的顺序。2026-08-20 已完成的 Docker A—B—C 运行只作为探索性探针，用来暴露设计问题和验证本机工具可用；它不是 P0 实现基线、协议决策或阶段验收。

从本计划起，工作顺序固定为：

1. 明确需求、非目标和证据口径；
2. 评审覆盖层消息语义、安全边界和故障模型；
3. 冻结测试设计与可复现证据格式；
4. 获得实现与外部运行授权；
5. 才修改工具、执行验证并判断是否进入 P0。

在第 4 步前，现有 `tools/t0/` 和 `scripts/run-t0-three-node.sh` 只维护阻断性缺陷，不扩展故障注入、生产协议、密码、媒体或硬件能力。

## SW-G0 评审记录

- 结论：Accepted；
- 日期：2026-08-24；
- 接受范围：D0/P0 边界、`SW-EXP-001` 的探索性证据定位、设计优先的工作顺序和实现暂停线；
- 直接结果：下一工作包是[覆盖层消息交付语义](../protocol/message-delivery-semantics.md)的 `SW-G1` 评审；
- 授权边界：本 gate 只允许继续设计与只读核对，不授权修改或重跑测试实现，也不授权安装或集成密码依赖。

## 计划边界

本计划负责：

- 强制 A 与 C 不可直连、B 为唯一中继的无射频测试拓扑；
- 文字消息的去重、lifetime、hop budget、确认、custody 与存储转发设计；
- 延迟、丢包、限速、乱序、重复、断链和重启的确定性故障模型；
- E2EE 候选选择前的需求、许可证、平台和持久状态评审；
- 测试配置、指标、日志、结果与结论边界。

明确不负责：

- HaLow 采购、发射、距离、法规、功耗、温升、天线或媒体验收；
- 量产硬件、生产语言、操作系统发行版、公共线格式或数据库冻结；
- 自研密码协议，或在库未确认前用合成载荷宣称 E2EE；
- 邻居发现、大规模 Mesh、群组媒体和多中继优化。

## SW-EXP-001 探索记录（2026-08-20）

探索性探针已经证明：本机 OrbStack/Docker 可以建立两张 internal bridge；A/C 没有共享网络；B 可以持久保存合成消息，并在 A/C 都断开时跨进程重启恢复。探针还覆盖了重复 ID、hop limit、lifetime 和未认证的目的端确认语义。

这些结果只回答“最低成本环境能否工作”，没有回答：

- 测试信封是否对应未来消息语义；
- 确认和删除提示如何认证，恶意 B 是否能伪造；
- 去重范围、缓存上限、时间语义、队列配额和淘汰顺序；
- 持久状态如何版本化、迁移、事务提交与崩溃恢复；
- 故障注入如何保持确定性且不改变被测语义；
- E2EE 库、身份、预密钥/KeyPackage、ratchet/epoch 状态与许可证；
- 结果产物如何复核、比较和判定阶段通过。

因此，脚本的 `T0 PASS` 只表示脚本内断言通过，不表示本计划、`SW-V*` 或 P0 已通过。该次运行统一登记为 `SW-EXP-001`。

## 从探针到正式设计

| 主题 | 采用依据与保留边界 |
| --- | --- |
| 拓扑与承载 | [软件验证规范](../testing/t0-p0-software-validation.md)保留 A—ab—B—bc—C 双网隔离。原 Docker 环境只证明当时可行，产品邻接与路由另按[网络设计](../architecture/network-and-routing.md)评审 |
| 故障注入 | [SW-G3](../testing/sw-g3-deterministic-validation-design.md)约束每跳故障、seed、profile、命中证据与判定。不得借注入改写业务语义 |
| 消息与确认 | [SW-G1](../protocol/message-delivery-semantics.md)区分逐跳接纳、目的端送达与已读。[产品信封](../protocol/node-data-envelope.md)另定消息身份、寿命与证明绑定。探针 JSON、摘要与未认证 ACK 不能触发产品清理 |
| 持久化 | 探针 JSON 快照、[I3 合成持久路径](../testing/sw-g4-synthetic-i3-plan.md)和[产品 Node 单库事务](../architecture/node-service-design.md#数据模型与联合事务)分别核对迁移、恢复和事务边界。真实密码状态须另验联合提交 |
| 证据 | 正式运行须绑定版本、拓扑、种子、故障、观察窗、预期与禁止断言、原始记录和复核结论。缺环境或故障命中证据时按原规则处理，不能据工具退出码推定通过 |

## 决策门

### SW-G0：计划与术语

已于 2026-08-24 接受。评审确认 D0/P0 边界、探索性证据定位、工作顺序和暂停线；该结论不替代 `SW-G1..G4`。

### SW-G1：覆盖层消息语义

已于 2026-08-24 接受[覆盖层消息交付语义](../protocol/message-delivery-semantics.md)，覆盖：

- ID、版本、origin/destination、lifetime、hop budget 和优先级；
- destination delivery、relay custody、read receipt 与删除提示；
- 去重范围、重放区别、乱序、重试、配额与淘汰；
- 正例、负例、未知版本、时钟异常、存储失败和崩溃恢复。

`SW-G1` 只冻结语义和不变量。二进制编码、生产语言与数据库以各自的后续 ADR 为准。原文关于工具扩展的说明按当时的前置理解，后续合成工作与真实安全验证分别见 SW-G2 至 SW-G4。

### SW-G2：E2EE 与身份候选

按[端到端加密候选评审](../security/e2ee-candidate-review.md)和[`SW-G2` 决策包](../security/e2ee-sw-g2-decision-package.md)比较候选的身份/投递映射、crash-safe 状态、许可证与适配证明。[暂停期快照](2026-12-paused-snapshot.md)保留 OpenMLS 两个固定图 Phase A 停止、mls-rs D2 固定图 Phase A 通过及 R1c-R/R1d-L 停止的证据。采用结论与阻塞见[当前状态](current.md)。

未通过 `SW-G2`，正式 SW-V1/V2 只能测试合成不透明载荷，不能测试或宣称 E2EE；候选受限运行仍按其独立精确合同的前置与授权执行。历史资料只陈述当时结果，不提供新运行授权。

### SW-G3：验证设计

已于 2026-08-28 接受[`SW-G3` 确定性故障与证据设计](../testing/sw-g3-deterministic-validation-design.md)，冻结 profile schema、固定 seed、单变量故障、指标、观察窗、停止条件、证据目录和 `PASS/FAIL/INVALID` 判定。该 gate 只允许继续形成 `SW-G4` 精确授权包，不授权实现或运行。

### SW-G4：实现授权

[`SW-G4 / SW-V0` Harness 最小实现与运行授权包](../testing/sw-g4-sw-v0-harness-authorization.md)已接受并按两个授权单位完成。四个 canonical profile 各三次通过且归一化一致；该结果只接受 harness 有效，不授权重跑、修改 profile/schema 或扩展 `SW-V1/V2/V3`。

### SW-G5：阶段判定

只有代码审查、单元/负向测试、三节点矩阵和证据复核都通过，才能把对应能力写为“Docker/Ethernet 软件模拟已验证”。是否进入 P0 还需要 `SW-G2` 的安全路线和 D0 的其他退出条件共同满足。

## 最小文字纵向切片的设计输入

[最小文字设计](../architecture/minimal-text-slice.md)记录用户状态、接口与失败矩阵。产品侧按 [ADR 0004–0009](../adr/README.md) 的已接受范围实施。设计接受、合成验收和真实通信分别判定。

| 对象 | 可复核的结果 | 保留的缺口 |
| --- | --- | --- |
| SW-G3 修订 2 | [首轮五用例裁决](../testing/sw-g3-revision-2-review.md#首轮合成矩阵所有者裁决2026-11-15)限定现有 I5 TCP variant、30 秒逻辑窗与 21 样本。断链命中与禁止误发有离线结果 | 未接受整体修订，未执行真实 TCP 矩阵 |
| Go 验证工具 | [I1–I5-I](../testing/README.md#合成实施与运行边界)分批验证算法、帧、持久路径、场景、证据及受控进程逻辑 | I5-R 等待合格宿主与独立运行授权。退役专机及盘点材料仅作[历史证据](2026-12-paused-snapshot.md)，正式 768 MiB 上限不变 |
| Rust 产品 Node | [拥有者循环离线收尾](../testing/node-control-ingress.md#拥有者循环离线收尾2026-11-15)已由合成输入覆盖派发、撤销、迟到结果与关闭故障 | 真实逐跳传输、平台时间、资源硬限额、回收与安全接入按 [HW1/P0 证据对照](../testing/node-security-integration-acceptance.md#i5-与-p0-证据对照2026-11-15)单独判断 |
| 正式 SW-V1/V2/V3 | V1/V2 的合成不透明载荷与 V3 的真实候选安全验证分开 | 尚未执行。安全、环境、资源与授权按对应合同逐项核对。以 HW1 证据申请复用时须逐条对照并获评审接受 |

## 已有工具的离线验证

下列命令保留为开发和 CI 参考，暂停期不据此运行。PR 检查固定 Go 1.26.10。本地使用符合 `tools/t0/go.mod` 的已安装版本，记录实际版本；需要复现 CI 工具链时使用相同补丁版本。

```bash
cd tools/t0
GOENV=off GOTOOLCHAIN=local GOWORK=off GOPROXY=off GOSUMDB=off GOVCS='*:off' \
  go test -mod=readonly -count=1 -timeout=3m ./...
```

测试覆盖重试、持久恢复和证据校验，以及 `sw-v0-harness` 中使用合成数据的命令逻辑。I5 的 Docker 调用由 fixture 代替，真实 shell 入口仅以无工具 PATH 验证停止路径；受控子进程与写入限于测试夹具和 Go 缓存。没有测试文件的命令包只完成编译。该入口的结论限于本地 Go 回归，正式网络、Docker 与 CLI 全流程另走各自验收入口。

实施流水及失败记录见[状态与历史索引](README.md)，CI 覆盖范围见[仓库治理](../governance/repository-governance.md#已有工具的质量入口演进)。

## 授权与停止线

- 文档评审和只读盘点不授权修改代码、安装依赖或运行容器；
- 修改测试实现需要明确范围；运行容器前再次说明命令、目标、副作用、时长和清理；
- 依赖安装、VM 启动、系统网络、`NET_ADMIN`、射频、硬件、真实密钥和外部状态分别授权；
- 任一设计缺失会影响安全、兼容、数据或结论时，停止实现并回到相应决策门；
- `SW-G2` 未完成前，OpenMLS 0.9.0 当前基线不再重跑或进入 Phase B；mls-rs 单元 D 保留正式历史 `STOP`，D2 对 A2/A3 固定的同一 94-package 图已形成 Phase A `PASS`。[许可证/NOTICE 与非实现者复核包](../testing/sw-g2-mls-rs-license-notice-review.md)已记录 R1/R1b、R1c-R 与 R1d-L 结果；当前分别处置 debug_tree 上游澄清与 r-efi 独立法律评审，不能继续按“R1 未执行”推进。新证据轨完整通过后才恢复 R2 前置，由所有者指定合格非实现者复核。任何补证/R2、D2 重跑、Phase B、进一步 gate 变化、依赖/provider/source 变化均须另行精确授权，不得复用 OpenMLS lockfile/cache 或相邻授权，也不得由 `SW-V0 PASS` 推导重跑或授权 `SW-V3`。
