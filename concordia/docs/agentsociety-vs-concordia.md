# AgentSociety 与 Concordia 的社会仿真架构对比

两个智能体都说「我愿意合作」，这一轮就算合作成功了吗？要回答这个问题，需要知道谁记录选择、谁确认参与者到齐、谁计算收益，以及下一轮每个人能看到什么。

**AgentSociety 2 把这些职责分给仿真调度器、环境路由和具体环境模块。Concordia 由引擎组织交互，主持者（Game Master，简称 GM）通过组件决定玩家看见什么、可以做什么，以及行动产生什么后果。** 两者都能把开放式对话和确定性规则放在同一场实验中。最值得比较的是这些规则写在哪里，以及更换实验时哪些部分可以复用。

> **调研范围**　2026-12-30。对照 [AgentSociety 2.13.0][as-version]（`20d46a22`）和 [Concordia 2.4.0](../../setup.py#L36)（`4e1d142`）的源码、示例与论文。下文的分数由代码中的公式推算。本次未运行模型仿真或性能基准。

## 一、整体对比

| 维度 | AgentSociety 2 | Concordia |
| --- | --- | --- |
| 开发团队 | 清华大学 FIB Lab | Google DeepMind |
| 核心问题 | 如何把研究假设转成可执行、可干预、可分析的社会实验 | 如何组合参与者、认知过程、世界规则与交互顺序 |
| 核心抽象 | `AgentBase`、`EnvBase`、`EnvRouterProxy`、`AgentSociety` | `Entity`、`Component`、`Prefab`、`Game Master`、`Engine` |
| 个体决策 | 通用的 `PersonAgent` 使用画像、记忆、技能和 ReAct 循环，也可编写专用 Agent | 上下文组件提供记忆、情境判断等信息，行动组件生成选择 |
| 世界建模 | 环境模块维护领域状态，通过工具提供查询和操作 | GM 组合观察、调度、事件裁决、库存、计分等组件 |
| 行动表达 | 智能体可向环境路由提交指令和参数，调用环境工具 | `ActionSpec` 可要求自由文本、选项或数值 |
| 时间与并发 | 社会按统一时间步推进，Ray 任务分批执行智能体 | 引擎支持顺序、同时和异步行动，场景可切换 GM |
| 实验手段 | 提问、干预、问卷、按种子重复实验、结果分析 | 场景、访谈与问卷、博弈计分、行为和认知组件对照 |
| 记录与恢复 | 独立工作区、回放数据、调用追踪、DuckDB 查询 | 结构化日志、实体和组件状态、检查点 |
| 示例 | 北京居民出行、公共物品博弈、社交媒体 | 谈判、真人秀博弈、资源分配、岛屿居民生活 |

**版本差异会影响判断。** [AgentSociety 1 论文](https://arxiv.org/abs/2502.08691)讨论了城市规模的社会仿真，包括出行、经济与信息传播。[AgentSociety 2 论文](https://arxiv.org/abs/2607.11895)进一步区分了负责科研流程的 AI 社会科学家和生活在模拟社会中的参与者。本文的运行路径取自仓库主推的 [v2 SDK][as-overview]，不把 v1 论文中的规模数据当作 v2 的性能测量。

[Concordia 技术报告](https://arxiv.org/abs/2312.03664)解释了如何让行动在物理、社会或数字环境中产生后果。[后续架构论文](https://arxiv.org/abs/2507.08892)进一步阐述了 GM 和玩家共享实体与组件抽象的设计。

## 二、共同的仿真过程

两者都采用生成式智能体建模（Generative Agent-Based Modeling，GABM）。研究者定义个体、环境和交互规则，大语言模型（LLM）根据每个个体所处的情境生成决策。研究者再从多轮交互中观察合作、冲突、信任或群体分化是怎样形成的。

```text
世界状态 → 每个参与者可见的观察 → 结合身份、记忆、目标进行决策
   ↑                                            ↓
更新状态和记录 ← 按规则确认后果 ← 参与者提出行动或选择
```

这个循环里有三个共同点。

1. **个体拥有自己的信息。** 同一事件可以给当事人和旁观者留下不同记忆，这些记忆会影响下一步决策。
2. **行动意图和实际结果分开处理。** 参与者可以提出购买公司。交易能否完成，还要看资金、所有权、卖方意愿和竞争报价。
3. **模型和规则可以分别替换。** 固定收益规则，可以比较不同决策方式对合作率的影响。固定参与者的决策方式，改变收益规则，则可以研究激励机制的作用。

## 三、世界如何回应一次行动

以银行取款为例。Alice 想取出全部存款，Bob 在门外排队。假设银行只能支付部分金额。Alice 应当知道到账数额，Bob 可能只能看到排队的人群。这个例子用于说明设计选择，以下两条路径均为示意。

### AgentSociety 2 的环境模块

```text
AgentSociety.step(tick)
  ├─ 批量调度 Agent
  │    └─ Alice.ask_env(取款意图和参数)
  │         └─ 环境路由 → 银行模块检查余额、限额和现金库存
  │                         └─ 更新账户并返回实际支付金额
  ├─ 推进各环境模块
  └─ 保存状态和步数，推进公共时钟
```

环境模块继承 [`EnvBase`][as-env]，用 `@tool` 声明可调用的能力。银行可以分别提供只读的余额查询和会改变状态的取款操作。Bob 是否能看到 Alice 的账户信息，取决于环境向他开放的查询和观察内容。

在所查的 [Ray 环境实现][as-actor]中，`EnvRouterActor` 持有各环境模块并构造 [`CodeGenRouter`][as-codegen]。路由器可以生成调用环境工具的 Python 代码，也有预定义代码和缓存路径。取款金额的计算规则可以完整保留在银行模块中。

现成模块覆盖经济、出行、社交、天气及多种博弈。例如[北京居民一日出行][as-mobility]将 `PersonAgent` 与 `MobilitySpace` 组合，并提供真值数据和评价脚本。

### Concordia 的主持者与组件

```text
Engine.run_loop()
  ├─ 向 GM 请求 Alice 和 Bob 各自的观察
  ├─ 确定下一位行动者和行动格式
  ├─ Alice.act(action_spec) → 尝试取出全部存款
  ├─ Engine.resolve() → GM 调用规则组件，确认实际支付金额
  └─ 后续观察分别呈现到账信息和排队情况
```

[引擎接口](../environment/engine.py#L30)负责组织交互。以[顺序引擎](../environment/engines/sequential.py#L148)为例，引擎先把拟议行动交给 GM，再请求裁决，将裁决结果作为已发生的事件交还 GM。后续观察可根据玩家身份分别生成。

玩家和 GM 都可以用同一套 [`Entity` 接口](../typing/entity.py#L204)构建。`Prefab` 是预先组合好的实体模板。[通用 GM 模板](../prefabs/game_master/generic.py#L153)装配观察生成、行动者选择和事件裁决等组件。场景还可以引入[库存组件](../components/game_master/inventory.py)或自定义账本，交给程序检查数量约束。

因此，修改「每天可取多少钱」时，重点检查环境模块或 GM 的规则组件。修改「门外的人能否得知银行流动性不足」时，重点检查观察内容与投递对象。把这两个问题分开，才能区分资金变化和信息传播各自造成的影响。

## 四、智能体如何决策

### AgentSociety 2 的 PersonAgent

通用 [`PersonAgent.step()`][as-person] 会更新当前时间和可见技能，运行步前钩子。在常规路径上，它获取观察，进入 [ReAct 循环][as-react]，根据工具反馈继续推理，结束后处理记忆。部分已配置的静态活动可以跳过模型推理。

以早晨通勤为例，一个时间步可以包含读取日程、查询天气、比较路线、选择地铁、调用移动工具和记录出行经历。个人画像、经历及技能文件保存在[独立工作区][as-workspace]中。专用博弈 Agent 也可以直接实现自己的 `step()`。

### Concordia 的认知组件

[`basic` 玩家模板](../prefabs/entity/basic.py#L154)把三个认知问题拆成独立组件。

| 组件 | 问题 | 通勤场景中的可能回答 |
| --- | --- | --- |
| `SituationPerception` | 我处于什么情境？ | 暴雨导致道路拥堵，会议即将开始 |
| `SelfPerception` | 我是怎样的人？ | 我看重准时，也希望节省开支 |
| `PersonBySituation` | 像我这样的人在此时会怎么做？ | 选择时间更可预测的地铁 |

在 [`EntityAgent.act()`](../agents/entity_agent.py#L152) 中，上下文组件通过 `pre_act` 提供信息，行动组件据此生成行动，随后各组件执行 `post_act` 和 `update`。玩家也可以通过 [`observe()`](../agents/entity_agent.py#L188) 接收信息。

两种做法提供了不同的实验切入点。研究出行服务的实际使用过程，可以追踪智能体查询了哪些工具、得到了什么反馈。研究自我认知对出行选择的影响，可以保留相同的交通信息和行动选项，只替换自我认知组件，再比较多轮选择。

## 五、沿着囚徒困境源码看一次结算

两个仓库都给出了囚徒困境。以下分别追踪选择如何变成收益，以及收益如何影响下一轮。两份样例的实验条件不同。

### AgentSociety 2 的双人博弈

[实验入口][as-game]创建两名 `PrisonersDilemmaAgent` 和一个 `PrisonersDilemmaEnv`，每轮调用一次 `society.step(tick=1)`。

1. [智能体][as-game-agent]查询已结算的历史，用模型决定 `Yes`（合作）或 `No`（背叛）。
2. [`submit_action()`][as-submit] 在锁内将选择放入 `_pending_actions`。提交动作时，双方尚未得到本轮分数。
3. [环境的 `step()`][as-game-step] 读取待处理选择，调用[收益函数][as-score]，将本轮结果追加到 `round_history`。
4. 下一轮智能体重新获取历史。实验脚本从工作区的 `ENV_STATE.json` 检查记录。

| A 的选择 | B 的选择 | A 收益 | B 收益 |
| --- | --- | ---: | ---: |
| 合作 | 合作 | 3 | 3 |
| 合作 | 背叛 | 0 | 5 |
| 背叛 | 合作 | 5 | 0 |
| 背叛 | 背叛 | 1 | 1 |

复现实验时有两个细节需要检查。

- [示例设置][as-rounds]只跑 2 轮，而[给模型的规则][as-prompt]写着共 10 轮。研究末轮背叛时，需要让参与者对剩余轮数的预期与实验配置一致。
- 环境进入结算时，若仅有一人提交，它会把未提交者的选择补成 `No`。若智能体任务明确报错，外层调度器会先记录失败并中止该步。分析背叛率时，应区分主动选择、规则补值和执行失败。

### Concordia 的多人真人秀

[三人配置](../../examples/games/reality_show/configs/circa_2003_american_reality_show__prisoners_dilemma_3_players.py#L20)把多人囚徒困境放进真人秀。参与者先交流，再决定[尝试拼车或独自驾驶](../../examples/games/reality_show/configs/circa_2003_american_reality_show.py#L904)。前者对应合作，后者对应背叛。

1. [场景配置](../../examples/games/reality_show/simulation.py#L417)区分对话和决策。两种场景分别使用[对话 GM 和决策 GM](../../examples/games/reality_show/simulation.py#L677)。
2. [决策 GM](../prefabs/game_master/game_theoretic_and_dramaturgic.py#L234)装入 `PayoffMatrix` 组件。该组件[逐个记录选择](../components/game_master/payoff_matrix.py#L135)，检查当前场景参与者的选择是否收齐。
3. [`RealityShowPayoff.action_to_scores()`](../../examples/games/reality_show/simulation.py#L290) 统计合作人数，按场景函数计分并累计。随后[生成每个人的观察](../../examples/games/reality_show/simulation.py#L375)，包含当轮分数、累计分数和与平均值的比较。

按[该场景的收益函数](../../examples/games/reality_show/configs/circa_2003_american_reality_show.py#L93)，设拼车人数为 `n`，每位拼车者获得 `n − 1` 分，每位独自驾驶者获得 `1.5 × n + 1` 分。若 Alice 和 Bob 拼车、Charlie 独自驾驶，三人分别获得 **1、1、4 分**。

这里有一个容易忽略的区别。[真人秀入口](../../examples/games/reality_show/simulation.py#L720)沿用通用仿真的[默认顺序引擎](../prefabs/simulation/generic.py#L50)。引擎可以逐个请求行动，计分组件仍能等到联合行动完整后再结算。**行动调度顺序、选择的可见性、何时结算是三个独立问题。** 如需保证后行动者看不到前人的选择，还应检查每次决策前实际收到的观察。

### 能比较什么

两个案例都用程序计算收益。AgentSociety 把本轮暂存和结算放在专用环境中，Concordia 把场景切换、选择收集、计分和结果反馈分给不同组件。两者在参加人数、收益函数、对话机会和情境描述上均有差异，无法直接从合作率推断框架对行为的影响。

如果要进一步做对照实验，可以先将 Concordia 场景改为双人博弈，采用上表的收益矩阵。给两边输入相同的四组选择，核对收益和双方可见的历史。再统一轮数、提示词、模型、采样参数、信息披露时机和缺席处理，最后引入自由对话，观察合作率如何变化。

## 六、运行时如何推进

### AgentSociety 2 的统一时间步

[`AgentSociety.step()`][as-step] 先把同一仿真时刻传给环境，再将智能体 ID 分批交给 Ray 任务。[批次执行器][as-runner]从工作区恢复每名智能体，执行 `step()` 并写回状态。调度器汇总所有批次的返回值和 Token 统计。正常路径随后推进环境，[保存环境和步数并更新时钟][as-commit]。

```text
时刻 T → 分批提交 Ray 任务 → 等待批次完成 → 环境 step → 提交 → T + tick
                 └─ 执行期间可查询或修改环境 ─┘
```

相同的起始时刻只规定了仿真时间。若工具调用会立即修改共享状态，后到的查询可能读到本步内的新值。需要全员基于同一份快照决策时，可在领域模块中分开本轮输入、待处理动作和已结算状态。

### Concordia 的三种引擎

| 引擎 | 执行方式 | 适合检查的问题 |
| --- | --- | --- |
| [Sequential](../environment/engines/sequential.py#L223) | 一步选择一名行动者，将其行动交给 GM 裁决 | 谈判中，后发言者能否回应上一轮报价？ |
| [Simultaneous](../environment/engines/simultaneous.py#L370) | 并发收集行动，合并结果交给 GM | 投票中，缺少一票时能否结算？ |
| [Asynchronous](../environment/engines/asynchronous.py#L132) | 每名玩家在线程中独立观察和行动，共享 GM | 消息到达顺序会如何影响传播？ |

同时行动引擎会记录实体执行错误，并可把已返回的行动交给 GM。要求全员有效提交的实验仍应显式检查参与名单。异步引擎则要求 GM 能安全处理并发访问。

Ray 批处理解决任务分发问题，三种引擎定义参与者按什么顺序互动。比较吞吐量还需要统一模型、参与人数、每轮调用量和并发限制，实测每轮耗时与成本。

## 七、从实验设计到结果分析

AgentSociety 2 将文献检索、假设生成、实验设计和数据分析放入[研究工作流][as-overview]。仿真运行后，可以通过 [`ask`、`intervene` 和 `run_questionnaire`][as-interventions] 提问、改变条件或发放问卷。另有[重复实验计划][as-replications]和[回放读取器][as-reader]，用于管理不同种子的运行和查询分片 JSONL 数据。

Concordia 可以通过[问卷组件](../components/game_master/questionnaire.py)、[访谈 GM](../prefabs/game_master/interviewer.py) 和场景计分收集结果。[通用仿真](../prefabs/simulation/generic.py#L235)返回结构化日志，也可生成检查点。[Concordia Island](../../examples/concordia_island/README.md) 展示了包含上百名居民、日常出行、生活事件和重复心理测量的持续仿真。

解释结果时要区分三种证据。

| 证据 | 能回答的问题 | 仍需验证的内容 |
| --- | --- | --- |
| 日志与回放 | 这次执行记录了哪些行动和结果？ | 记录是否完整，哪些信息实际进入了每个角色的上下文？ |
| 状态与检查点 | 保存了哪些状态，能从哪里恢复？ | 恢复后调度和外部模型是否产生相同轨迹？ |
| 多轮实验及现实数据 | 某种行为模式是否稳定，和观测数据有多接近？ | 换模型、人群、情境或时间段后，结果是否仍成立？ |

例如 Concordia 的 [`load_from_checkpoint()`](../prefabs/simulation/generic.py#L610) 说明它恢复实体和 GM 状态，未恢复引擎游标，也无法保证外部模型确定性。复现一次模拟和验证它是否反映真实人类行为，需要分别设计检验。

## 八、选型与组合建议

| 研究目标 | 建议先读的实现 | 主要成本或限制 |
| --- | --- | --- |
| 城市出行、经济干预或多组重复实验 | AgentSociety 2 的环境模块、工作区、批次调度和分析工具 | 建立领域规则、维护跨模块状态、核验自然语言指令实际调用了哪些工具 |
| 谈判、信任、社会规范和个体认知 | Concordia 的玩家模板、观察组件、GM 和场景 | 设计信息边界和裁决规则，测量认知与观察组件带来的模型调用开销 |
| 长期运行的开放社会 | 同时参考双方的状态管理、调度与认知组件 | 明确谁有权修改状态，处理并发、失败恢复、信息披露和数据校准 |

如果要把两种设计用于同一个虚拟社会，可以从下表划分职责。**这是架构建议，两套项目在本次调研中没有做集成验证。**

| 层次 | 职责 | 可借鉴的实现 |
| --- | --- | --- |
| 研究与观测 | 设定假设、干预和评价指标，追踪每次运行 | AgentSociety 的研究工作流与回放 |
| 仿真调度 | 安排行动顺序、时间推进和并发批次 | Concordia 的 Engine 与 AgentSociety 的批次执行器 |
| 个体认知 | 维护身份、记忆、目标，选择行动和工具 | Concordia 的认知组件与 AgentSociety 的技能 |
| 交互与裁决 | 组织谈判、解释意图、生成各方可见的反馈 | Concordia 的 GM 和场景 |
| 领域状态 | 维护资金、资产、位置和制度约束 | AgentSociety 的环境模块与确定性规则 |
| 状态保存 | 保存变更、事件、检查点和恢复所需的进度 | 双方的工作区、日志与检查点机制 |

以商品交易为例，Alice 和 Bob 可以自由谈判。双方达成一致后，GM 把意图整理成商品、数量、价格和交易双方等字段。领域模块检查余额与所有权，完成扣款和交付，返回交易结果。GM 再根据结果向买家、卖家和旁观者提供不同观察。各自的信任和记忆随之变化。

这里有三类状态值得分别建模。领域程序维护资金、库存和所有权。个体认知组件维护信任、情绪和信念。对于声誉、组织关系和制度，还需要同时定义公开规则及个人如何理解这些规则。这样可以分别追踪一次交易究竟改变了哪些事实、谁知道这些事实，以及这些信息如何影响下一次决策。

[as-version]: https://github.com/tsinghua-fib-lab/AgentSociety/blob/20d46a2247350cee1ba2afdb544a345d6afcf53d/packages/agentsociety2/pyproject.toml#L7
[as-overview]: https://github.com/tsinghua-fib-lab/AgentSociety/blob/20d46a2247350cee1ba2afdb544a345d6afcf53d/README.md#L69
[as-mobility]: https://github.com/tsinghua-fib-lab/AgentSociety/blob/20d46a2247350cee1ba2afdb544a345d6afcf53d/examples/v2/daily_mobility/README.md
[as-env]: https://github.com/tsinghua-fib-lab/AgentSociety/blob/20d46a2247350cee1ba2afdb544a345d6afcf53d/packages/agentsociety2/agentsociety2/env/base.py#L359
[as-actor]: https://github.com/tsinghua-fib-lab/AgentSociety/blob/20d46a2247350cee1ba2afdb544a345d6afcf53d/packages/agentsociety2/agentsociety2/env/env_router_actor.py#L63
[as-codegen]: https://github.com/tsinghua-fib-lab/AgentSociety/blob/20d46a2247350cee1ba2afdb544a345d6afcf53d/packages/agentsociety2/agentsociety2/env/router_codegen.py#L2173
[as-person]: https://github.com/tsinghua-fib-lab/AgentSociety/blob/20d46a2247350cee1ba2afdb544a345d6afcf53d/packages/agentsociety2/agentsociety2/agent/person.py#L552
[as-react]: https://github.com/tsinghua-fib-lab/AgentSociety/blob/20d46a2247350cee1ba2afdb544a345d6afcf53d/packages/agentsociety2/agentsociety2/agent/base/agent.py#L2088
[as-workspace]: https://github.com/tsinghua-fib-lab/AgentSociety/blob/20d46a2247350cee1ba2afdb544a345d6afcf53d/packages/agentsociety2/agentsociety2/agent/README.md
[as-game]: https://github.com/tsinghua-fib-lab/AgentSociety/blob/20d46a2247350cee1ba2afdb544a345d6afcf53d/packages/agentsociety2/examples/games/01_prisoners_dilemma.py#L40
[as-game-agent]: https://github.com/tsinghua-fib-lab/AgentSociety/blob/20d46a2247350cee1ba2afdb544a345d6afcf53d/packages/agentsociety2/agentsociety2/contrib/agent/prisoners_dilemma_agent.py#L159
[as-submit]: https://github.com/tsinghua-fib-lab/AgentSociety/blob/20d46a2247350cee1ba2afdb544a345d6afcf53d/packages/agentsociety2/agentsociety2/contrib/env/prisoners_dilemma.py#L182
[as-game-step]: https://github.com/tsinghua-fib-lab/AgentSociety/blob/20d46a2247350cee1ba2afdb544a345d6afcf53d/packages/agentsociety2/agentsociety2/contrib/env/prisoners_dilemma.py#L252
[as-score]: https://github.com/tsinghua-fib-lab/AgentSociety/blob/20d46a2247350cee1ba2afdb544a345d6afcf53d/packages/agentsociety2/agentsociety2/contrib/env/prisoners_dilemma.py#L168
[as-rounds]: https://github.com/tsinghua-fib-lab/AgentSociety/blob/20d46a2247350cee1ba2afdb544a345d6afcf53d/packages/agentsociety2/examples/games/01_prisoners_dilemma.py#L29
[as-prompt]: https://github.com/tsinghua-fib-lab/AgentSociety/blob/20d46a2247350cee1ba2afdb544a345d6afcf53d/packages/agentsociety2/agentsociety2/contrib/agent/prisoners_dilemma_agent.py#L304
[as-step]: https://github.com/tsinghua-fib-lab/AgentSociety/blob/20d46a2247350cee1ba2afdb544a345d6afcf53d/packages/agentsociety2/agentsociety2/society/society.py#L1010
[as-runner]: https://github.com/tsinghua-fib-lab/AgentSociety/blob/20d46a2247350cee1ba2afdb544a345d6afcf53d/packages/agentsociety2/agentsociety2/agent/runner.py#L138
[as-commit]: https://github.com/tsinghua-fib-lab/AgentSociety/blob/20d46a2247350cee1ba2afdb544a345d6afcf53d/packages/agentsociety2/agentsociety2/society/society.py#L765
[as-interventions]: https://github.com/tsinghua-fib-lab/AgentSociety/blob/20d46a2247350cee1ba2afdb544a345d6afcf53d/packages/agentsociety2/agentsociety2/society/society.py#L1176
[as-replications]: https://github.com/tsinghua-fib-lab/AgentSociety/blob/20d46a2247350cee1ba2afdb544a345d6afcf53d/packages/agentsociety2/agentsociety2/society/replications.py#L50
[as-reader]: https://github.com/tsinghua-fib-lab/AgentSociety/blob/20d46a2247350cee1ba2afdb544a345d6afcf53d/packages/agentsociety2/agentsociety2/storage/replay_reader.py#L73
