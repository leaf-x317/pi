# SDK

`@earendil-works/pi-coding-agent` 将 Pi 嵌入 Node.js 或 Bun 进程。它提供对 agent（智能体）、会话、工具、模型以及命令行应用所用资源的直接 TypeScript 访问。

在进程内进行 TypeScript 集成时使用 SDK。对于与语言无关或隔离的子进程，见 [CLI 集成](cli-integration.md)。

```typescript
import { createAgentSession } from "@earendil-works/pi-coding-agent";

const { session } = await createAgentSession();

try {
  await session.prompt("What files are in the current directory?");
  console.log(session.getLastAssistantText());
} finally {
  session.dispose();
}
```

这会使用工作目录、已发现的资源、已存储的设置和已配置的凭据。`prompt()` 在运行结束时解析。

[完整的最小示例](../examples/sdk/01-minimal.ts)还会流式传输文本事件。所有 [SDK 示例](../examples/sdk/)都会随仓库一起进行类型检查。

<a id="session-management"></a>

## 会话生命周期

`createAgentSession()` 创建 `AgentSession`。会话拥有一个对话、其模型和工具、排队的消息、上下文压缩状态以及扩展运行时。

通过 `session.messages`、`session.model`、`session.thinkingLevel`、`session.systemPrompt` 和 `session.getActiveToolNames()` 读取当前状态。

`session.systemPrompt` 是只读的，返回当前生效的系统提示词，包括尚未发送给模型的更改。工具更改会在下一次请求之前向模型声明。

<a id="sessionmanager-api"></a>

### 会话存储

会话默认持久化。`SessionManager` 拥有持久化或内存中的条目树，并跟踪其活动叶节点。分支操作会更改该叶节点，但不会删除被放弃的分支。当 Pi 重建模型上下文时，管理器会选择活动分支并应用上下文压缩。

`SessionManager` 是最终确定的模型上下文的权威来源。要恢复外部历史，请使用包含这些条目的管理器构造会话。给 `session.agent.state.messages` 赋值不会替换持久化上下文。

当宿主不希望使用会话文件时，请使用内存中的管理器：

```typescript
import { createAgentSession, SessionManager } from "@earendil-works/pi-coding-agent";

const { session } = await createAgentSession({
  sessionManager: SessionManager.inMemory(),
});
```

关于创建、打开、继续、列出和 fork 会话，见经过类型检查的[会话示例](../examples/sdk/11-sessions.ts)。[会话文件格式](session-format.md)定义了持久化的 JSONL 契约，[消息类型](message-types.md)定义了对话记录中的值。确切的方法和签名请使用导出的 TypeScript 声明或 [`session-manager.ts`](../src/core/session-manager.ts)。

`cwd` 选择用于项目资源发现、上下文文件、会话分组和内置工具路径的工作区。当目标目录与 `process.cwd()` 不同时，请显式传入。

`session.dispose()` 会中止活动工作、使扩展上下文失效、断开与 agent 的连接并移除事件监听器。在不再需要会话时调用它。

`AgentSessionRuntime` 添加了 `newSession()`、`switchSession()`、`fork()` 和 `importFromJsonl()`。每个操作都会替换活动的 `AgentSession`，并为目标工作目录重新创建服务。

运行时替换后，订阅属于旧的 `AgentSession`，必须重新绑定。见[会话运行时示例](../examples/sdk/13-session-runtime.ts)。

## 发送提示词

`prompt()` 会处理扩展命令，并在普通用户消息进入 agent 之前展开基于文件的提示词模板。对于被接受的 agent 运行，它会在运行结束后解析，包括自动重试。

如果在会话已经流式传输时发送提示词，必须指明它应引导当前运行还是接在其后。不指定该选择而调用 `prompt()` 会被拒绝，而不会进行猜测。

引导消息会在当前助手回合及其工具调用之后进入。后续消息会在当前运行完成待处理工作之后进入。`steer()` 和 `followUp()` 直接提供这些行为；如果输入被排队（包括被扩展转换之后），它们返回 `"queued"`；如果扩展消费了输入，则返回 `"handled"`。

`abort()` 停止活动操作并等待会话变为空闲。`waitForIdle()` 会等待但不中止它。

## 订阅事件

当宿主需要流式输出时，请在发送提示词之前订阅：

```typescript
const unsubscribe = session.subscribe((event) => {
  if (event.type === "message_update" && event.assistantMessageEvent.type === "text_delta") {
    process.stdout.write(event.assistantMessageEvent.delta);
  }
});

try {
  await session.prompt("Explain this repository");
} finally {
  unsubscribe();
}
```

会话事件报告消息更新、工具执行、队列、上下文压缩、重试和运行生命周期变化。

`message_end` 包含权威的已完成消息。`agent_end` 标记一次底层 agent 运行的结束，但之后仍可能发生自动恢复或排队的工作。

当宿主需要知道 Pi 不会自动继续时，请使用 `agent_settled`。

## 配置会话

在没有覆盖配置的情况下，工厂会创建 `ModelRuntime`、基于文件的 `SettingsManager`、持久化 `SessionManager`、`DefaultResourceLoader` 以及配置的默认工具。

