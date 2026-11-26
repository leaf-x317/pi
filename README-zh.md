<p align="center">
  <a href="https://pi.dev">
    <img alt="pi logo" src="https://pi.dev/logo-auto.svg" width="128">
  </a>
</p>
<p align="center">
  <a href="https://discord.com/invite/3cU7Bz4UPx"><img alt="Discord" src="https://img.shields.io/badge/discord-community-5865F2?style=flat-square&logo=discord&logoColor=white" /></a>
  <a href="https://www.npmjs.com/package/@earendil-works/pi-coding-agent"><img alt="npm" src="https://img.shields.io/npm/v/@earendil-works/pi-coding-agent?style=flat-square" /></a>
</p>

> 来自新贡献者的新 issue 和 PR 默认会被自动关闭。维护者每天会审查被自动关闭的 issue。参见 [CONTRIBUTING.md](CONTRIBUTING.md)。

# Pi

Pi 是一个极简、可扩展的 agent harness（智能体运行框架），你可以把它打造成你自己的样子。

让 Pi 适应你的工作流，而不是反过来。你可以用[扩展](packages/coding-agent/docs/extensions.md)、[技能](packages/coding-agent/docs/skills.md)、[提示词模板](packages/coding-agent/docs/prompt-templates.md)和[主题](packages/coding-agent/docs/themes.md)来定制 Pi。把它们打包成 [Pi 包](packages/coding-agent/docs/packages.md)，通过 npm 或 git 分享。

Pi 自带强大的默认行为，但刻意不包含子智能体（sub-agents）和计划模式（plan mode）等功能。你可以让 Pi 构建你想要的功能，或安装一个按你的方式实现它的包。

