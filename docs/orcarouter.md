# 在宿主 Agent 中使用 OrcaRouter

[返回 README](../README.md) · [Canvas 凭证](credentials.md) · [CLI 手册](cli.md)

SJTU Canvas Skill 通过本地 CLI 获取课件、字幕和复习上下文，由宿主 Agent 调用模型整理最终笔记。OrcaRouter 接入在 **宿主 Agent 的 Provider 配置** 中完成；本仓库提供可直接参考的配置文件。

OrcaRouter 是可选项。安装或更新 skill 不会自动切换模型，也不会修改宿主 Agent 的配置。Canvas CLI 没有单独的模型调用开关。

## 1. 准备账号与模型

通过 [本项目的 OrcaRouter 推荐链接](https://www.orcarouter.ai/ref/ref_c7133ee212f94d67d796) 注册，在平台控制台创建自己的 API Key。该链接用于合作归因，维护者可能从推荐用户的实际消费中获得分成；是否使用由你决定。已有账号也可以直接使用自己的 Key，推荐归因以平台规则为准。

| 配置项 | 值 |
| --- | --- |
| API Base URL | `https://api.orcarouter.ai/v1` |
| 本文使用的密钥环境变量 | `ORCAROUTER_API_KEY` |
| 示例模型 ID | `orcarouter/auto`，也可换成平台当前提供的具体模型 ID |
| Hermes / OpenClaw 协议 | OpenAI-compatible Chat Completions |
| Codex CLI 协议 | OpenAI Responses API |

示例中的 `orcarouter/auto` 是自动路由，**不表示免费**。费用、工具调用能力、上下文长度与模型可用性以当前目录为准。只想尝试免费服务时，先查阅 [免费模型说明](https://docs.orcarouter.ai/routing/free-models) 和 [活动页面](https://www.orcarouter.ai/zh-CN/offers)，选择适合 Agent 工具调用的模型，并留意长课件、字幕可能超过免费请求限制。

只需配置你正在使用的 Agent。修改前保留原有配置，在现有结构中合并下方示例；不要用片段覆盖整个配置文件。

## 2. 选择宿主 Agent

### Hermes Agent

配置文件：[providers/hermes.yaml](providers/hermes.yaml)。

1. 将示例中的 `model` 字段合并到当前 Hermes 配置目录的 `config.yaml`（默认 `~/.hermes/config.yaml`）。这会将该配置的默认模型切到 OrcaRouter，请保留旧的 `model` 设置以便恢复。
2. 在同一 Hermes 配置目录的 `.env` 中加入 `ORCAROUTER_API_KEY="your_orcarouter_api_key"`，替换为自己的密钥。这里是 **Hermes 的 `.env`**，不是本 skill 或课程目录的 `.env`。
3. 启动新的 `hermes` 会话，查看 `/model` 并发送一条简单测试消息。

自定义端点使用 `provider: custom`，`base_url` 包含 `/v1`，`api_mode` 为 `chat_completions`。按 OrcaRouter 的 Hermes 指南，密钥名称使用 `ORCAROUTER_API_KEY`。如果使用了 Hermes profile 或自定义配置目录，请修改实际启用的那份配置。

恢复时通过 `hermes model` 选择原 Provider，或还原原来的 `model` 设置后开启新会话。

来源：[OrcaRouter 的 Hermes 配置指南](https://docs.orcarouter.ai/integrations/hermes-agent)。

### Codex CLI

配置文件：[providers/codex.toml](providers/codex.toml)。

1. 将 `[model_providers.orcarouter]` 表合并到 **用户级** `~/.codex/config.toml`，或实际 `CODEX_HOME` 下的 `config.toml`。保留现有 Provider 和默认模型。不要写到仓库内的 `.codex/config.toml`。
2. 让启动 Codex 的进程环境包含 `ORCAROUTER_API_KEY`；Codex 不会因为 skill 的 `.env` 中有这个变量就自动读取它。
3. 在准备好的终端中显式选择本次会话使用 OrcaRouter：

```bash
codex -c model_provider=orcarouter --model orcarouter/auto
```

配置使用 `wire_api = "responses"`。密钥通过 `env_key` 引用，真实 Key 无需写入 TOML。`~` 在 Windows 中表示用户目录。

该片段只注册 Provider；上述启动参数仅对该次启动生效。恢复时正常启动 Codex，或显式选择原 Provider。这里提供的是 CLI 用法，桌面客户端请以其支持的 Provider 配置方式为准。

来源：[OpenAI 配置参考](https://developers.openai.com/codex/config-reference/)、[单次启动覆盖配置](https://developers.openai.com/codex/config-advanced/)、[OrcaRouter 的 Codex 指南](https://docs.orcarouter.ai/integrations/codex-cli)。

### OpenClaw

配置文件：[providers/openclaw.json](providers/openclaw.json)。

1. 将片段合并到 `~/.openclaw/openclaw.json` 的现有 `models` 配置，保留已有 Provider。示例使用 `mode: "merge"`；如果你有意使用 `replace` 限定模型列表，请保留原模式，只添加新的 Provider。
2. 在运行 OpenClaw Gateway 的环境或其 `~/.openclaw/.env` 中设置 `ORCAROUTER_API_KEY`。JSON 中的 `${ORCAROUTER_API_KEY}` 是环境变量引用，不要替换成公开提交的真实密钥。
3. 重新加载配置后，在目标会话中选择：

```text
/model orcarouter/orcarouter/auto -s
```

第一个 `orcarouter` 是 OpenClaw 的 Provider 名，后面的 `orcarouter/auto` 是网关模型 ID。示例只添加候选 Provider，不修改 `agents.defaults.model.primary`。如果配置了模型允许列表，还需按当前 OpenClaw 版本将这个完整模型引用加入允许列表。

恢复会话原默认值时使用 `/model default -s`；如之前有单独选定的模型，再用 `/model` 选回它。

来源：[OrcaRouter 的 OpenClaw 指南](https://docs.orcarouter.ai/integrations/openclaw)、[OpenClaw 环境变量配置](https://docs.openclaw.ai/gateway/config-secrets-env)、[会话模型选择](https://docs.openclaw.ai/concepts/models)。

## 3. 验证并开始复习

先开一个不含课程资料的新会话，发送“请只回复：连接成功”，并在宿主 Agent 的模型状态和 OrcaRouter 控制台用量记录中核对实际 Provider / 模型。仅收到回复，不能证明请求一定经过了 OrcaRouter。模型测试可能产生费用。

然后确认 skill 可执行 `uv run main --help`，再使用 README 中的复习提示词。需要测试工具能力时，可让 Agent 读取一个普通本地文本文件并总结；课程查询仍需单独配置 Canvas Token 和 Cookie。

| 问题 | 检查项 |
| --- | --- |
| `401` / 认证失败 | Key 是否有效，是否放在宿主 Agent 实际读取的位置；不要使用 Canvas Token |
| 找不到模型 | 从当前 OrcaRouter 模型目录复制完整 ID，并核对 Key 的模型权限 |
| 找不到接口 | Base URL 是否包含 `/v1`；Codex 使用 Responses，Hermes / OpenClaw 示例使用 Chat Completions |
| 仍使用原 Provider | 确认启动参数、会话模型选择和实际配置目录；检查是否有旧会话覆盖 |
| 只会聊天、不会调用工具 | 检查模型工具调用支持和宿主工具权限，换用兼容的模型 |
| 长课件或多讲字幕被拒绝 | 按讲次拆分，检查上下文和免费请求限制；不要自动改用付费模型 |

提供给 Agent 的课件文本、字幕与对话可能发送到 OrcaRouter 及上游模型服务商。确认课程资料允许云端处理，并避免把 `.env`、Cookie、Token、API Key 或不必要的个人信息放入模型上下文。平台处理规则见 [Data Handling](https://docs.orcarouter.ai/operations/data-handling)。

## OSS 合作归因（维护者）

[合作计划页面](https://www.orcarouter.ai/zh-CN/built-with) 当前要求：公开仓库中包含实际的 Provider 配置、使用 GitHub 账号申请并验证仓库所有权、经人工审核后参与合作；仅在 README 中提及平台不算配置接入。

本仓库已提供 `docs/providers/` 中的三份配置，并在本页和 README 使用维护者提供的专属推荐链接。推荐链接用于新用户注册归因；配置 Base URL、填写项目名称或添加未经确认的请求头不能代替这一步。

发布这些改动后，在合作后台核对仓库审核状态、推荐链接和归因记录。仓库中的配置和链接不代表平台已审核通过或已经产生收益；分成比例与结算以合作后台的实际条款为准。

上述公开配置与接入要求核对于 2026-09-23。宿主版本变化时，以对应官方文档为准。