可以显式提供每个边界：

- `modelRuntime`、`model`、`thinkingLevel` 和 `scopedModels` 控制模型访问和选择。
- `settingsManager` 提供合并后的设置或内存配置。
- `sessionManager` 提供持久化或内存中的对话历史。
- `resourceLoader` 提供扩展、技能、提示词模板、主题和上下文文件。
- `tools`、`noTools`、`excludeTools` 和 `customTools` 控制活动工具集。

当你希望使用标准发现流程并选择性覆盖时，请使用 `DefaultResourceLoader`。当宿主完全拥有资源存储和发现时，请提供自定义 `ResourceLoader`。

<a id="inlineextension"></a>

内联扩展工厂可以通过 `DefaultResourceLoader` 提供。仅当需要在诊断信息和启动输出中拥有稳定名称时，才为其提供 `InlineExtension` 名称。当另一个扩展注册了某个工具、命令或标志，且其名称与该内联扩展在加载期间注册的名称相同时，带有 `replaceable: true` 的具名内联扩展会被跳过，而不是让两者带着冲突一起加载。CLI 的内置 codemode、工具搜索和 MCP 扩展是可替换的。带有 `builtin: true` 的具名条目不是内联扩展：它提供 `builtin:<name>` 扩展的代码，该扩展会像已配置的扩展文件一样加载。它默认加载，列在 `pi config` 中，并可通过 `extensions` 设置中的 `-builtin:<name>` 或 `noExtensions` 禁用；`additionalExtensionPaths: ["builtin:<name>"]` 可显式加载它。它在项目信任解析之后加载，因此无法处理 `project_trust`。CLI 的内置扩展使用它。

<a id="codemode-mcp"></a>

CLI 将 `codemode`、`tool_search` 和 MCP 作为内置扩展加载。SDK 会话不会这样做；请将 `createCodemodeExtension()`、`createToolSearchExtension()` 和 `createMcpExtension()` 添加到 `DefaultResourceLoader` 的 `extensionFactories` 中。`codemode` 和 `tool_search` 注册为未激活：可通过 `defaultTools` 设置启用它们（`["+codemode", "+tool_search"]` 会保留其他默认工具），或让 MCP 扩展激活它们：对于采用 `codemode` 暴露的服务器，使用 `codemode`；对于采用 `deferred` 暴露的服务器，使用 `tool_search`。MCP 扩展会在 `session_start` 时连接其服务器，因此请调用 `session.bindExtensions()`。见 [Codemode 与 MCP](../examples/sdk/14-codemode-mcp.ts)。

关于模型、工具、扩展和完全控制的重点示例，见[模型](../examples/sdk/02-custom-model.ts)、[工具](../examples/sdk/05-tools.ts)、[扩展](../examples/sdk/06-extensions.ts)和[完全控制](../examples/sdk/12-full-control.ts)。

## 示例

| 示例 | 用途 |
|---|---|
| [最小示例](../examples/sdk/01-minimal.ts) | 创建、发送提示词、观察并释放会话 |
| [自定义模型](../examples/sdk/02-custom-model.ts) | 选择模型和思考级别 |
| [系统提示词](../examples/sdk/03-custom-prompt.ts) | 替换或追加系统提示词 |
| [技能](../examples/sdk/04-skills.ts) | 发现、过滤和添加技能 |
| [工具](../examples/sdk/05-tools.ts) | 选择内置工具及其工作目录 |
| [扩展](../examples/sdk/06-extensions.ts) | 加载基于文件的扩展和内联扩展 |
| [上下文文件](../examples/sdk/07-context-files.ts) | 添加或替换项目说明 |
| [提示词模板](../examples/sdk/08-prompt-templates.ts) | 添加文件形式的提示词模板 |
| [凭据](../examples/sdk/09-api-keys-and-oauth.ts) | 配置凭据和模型存储 |
| [设置](../examples/sdk/10-settings.ts) | 提供基于文件或内存中的设置 |
| [会话](../examples/sdk/11-sessions.ts) | 控制会话持久化和恢复 |
| [完全控制](../examples/sdk/12-full-control.ts) | 替换默认发现和状态服务 |
| [会话运行时](../examples/sdk/13-session-runtime.ts) | 安全地替换活动会话 |
| [Codemode 与 MCP](../examples/sdk/14-codemode-mcp.ts) | 添加 `codemode`、`tool_search` 和 MCP 扩展 |

<a id="exports"></a>

## 资源

- [选择模型](models.md)介绍模型选择和兼容端点；[提供商](providers.md)介绍凭据和提供商特定设置。
- [配置](configuration.md)说明常规发现和设置；[设置](settings.md)列出所有设置项。
- [会话与上下文](sessions.md)说明会话行为；[会话格式](session-format.md)定义持久化条目；[消息类型](message-types.md)定义共享的对话记录值。
- [扩展](extensions.md)、[技能](skills.md)和[提示词模板](prompt-templates.md)记录通过 `ResourceLoader` 提供的资源。
- [CLI 集成](cli-integration.md)介绍进程内 SDK 集成之外的打印、JSON 和 RPC 替代方案。
