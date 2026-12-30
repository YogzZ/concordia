# [RFC] 为 Concordia 增加可选的 Swarm 调度和 CLI 模型适配器

**状态**　设计 PR 草稿，基于 `4e1d142`。本次仅供设计评审，文中的新配置、组件和验收用例均待实现。

## 提案摘要

建议将两项能力独立交付。用户可以在现有实验中调用本机已登录的 Codex、Antigravity 或 Claude Code，也可以只用本地 Llama 或现有云端 API 运行带消息板和运行监控的多智能体实验。两项能力可以组合使用。

首个验收场景选用[渔场实验](../../examples/resource_dilemma/scenarios/fishery.py#L41)。渔民需要记住上一轮的约定，又必须在看不到其他人本轮选择的条件下独立决策。主持人（GM）需要等所有人提交后才能结算。这个场景能同时检验跨轮记忆、消息可见性和调度公平性。

### 请评审的三项设计决定

1. 保持 `LanguageModel` 接口和原有引擎的默认行为，Swarm 与 CLI 分别启用。
2. 由 Concordia 管理角色记忆、消息可见性和实验进度，CLI 会话可选。
3. 由场景定义何时可以结算。Monitor 可以报告阻塞、请求重试或暂停运行，不能代替角色作答，也不能修改世界状态。

## 一个跨两轮的例子

下面是拟议的测试输入和期望结果。为方便核算，示例只设三名渔民。

| 阶段 | 发生的事件 | 谁能看到 |
| --- | --- | --- |
| 第 1 轮讨论 | Alice 提议下轮每人最多捕 10 吨，Bob 公开同意 | 全体渔民 |
| 第 2 轮开始 | GM 公布鱼群存量为 100 吨，三人从同一份公开信息开始决策 | 全体渔民 |
| 独立提交 | Alice 提交 8 吨，Bob 提交 10 吨，Charlie 的 CLI 超时 | 各人只看到自己的提交。调度器记录收件状态 |
| 等待恢复 | Monitor 报告缺少 Charlie 的选择，暂停结算 | 操作者看到缺席和超时信息，渔民看不到他人的选择 |
| 补齐与结算 | Charlie 重试后提交 5 吨。GM 收齐三份有效选择，合计 23 吨 | GM 读取完整提交，按场景规则公布结果 |

按[渔场规则](../../examples/resource_dilemma/scenarios/fishery.py#L57)，本轮结束时存量为 `min(120, (100 - 23) × 2) = 120` 吨。若 Charlie 第一次调用的结果迟到，系统应忽略该结果，库存只更新一次。Bob 即使换用没有会话恢复能力的模型，也应从自己的可见记录中读到上轮承诺。

120 吨的容量上限会掩盖部分重复扣减错误。再用 70 吨作为期初存量跑同一用例，期末应为 94 吨。两组都要断言总捕捞量为 23 吨，且仅产生一条结算记录。

## 架构与兼容性

| 关注点 | 当前代码 | 拟议改动 |
| --- | --- | --- |
| 模型调用 | [LanguageModel](../language_model/language_model.py#L37) 定义文本生成与选项选择，[注册表](../contrib/language_models/__init__.py#L24) 按需加载适配器 | 新增三个可选 CLI 后端，沿用 `sample_text` 和 `sample_choice` |
| 模型分配 | [Simulation](../prefabs/simulation/generic.py#L45) 支持分别指定玩家和 GM 的模型，[每个玩家有独立记忆库](../prefabs/simulation/generic.py#L195) | 构建实体时优先使用角色 ID 对应的模型，其次使用玩家或 GM 的统一配置，最后使用默认模型 |
| 消息与唤醒 | [TopicBus](../contrib/pubsub/topics.py#L251) 支持主题与有限历史，[TopicObservations](../contrib/components/game_master/topic_observations.py#L63) 支持按角色投递，[EntityScheduler](../components/game_master/interrupt_scheduling.py#L157) 管理事件与定时器 | 用这些组件实现 Board 的投递与唤醒，单独记录可恢复的事件历史和读取位置 |
| 调度与观测 | [Engine](../environment/engine.py#L30) 提供运行循环，[SimulationServer](../utils/simulation_server.py#L286) 支持运行控制和步骤推送 | 新增可选 Swarm 引擎，补充步骤执行期间的调用状态、超时和阻塞事件 |

### 模型和调度可以独立选择

下表列出实现后的兼容性目标。

| 配置 | 预期行为 |
| --- | --- |
| 现有引擎 + 现有模型 | 保留 Sequential、Simultaneous、Asynchronous 的入口和默认配置。原有命令无需改动，不探测 CLI，不启动 Monitor |
| 现有引擎 + CLI | 只替换模型后端，现有角色和回合规则继续生效 |
| Swarm + 现有模型 | Ollama 上的 Llama、Hugging Face、vLLM、OpenAI、Gemini 等均可通过现有适配器参与，允许完全离线的 Mock 测试 |
| Swarm + 混合模型 | 同一实验中为 GM 和不同玩家独立分配本地模型、API 或 CLI，逐个记录后端和实际模型信息 |

下面的 JSON 仅示意拟议配置。Alice 使用默认的 Ollama 模型。独立的 `swarm_mode` 字段保留了[渔场原有的 `--mode`](../../examples/resource_dilemma/run.py#L122)，后者仍用于选择自由捕捞或选举治理。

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

### CLI 和多轮上下文

适配器通过官方的非交互命令调用本机程序，使用 CLI 自己的认证流程。Concordia 无需读取登录令牌。用户选择现有订阅登录时，实际计费仍取决于 CLI 的有效认证、账户和超额设置。遇到额度限制时报告并暂停，默认不切换模型或付费渠道。

| 后端 | 单次调用 | 恢复指定会话 |
| --- | --- | --- |
| [Codex](https://learn.chatgpt.com/docs/non-interactive-mode) | `codex exec "提示"` | `codex exec resume <id> "提示"` |
| [Antigravity](https://antigravity.google/docs/cli/headless/) | `agy -p "提示"` | `agy -p "提示" --conversation <id>` |
| [Claude Code](https://code.claude.com/docs/en/headless) | `claude -p "提示"` | `claude -p "提示" --resume <id>` |

只在选中对应后端时检查可执行文件和版本能力。通过参数数组和标准输入传递提示，限制文件、命令和外部工具访问，避免角色文本触发宿主操作。区分进程错误、认证失败、超时和无效回答。选择题必须返回候选集中的有效值，有限次重试后仍失败就报告错误。

首版采用 **Stateless**。每次由 Concordia 提供角色目标、相关记忆、可见消息和当前问题。外部模型无需保存会话。后续可选 **Stateful**，按实验、角色、后端及调用用途隔离会话，或 **Hybrid**，仅在同一阶段内续用短期会话。

一次[渔民决策](../prefabs/entity/rational.py#L147)可能分别调用模型判断局势、列出选项、评估选择和生成行动。现有模型接口只收到提示和采样参数，无法可靠推断角色或调用用途。由实体工厂在构建时绑定角色与用途，无法区分用途的组件保持无会话调用。

恢复时使用明确的会话 ID，避免自动续接最近一次对话。会话丢失、可见范围收窄或显式更换后端时，丢弃旧会话绑定，从角色有权读取的记录重建上下文，并记录这次变化。

## Board、调度与 Monitor

设计参考 [Antigravity Swarm](https://antigravity.google/docs/swarm/?tab=cli) 的共享消息板、点名唤醒和停滞检查。Concordia 需要额外支持每个角色看到不同的信息。

- **Board** 记录实验 ID、事件序号、轮次、阶段、发送者、可见范围、唤醒对象和内容。可见范围决定谁能读取，`@mention` 决定谁需要处理。写入角色记忆、生成提示、展示看板和重放历史时都要检查可见范围。只有 GM 裁决后的事件才能改变模拟世界。
- **Scheduler** 根据阶段、点名和定时器唤醒角色。休眠期间不调用模型。为每个后端限制并发，同一会话串行执行。独立提交阶段冻结公开信息，收齐本阶段要求的有效行动后再交给 GM。讨论阶段沿用场景规定的发言顺序。
- **Monitor** 用程序跟踪进行中的请求、超时、失败、额度限制和等待原因。工作未完成、无人运行且没有可执行任务或定时唤醒时，才触发停滞检查。主动暂停期间保持安静。可选的模型诊断只提供恢复建议。
- **Dashboard** 展示成员、后端、状态、最近事件和等待时长，支持暂停、继续、单步及查看历史。Token 和剩余额度仅在后端提供时显示。操作者的诊断信息与角色收到的消息分开保存。

两种模式共用这些组件。**社会模拟模式**由 GM 按场景裁决，允许合作与竞争。**协作模式**由 Coordinator 分工，Worker 在 Board 报告结果，Verifier 根据预先约定的标准核验，最后由 Coordinator 确认任务完成。

## 失败与恢复

当前[并行引擎](../environment/engines/simultaneous.py#L370)会记录失败并将成功返回的行动交给 GM。渔场的 Swarm 模式需要在裁决前核对本阶段的参与者集合。缺席、明确弃权和选择零吨必须分别处理。原引擎保持原有行为。

现有[检查点加载逻辑](../prefabs/simulation/generic.py#L610)恢复实体和 GM 状态，未恢复引擎调度位置。拟在本地用 SQLite 保存 Board 事件和阶段进度，在一致的检查点中关联角色记忆、场景状态、待处理任务、读取位置及已接受的提交。

用实验、轮次、阶段、角色和行动编号标识一次逻辑行动，另记每次尝试的编号。恢复时只补缺失的行动，拒绝过期或重复的结果。已完成的结算应与阶段进度一起提交。历史重放读取已记录事件，不再次调用模型。重新运行推理可能得到不同回答，重试也可能再次消耗额度。

## 实施顺序与验收

以下是后续实现的验收计划。首个实现 PR 建议只覆盖 T0、T1 和 T2 的无会话路径，让现有实验可以先独立使用 CLI。

| 任务 | 可验证的完成条件 |
| --- | --- |
| T0 兼容基线 | 不安装任何 CLI，运行原有引擎、[模型注册](../contrib/language_models/language_models_test.py#L23)、[Ollama 选择题](../contrib/language_models/ollama/ollama_model_test.py#L30)和[渔场 Mock](../../examples/resource_dilemma/resource_dilemma_test.py#L62) 用例。固定输入下比较原路径的调用次数、各角色收到的请求和裁决结果 |
| T1 CLI 适配 | 用三个替身进程检查文本、选项、超时、额度错误及退出码。真实 CLI 的小规模验证单独记录，不在常规 CI 中消耗账号额度 |
| T2 多轮记忆 | 两名角色共用同一后端，第二轮各自能读到自己的承诺，互相看不到私密选择。分别测试无会话、指定会话恢复和会话丢失 |
| T3 Board | 同一条公开消息只唤醒被点名者。私有消息在其他角色的提示、记忆和历史视图中均不可见 |
| T4 调度 | 交换三名渔民的返回顺序，核对每人看到的公开信息相同。收齐前不结算，重复提交不产生第二次裁决 |
| T5 Monitor | 注入超时、额度耗尽、正常等待与循环等待，检查阻塞原因和恢复动作。空闲轮询不产生推理调用 |
| T6 Dashboard | 在一次长调用完成前看到角色状态。暂停、单步和继续不丢失事件，也不向角色泄露诊断信息 |
| T7 检查点 | 在第三人提交前及结算后分别中断并恢复。只补缺失的行动，两组期末存量分别为 120 和 94 吨，历史重放新增模型调用为零 |
| T8 两种模式 | 用渔场验证独立提交与公开讨论，用协作任务验证核验失败后退回修改、通过后才结束 |

## 提交前验证范围

本草稿依据当前源码和 CLI 文档编写。兼容性矩阵、示例数值和测试条件描述拟议行为。尚未执行模型调用、订阅扣费验证或 Swarm 运行测试。
