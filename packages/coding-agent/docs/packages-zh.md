# Pi 包

Pi 包将扩展、技能、提示词模板和主题作为单个单元安装和分发。当定制内容应通过 npm 或 git 共享，或多个资源属于同一整体时，使用包。

包是普通目录或 npm 包。它可以提供常规资源目录，通过 `pi` 键在 `package.json` 中声明显式路径，并携带自己的运行时依赖。

## 安装和管理包

从 npm、git 或本地路径安装：

```bash
pi install npm:@example/pi-tools@1.0.0
pi install git:github.com/example/pi-tools@v1
pi install ./local-package
```

`pi list` 显示已配置的包。使用 `pi remove <source>` 移除一个包，使用 `pi update --extensions` 协调包的安装状态。所有包命令和选项参见[命令行](cli.md#package-commands)。

如果已配置的包在启动时安装失败，例如 npm 无法访问注册表，Pi 会发出警告、跳过该包的资源并继续运行。Pi 会在下次启动或 `/reload` 时再次尝试安装它。`pi install` 和 `pi update --extensions` 仍会报告失败并以非零状态退出。

个人安装会写入 `~/.pi/agent/settings.json`。添加 `--local` 或 `-l` 可将包声明写入 `.pi/settings.json`。Pi 仅在授予项目信任后读取该文件中的声明。

项目包仅在项目信任确认后才会安装和加载。包可以执行扩展代码，并可以包含指示模型运行程序的技能。安装前检查第三方包源代码。在授予项目信任前检查项目包声明。

使用 `--extension` 或 `-e` 在单次调用中试用包，而不将其添加到设置：

```bash
pi -e npm:@example/pi-tools
```

Pi 将 `-e` 包缓存在 `~/.pi/agent/tmp/extensions/` 下，并在每次启动和 `/reload` 时检查它们。如果注册表中有与规范匹配的较新版本，npm 包会被重新安装。精确版本号（如 `@1.2.3`）不会被检查。git 包会被获取并重置到远程分支或 ref。如果某个 ref 是已检出的提交哈希，则不会获取。如果检查失败或启用了离线模式，Pi 会加载缓存副本。

## 选择来源

| 来源 | 示例 | 行为 |
|---|---|---|
| npm | `npm:@example/pi-tools@1.0.0` | 安装在 Pi 的 npm 目录下 |
| git | `git:github.com/example/pi-tools@v1` | 克隆并协调到选定的 ref |
| URL | `https://github.com/example/pi-tools` | 视为 git 来源 |
| 本地 | `./pi-tools` | 从解析后的路径加载，不复制 |

带版本号的 npm 规范会被固定。Git 标签和提交也会被固定；包更新会协调检出内容，但不会移动已配置的 ref。

相对本地路径从包含它们的设置文件解析。文件路径加载一个扩展。目录遵循常规包发现规则。

## 创建包

最简单的包使用常规目录：

```text
my-pi-package/
├── package.json
├── extensions/
├── skills/
├── prompts/
└── themes/
```

如果没有 `pi` 清单，Pi 会从这些目录中发现 TypeScript 和 JavaScript 扩展、技能目录、Markdown 提示词和 JSON 主题。

当资源位于其他位置或需要过滤时，使用显式清单：

```json
{
  "name": "my-pi-package",
  "keywords": ["pi-package"],
  "pi": {
    "extensions": ["./src/extension.ts"],
    "skills": ["./resources/skills"],
    "prompts": ["./resources/prompts/*.md"],
    "themes": ["./resources/themes/*.json"]
  }
}
```

路径相对于包根目录。数组接受 glob 模式和排除项。当 glob 遍历无法发现以点开头或符号链接的资源根目录时，请直接列出它们。

`pi-package` 关键字使 npm 包有资格在 [Pi 包展示库](https://pi.dev/packages)中被发现。可选的 `pi.image` 和 `pi.video` 字段会添加展示库预览。

## 显示变更日志

包更新后，Pi 可以显示更改内容。在下一次全新启动时，Pi 读取包变更日志，并在“Extension Updates”下显示比上次所见版本更新的条目，方式与其显示自身变更日志相同。Pi 首次看到某个包时，会记录版本而不显示任何内容。

这适用于至少加载一个扩展的包。仅提供技能、提示词模板或主题的包不会显示变更日志。

默认情况下，Pi 从包根目录读取 `CHANGELOG.md`。将 `pi.changelogPath` 指向包内的另一个文件，或将其设置为 `""` 以禁用变更日志：

```json
{
  "name": "my-pi-package",
  "version": "1.2.0",
  "pi": {
    "changelogPath": "./docs/CHANGELOG.md"
  }
}
```

使用与 Pi 变更日志相同格式的版本标题，例如 `## [1.2.0]` 或 `## 1.2.0 - 2026-01-01`。条目会与 `package.json` 中的 `version` 字段匹配，因此 git 包仅在该字段增加时显示变更日志。`collapseChangelog` 设置会将本节压缩为每个包一行，例如 `Updated my-pi-package to v1.2.0.`。与 Pi 自身的变更日志不同，`/changelog` 不显示包变更日志，因此请阅读包的变更日志文件或仓库以了解详情。

## 声明依赖

将扩展导入的运行时包放入 `dependencies`。Pi 在安装 npm 或 git 来源的包时，也会安装包的依赖。

Pi 向扩展和技能提供这些包：

- `@earendil-works/pi-ai`
- `@earendil-works/pi-agent-core`
- `@earendil-works/pi-coding-agent`
- `@earendil-works/pi-tui`
- `typebox`

在上方列出的宿主提供的包应在 `peerDependencies` 中声明为 `"*"` 范围，并且不要捆绑它们。Pi 会抑制受管理的 npm 包和使用 npm、pnpm 或 Bun 安装的 git 包的自动 peer 安装。本地包不会被安装或修改，因此其依赖树仍由包作者负责。

不要在 `dependencies` 中列出宿主提供的包。物理副本可能绕过编译后 ESM 中 Pi 的扩展模块映射，并创建重复的类、注册表和初始化工作。当 Pi 检测到此清单配置时，会报告扩展警告。作为依赖使用的其他 Pi 包必须包含在发布的 tarball 中，并通过其 `node_modules` 资源路径引用。

已安装的包以独立模块根加载。不要依赖两个包共享同一依赖实例，也不要依赖一个包解析另一个包未声明的依赖。

## 选择包资源

设置中的对象形式会收窄从包加载哪些资源：

```json
{
  "packages": [
    {
      "source": "npm:@example/pi-tools",
      "extensions": ["extensions/*.ts", "!extensions/legacy.ts"],
      "skills": [],
      "prompts": ["prompts/review.md"]
    }
  ]
}
```

对每种资源类型：

- 省略属性以加载包允许的所有内容。
- 使用 `[]` 不加载该类型的任何内容。
- 使用 `!pattern` 排除 glob 匹配项。
- 使用 `+path` 包含一个精确的允许路径。
- 使用 `-path` 排除一个精确路径。

过滤器会收窄包清单。它们不会公开包本身未声明的资源。

运行 `pi config` 以启用或禁用发现的资源以及 Pi 的内置扩展。它从个人配置开始；按 Tab 切换作用域，或运行 `pi config --local` 从项目覆盖项开始。

## 了解作用域和身份

同一个包可以出现在个人设置和项目设置中。项目条目通常会替换个人条目。使用 `autoload: false` 时，项目条目则作为个人包的过滤增量生效。

Pi 通过包名称标识 npm 包，通过不带 ref 的仓库 URL 标识 git 包，通过解析后的绝对路径标识本地包。这可以防止同一个包通过等效声明被加载两次。

在打包前，使用[扩展](extensions.md)、[技能](skills.md)、[提示词模板](prompt-templates.md)和[主题](themes.md)设计每种资源。
