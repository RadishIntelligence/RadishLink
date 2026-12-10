# RadishLink 当前状态

规划复核：2026-12-08（继续等待 HW1 到货，恢复后的通用软件开发使用 Mac）

规划导航整理：2026-11-01。[能力地图](../topics.md)连接原工作包、实施切片与验收；导航整理不改变产品或实验结果，11 月 2 日接续见[当前优先级](#当前优先级)。

## 当前阶段

**项目暂停。** 所有者决定等 HW1 硬件到货后再恢复。三台板卡按同批到货的预期安排，实际 PCB 版号在恢复后逐台核对，同时核对 B 节点 USB 网卡。等待期间释放本项目的开发窗口；没有新实物或交付证据时，离线矩阵保持现状。由所有者通知恢复后，对照 [HW1 到货验收条件](../hardware/hw1-hw-g1-review.md#上板验收条件)逐台核对，决定接受、改选或继续等待。接受后按 HW-G3 确定写卡、上电和台架执行范围。

项目处于 `D0：产品定义、法规预检与三节点 POC 准备`。已有消息语义、确定性验证设计、harness 和密码候选依赖检查；尚无已验证的产品 E2EE 闭环、实体 Linux 台架、HaLow 距离或媒体能力。

本页只保存当前结论、关键风险、下一项决策与停止线。历史 run、hash、失败时间线和当时授权见[2026-09-03 状态与批次快照](2026-09-03-progress.md)及对应测试专题；I1 算法、I2 有界读写与 I3 合成持久路径均完成离线验证，不重判历史结果，不代表重新执行正式实验或复核远程配置。

I1–I5-I 已提交并通过有限离线验证；容量核验和受限双构建 helper 尚未接入运行入口，真实环境与 daemon 隔离未完成，整批预算仍为 768 MiB。2026-10-06 宿主结果回收与有效 guest 盘点通过：Debian 13 ARM64、Landlock ABI 6，已查包和路径未发现 Go/Docker/containerd/runc；构建身份、克隆身份处理及四个容量域仍未准备。详见[实测结果](../testing/sw-g4-synthetic-i5-resource-isolation.md#宿主回收与第二次盘点实测结果2026-10-06)。

[环境准备评审包](../testing/sw-g4-synthetic-i5-environment-preparation.md)已细化官方工具候选、身份交接与完整容量关系；Docker 索引摘要一致但签名未验证，依赖闭包及宿主 backing/日志硬上限仍缺。启动事件、宿主输入源诊断和前置失败报告修复的历史证据保留在该专题。

2026-10-09 包表 stdout 专属 512 KiB 调整获准应用，随后[完整补充盘点和正常回收通过](../testing/sw-g4-synthetic-i5-environment-preparation.md#完整补充盘点与正常回收通过2026-10-09)：取得 1565 个包记录，确认 guest 已有 APT/dpkg/gpgv/sqv；swap 位于 `/dev/vda4`、约 2.584 GiB，采样未用，根/EFI 仍可写，Docker/containerd unit 及 policy-rc.d 不存在。最终结果 474110 bytes，仍低于原 512 KiB 上限；VM 正常停止、未强制关机，配置和全部 VM 状态一致。下一步基于完整基线收敛验签、安装差量与系统盘/swap/宿主写入硬边界；本次不代表这些门已通过。七个 VM 相关单次包及一次宿主观察均已消费，I5-R 继续禁止。

2026-11-14，I5 专机 `RadishLink-I5-Debian13-ARM64` 已退役。UTM 列表已移除该专机，`.utm` 包已移入废纸篓，历史记录和宿主盘点证据原位保留。项目恢复后，通用软件开发、可在宿主执行的构建和测试使用本机 macOS。只有节点内核、驱动、BSP、硬件台架或隔离实验所需的行为才进入对应嵌入式 Linux、实板或合格来宾环境。额外 Linux / Windows 宿主兼容留到功能完善、准备正式发布并转入长期维护时集中处理。正式 I5-R 仍等待满足[宿主资源与写入隔离要求](../testing/sw-g4-synthetic-i5-linux-host-assessment.md#最低条件能力要求与容量筛选分开)的环境。

开发只用本机 macOS，优先完成当前可做的功能。本机不再提供 Windows / Linux UTM 虚拟机，待相应机器到位后再做原生兼容验收。特殊验证可用 Docker，移动端可复用本机已有的 Android / iOS 模拟器。每轮先检查可用空间，结束或中止后清理本轮容器、测试卷、绑定挂载目录中的测试数据，以及模拟器里的测试应用、数据和临时文件。保留共享卷、宿主原文件和已有模拟器。

## 已确定的产品与工程基线

- 项目名 `RadishLink`，标语 `无网亦可达`；正式设备同时具备终端与中继能力，中继启用受电量、温度、用户策略和网络状态约束。
- 设备必须独立完成联系人选择、文字收发、按键通话和基本状态查看；手机是附近伴侣，不是运行前提。
- 主系统为嵌入式 Linux；ESP32-S3 只作为交互、电源、唤醒等辅助域候选。
- 长距承载首选评估 Wi-Fi HaLow，近距使用独立 2.4 GHz Wi-Fi/BLE；无线承载与覆盖层分离，不冻结量产器件、监管域或路由实现。
- 应用 E2EE 与逐跳保护分层，中继不得获得内容明文；三节点是中继验证的最低规模，替代路径恢复另需可用的替代链路。
- 产品阶段保留 `D0/P0/P1/P2/E0`；首台文字/语音 E0 不以 P2 为前置。2026-10-09 所有者已选择 Node 持有身份、会话与受保护历史，手机为可断开的已授权界面；具体安全机制和 SW-G2 仍未通过，见[项目执行计划](project-execution-plan.md)。
- 首期为 3–5 人熟人小队入场前配对，交换短文字、状态与按键通话；一次白天 6–8 小时活动、当天可充电，首台允许背包携带，均为设计目标。2026-10-24 按所有者授权采用[使用量与携带规划值](../product-definition.md#使用量与携带规划基线2026-10-24)，不是实测或正式 profile 参数。首期地区为上海。整套目标 2000–3000 元、累计硬上限 3000 元。无可复用设备，累计支出基线 0 元。首轮完整三节点暂缓功率计，已给价小计 1824 元，评审上限 2000 元。实际到手额与合法无线配置待确认。见[HW1 预算复核](../hardware/poc-purchase-list.md#hw1-决策成本复核2026-11-15)。
- 硬件按三台 Linux 有线台架、单台交互 Demo 顺序推进；无可复用设备，优先评估 Radxa ZERO 3E 2GB 全新增方案，未冻结或采购。许可证先评审所有者控制的 Linux ARM64 合成实验且暂不对他人交付，优先推进固定 mls-rs 0.56.0；两包处置与未来渠道仍须分别评审。
- 原创内容采用根目录 `LICENSE` 的 `RadishLink Source-Available License 1.0`，不是开放源码许可证。
- 串行普通开发在 `dev`，`master` 为默认稳定主线；主题分支与 PR 适用条件见[仓库治理](../governance/repository-governance.md)。2026-11-15 公开仓库迁至 [RadishIntelligence/RadishLink](https://github.com/RadishIntelligence/RadishLink)。迁移后复核了[分支保护与合并选项](../../.github/rulesets/README.md#radishlink-远程实例状态)，私密漏洞报告保持启用。同日恢复迁移前的管理员 PR 内绕过、Secret Scanning 和 Push Protection，三项均通过 API 回读核对。

## 各证据轨状态

| 证据轨 / gate | 当前结论 | 后续缺口与正式记录 |
| --- | --- | --- |
| `PLAN-G0 / SW-G0 / SW-G1` | 已接受计划、术语和消息交付语义 | [执行计划](project-execution-plan.md)、[软件计划](d0-t0-p0-plan.md)、[消息语义](../protocol/message-delivery-semantics.md) |
| `SW-G3` | 1.0 设计已接受。首轮五用例采用现有 I5 TCP variant、30 秒逻辑窗与 21 样本，BC 同批命中及关 gate 误发判定已完成离线验证。整体修订仍待评审，Node 证据寿命按 ADR 0005 D10 的有限接受范围 | [首轮裁决与离线证据](../testing/sw-g3-revision-2-review.md#首轮合成矩阵所有者裁决2026-11-15)；正式 TCP、进程回收及其资源证据继续等待 I5-R 前置 |
| `SW-G4 / SW-V0` | 已完成；四个 canonical profile 各三次通过且归一化一致 | 只证明 harness；[正式记录](../testing/sw-g4-sw-v0-harness-authorization.md)不授权重跑或扩展 |
| 后续 `SW-G4 / I1` | 有限范围已接受，离线算法实施与验证通过 | [I1 记录](../testing/sw-g4-synthetic-i1-plan.md)覆盖重试与长度边界；全量回归先受沙盒缓存权限阻断，获准同命令复验通过；无正式场景结果 |
| 后续 `SW-G4 / I2` | 有限范围已接受，实施与离线验证通过 | [I2 记录](../testing/sw-g4-synthetic-i2-plan.md)覆盖显式限额、V0 兼容和短写拒绝；全量 vet/test 首次受缓存权限阻断，同命令获准复验通过；[队列/事务接入](../architecture/minimal-text-slice.md#队列与事务的接入设计)仍为候选 |
| 后续 `SW-G4 / I3` | 有限范围已接受，十文件实施与离线验证通过 | [I3 记录](../testing/sw-g4-synthetic-i3-plan.md)覆盖合成 envelope/store v1、四消息资源、完整持久路径、事务错误与进程重开；全量 vet/test 首次缓存权限失败，同命令获准复验通过；不等于真实安全或正式场景 |
| 后续 `SW-G4 / I4` | 有限范围已接受，实施与离线验证通过 | [I4 记录](../testing/sw-g4-synthetic-i4-plan.md)覆盖观测/证据合同、五 profile 七子用例共 21 个独立样本及三次比较、事实篡改拒绝；全量 vet/test 通过，不是正式 SW-V1/V2 结果 |
| 后续 `SW-G4 / I5` | I5-I 有限范围已接受，实施与离线验收通过；I5-R 未执行且入口停止 | [I5 方案](../testing/sw-g4-synthetic-i5-plan.md)覆盖控制/节点/监督器与 V3 证据；[资源隔离补充设计](../testing/sw-g4-synthetic-i5-resource-isolation.md)保留 768 MiB，证据计费、容量探测和受限双构建 helper 离线通过；运行接入、daemon 隔离与真实环境验收未完成，实际 TCP 三容器矩阵未运行 |
| `SW-EXP-001` | Docker/Ethernet 合成载荷探索成立 | 不是正式消息实现、E2EE 或 P0 验收 |
| OpenMLS `0.8.1` | Phase A `STOP`：advisory 与许可证门 | [历史授权与结果](../testing/sw-g2-openmls-spike-authorization.md)，Phase B 禁止 |
| OpenMLS `0.9.0` | 单元 E：固定 264-package 图 Phase A `STOP` | 独立 audit 未发现 vulnerability，但有 unmaintained 信息项；当前门拒绝三个 MPL-2.0 crate；[正式记录](../testing/sw-g2-openmls-0.9-phase-a-authorization.md) |
| mls-rs `0.56.0` | D2：同一固定 94-package 图 Phase A `PASS`；D 的旧 feature-gate `STOP` 保留 | [Phase A 记录](../testing/sw-g2-mls-rs-phase-a-authorization.md)；工具通过不等于分发义务或安全适配完成 |
| mls-rs 许可证证据 | R1/R1b 传输负向；R1c-R 为 `STOP/license-evidence`；R1d-L 为 `STOP/license-disposition` | [补证与复核包](../testing/sw-g2-mls-rs-license-notice-review.md)、[处置评审](../testing/sw-g2-mls-rs-license-disposition-review.md)；R2 前置未满足 |
| `SW-G2 / SW-V1..V3` | E2EE 决策未通过，后续正式场景未执行 | [决策包](../security/e2ee-sw-g2-decision-package.md)；没有已验证 E2EE 或产品软件闭环 |
| `HW` | 仍处于 `HW-G0`。首轮上限 2000 元，后续预留 1000 元。固定镜像验签、静态核对和 BSP 来源复核已完成，Mac 串口路径已整理。HW-G1 待三台板卡及 USB 网卡的交付证据和评审裁决 | [成本复核](../hardware/poc-purchase-list.md#hw1-决策成本复核2026-11-15)、[设备与 BSP 预检评审](../hardware/hw1-hw-g1-review.md) |
| `RF` | 上海地区输入已确认，SKU/配置与法规结论未关闭，保持 `RF-R0` | [法规预检](../regulatory/radio-compliance.md)，采购与发射暂停 |

mls-rs 当前实质缺口：R1c-R 已为 9 个 mls-rs package 取得 Apache-2.0/MIT 正文；`debug_tree 0.4.0` 缺绑定固定源码的 MIT notice/holder，`r-efi 6.0.0` 的 `AUTHORS` 含完整 MIT 正文与归属，但缺另两项声明 alternative 的完整正文。前者的 R1d-U-P/I 已完成澄清设计及离线 helper，公开发送 X 与只读收集 R 均未执行；后者等待独立法律评审后再分流。这是证据和处置缺口，不是许可证不存在、违法或候选淘汰结论。

## 当前优先级

下列顺序供项目恢复后接续。

2026-11-10 所有者确认按“先解除真实台架阻塞，再恢复接线”收口。**下一交付是可作出接受、改选或暂停决定的三节点有线台架准备包**；不以新增离线组件数量衡量阶段推进。详细职责和关闭依据见[近期工作包](project-execution-plan.md#近期工作包与决策顺序)。

| 顺位 | 必须完成的任务 | 必要阻塞 / 退出结果 |
| --- | --- | --- |
| 1 | HW1 完整三节点预算与镜像/BSP 可执行性决定 | 下一批收齐三台同 PCB 版的交付证据，以及 USB 网卡批次与 VID/PID 证据。若网卡只能到货枚举，由评审者裁决退换风险，并确认固定 BSP 的隔离台架用途。Mac 驱动绑定与回环属于 HW-G3 执行前置，订单差额留到采购评审。[交付与裁决清单](../hardware/hw1-hw-g1-review.md#下一批交付与裁决2026-11-15) |
| 2 | SW-G2 固定候选的有限处置批次 | [两包评审交接](../security/e2ee-sw-g2-decision-package.md#许可证评审交接准备2026-11-15)已备，固定输入与本地预检已复核。待 `debug_tree` 公开账号及逐字预审、`r-efi` 独立法律评审者及交接范围。R2 和 Phase B 仍待原前置 |
| 3 | 拥有者循环的一个离线收尾批次（已完成） | 合成输入已覆盖任务派发、结果唤醒、满额停机和迟到结果归还，并核对旧实例、事务隔离和 Join 失败。详见[离线验收](../testing/node-control-ingress.md#拥有者循环离线收尾2026-11-15) |
| 4 | 条件具备后接通最小真实文字链 | 可用 HW1、固定逐跳适配层、安全候选、可信时间及硬资源/时限/关闭证据齐备后，接真实解析、签验、工作池和传输；A→B→C 与 B 不可解密分别留证 |

阶段出口按[路线图](../roadmap.md)：D0 关闭可执行的无射频实验设计；P0 仍需真实三节点加密文字、恢复、最小设备交互与本地访问。纯有线开发可按自身前置推进，无线采购、发射和 E0 仍遵循对应条件。**项目仍在 D0，SW-G2 待通过，整套累计硬上限 3000 元。**

后置：无资源变化的 I5 实现/重复盘点、语音/视频/附件、通用调度与恢复扩展、量产硬件、分发包装及额外平台矩阵。[I5 与 P0/HW1 证据对照](../testing/node-security-integration-acceptance.md#i5-与-p0-证据对照2026-11-15)已整理。HW1 实体取证、实际安全验收及 I5-R 宿主与运行证据仍待对应前置，正式义务沿原合同复核。

停止扩张：台架、安全候选或宿主仍无可行路径时，保留明确等待项；上述离线收尾完成后不自动派生新批次。新增任务仅限直接阻塞这次交付的正确性、安全、数据保全或可执行性问题。下一轮执行另按具体范围授权。

### 既有证据与停止线

11 月 8 日的全部提交与代码核对集中在[日终回顾](2026-11-08-progress.md)。该回顾的“接下来的事项”保留当日语境，当前顺位以上表为准。

2026-10-28 的 D15/D16 与 D17 同 boot 实现及当时证据保留于[当天回顾](2026-10-28-progress.md)。2026-11-02 完成 owner 锁生命周期修复、D18/schema v9 时钟域、候选分页和同步离线拥有者周期，见[当天回顾](2026-11-02-progress.md)。2026-11-08 的单次交接、通道实例绑定、晚到逐跳 ACK 终结及待发 ACK 描述符离线实现已本地提交为 `494c671`、`5f4f9a7`、`89815e5` 和 `ed0c8e2`，见[外发验收](../testing/node-outbound-scheduling.md#待发-ack-描述符离线接续2026-11-08)。

本机已复现的继承锁窗口得到针对性修复，历史个例不补造逐次归因，Linux/真实环境仍未验证。v9 先隔离旧域再建立空新活动，旧权限不恢复；每域计费但总额不增加，归档满额拒绝。周期仅处理调用者已捕获/核验的内部输入，成功提交后推进位置；候选、Store 提交修订、政策修订和发送交接不能互相替代，不构成真实运行或安全门通过。

[帧边界与 G0 输入准备](../testing/node-framing-and-graph-inputs.md)仅覆盖 4 邻居/64 KiB/10 秒组装及 7957-byte 可复现审阅包。framing 未接入 transport/Service；D15/D16 内部持久字段已实施，业务身份与活动/撤销已在内部事务关联；共享外发/轮转及 kind 2/3 入站限速/有界等待已完成内部接线，当前域/活动的候选分页与同步离线拥有者周期已完成；真实输入路由/验证工作池、传输公平与输出交接、可信 boot/UTC 与真实配对/签验仍缺，严格 CBOR/MLS 未接入。D18 只开放内部合成边界，没有 Service/CLI 恢复命令；[新图 G1/G2](../testing/node-security-graph-review-package.md)缺真实硬资源、网络和进程监督证据，未执行。许可证/R2、Phase B、可信平台和真实运行停止线不变。

Store 已按实例实现两步关闭，并离线接入帧组装、读取额度、就绪轮转与下游预留。关闭中撤下帧槽并拒绝原实例续写，已派发租约及登记分别等归还与关闭确认。真实传输、严格解码及工作池仍待各自前置。见 [两步关闭离线验收](../testing/node-control-ingress.md#实例两步关闭离线验收2026-11-08)和[有界入站离线验收](../testing/node-framing-and-graph-inputs.md#有界入站离线验收2026-11-08)。

入站已准备 34 个字节向量，并使用合成解码结果验收拥有者分流，提交为 `bb22380`。数据及回执按各自可用字节同步借用原帧，退出与报告沿用 16 槽，逐跳 ACK 复核原实例后进入既有终结槽。候选解析、签验与实际工作池仍待前置。见 [字节向量与离线分流验收](../testing/node-framing-and-graph-inputs.md#入站字节向量与离线分流2026-11-08)。

入站与外发已离线共用运行期时钟下限，提交为 `f43895e`。控制帧按解码后的可信采样进入原限速队列，排队只改内存。验签结果由原事务同时提交控制责任与适用的时钟。见 [时钟衔接验收](../testing/node-control-ingress.md#入站时钟与控制限速衔接2026-11-08)。

控制验证的离线派发在每个原租约内预留独立的结果位置，提交为 `dc39ce3`。满额时仍可归还，关闭后迟到结果按原实例释放租约。缺结果的租约等 worker Join 成功再收回。见 [派发与归还验收](../testing/node-control-ingress.md#验证派发与结果归还2026-11-08)。

11 月 8 日所有者选择 HW1 首轮按完整三节点准备并优先评审 Armbian。该轮记录保留当时的 1000 元上限比较与固定镜像元数据，当前预算与下一步以上表为准。见[预算取舍](../hardware/poc-purchase-list.md#hw1-预算取舍2026-11-08)和[首轮评审记录](../hardware/hardware-validation-plan.md#首轮范围与镜像信任评审2026-11-08)。

2026-10-18 已完成 RPC/宿主生命周期、初始化与容量评审、合成暂存收尾、执行合同纯校验、原生初始化和 P/N/S/W 生命周期的离线实现，最新实现提交为 `fa48743`。完整提交清单、代码/文档核对与[接下来的事项](2026-10-18-progress.md#接下来的事项)见当天回顾。宿主保守 897 秒/绝对 900 秒、guest 540 秒不变；真实 FD loader、来源/物理边界及运行授权仍缺，离线结果不证明 Linux/UTM 实测通过。

宿主决策与预算设计已提交为 `40520ae`。所有者选择 A：保留完整写入合同、优先已有 Linux 资源、暂不新增采购，并确认目前只有已记录的 Mac/UTM；[路线 A 评估](../testing/sw-g4-synthetic-i5-linux-host-assessment.md)判定暂无合格宿主。完整准备候选为 3608 MiB（424 + 3184），只适用于复用既有 Linux 基线、不重装/整盘迁移，尚未证明够用或获执行批准；正式 I5 768 MiB 不变。资源事实不变时不重复盘点或扩大实现，全部真实入口继续 STOP。

以下按原工作包保留 11 月 8 日的实现、缺口与恢复条件，不表示当前优先级；当前顺位见本节上表，关闭标准见[项目执行计划](project-execution-plan.md#近期工作包与决策顺序)：

1. Node 既有实现。独立停止与拥有者收束已提交为 `1eeff29`，[资源账本](../architecture/node-owner-resource-ledger.md)为 `a02794a`，[有界输入评审稿](../architecture/node-bounded-ingress.md)为 `c6e83ef`，T-B 接纳为 `5f08898`，T-B ACK 恢复为 `6534399`，T-C ACK 恢复为 `d55671d`。[控制对象 ACK 恢复](../testing/node-outbound-scheduling.md#控制对象-ack-来源持久化与恢复2026-11-08)已接入 v10。合格的新接纳保存原上游，旧对象迁移后来源留空。有线接入评审为 `61dcb75`，46 项既有离线测试通过；[依赖与接线准入评审](../architecture/node-bounded-ingress.md#有线传输依赖候选)为 `fabdec6`。候选锁解析包及本机合成探针为 `d94ca22`。[Linux 宿主筛选](../testing/node-wired-graph-resolution.md#linux-宿主筛选与验收顺序)已列明写入域、独立监督和出站的验收顺序，当前尚无已登记的可用原生 Linux 宿主，候选锁待环境验证。真实接线还需合格台架上的可信时间、资源、时限和关闭证据。工作池、可信平台、许可证/R2/Phase B 和新图门保持，长期归档仍满额拒绝。
2. [SW-G2 首份评审材料](../security/e2ee-sw-g2-decision-package.md#首份评审材料及复制边界2026-11-08)已固定仓库内的输入、摘要与复制边界，第三方材料仍留原处。下一步由所有者分别落实 `debug_tree` 已冻结澄清请求的公开账号与逐字预审，以及 `r-efi` 独立法律评审者和具体材料范围。专业意见、新证据与实际产物的复制/留存清单未完成，R2 与 Phase B 继续停止。
3. [Node 安全接入与 Linux ARM64 验收准备](../testing/node-security-integration-acceptance.md)已覆盖 T-C/T-D 提交两侧退出的合成恢复核对，并明确首次信任、签验、撤销、联合事务和接线用例。实际安全用例未执行；下一次接线评审须补可用 HW1、固定逐跳适配层、可信时间和硬资源/时限/关闭证据。继续区分 HW1 与 I5 宿主资源门。
4. I5 后续先满足[路线 A 宿主资源门](../testing/sw-g4-synthetic-i5-linux-host-assessment.md)，不把当前 Mac/UTM 改名或增加 guest 配额当作达标。资源条件变化后复核完整准备预算、真实输入与可信基座，冻结真实 FD loader、非 UTM 控制面和新版执行合同，再另行授权实现、原生环境验收及验签/APT。安装、冷构建、daemon/store 计费和正式 21 样本 I5-R 仍各有前置；不直接创建满额四盘后安装，不在域外先构建。V0 历史合同与 SW-G2 安全门不变。
5. [T0 离线测试](../governance/repository-governance.md#已有工具的质量入口演进)和[实验前置脚本检查](../governance/repository-governance.md#实验前置脚本的离线检查)已接入 PR workflow 并汇入 `Candidate Quality`，覆盖 Node G0 固定输入、I5 资源自测和相关 shell 语法。迁移后在 `dev` [手动调度 PR Checks](https://github.com/RadishIntelligence/RadishLink/actions/runs/43704563195)，三个检查与聚合 job 均通过。后续按实际需求维护重复实验职责，并继续推进全新增硬件及能量/体积/成本预算。

## 关键风险

- **上海合规与预算可行性待确认**。首轮三节点暂缓功率计后仍比原上限多 824 元，后续增量也须计入整套预算。上海合法无线配置待核对。MM8108 覆盖范围与国外支持地区不能推导上海合法配置，地区问题可能改变承载路线。
- **安全适配未证明**：依赖图通过不能证明离线建组、分区并发、撤销传播、崩溃原子性或中继清理证明可实现；mls-rs 完整第三方安全审计缺口仍在。
- **安全与交互机制未冻结**：Node/手机职责已选定，首次信任、撤销与 COSE 已有 D11—D14 已接受设计基线但未实现；真实事务与严格解析资源仍待证明。覆盖层 hop 不自动等于物理 hop，未来手机独立端点也不自动继承 Node 会话。
- **工程样机预算缺少实测**：Linux、双无线、常开中继和媒体共同影响电池、温度、体积与成本；开发板和 PHY 峰值不能替代产品数据。
- **验证和维护成本偏重**：`SW-EXP-001` 不能继承为产品协议；已有脚本重复和长文件需要在后续相关实施中收敛。当前仓库 PR 检查覆盖卫生、T0 离线 Go 测试与实验前置脚本检查，Node 回归和正式场景仍有各自入口。
- **I5-R 运行前资源边界未关闭**：Go cache/temp、bootstrap 和 Docker builder/daemon 写入不能靠 artifact 采样约束；证据/诊断已有写前计费，容量探测与构建持续检查仅完成 helper 离线验证；实际接入、daemon/store 阶段预留及控制请求阻塞期间检查仍待实施。入口保持停止；五部分合计 768 MiB 已无域外开销余量，实际 guest 设备须在各域完整额度内为有硬上限的 backing/环境写入留空间。退役前的补充盘点确认专机系统盘 `/dev/vda4` 有约 2.584 GiB swap（采样 used=0），宿主以可写 QCOW2 承载系统盘；当时两者均无完整额度归属。后续环境仍须验证容量可行性和超限写入拒绝。

## 当前停止线

- 既有七个 VM 相关单次操作包及一次宿主观察均已结束并消费，不能继承为再次启动/重跑授权。最新一次正常关机，不消除此前强制停止后的系统盘完整性未检查这一缺口。I5 shell preflight/run 与直接 Go synthetic-run 均因缺少整批资源隔离而停止；不绕过停止检查、先在域外构建或自动调整共享 daemon。环境准备需另行精确授权，离线拒绝回归不构成资源修复完成或 I5-R 放行。
- 不采购 HaLow、不射频发射、不做量产 PCB；Node 基线按 ADR 0004、安全接入方向按 ADR 0005 接受；精确协议设计按 ADR 0006/0007 的接受范围执行，实际密码实现、新依赖完整图和硬件选择未放行；`HW-G2` 前不采购，`HW-G3` 前不刷写或启动实体台架，无线操作另受 `RF-R*` 约束。
- OpenMLS 两个固定图的 Phase B 禁止；mls-rs D2 的 `PASS` 不授权 Phase B。许可证证据轨和 R2 未完成，`SW-G2` 未通过。
- 不自动第四次运行 R1、不扩展 selector、不补写或重判 R1c evidence、不改 gate/allowlist/advisory ignore、版本、provider、source 或 lockfile；新证据与策略变更须另行明确范围。
- `debug_tree` X/R 继续遵循[已冻结的精确澄清合同](../testing/sw-g2-mls-rs-debug-tree-upstream-clarification-plan.md)。公开账号和逐字消息须预审；发送、收集、回复接受性分别按合同处理，不自动监控、追问、编辑或关闭 Issue。
- `r-efi` 的 MIT alternative 须独立法律评审；R1d-L 不能替代 R2。R2 仅在新证据轨有效完整通过后，由所有者指定符合条件的复核者执行。
- 既有 `SW-V0`、审计 bundle、D2 和其他实验运行的单次授权不延续；不重跑、扩展 profile/schema、安装密码依赖或清理旧 evidence/cache。
- I1/I2/I3/I4 的有限离线实施均已完成；I4 只增加 offline-i3 variant 的有限 profile/evidence schema 2 与观测接口，不构成网络运行、完整矩阵、安全适配或外部写入授权；无射频证据与地区法规分别关门。

## 验证入口与结论边界

默认文档/仓库检查：

```bash
./scripts/check-repo.sh
git diff --check
```

已有 Go 工具的离线单元测试方法见[软件工作计划](d0-t0-p0-plan.md)。单元测试与仓库卫生通过只覆盖对应代码和文本，不代表 harness 的正式 Docker run 或产品验收。

探索性 `./scripts/run-t0-three-node.sh` 与正式 harness `./scripts/run-sw-v0-harness.sh run` 都不是默认重跑入口。前者的历史 `T0 PASS` 仅对应未加密合成探针，后者只验证 topology、fault hit、clock 与 evidence；均不证明 P0、HaLow、E2EE、距离、媒体、功耗或法规能力。
