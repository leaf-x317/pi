# 在隔离环境中运行 Pi

使用隔离环境来限制生成的命令可以访问或影响的文件、凭据、进程和网络服务。

你可以隔离整个 Pi 进程，也可以将 Pi 保留在宿主机上，并将选定的工具路由到隔离环境中。

## 选择隔离方法

| 方法 | Pi 运行位置 | 隔离内容 | 凭据处理 | 最适合 |
|---|---|---|---|---|
| 普通 Docker | 容器 | Pi、内置工具、`!` 命令和扩展 | 传入容器的凭据 | 直接的本地容器边界 |
| Docker Sandboxes | 托管沙箱 | Pi、内置工具、`!` 命令和扩展 | 提供商凭据保留在宿主机上，由代理替换 | 不暴露真实提供商密钥的托管本地隔离 |
| OpenShell | 本地或远程沙箱 | Pi、内置工具、`!` 命令和扩展 | 受策略控制的凭据和推理路由 | 文件系统、进程、网络和凭据策略 |
| Gondolin 扩展 | 宿主机 | 内置工具和 `!` 命令 | 已存储的 Pi 凭据保留在宿主机上，但命令会继承宿主机的环境变量 | 在保留宿主界面的同时，用本地微型虚拟机执行工具 |

该方法会改变扩展的运行位置。当整个 Pi 进程在隔离环境中运行时，其扩展也在那里运行。当宿主机上的 Pi 通过 Gondolin 委托内置工具时，其他扩展工具仍在宿主机上运行，除非它们也委托自己的工作。

## 确定 Pi 可以访问什么

隔离的进程仍然可以影响你暴露给它的资源：

- 读写模式的宿主机挂载会让 Pi 修改这些宿主机文件。
- 挂载 `~/.pi/agent` 会暴露你的 Pi 凭据、设置、扩展和会话。
- 传入容器的环境变量对容器内的进程可用。
- 网络访问可能允许代码或工具输出离开环境。
- 仅隔离工具不会约束宿主机上的 Pi 进程，也不会约束不使用隔离后端的扩展工具。

只暴露任务所需的工作文件夹、凭据和网络目标。当你不想让写入影响宿主机时，请使用只读挂载，或将文件复制到环境中再复制出来。

## 在普通 Docker 中运行 Pi

普通 Docker 提供了最简单的整进程容器边界。

### 构建镜像

创建 `Dockerfile.pi`：

```dockerfile
FROM node:24-bookworm-slim

RUN apt-get update \
  && apt-get install -y --no-install-recommends bash ca-certificates git ripgrep \
  && rm -rf /var/lib/apt/lists/*
RUN npm install -g --ignore-scripts @earendil-works/pi-coding-agent

WORKDIR /workspace
ENTRYPOINT ["pi"]
```

在包含该文件的目录中构建：

```bash
docker build -t pi-sandbox -f Dockerfile.pi .
```

### 启动 Pi

在你希望 Pi 访问的工作文件夹中运行：

```bash
docker run --rm -it \
  -e ANTHROPIC_API_KEY \
  -v "$PWD:/workspace" \
  -v pi-agent-home:/root/.pi/agent \
  pi-sandbox
```

将 `ANTHROPIC_API_KEY` 替换为你的提供商所需的凭据。名为 `pi-agent-home` 的卷会在多次运行之间保留容器本地的设置、凭据和会话。

除非容器应当访问宿主机上的 Pi 配置和凭据，否则不要挂载宿主机的 `~/.pi/agent`。

### 验证工作区

在 Pi 中运行：

```text
!pwd
```

该命令应报告 `/workspace`。`/workspace` 下的更改会写回已挂载的宿主机文件夹。如果这不可接受，请移除绑定挂载或改用只读挂载。

## 使用 Docker Sandboxes 运行 Pi

[Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) 在托管沙箱中运行完整的 Pi 进程。其代理可以将真实的提供商凭据保留在宿主机上，并在请求离开沙箱时进行替换。

