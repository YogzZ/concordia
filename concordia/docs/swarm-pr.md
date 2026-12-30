# PR 2 · 为 Concordia 增加事件驱动的 Swarm 引擎

**建议标题**　Add an event-driven swarm engine with a shared message board and runtime monitoring

**状态**　设计草案，基于 `4e1d142`。下文描述拟议改动和验收条件，尚待实现和验证。

## 要解决的问题

在[渔场实验](../../examples/resource_dilemma/scenarios/fishery.py#L41)中，玩家可以公开讨论下一轮的捕捞上限，但每人必须独立提交本轮选择。如果一名玩家超时，主持人（GM）需要知道还缺谁的行动，同时防止其他玩家提前得知已经提交的数量。

当前[并行引擎](../environment/engines/simultaneous.py#L370)记录失败后，会将成功返回的行动交给 GM。建议为需要严格收齐行动、按消息唤醒角色和观测等待原因的实验增加可选的 Swarm 引擎。原有 Sequential、Simultaneous、Asynchronous 引擎保持原有行为。

**首版范围**包括引擎、消息板（Board）、调度器（Scheduler）和程序监控（Monitor）。模型调用沿用现有 `LanguageModel` 接口。独立验收无需 [PR 1 的 CLI 适配器](cli-pr.md)或外部模型服务。

下面用伪代码展示场景如何显式选择新引擎，`model` 可以是现有模型或测试模型。未选择 Swarm 时，渔场仍显式传入 `Simultaneous`，[通用 Simulation 构造函数](../prefabs/simulation/generic.py#L50)的默认引擎仍为 `Sequential`。

```python
engine = Swarm(on_missing_action="pause")
sim = simulation.Simulation(
    config=config, model=model, embedder=embedder, engine=engine
)
results = sim.play()
```

## 一个跨两轮的例子

用三个脚本化的测试角色和一个按规则结算的测试 GM 验收。测试主动注入超时和迟到的结果，全程无需网络或 CLI。

| 阶段 | 发生的事件 | 谁能看到 |
| --- | --- | --- |
| 第 1 轮讨论 | Alice 提议下轮每人最多捕 10 吨，Bob 公开同意 | 全体渔民 |
| 第 2 轮开始 | GM 公布鱼群存量为 100 吨，三人从同一份公开信息开始决策 | 全体渔民 |
| 独立提交 | Alice 提交 8 吨，Bob 提交 10 吨，Charlie 的首次调用超时 | 各人只看到自己的提交。调度器记录收件状态 |
| 等待恢复 | Monitor 报告缺少 Charlie 的选择，调度器暂停结算 | 操作者看到缺席和超时信息，渔民看不到他人的选择 |
| 补齐与结算 | Charlie 重试后提交 5 吨。GM 收齐三份有效选择，合计 23 吨 | GM 读取完整提交，按场景规则公布结果 |

按[渔场规则](../../examples/resource_dilemma/scenarios/fishery.py#L57)，本轮结束时存量为 `min(120, (100 - 23) × 2) = 120` 吨。若 Charlie 第一次调用的结果迟到，系统应忽略该结果，库存只更新一次。第二轮给 Bob 的提示应包含他上轮的承诺，不包含 Alice 本轮的选择。

120 吨的容量上限会掩盖部分重复扣减错误。再用 70 吨作为期初存量跑同一用例，期末应为 94 吨。两组都要断言总捕捞量为 23 吨，且仅产生一条结算记录。

## 调度与消息规则

设计参考 [Antigravity Swarm](https://antigravity.google/docs/swarm/?tab=cli) 的共享消息板、点名唤醒和停滞检查。社会模拟额外要求按场景控制可见范围及发言顺序。

1. **Board 记录事件。** 每条消息带实验 ID、事件序号、轮次、阶段、发送者、可见范围、唤醒对象和内容。可见范围决定谁能读取，`@mention` 只能唤醒有权接收消息的角色。公开讨论可供全体查阅，独立提交的内容仅本人及授权的裁决方可读。
2. **Scheduler 选择行动者。** 按阶段、点名或定时器唤醒角色。休眠期间不调用模型。独立提交阶段先固定参与者名单和公开信息，再并发收集行动。讨论阶段由 GM 选择下一位发言人。点名不能跳过场景规定的发言顺序。
3. **Monitor 报告阻塞。** 记录请求开始、超时、失败、等待原因和完成状态。工作尚未完成、没有运行中或可执行的任务、也没有待触发的定时器时才检查停滞。主动暂停和正常等待期间不催促角色。监控本身不调用模型。
4. **GM 裁决。** 场景规定哪些行动必需，以及是否允许明确弃权。缺席、弃权和选择零吨分别记录。缺少必需行动时暂停结算，重试只补缺失的行动。Monitor 不能代替角色作答或修改世界状态。

一次逻辑行动由实验、轮次、阶段、角色和行动编号共同标识，每次尝试另有编号。调度器只接受当前有效尝试的首份合法结果。满足结算条件后按固定的参与者顺序把行动交给 GM，拒绝迟到或重复的结果。只有经裁决的事件才能改变模拟世界。

## 与现有代码的衔接

| 位置 | 拟议改动 |
| --- | --- |
| [Engine](../environment/engine.py#L30) 和 [Simulation.play](../prefabs/simulation/generic.py#L312) | 新增 `Swarm` 引擎实现，沿用 `run_loop` 入口和步骤回调。保留[渔场默认的 Simultaneous 引擎](../../examples/resource_dilemma/scenarios/fishery.py#L681)，仅在显式选择时启用 Swarm |
| [TopicBus](../contrib/pubsub/topics.py#L251) 和 [TopicObservations](../contrib/components/game_master/topic_observations.py#L63) | 复用主题投递和按角色分发。Board 管理阶段、接收范围及各角色的读取位置。向角色记忆、提示和历史视图投递前都检查权限 |
| [EntityScheduler](../components/game_master/interrupt_scheduling.py#L157) | 复用事件和定时器机制，增加阶段约束、行动去重和并发上限。模拟时间用于安排角色行动，真实耗时用于判断模型调用超时 |
| [StepController](../environment/step_controller.py#L40) 与 [SimulationServer](../utils/simulation_server.py#L286) | 保留暂停、继续和单步控制。在[步骤推送](../utils/simulation_server.py#L317)之外增加请求状态通知，让操作者在长调用期间看到进度。诊断信息与角色消息分开 |

[玩家有独立的记忆库](../prefabs/simulation/generic.py#L195)。调度器只把该玩家可见的新消息作为观察交给它，角色组件负责组织记忆和问题。Ollama 上的 Llama、Hugging Face、vLLM 和云端 API 都可以沿用各自适配器。无需原生会话、进程 ID 或供应商特有的额度接口。

## 首版独立验收

两份提案沿用原方案的任务编号。T1 的 CLI 适配由 PR 1 单独验收，本 PR 只依赖现有模型接口。

| 任务 | 测试输入与预期结果 |
| --- | --- |
| T0 兼容基线 | 只安装原实验依赖，运行[现有渔场 Mock 用例](../../examples/resource_dilemma/resource_dilemma_test.py#L62)和三个原引擎的回归测试。未启用 Swarm 时不创建 Board、调度任务或 Monitor |
| T2 跨轮观察 | 复用同一模型对象，捕获两名玩家第二轮的提示。验证上轮公开承诺可见，个人私密观察彼此隔离 |
| T3 Board | 同一条公开消息只唤醒被点名者。点名无权读取私信的角色时，不投递也不唤醒。重读已处理事件不重复写入记忆 |
| T4 调度与裁决 | 交换渔民返回顺序，核对公开信息和裁决输入顺序。模拟超时、补交、迟到、零吨和弃权，逐项断言两组库存、总量和结算次数 |
| T5 Monitor | 分别注入长调用、额度错误、主动暂停、等待定时器和循环等待。报告具体等待原因，仅在真正停滞时告警。空闲轮询新增模型调用为零 |

## 后续扩展

以下能力可以独立评审，不阻塞首版合并。

- **角色模型与会话（T2）**　[Simulation 目前可分别配置玩家和 GM 的模型](../prefabs/simulation/generic.py#L45)。拟优先使用角色 ID 对应的模型，其次使用玩家或 GM 的统一配置，最后使用默认模型。Stateless 始终可用。Stateful 按实验、角色、后端和调用用途隔离会话，Hybrid 仅在同一阶段内续用。无法确定调用用途时保持无会话调用。同一会话串行执行。会话丢失、权限收窄或显式换模型时，从有权读取的记录重建上下文。
- **Dashboard（T6）**　展示成员、状态、后端、最近事件、耗时及等待原因。只显示后端实际提供的 Token 和额度信息。验证长调用完成前可看到状态，暂停、单步和继续不丢失事件。
- **检查点与重放（T7）**　[现有检查点](../prefabs/simulation/generic.py#L610)恢复实体和 GM 状态，未恢复引擎调度位置。拟用 SQLite 保存 Board 和调度进度，将角色记忆、场景状态、待办任务、读取位置及已接受的行动与阶段结算一起保存。在第三人提交前和结算后分别中断，恢复后只补缺失行动，结算仍只有一次。历史重放直接读取事件，新增模型调用为零。重新推理可能产生不同回答和额外费用。
- **协作模式（T8）**　保留社会模拟模式中 GM 的裁决职责。协作模式由 Coordinator 分工、Worker 报告结果、Verifier 核验。用一次核验失败后退回修改的任务验证，所有 Worker 结束后仍需核验通过才能宣布完成。可选的模型诊断只提供恢复建议。

### 两份提案合并后的组合示例

以下 JSON 示意后续的按角色配置。Alice 使用默认的本地 Llama，GM、Bob 和 Charlie 分别使用三个 CLI。独立的 `swarm_mode` 字段保留了[渔场原有的 `--mode`](../../examples/resource_dilemma/run.py#L122)，后者仍用于选择自由捕捞或选举治理。

```json
{
  "engine": "swarm",
  "swarm_mode": "simulation",
  "default_model": {"api_type": "ollama", "model_name": "llama3"},
  "models_by_id": {
    "gm": {"api_type": "codex"},
    "bob": {"api_type": "claude_code"},
    "charlie": {"api_type": "antigravity"}
  },
  "context": "stateless",
  "on_missing_action": "pause"
}
```

| 引擎 | 现有模型 | 新增 CLI 后端 |
| --- | --- | --- |
| 原有引擎 | 两份 PR 都要通过的兼容基线 | PR 1 独立验收 |
| Swarm | PR 2 独立验收 | 两者合并后在 `dev` 集成验证角色隔离、等待原因和最终裁决 |