你可以[交互式](packages/coding-agent/docs/usage.md)使用 Pi，在[打印或 JSON 模式](packages/coding-agent/docs/cli.md)下自动化运行，通过 [RPC](packages/coding-agent/docs/rpc.md) 控制它，或用 [Pi TypeScript SDK](packages/coding-agent/docs/sdk.md) 构建应用。真实集成示例见 [OpenClaw](https://github.com/OpenClaw/OpenClaw)。

## 快速开始

安装命令行界面：

```bash
curl -fsSL https://pi.dev/install.sh | sh
```

在 Windows 上：

```shell
powershell -c "irm https://pi.dev/install.ps1 | iex"
```

安装器会锁定所有依赖，并用 `pi update` 更新 Pi。也可以直接用 npm 安装，但它不会锁定传递依赖：

```bash
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
```

Pi 需要 Node.js 22.19 或更新版本。macOS、Linux 和 Windows 安装器会在需要时自动安装。正常的 npm 安装不需要依赖的生命周期脚本。

在你希望 Pi 工作的目录中启动 Pi：

```bash
cd /path/to/project
pi
```

要使用内置的 AI 提供商，在 Pi 内运行 `/login` 连接订阅或 API key。然后给 Pi 一个任务。

完整的安装和使用说明见[文档](https://pi.dev/docs/latest)，演示见 [pi.dev](https://pi.dev)。

## 使用 Nix 运行

```bash
nix run github:earendil-works/pi/stable
```

`stable` 指向最新发布版。用 `nix profile add github:earendil-works/pi/stable` 安装，用 `nix profile upgrade pi` 更新。可用发布标签（如 `github:earendil-works/pi/v1.0.0`）固定版本，或用 `github:earendil-works/pi` 获取 `main` 上未发布的变更。Nix 会从源码构建 Pi。

支持 Linux 和 macOS 上的 ARM64 和 x86-64。用 `nix build .` 或 `nix run .` 构建或运行你的 checkout。

Nix 构建在离线环境下进行，因此内置的模型数据来自 `nix/model-catalog.json` 中固定的 pi.dev 模型目录版本。运行时，Pi 仍照常覆盖来自 pi.dev 的更新目录数据。当该固定版本与 checkout 不再匹配时（例如新增了提供商或新的模型类型），Nix 工作流会在 `main` 上替换它。手动刷新：

```bash
npm run update:model-catalog-pin
```

## 包

本 monorepo 包含 Pi CLI 及其支撑库。

| 包 | 说明 |
|---------|-------------|
| **[@earendil-works/chord](packages/chord)** | 跨进程应用的对象运行时：契约、文档、存储、链接、支持热重载的插件、HTTP、worker、Web 与终端客户端 |
| **[@earendil-works/pi-telemetry](packages/telemetry)** | 厂商中立的遥测契约、参考适配器、一致性测试和带类型的 schema |
| **[@earendil-works/pi-ai](packages/ai)** | 统一的多提供商 LLM API（OpenAI、Anthropic、Google 等） |
| **[@earendil-works/pi-durable](packages/durable)** | 持久化的对话、任务和文档运行时 |
| **[@earendil-works/pi-agent-core](packages/agent)** | 支持工具调用和状态管理的 agent 运行时 |
| **[@earendil-works/pi-coding-agent](packages/coding-agent)** | 交互式编码 agent CLI |
| **[@earendil-works/pi-tui](packages/tui)** | 支持差分渲染的终端 UI 库 |

Slack/聊天自动化与工作流见 [earendil-works/pi-chat](https://github.com/earendil-works/pi-chat)。

## 权限与容器化

Pi 不包含用于限制文件系统、进程、网络或凭据访问的内置权限系统。默认情况下，它以启动它的用户和进程的权限运行。

如果你需要更强的隔离边界，请对 Pi 进行容器化或沙箱化。三种模式见 [packages/coding-agent/docs/containerization.md](packages/coding-agent/docs/containerization.md)：

- **Gondolin 扩展**：将 `pi` 和提供商认证保留在宿主机上，同时把内置工具和 `!` 命令路由到本地 Linux 微型虚拟机中。
- **普通 Docker**：在本地容器中运行整个 `pi` 进程，实现简单隔离。
- **OpenShell**：在受策略控制的沙箱中运行整个 `pi` 进程。

## 贡献

贡献指南见 [CONTRIBUTING.md](CONTRIBUTING.md)，项目特定规则（面向人类和 agent）见 [AGENTS.md](AGENTS.md)。Pi 的长期规划可在 [RFC](https://rfc.earendil.com/keyword/pi) 中查看。

## 开发

```bash
npm install --ignore-scripts  # 安装所有依赖，不运行生命周期脚本
npm run build         # 刷新模型数据，然后构建所有包
npm run build:offline # 使用现有模型数据重新构建，不访问网络
npm run check         # 运行 lint、格式化和类型检查
./test.sh            # 运行测试（无 API key 时跳过依赖 LLM 的测试）
./pi-test.sh         # 从源码运行 pi（可在任意目录运行）
```

### 在 monorepo 之外使用本地包

把所有公开包构建成一套一致的本地产物：

```bash
npm run pack:packages -- --out .artifacts/pi-packages
```

这会先刷新模型数据再构建 `pi-ai`。若模型数据已就绪、想避免网络访问，传入 `--offline-model-data`。

然后配置一个外部项目使用其中一个包，并从同一套产物中解析它所有的 Pi 依赖。默认使用 npm：

```bash
node scripts/use-local-packages.mjs \
  --manifest .artifacts/pi-packages/manifest.json \
  --consumer ../my-project \
  --package @earendil-works/pi-durable \
  --package @earendil-works/pi-agent-core
cd ../my-project
npm install --ignore-scripts
```

对于 pnpm 项目，把 `--consumer` 指向 workspace 根目录：

```bash
node scripts/use-local-packages.mjs \
  --manifest .artifacts/pi-packages/manifest.json \
  --consumer ../my-project \
  --package @earendil-works/pi-agent-core \
  --package-manager pnpm
cd ../my-project
pnpm install --ignore-scripts
```

每个直接依赖重复一次 `--package`。该命令会用带内容哈希的本地 `file:` 引用更新使用方的 `package.json`。传递依赖的覆盖会写入 npm 的 `package.json` 或 pnpm 的 `pnpm-workspace.yaml`。安装或更新使用方期间请保持产物目录可用。修改 Pi 源码后需重新运行这两条命令。

## 从发布源码构建独立二进制文件

GitHub release 包含一个带版本号的源码归档，并由该 release 的 `SHA256SUMS` 文件校验。解压后运行与官方二进制相同的构建脚本：

```bash
VERSION="<release-version>"
tar -xzf "pi-${VERSION}-source.tar.gz"
cd "pi-${VERSION}"
./scripts/build-binaries.sh --offline-model-data --platform linux-x64 --out "$PWD/out"
```

归档包含发布版的模型数据和原生预编译产物。`--offline-model-data` 会直接使用该模型数据而不刷新提供商目录。该脚本会安装依赖并连同运行时资源一起构建可执行文件；若依赖已就绪，可传入 `--skip-install`。

## 供应链加固

我们把 npm 依赖变更视为需要审查的代码变更。

- 直接外部依赖锁定为精确版本。内部 workspace 包保持版本范围。
- `.npmrc` 设置 `save-exact=true` 和 `min-release-age=2`，避免 npm 解析到当天发布的依赖。
- `package-lock.json` 是依赖的权威来源。除非设置 `PI_ALLOW_LOCKFILE_CHANGE=1`，pre-commit 会阻止误提交 lockfile。
- `npm run check` 校验直接依赖的版本锁定、原生 TypeScript 导入兼容性，以及生成的 coding-agent 安装锁文件。
- pi.dev 安装器从 `packages/coding-agent/install-lock/` 安装（该目录由根 lockfile 生成），以锁定传递依赖。npm 包则不锁定传递依赖。
- 本地发布冒烟测试和 npm 发布使用同一个 tarball 打包器；npm 发布的是经过验证的 tarball，而不是重新打包 workspace 目录。
- 本地发布安装、文档中的 npm 安装和 `pi update --self` 在支持时都使用 `--ignore-scripts`。
- CI 使用 `npm ci --ignore-scripts` 安装，并有定时 GitHub 工作流运行 `npm audit --omit=dev` 和 `npm audit signatures --omit=dev`。
- 安装锁文件的生成对依赖生命周期脚本有显式允许列表；新增带生命周期脚本的依赖在审查前会导致检查失败。

## 分享你的开源编码 agent 会话

如果你用 Pi 或其他编码 agent 从事开源工作，请分享你的会话。

公开的 OSS 会话数据能帮助改进编码 agent，使其基于真实任务、工具使用、失败与修复，而不是玩具基准。

完整说明见[这条 X 帖子](https://x.com/badlogicgames/status/2037811643774652911)。

要发布会话，请使用 [`badlogic/pi-share-hf`](https://github.com/badlogic/pi-share-hf)。设置说明见其 README.md。你只需要一个 Hugging Face 账号、Hugging Face CLI 和 `pi-share-hf`。

你也可以看[这个视频](https://x.com/badlogicgames/status/2041151967695634619)，其中演示了我如何发布自己的 `pi-mono` 会话。

我会定期在这里发布自己的 `pi-mono` 工作会话：

- [Hugging Face 上的 badlogicgames/pi-mono](https://huggingface.co/datasets/badlogicgames/pi-mono)

## 许可证

MIT

<p align="center">
  <a href="https://pi.dev">pi.dev</a> 域名由
  <br /><br />
  <a href="https://exe.dev"><img src="packages/coding-agent/docs/images/exy.png" alt="Exy 吉祥物" width="48" /><br />exe.dev</a> 慷慨捐赠
</p>
