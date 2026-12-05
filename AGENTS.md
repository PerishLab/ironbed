# Ironbed

工作开始时及交付或关闭 Issue 前，均须阅读规范的 [PerishLab delivery governance](https://github.com/PerishLab/.github/blob/main/GOVERNANCE.md)。该文件拥有组织级 Issue、拉取请求与验收政策；本文件只保留本仓章程与硬约束，禁止复写组织法源。

## Question

Ironbed 是面向域内能力的独立开放执行试验台：将待测装置挂到已知良好的机架上施压与度量，卸下后再复用机架。机架从不决定工作为何存在，也不解释结果对另一产品意味着什么。核心问题是在控制面给出一次已授权、不可变的 attempt（带 lease）且基础设施供给执行 seat 之后，完成 materialize → execute → observe → finalize → scrub，并交出有序证据、不可变工件与唯一终态收据，使 seat 回到可复用的洁净态。

## Responsibility

- **闭包边界**：Ironbed 始于控制面交付一次已授权不可变 attempt（带 lease）与基础设施供给的执行 seat；终于上报有序证据、不可变工件与唯一终态收据，且 seat 已 scrub 至可复用洁净态。
- **`crates/proto`**：可独立发布的传输无关边界契约；不含网络、存储、调度、执行器或 Codehull 模型。
- **`crates/runner`**：可执行试验台；解释计划、精确物化源、监督进程树、超时与取消、临时能力移除、有序日志与证据、有界工件传输、attempt 局部恢复、清理、可复用 seat 核验，以及执行边界兼容性；经 `plumb::identity!("IRONBED")` 承载发布身份区。
- **仓库与发布形态**：Day 0 将 proto 与 runner 置于同一仓库与发布列车（`codehull -> ironbed-proto <- ironbed`）；`plumb.toml` 声明产品 `ironbed`、权威、二进制 `ironbed`（三目标）与 perish 注册表上的 `ironbed-proto`；`runseal.toml` / `.runseal/resources` 仅承载环境型仓库本地 profile。独立 proto 仓仅在独立兼容、消费者或修订压力成立时挣得。

## Invariants

### 闭包与所有权

- Ironbed 拥有执行语义、局部恢复、观测、清理，以及表达该边界所需协议；不拥有仓库或 actor 真相、身份与能力签发、全局调度或重试、持久 Run 投影、机队容量、主机/镜像生命周期，或下游工件含义。不确定的外部效应永不被静默重放。
- 私有 v0 排练形状是可执行压力，不是公开协议承诺；稳定契约仅由另一实现、语言、发布节奏、兼容窗口或修订权威挣得。每个公开模型元素必须闭合可枚举的消费者场景；当前私有形状保留 Hardrig 交付、host/container/VM seat 复用、实时取消、provider 丢失与精确发布工件的压力，但不把 provider 特有细节抬升进协议。

### Provider 与 seat 边界

- Seat 是强制执行的 provider 边界，不是机器句柄。Provider 声明并证明 substrate、镜像、身份、隔离、资源授予、网络可达、前置条件、lease fencing，以及 runner 丢失后的清理。Ironbed 仅比对可独立观测的表面事实，并只报告它能证明的内容。
- Provider 将绝对私有 seat 描述符与 attempt 分开传递：命名一个不透明 generation 以及显式只读、私有与临时授予；attempt 按 ID 引用授予。Ironbed 核验程序与工作目录被覆盖，但不声称已证明 provider 的挂载、身份、网络或源断言。
- Generation 无时钟或序语义：它把 provider 清理绑定到精确退役的 offer，替换必须使用另一值。消费者私有状态可在 seat 销毁后存活，且永不被解释为回滚或未刷写字节的持久性。
- 工件目标是独立的 provider 资源，不在进程授予列表中；Ironbed 仅在进程监督与直接进程 reap 之后打开它。主机排练为尽力而为；外围策略决定 provider 机制是否提供足够隔离。

### 监督、取消与证据

- 操作系统管道向证据写入器供给有界通道；stdout 与 stderr 共用一个保留字节上限。耗尽则终止进程组，保留每流偏移，报告已观测但丢弃的字节，且不在流之间发明全序。
- Unix 上每个子进程启动于新进程组；超时与 runner 侧中止向该组发信号。终态帧证明直接进程 reap 以及 Ironbed 发出的任何信号，不证明 provider 清理。
- 实时取消要求 Ironbed 保持存活、终止子进程组、排空输出、reap 直接进程并发出 `cancelled` 终态帧。Unix 信号与 provider 建立的字节流是启动传输，不是 attempt 词汇。若 runner 自身丢失，则不存在终态帧；仅 provider 可证明 seat 销毁。

### 工件、恢复与拓扑

- Attempt 按稳定逻辑 ID 与一个可移植的新鲜 basename 请求有序单文件工件。Reap 之后，Ironbed 将每个源经独立字节上限流式传输、哈希、sync 暂存文件并发布且不替换；工件帧先于唯一 finished 帧。超时、取消、输出耗尽与正常退出共用此有界工件阶段。传输失败为终态且永不重放执行。目标在终态收据前保持 attempt 作用域；runner 丢失后，provider 丢弃整个未确认目标，而不从文件或部分帧推断完整性。
- 存活期间 Ironbed 拥有子进程恢复；丢失之后由 container、VM、cgroup 或等价 provider 边界关闭 seat。新的已授权 attempt 必须先观测保留的私有状态与任何不确定外部效应，再由控制面选择下一步。

### 源码与交付纪律

- 禁止直接提交 `main`；在主题分支工作，经 Concord Issue 驱动交付。产品词汇与法则留在本章程；仓库机制仍属 Plumb 修订权。未经明确操作员授权，不得部署、发布、创建凭据或变更实况 runner 机队。

## Non-goals

- 不拥有仓库事实、身份、权威、全局调度、重试决策、持久 run 真相、主机、虚拟机、镜像、机队容量或轮换。
- 不签发身份与能力、不持有持久 Run 投影、不管理主机/镜像生命周期，也不赋予下游工件含义。
- 不把私有 v0 排练形状宣称为公开协议；不把 provider 特有细节抬升为协议词汇。
- 不静默重放不确定的外部效应；不在 runner 丢失后伪造终态帧或从部分帧推断工件完整性。

## Authorities

- [plumb.toml](plumb.toml)：`[identity]` ns `ironbed`、座位与文件白名单、发布权威 `https://releases.ironbed.perish.uk`、二进制 `ironbed` 三目标与 cargo 附件 `ironbed-proto`。
- `.plumb/affirmed.toml`：根章程与 Plumb 规则的 affirm 摘要。
- [GOVERNANCE.md](https://github.com/PerishLab/.github/blob/main/GOVERNANCE.md)：组织级交付治理。
- 上游压力与 seat 复用语境来自 Hardrig 交付及 host/container/VM provider；控制面与基础设施供给 attempt/lease/seat，Ironbed 不取代它们。

### Gaps

- 稳定公开协议与独立 proto 仓尚未挣得；当前私有 v0 形状仅为可执行压力。
- 主机排练隔离强度由外围策略裁决；Ironbed 不声称已证明 provider 的挂载、身份、网络或源断言。
- Runner 丢失后的 seat 销毁与未确认工件丢弃归 provider 证明；本章程与本地 Guard 不构成实况机队或生产收敛证明。

## Verification

合入前须通过以下门禁：

```bash
runseal profile
plumb doctor .
cargo fmt --all --check
cargo clippy --locked --workspace --all-targets -- -D warnings
cargo check --locked --workspace --all-targets --release
cargo test --locked --workspace
ectropy .
```

- 修改 `AGENTS.md` 或 `plumb.toml` 后执行 `plumb affirm --write`，确认零 `document.charter-skeleton`、`document.unstructured-whitelist`、`document.bailiwick-indexed`、`structure.seat-affirmed` 或 `unknown to the skeleton` 发现。
- 需要环境时使用 `runseal profile` 校验仓库 profile，并以 `runseal : <command> [args...]` 注入环境；`@perishlab/*` 依赖经 Runseal `liberte` 档案注入凭据。
- 提交须携带 `Plumb-Guard-Proof`，禁止 `--no-verify`。

## Exit

- 根 `AGENTS.md` 符合 `# Ironbed` 与七个规范英文单字 H2；`ARCHITECTURE.md` 已吸收并移除；`plumb affirm --write` 与 `runseal :liberte plumb doctor .` 通过。
- 修改严格限定在授权路径内，工作区无未跟踪残留；在 `task/50` 上留下附带 `Plumb-Guard-Proof` 的干净本地提交，经 Concord Issue 验收后着陆。
