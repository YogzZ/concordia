# PR 1 · 让现有实验使用 Codex、Claude Code 和 Antigravity CLI

**建议标题**　Add CLI-based language model providers for Codex, Claude Code and Antigravity

**状态**　设计草案，基于 `4e1d142`。以下参数和行为是实现目标，当前版本尚未注册这三个后端。

## 要解决的问题

已经在本机登录这些 CLI 的用户，希望直接用它们运行 Concordia 实验，并保留原有角色、记忆和回合规则。建议把每个 CLI 包装为一个 [LanguageModel](../language_model/language_model.py#L37)，让现有引擎照常调用模型。

本 PR 可以单独合并。验收只使用现有引擎，无需引入 [PR 2 的 Swarm 引擎](swarm-pr.md)、Board 或 Monitor。

## 用户如何使用

以[渔场实验](../../examples/resource_dilemma/scenarios/fishery.py#L681)为例，以下是实现后预期支持的命令。实验仍使用原来的 `Simultaneous` 引擎。

```bash
python -m examples.resource_dilemma.run \
  --api_type=codex \
  --scenario=fishery \
  --num_cycles=2
```

切换后端时只需替换 `--api_type`。用户也可以用 `--model_name` 指定对应 CLI 支持的模型。

| 拟新增的 `api_type` | 官方非交互入口 | 首版的调用方式 |
| --- | --- | --- |
| `codex` | [Codex](https://learn.chatgpt.com/docs/non-interactive-mode) | `codex exec "提示"` |
| `claude_code` | [Claude Code](https://code.claude.com/docs/en/headless) | `claude -p "提示"` |
| `antigravity` | [Antigravity](https://antigravity.google/docs/cli/headless/) | `agy -p "提示"` |

[渔场入口](../../examples/resource_dilemma/run.py#L93)目前会给省略的 `--model_name` 填入 `gpt-4o`。拟在该入口区分省略和显式指定。省略时，三个新后端沿用各自 CLI 的默认模型，已有后端继续使用原来的默认值。显式传入的模型名原样交给所选后端。保留 [language_model_setup](../contrib/language_models/__init__.py#L62) 的函数签名，CLI 适配器约定空模型名表示省略模型参数。

CLI 负责认证，Concordia 不读取令牌或复制登录文件。实际使用的账户、套餐额度及超额费用取决于 CLI 的有效配置。适配器遇到认证或额度错误时报告原因，避免自动改用其他账号、模型或计费渠道。

## 实现边界

按[模型适配器贡献指南](../contrib/language_models/README.md#L37)组织代码。

| 改动位置 | 职责 |
| --- | --- |
| `concordia/contrib/language_models/cli/base.py` | 共享子进程启动、超时清理、错误分类、输出校验和重试上限 |
| 同目录的 `codex.py`、`claude_code.py`、`antigravity.py` | 各自组装命令参数、解析最终回答，处理后端特有的退出状态和能力差异 |
| [模型注册表](../contrib/language_models/__init__.py#L24) | 注册三个名称，按需加载。只有选中该后端时才检查相应的可执行文件 |
| [渔场入口](../../examples/resource_dilemma/run.py#L155)、适配器测试和使用说明 | 处理默认模型选择，提供可复现的调用示例和失败用例 |

保留现有 `Engine`、Agent、GM、记忆组件和其他模型适配器的接口。只使用 Ollama、Hugging Face、vLLM 或云端 API 的环境无需安装 CLI。`--disable_language_model` 继续[优先返回 Mock 模型](../contrib/language_models/__init__.py#L84)。

### 两个接口的返回约定

- **`sample_text`** 仅返回最终文本，将进度、工具事件和错误信息与回答分开。处理终止串和超时，对后端无法支持的采样参数明确记录限制。
- **`sample_choice`** 在调用者提供的 `responses` 中精确匹配，返回 `(index, response, info)`。例如[选择题调用方](../document/interactive_document.py#L322)展示 `(a) ACCEPT (b) DECLINE` 时，候选值可能是 `["a", "b"]`。选择 `b` 应返回索引 `1` 和字符串 `"b"`。候选值也可能是任意完整字符串。重复无效回答达到上限后抛出 `InvalidResponseError`，禁止默认选中第一项。

使用参数数组和后端支持的标准输入传递提示，避免拼接 shell 命令。限制文件写入、命令执行和外部工具访问。超时时结束本次调用并回收进程。区分程序缺失、未登录、额度受限、进程失败和回答格式错误，日志不包含凭证。

### 多轮记忆与 CLI 会话

首版每次调用都提供独立提示（Stateless）。[每位玩家有独立记忆库](../prefabs/simulation/generic.py#L195)，同一个玩家的[一次决策](../prefabs/entity/rational.py#L147)可能包含判断局势、列举选项、评估选择等多次采样。角色记忆由 Concordia 传入，每次采样都不自动续接上一次 CLI 对话。

后续可选支持 `codex exec resume <id>`、`claude -p "提示" --resume <id>` 和 `agy -p "提示" --conversation <id>`。适配器只负责按指定 ID 恢复会话。将会话绑定到实验、角色和调用用途，以及决定何时重建上下文，属于调度侧的扩展。基础模型接口无需增加会话参数。

## 独立验收

以下用例均应在没有 Swarm 代码的环境中通过。两份提案沿用原方案的任务编号，T0 检查兼容性，T2 从各自的调用边界检查跨轮记忆。常规 CI 使用替身进程，真实账号调用另行记录 CLI 版本、所选模型和结果。

| 任务 | 测试输入与预期结果 |
| --- | --- |
| T0 兼容基线 | 不安装三个 CLI，运行[注册表](../contrib/language_models/language_models_test.py#L23)、[Ollama 选择题](../contrib/language_models/ollama/ollama_model_test.py#L30)和[渔场 Mock](../../examples/resource_dilemma/resource_dilemma_test.py#L62) 用例。旧配置、默认模型及调用次数保持不变 |
| T1 后端选择 | 分别检查三个可执行文件收到的参数。省略模型名时不传 `gpt-4o`，显式指定时原样传入。Mock 模式启动的子进程数为零 |
| T1 输出与错误 | 对每个后端模拟文本、乱序选项、任意字符串、含进度信息的输出、无效回答、超时、非零退出码和额度错误。核对返回值、错误类型、重试次数和进程回收 |
| T1 实验入口 | 用脚本化的 CLI 替身运行上面的两轮渔场命令，附加 `--use_dummy_embedder` 避免下载向量模型。检查实际选中的后端、玩家和 GM 的请求、有效行动与结算记录 |
| T2 跨轮记忆 | 两名角色共用一个后端。用替身进程捕获第二轮提示，验证各自能读到自己的上轮承诺，私有观察不会经共享会话传给另一人 |

**验收边界**　本 PR 负责把调用失败报告给引擎。[原并行引擎](../environment/engines/simultaneous.py#L370)可能继续处理其他角色的成功结果。强制收齐全部行动后再结算由场景和调度器决定。真实套餐扣费、原生会话恢复和跨引擎组合均不作为本 PR 的合并条件。