在创建沙箱之前配置凭据。不要在沙箱内运行 `/login`，因为那会将真实凭据写入沙箱。

### 使用 Claude Pro 或 Max token

在装有 Claude Code 的机器上使用 `claude setup-token` 生成 token。如果已经配置了 `anthropic` secret，请先移除它，以免代理在 bearer token 之外再添加 API key 请求头：

```bash
sbx secret rm anthropic

sbx secret set-custom \
  --host api.anthropic.com \
  --env ANTHROPIC_OAUTH_TOKEN \
  --placeholder 'sk-ant-oat01-{rand}'
```

`sbx secret set-custom` 从标准输入读取真实 token。沙箱会收到一个 OAuth 形式的占位符，代理只会对发往已配置主机的请求替换它。

对于 Anthropic API key，请改用 `sbx secret set anthropic`。

### 启动 Pi

在你希望挂载的工作文件夹中运行：

```bash
sbx run --kit "docker.io/sbx/pi-kit:latest" pi
```

对于现有沙箱，请以非交互方式运行 Pi：

```bash
sbx exec <sandbox-name> -- pi -p "list the failing tests"
```

关于其他提供商、故障排除和镜像固定，见 [Pi kit 文档](https://github.com/docker/sbx-kits-contrib/tree/main/pi)。

## 使用 OpenShell 运行 Pi

[NVIDIA OpenShell](https://docs.nvidia.com/openshell/about/overview) 提供本地或远程沙箱，并支持文件系统、进程、网络、凭据和推理策略。

### 选择网关

每个沙箱都需要一个活动网关：

```bash
openshell gateway add <gateway-url> --name <name>
openshell gateway select <name>
```

### 创建沙箱

```bash
openshell sandbox create --name pi-sandbox --from pi -- pi
```

Pi、其内置工具、`!` 命令和扩展工具都在 OpenShell 边界内运行。

### 将文件传输到远程沙箱

远程网关不会绑定挂载宿主机的工作文件夹。请在沙箱内克隆仓库，或显式传输文件：

```bash
openshell sandbox upload pi-sandbox ./working-folder /workspace
openshell sandbox download pi-sandbox /workspace/working-folder ./working-folder-out
```

OpenShell 的推理路由可以将原始模型凭据保留在沙箱之外。配置后，将 Pi 指向网关暴露的相应 OpenAI 兼容或 Anthropic 兼容端点。

## 通过 Gondolin 路由工具

[Gondolin](https://github.com/earendil-works/gondolin) 是一个本地 Linux 微型虚拟机。其示例扩展将 Pi 进程和基于文件的提供商凭据保留在宿主机上，同时将内置工具和用户的 `!` 命令路由到虚拟机中。

虚拟机内的命令会继承宿主机进程环境。因此，通过环境变量提供的提供商密钥可能在虚拟机内可见。除非移除敏感变量或更改扩展的环境处理方式，否则不要将此模式用作凭据边界。

Gondolin 需要 Node.js 23.6 或更新版本，以及通过操作系统包管理器安装的 QEMU。

### 安装扩展

在 Pi 源码 checkout 中运行：

```bash
mkdir -p ~/.pi/agent/extensions
cp -R packages/coding-agent/examples/extensions/gondolin ~/.pi/agent/extensions/gondolin
cd ~/.pi/agent/extensions/gondolin
npm install --ignore-scripts
```

### 启动 Pi

在你希望挂载的工作文件夹中运行 Pi：

```bash
cd /path/to/working-folder
pi -e ~/.pi/agent/extensions/gondolin
```

该扩展会将宿主机工作文件夹挂载到虚拟机中的 `/workspace`，并覆盖 `read`、`write`、`edit`、`bash`、`grep`、`find` 和 `ls`。`/workspace` 下的文件更改会写回宿主机。

其他扩展工具仍在宿主机上运行，除非它们显式委托自己的操作。在添加可能绕过虚拟机边界的工具之前，请查看 [Gondolin 示例](../examples/extensions/gondolin/)。
