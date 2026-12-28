# 验证方案、运行合同与证据

[当前状态与执行限制](../status/current.md) · [工作包与证据依赖](../status/project-execution-plan.md) · [专题地图](../topics.md)

## 产品与实板验收

- [Node 安全接入、Linux ARM64 与 HW1/P0 证据对照](node-security-integration-acceptance.md)
- [硬件台架与单节点交互](../hardware/hardware-validation-plan.md)
- [外场、距离与分项通过条件](field-validation-plan.md)

## Node 离线实施与故障记录

- [服务与事务基础](node-service-foundation.md) · [运行可靠性与锁诊断](node-service-reliability.md)
- [证明生命周期](node-receipt-lifecycle.md) · [业务政策](node-business-policy.md)
- [数据持久化与时间](node-data-persistence.md) · [控制持久化与预算](node-control-persistence.md)
- [活动生命周期与跨 boot 隔离](node-activity-lifecycle.md)
- [共享外发与 ACK 来源恢复](node-outbound-scheduling.md) · [控制入站与拥有者循环](node-control-ingress.md)
- [帧边界与依赖图输入](node-framing-and-graph-inputs.md) · [有线传输候选锁评审](node-wired-graph-resolution.md)

## 候选与许可评审

- [SW-G2 决策包](../security/e2ee-sw-g2-decision-package.md)
- [mls-rs 静态门](sw-g2-mls-rs-spike-authorization.md) · [固定图 Phase A](sw-g2-mls-rs-phase-a-authorization.md)
- [许可证与 NOTICE 补证](sw-g2-mls-rs-license-notice-review.md) · [独立处置评审](sw-g2-mls-rs-license-disposition-review.md)
- [OpenMLS 0.8.1 历史合同与结果](sw-g2-openmls-spike-authorization.md)
- [OpenMLS 0.9.0 历史合同](sw-g2-openmls-0.9-spike-authorization.md) · [Phase A 记录](sw-g2-openmls-0.9-phase-a-authorization.md)

## 验证设计与历史运行

- [三节点探索性探针](t0-p0-software-validation.md)
- [SW-G3 确定性设计](sw-g3-deterministic-validation-design.md) · [修订 2 与首轮五用例评审](sw-g3-revision-2-review.md)
- [SW-G4 / SW-V0 harness 原授权与结果](sw-g4-sw-v0-harness-authorization.md)

## 合成实施与运行边界

- [I1 重试与长度](sw-g4-synthetic-i1-plan.md) · [I2 有界读写](sw-g4-synthetic-i2-plan.md)
- [I3 持久路径](sw-g4-synthetic-i3-plan.md) · [I4 场景与证据](sw-g4-synthetic-i4-plan.md)
- [I5-I 与 I5-R 原合同](#工具读取的固定原件) · [整批资源隔离](sw-g4-synthetic-i5-resource-isolation.md)
- [路线 A 宿主资格](sw-g4-synthetic-i5-linux-host-assessment.md) · [FD loader 裁决](sw-g4-synthetic-i5-host-loader-decision.md)
- [原生执行合同](sw-g4-synthetic-i5-execution-contract.md) · [宿主写入与生命周期](sw-g4-synthetic-i5-host-delivery.md)

## 已退役专机的历史材料

- [原环境准备与盘点](sw-g4-synthetic-i5-environment-preparation.md) · [可行性记录](sw-g4-synthetic-i5-environment-feasibility.md)
- [原生初始化离线记录](sw-g4-synthetic-i5-native-initialization.md) · [专机退役与开发宿主分工](../status/2026-12-paused-snapshot.md)

## 工具读取的固定原件

- [debug_tree 上游澄清计划](sw-g2-mls-rs-debug-tree-upstream-clarification-plan.md) · [固定提交与原件核对](../../scripts/run-sw-g2-mls-rs-license-upstream-clarification.py)
- [I5 三进程合成验证计划](sw-g4-synthetic-i5-plan.md) · [计划全文摘要](../../tools/t0/cmd/sw-v0-harness/process_runtime.go)
- [Node 安全新图评审包](node-security-graph-review-package.md) · [两个 TOML 块及摘要](../../scripts/node_security_graph_inputs.py)
