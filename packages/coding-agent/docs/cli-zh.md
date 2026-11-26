<a id="cli-and-modes-reference"></a>

# 命令行

本页介绍 Pi 内置的命令行命令和选项。运行 `pi --help`，或在命令后追加 `--help`，可查看你所安装版本的确切接口。顶层帮助还会列出已加载扩展注册的选项。

```sh
pi [options] [--] [@files...] [messages...]
pi install <source> [options]
pi remove <source> [options]
pi uninstall <source> [options]
pi update [target] [options]
pi list
pi config [options]
pi auth login <provider> [--api-key] [--no-browser]
pi auth logout <provider>
pi auth <check|print-api-key|print-bearer-token> [options]
pi mcp <add|remove|list|login|logout> [options]
```

<a id="modes"></a>

## 调用与输出

```sh
pi
pi --print "Summarize this repository"
git diff | pi --print "Review this change"
pi --mode json "Inspect this repository" > events.jsonl
```

当 stdin 和 stdout 都是终端时，Pi 会打开终端 UI，除非 `--print`、`--mode json` 或 `--mode rpc` 选择了其他接口。当任一数据流被重定向，且未选择 JSON 或 RPC 模式时，Pi 使用打印模式。关于交互式、打印、JSON、RPC 和 SDK 集成之间的选择，见 [CLI 集成](cli-integration.md)。

| 输入 | 行为 |
|---|---|
| `message` | 提供初始提示词 |
| `@path` | 在首个提示词中包含文本文件或图像 |
| 管道输入的 stdin | 将其内容前置到首个提示词 |
| `--` | 停止选项解析，使提示词可以以 `-` 开头 |

Pi 从当前工作目录解析 `@path`。工作目录还控制项目配置、资源发现和会话分组。

`--print` 控制 Pi 是否运行一次后退出。`--mode` 选择输出接口。当 stdin 和 stdout 都是终端时，`--mode text` 不会强制一次性执行；需要该行为时请使用 `--print`。

| 选项 | 行为 |
|---|---|
| `-p`, `--print` | 运行提供的提示词，将最终的助手文本写入 stdout，然后退出 |
| `--mode text` | 选择文本输出；当 stdin 和 stdout 都是终端时仍会打开终端 UI |
| `--mode json` | 运行提供的提示词，将 JSONL 事件写入 stdout，然后退出 |
| `--mode rpc` | 从 stdin 读取 JSONL 命令，并将响应和事件写入 stdout，直到关闭 |
| `--export <input> [output]` | 将会话文件导出为 HTML 后退出；省略 `output` 时推导目标路径 |

RPC 模式拒绝 `@file` 参数。JSON 和 RPC 模式将 stdout 保留给协议记录。见 [JSON 事件流](json.md) 和 [RPC 协议](rpc.md)。

<a id="model-options"></a>

## 模型

```sh
pi --model sonnet:high
```

关于模型选择，见 [选择模型](models.md)；关于凭据，见 [提供商](providers.md)。

- `--provider <name>`<br>
  将 `--model` 查找限制在一个提供商内。需要同时指定 `--model`。
- `--model <pattern>`<br>
  按精确 ID 或 ID/名称的模糊匹配选择。接受 `provider/id` 以及可选的 `:<thinking>` 后缀。若有多个提供商匹配，Pi 优先选择已有凭据的提供商，否则要求指定 `--provider`。
- `--api-key <key>`<br>
  使用非持久化的 API key 覆盖项。需要通过 `--model` 或 `--models` 选择一个模型。它不会在提供同一模型的多个提供商之间做出选择。
- `--thinking <level>`<br>
  设置 `off`、`minimal`、`low`、`medium`、`high`、`xhigh` 或 `max`。它会覆盖 `--model` 后缀，并被限制在模型的能力范围内。
- `--models <patterns>`<br>
  设置用于启动和循环切换的逗号分隔范围。接受精确 ID、模糊匹配、不区分大小写的 glob 以及可选的 `:<thinking>` 后缀。若某个模型由多个提供商提供，则会为每个提供商各添加一次，并给出警告。
- `--list-models [search]`<br>
  列出可用模型，可选地按模糊搜索过滤，然后退出。

<a id="session-options"></a>

## 会话

```sh
pi --continue
```

关于继续、fork、命名和存储会话，见 [会话与上下文](sessions.md)。

- `-c`, `--continue`<br>
  继续当前目录最近的会话。
- `-r`, `--resume`<br>
  打开会话选择器，并在所选会话的工作目录中继续它。按 Tab 可包含其他目录中的会话。
- `--session <path|id>`<br>
  按文件路径或完整/部分 ID 打开会话，并在其工作目录中继续它。如果该 ID 只匹配到为其他目录存储的会话，Pi 会改为询问是否将其 fork 到当前目录。
- `--session-id <id>`<br>
  打开当前目录中 ID 匹配的现有会话，否则创建该会话。ID 接受字母、数字、`.`、`_` 和 `-`。
- `--fork <path|id>`<br>
  按文件路径或完整/部分 ID 选择会话，将其 fork 为当前目录中的新会话。
- `--session-dir <dir>`<br>
  覆盖存储和查找位置。它的优先级高于 `PI_CODING_AGENT_SESSION_DIR` 和 `sessionDir` 设置。
- `--no-session`<br>
  使用不持久化的内存中会话。
- `-n`, `--name <name>`<br>
  设置会话显示名称。

约束：

- 会话 ID 必须以字母或数字开头和结尾。
- `--fork` 不能与 `--session`、`--continue`、`--resume` 或 `--no-session` 组合使用。
- `--session-id` 不能与 `--session`、`--continue` 或 `--resume` 组合使用。与 `--fork` 组合可指定新 ID。

<a id="tool-options"></a>

## 工具

```sh
pi --tools read,grep,find,ls --print "Review this project"
```

关于配置默认工具选择，见 [设置](settings.md#tools)。

- `-t`, `--tools <list>`<br>
  用逗号分隔的允许列表替换默认选择，列表可包含内置、扩展或自定义工具。条目为工具名称或模式，其中 `*` 匹配任意字符。除非某个条目以 `mcp__` 开头，否则保留 MCP 工具（见 [MCP 工具](#mcp-tools)）。仅由 `+name` 和 `-name` 条目组成的列表不是允许列表；它会改为修改默认选择。
- `-xt`, `--exclude-tools <list>`<br>
  在所有其他选择选项之后禁用逗号分隔的工具名称或模式，包括 MCP 工具。
- `-nbt`, `--no-builtin-tools`<br>
  禁用默认内置工具，同时保留扩展和自定义工具。
- `-nt`, `--no-tools`<br>
  启动时禁用所有内置、扩展、自定义和 MCP 工具。

默认启用的工具是 `read`、`bash`、`edit` 和 `write`，除非 `defaultTools` 修改了它们。使用普通名称的 `--tools` 会替换整个选择，因此需要列出所有想要的工具。与 `defaultTools` 一样，它也接受仅由 `+name` 和 `-name` 条目组成的列表，用于从默认选择中添加或移除工具：`pi --tools +codemode,-write` 会保留其他默认工具，启用 `codemode` 并禁用 `write`。这些条目接受精确的工具名称，而不是 `*` 模式；若要按模式禁用工具，请使用 `--exclude-tools`。普通名称与 `+name`/`-name` 条目不能混用。`/reload` 会启用新添加到 `defaultTools` 的工具，但用 `-name` 移除的工具仍保持移除状态。

<a id="mcp-tools"></a>

`--tools` 选择向模型声明的工具。它不会移除 MCP 工具，MCP 工具的可调用范围由它们的[暴露](mcp.md#control-tool-exposure)设置决定：`pi --tools read,codemode` 仍可从 codemode 脚本调用所有 MCP 工具。没有任何条目指定或匹配的 MCP 工具，无论其暴露设置如何，都不会被直接声明；只有 `tool_search` 被列出时，才能加载它。一旦某个条目以 `mcp__` 开头，`--tools` 也会过滤 MCP 工具，因此下面只保留 `radius` 服务器的工具：

```sh
pi --tools read,bash,codemode,'mcp__radius__*'
```

MCP 资源工具（`list_mcp_resources`、`list_mcp_resource_templates`、`read_mcp_resource`）算作 MCP 工具。要移除 MCP 工具，请使用 `--exclude-tools 'mcp__*'` 或 [`--no-mcp`](#resource-options)。

| 内置工具 | 用途 |
|---|---|
| `read` | 读取文本文件和支持的图像 |
| `bash` | 运行 shell 命令 |
| `powershell` | 在 Windows 上运行 PowerShell 命令 |
| `edit` | 对现有文件应用精确的文本替换 |
| `write` | 创建或覆盖文件 |
| `grep` | 搜索文件内容 |
| `find` | 使用 glob 模式查找路径 |
| `ls` | 列出目录内容 |

内置扩展还会添加两个工具。它们默认关闭；当 MCP 服务器需要它们时，MCP 扩展会将其打开（见 [MCP](mcp.md#control-tool-exposure)）。要自行启用它们，请在 `--tools` 或 `defaultTools` 中指定它们的名称。

| 内置扩展 | 用途 |
|---|---|
| `codemode` | 运行调用其他工具的 JavaScript，例如通过 `Promise.allSettled` 并行调用；只有脚本的输出会到达模型 |
| `tool_search` | 搜索未向模型声明的工具（`codemode` 和 `deferred` 暴露，例如 MCP 工具），并为下一次调用声明匹配项 |

### 启用 codemode

要为每个会话启用 `codemode`，请将其添加到 `~/.pi/agent/settings.json` 或项目的 `.pi/settings.json` 中的默认工具列表：

```json
{
  "defaultTools": ["+codemode"]
}
```

这会保留 `read`、`bash`、`edit` 和 `write`，并添加 `codemode`。若只针对一次调用，请使用 `--tools` 添加它：

```sh
pi --tools +codemode
```

即使不使用 MCP，codemode 也很有用：脚本可以并行运行多个工具调用，在大型输出到达模型前进行过滤，通过 `models.classify()` 调用 TypeSafe 的 Jev 等决策模型（见 [使用决策模型](models.md#use-decision-models)），并通过 `models.generateImages()` 生成图像（见 [使用图像模型](models.md#use-image-models)）。

### codemode 如何工作

脚本在 QuickJS 沙箱中运行，并通过 `tools.<name>(args)` 访问其他工具。[Codemode](codemode.md) 介绍了脚本 API、工具的列出和查找方式、`store()` 与 `models` 全局对象，以及相关限制。

### 工具搜索

`tool_search` 默认关闭；可通过 `"defaultTools": ["+tool_search"]` 或 `--tools` 启用。它对尚未声明的工具使用与 `searchTools()` 相同的排序，并为下一次模型调用声明匹配项。已加载的工具会像其他工具变更一样记录在会话中，因此它们在该分支上保持已声明状态。

<a id="resource-options"></a>

## 资源

```sh
pi --extension ./review.ts
```

关于常规目录和项目信任，见 [配置](configuration.md)；关于配置的路径，见 [设置](settings.md#resources)；关于包来源，见 [Pi 包](packages.md)。

- `-e`, `--extension <path>`<br>
  加载扩展文件或目录，或内置扩展（例如 `builtin:mcp`），可重复指定。
- `-ne`, `--no-extensions`<br>
  禁用已发现、已配置和内置的扩展。显式指定的 `-e` 路径仍会加载，因此 `pi -ne -e builtin:mcp` 只保留内置 MCP 支持。
- `--no-mcp`<br>
  在本次运行中禁用内置 MCP 支持：不连接任何服务器，也没有 MCP 工具或 `/mcp`。它不会影响替换内置 MCP 支持的扩展。
- `--skill <path>`<br>
  加载技能文件或目录，可重复指定。
- `-ns`, `--no-skills`<br>
  禁用已发现和已配置的技能。显式指定的 `--skill` 路径仍会加载。
- `--prompt-template <path>`<br>
  加载提示词模板文件或目录，可重复指定。
- `-np`, `--no-prompt-templates`<br>
  禁用已发现和已配置的提示词模板。显式指定的 `--prompt-template` 路径仍会加载。
- `--theme <path>`<br>
  加载主题文件或目录，可重复指定。
- `--use-theme <name[/name]>`<br>
  为本次运行选择初始交互主题。
- `--no-themes`<br>
  禁用已发现和已配置的主题。显式指定的 `--theme` 路径仍会加载。
- `-nc`, `--no-context-files`<br>
  禁用 `AGENTS.md` 和 `CLAUDE.md` 发现。

资源路径仅适用于当前进程。相对路径从当前工作目录解析。

<a id="prompt-and-display-options"></a>

## 提示词与进程

```sh
pi --append-system-prompt ./instructions.md
```

关于保存的配置，见 [配置](configuration.md)；关于项目信任，见 [安全](security.md#understand-project-trust)；关于进程控制，见 [环境变量](environment-variables.md)。

- `--system-prompt <text|path>`<br>
  用文本或现有文件的内容替换默认系统提示词。
- `--append-system-prompt <text|path>`<br>
  将文本或现有文件追加到系统提示词，可重复指定。
- `--tui-mode <mode>`<br>
  使用 `fullscreen`（默认）或 `regular` 终端模式。
- `--verbose`<br>
  显示详细的交互式启动信息，覆盖 `quietStartup`。
- `-a`, `--approve`<br>
  在本次进程中信任项目本地配置和资源。
- `-na`, `--no-approve`<br>
  在本次进程中忽略受项目信任限制的项目本地配置和资源。
- `--offline`<br>
  禁用自动网络活动，包括模型目录刷新。等同于 `PI_OFFLINE=1`。
- `-h`, `--help`<br>
  显示帮助，包括已加载扩展注册的标志，然后退出。
- `-v`, `--version`<br>
  显示 Pi 版本，然后退出。

扩展可以注册额外的长选项。未知的短选项会被拒绝。

## 包命令

```sh
pi install npm:@scope/package
```

关于来源格式、过滤、安装和项目范围，见 [Pi 包](packages.md)。

### 常用任务

| 任务 | 命令 |
|---|---|
| 安装包 | `pi install <source>` |
| 列出已配置的包 | `pi list` |
| 移除包及其设置条目 | `pi remove <source>` |
| 配置加载哪些包资源 | `pi config` |

在 `install`、`remove`、`uninstall` 或 `config` 后添加 `--local` 或 `-l`，可使用项目设置而非全局设置。

### 更新 Pi 或包

运行不带目标的 `pi update` 会更新 Pi 本身。

| 任务 | 命令 |
|---|---|
| 更新 Pi | `pi update` |
| 更新所有已安装的包 | `pi update --extensions` |
| 更新一个已安装的包 | `pi update <source>` |
| 刷新模型目录 | `pi update --models` |
| 更新 Pi 和所有已安装的包 | `pi update --all` |

当所选更新包含 Pi 时，添加 `--force` 可重新安装 Pi。

当 Pi 由其他包管理器（例如 Nix）提供时，`pi update` 无法更新 Pi。请使用该包管理器更新 Pi，例如 `nix profile upgrade pi`。包和模型目录更新仍然可用。

#### 自定义更新命令

如果 Pi 由包装器或其他包管理器提供，请设置 `PI_SELF_UPDATE_COMMAND`，让 `pi update` 运行其更新命令：

```sh
export PI_SELF_UPDATE_COMMAND="mise use -g npm:{packageName}@{version}"
```

仅当 pi.dev 有更新版本时，`pi update` 才会运行该命令，并将 `{packageName}`、`{version}` 和 `{installSpec}`（`{packageName}@{version}`）替换为该版本。该值按空格拆分。对于包含空格的参数，请改用 `~/.pi/agent/settings.json` 中的 `selfUpdateCommand` 设置，这是一个 argv 数组，例如 `["nix", "profile", "upgrade", "pi"]`。

### 别名和命令选项

- `pi uninstall <source>` 是 `pi remove <source>` 的别名。
- `pi update --self`、`pi update self` 和 `pi update pi` 是 `pi update` 的别名。
- `pi update --extension <source>` 是 `pi update <source>` 的别名。
- `-a`, `--approve` 在单条命令中信任项目本地文件。`-na`, `--no-approve` 忽略受项目信任限制的项目本地文件。
- 在命令后追加 `-h` 或 `--help`，可查看其确切用法和选项约束。

## 凭据命令

`pi auth login <provider>` 在终端中登录提供商后退出，不启动会话。它使用账户登录并打开浏览器，类似于 `/login <provider>`。不支持账户登录的提供商会要求输入 API key。登录 Radius 时，如果尚无全局服务器使用该登录，还会将 Radius MCP 服务器添加到 `~/.pi/agent/mcp.json`。这需要交互式终端。

| 选项 | 说明 |
|---|---|
| `--api-key` | 保存 API key，而不是使用账户登录；读取密钥时不会回显 |
| `--no-browser` | 不打开浏览器；使用提供商的其他登录方式，例如通过 SSH 使用设备码。有多个方式时会询问。不能与 `--api-key` 同时使用 |

`pi auth logout <provider>` 移除 `pi auth login` 或 `/login` 存储的凭据，类似于 `/logout`。环境变量和 `models.json` 配置保持不变。未存储任何内容时，它以状态码 `0` 退出，因此可以安全地重复执行。

```sh
pi auth login radius
pi auth logout radius
pi auth check --provider openai --json
```

其他身份验证命令需要 `--provider <provider>` 或 `--model <model>`。支持的方法见 [提供商](providers.md)。

| 命令 | 说明 |
|---|---|
| `pi auth check` | 输出 `ready`、`not_ready` 或 `invalid`；分别以状态码 `0`、`1` 或 `2` 退出 |
| `pi auth print-api-key` | 输出解析后的 API key |
| `pi auth print-bearer-token` | 输出解析后的 OAuth bearer token |

| 选项 | 适用命令 | 说明 |
|---|---|---|
| `--provider <provider>` | 全部 | 解析某个提供商的凭据 |
| `--model <model>` | 全部 | 从模型解析凭据；可与 `--provider` 组合使用 |
| `--json` | `auth check` | 将结构化结果以 JSON 写出 |
| `--credentials` | `auth check` | 就绪时输出解析后的凭据 |
| `--no-refresh` | `auth check` | 不刷新过期的 OAuth 凭据；默认会刷新 |
| `--min-expiry <duration>` | `print-bearer-token` | 要求 token 剩余有效期达到指定值，使用 `ms`、`s`、`m` 或 `h`，例如 `30m` |

凭据输出命令会将密钥写入 stdout。

## MCP 命令

这些命令在会话之外工作，因此 agent（智能体）可以通过 `bash` 运行它们。见 [MCP 服务器](mcp.md)。

| 命令 | 说明 |
|---|---|
| `pi mcp add <server> [options] -- <command> [args...]` | 在 `mcp.json` 中添加或替换 stdio 服务器；`--env KEY=VALUE`（可重复）和 `--cwd <dir>` 设置其环境和工作目录。命令之后的参数会传递给它 |
| `pi mcp add <server> [options] --url <url>` | 添加或替换 streamable HTTP 服务器；`--header KEY=VALUE`（可重复）、`--bearer-token-env-var <NAME>`（发送 `Authorization: Bearer ${NAME}`）、`--oauth-client-id`、`--oauth-client-secret`、`--oauth-callback-port`、`--oauth-client-name` 和 `--oauth-client-registration`（`auto`、`cimd` 或 `dcr`）用于配置身份验证 |
| `pi mcp remove <server>` | 从 `mcp.json` 中移除服务器；已存储的 OAuth 凭据会保留 |
| `pi mcp list [--json]` | 连接每个启用的服务器，并输出其状态、工具和错误；当某个配置条目无效或某个启用的服务器未连接时，以 `1` 退出 |
| `pi mcp login <server> [-l] [--timeout <seconds>]` | 登录 OAuth 服务器：打开授权页面并等待浏览器；终端也接受粘贴的重定向 URL。`--timeout` 限制整个登录过程，包括向授权服务器发出的请求（默认 300 秒）。`-l` 要求服务器定义在项目的 `.pi/mcp.json` 中 |
| `pi mcp logout <server> [-l]` | 删除服务器已存储的 OAuth 凭据 |

`add` 和 `remove` 会修改 `~/.pi/agent/mcp.json`；使用 `--local`（`-l`）时修改当前目录中的 `.pi/mcp.json`。`add` 还接受 `--exposure <mode>`（见 [暴露](mcp.md#control-tool-exposure)）和 `--description <text>`，但不会连接服务器；运行 `pi mcp list` 检查服务器。

项目的 `.pi/mcp.json` 文件只会为已经受信任的项目读取。
