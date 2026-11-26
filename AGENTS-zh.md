# 开发规则

## 对话风格

- 回答保持简短、简洁
- 提交、issue、PR 评论或代码中不使用 emoji
- 不要空话或欢快的填充文字（例如用 "Thanks @user"，而不是 "Thanks so much @user!"）
- 只使用技术性文字，直接表达
- 使用简洁、清晰、简单的语言。使用前先解释无法避免的术语。
- 按以下方式解释非平凡的设计和问题：问题、具体示例或简短执行轨迹，然后是解决方案。说明为什么该解决方案必要，并将其与可选的复杂性区分开。
- 相比于抽象总结、密集术语或未经解释的变更列表，更倾向于具体行为和简短示例。
- 当用户提问时，先回答问题，然后再进行编辑或运行实现命令。
- 当回应用户反馈或分析时，先明确说明你同意还是不同意，然后再说明你改了什么。

## 代码质量

- 在进行大范围变更之前、在编辑尚未完整检查的文件之前，以及在被要求调查或审计时，完整阅读文件。不要依赖搜索片段进行大范围变更。
- 在推荐修复设计之前，检查同类实现（其他适配器、提供商、命令）如何处理同一关注点，并遵循该模式。如果你偏离该模式，说明原因。
- 除非绝对必要，否则不使用 `any`。
- 永远不要用 `in` 区分类型化联合的成员（`"report" in entry`）：应创建带标签联合（一个 `kind` 字段）并基于标签进行 switch。`in` 仅用于信任边界处类型未知的值（线上输入、文件、Node 错误）、特性检测，以及已存储或冻结的线上格式——更改这些格式需要提升版本号（请在注释中说明）。
- 不要对 TypeScript 已保证类型的值做运行时检查（不要对类型化参数、类型化回调结果或类型化声明使用 `typeof`/`instanceof`/`Array.isArray`/形状守卫）。只在明确的信任边界（线上输入、经过 schema 检查的参数和 params）进行验证。
- 永远不要通过序列化来比较值（`JSON.stringify`、规范化 JSON、拼接的文本键）：每次比较都会分配内存，即使没有任何变化。如果值共享，则按标识比较；否则逐字段比较（对于名称集合：大小相同，且每个名称都在另一个集合中）。如果文本键不可避免（`Map` 键），只构建一次并保留它。
- 内联只有一个调用点的单行辅助函数。
- 在 node_modules 中检查外部 API 类型；不要猜测。
- **禁止内联导入**（`await import()`、`import("pkg").Type`、动态类型导入）。只使用顶层导入。
- 在 `packages/coding-agent` 中，通过 `src/config.ts` 中的辅助函数解析包资源。不要直接使用 `__dirname`；这些辅助函数会处理源码检出、npm 安装和独立二进制文件。
- 永远不要为了修复过时依赖的类型错误而删除或降级代码；应改为升级依赖。
- 在根配置检查的代码（`packages/*/src`、`packages/*/test`、`packages/coding-agent/examples`）中，只使用可擦除的 TypeScript 语法（Node strip-only 模式）：不使用参数属性、`enum`、`namespace`/`module`、`import =`、`export =` 或其他需要 JS 输出的构造。使用显式字段加构造函数赋值。
- 在删除看似有意保留的功能或代码之前，始终先询问。
- 除非用户要求，否则不要保留向后兼容性。
- 永远不要硬编码按键检查（例如 `matchesKey(keyData, "ctrl+x")`）。将默认值添加到 `TUI_KEYBINDINGS`（`packages/tui`）或 `APP_KEYBINDINGS`（`packages/coding-agent`），使它们保持可配置。
- 永远不要直接修改 `packages/ai/src/models.generated.ts`；应改为更新 `packages/ai/catalog/` 中的目录定义（见其 README），然后重新生成。包含生成的 `models.generated.ts` diff 始终可以，即使重新生成包含无关的上游模型元数据变更。`packages/ai/src/providers/data/` 中生成的模型数据已被 gitignore：永远不要暂存它，也不要在 git 历史中查找它。

## Chord v2 代码风格

用于 Chord v2（`packages/chord/src/`）及其测试在编写和审查时的约束。范本来自 pi-durable 的源码。

- 文件：每个文件一个概念，按概念命名；不要只有单个辅助函数的文件，不要大杂烩文件。第一行：一条说明该文件用途的注释。顺序：导入、导出的类型，然后是公共入口点优先，其辅助函数按使用顺序置于下方；常量紧挨在其第一个使用者上方。顶层声明之间空一行。按概念拆分文件，绝不按大小拆分：一个概念可以占据长文件（约 1,000 行以内没问题）；文件中出现第二个概念就是拆分的理由。
- 函数：每个导出都有一行文档注释，说明它做什么或保证什么。内联注释解释非显而易见的原因（成本、竞态、已决定的规则），绝不解释下一行做什么。函数应短小且职责单一（约 40 行需要说明理由；针对带标签联合的一个 `switch` 可以例外）。不要使用用于切换行为的布尔标志参数：使用两个函数或一个带标签的值。永远不要将相同的行写两次。上下文放在最后：必需参数，然后是 `context`/`ctx`（始终必需，如 Durable 中那样；仅在错误报告路径上可选），然后是可选的参数。
- 类型与检查：每个状态和结果都使用带标签联合。仅在 TypeScript 无法表达已决定的不变式时使用类型断言，并且每次断言都附上简短原因。其余每个运行时检查都要说明它服务的信任边界（线上输入、经过 schema 检查的 params 和参数、类型无法表达的声明策略）。同主机值是普通数据，按约定不可变：永远不要为了强制执行而复制、冻结或遍历它；仅当决策明确要求时冻结 Chord 拥有的元数据。不要针对损坏的适配器、调用方或我们自己的模块编写防御性代码。
- 成本与内存：不做决策未要求的热路径工作（遍历、复制、编译、每次调用分配）。执行计数工作的函数通过其上下文计数；调用点绝不为其他函数计数。缓存是以其所有者作为键的 `WeakMap`，每个缓存都有 GC 测试；不要模块级强缓存。
- 命名与 API：使用设计中的词汇（`params`、`binding`、`principal key`），不要发明同义词；使用已决定的 `ChordError` 代码和原因。只导出后续层或应用需要的内容。不设开发或测试模式，不设未经请求的选项。
- 测试：每个源文件一个测试文件，每个机制一个 `describe`，逐项落实层规范中的测试列表；通过内存遥测适配器进行成本防护；每个缓存和绑定都要有 GC 测试。每个切片还要在 `packages/chord/test/examples/NN-topic.ts` 中添加一个或多个可运行示例，每个示例一个主题，跨切片连续编号，作为 Chord 用户的参考编写（Durable 的 `test/examples/` 格式：包含展示内容和运行方式的头部、带注释的步骤、打印结果）。
- 切片：Chord v2 按垂直切片构建（`packages/chord/docs/slices.md`）。实现者和审查者完整阅读切片规范、`slices.md` 中的功能映射以及 `packages/chord/docs/design.md` 的全部内容，并对照这三者检查工作；切片规范引用设计章节只是用于定位，不是阅读范围的限制。
- 延期工作：任何留给后续切片的内容都会在同一次变更中写入 `packages/chord/docs/slices.md` 中该切片下的 "Carry-over" 一节；切片的规范和构建包含其章节的每个条目。
- 报告前：像陌生人一样从头到尾重新阅读每个变更文件；每个文件都必须无需来回跳转即可理解。然后运行 `npm run check` 和该层的测试。

## 审查

- 当审查者（子 agent 或其他会话）在其他审查者仍在审查期间提交报告时，不要零散地总结或转述他们的发现。等所有报告到齐后，再给出一份涵盖所有报告的单一报告。

## 命令

- 代码变更后（不是文档）：`npm run check`（完整输出，不要截取末尾）。在提交前修复所有错误、警告和信息级提示。它不运行测试。
- `apps/p2` 在根检查和根测试之外。p2 变更后还要运行 `cd apps/p2 && npm run check`；p2 的测试套件是 `cd apps/p2 && npm test`（TUI 测试需要 Node 26，浏览器测试需要 `CHROMIUM_BIN`）。
- 当某处需要构建输出（`dist/`）时运行 `npm run build`：导入构建后包的测试或基准测试、Durable 的 workerd 套件。Chord 和 Durable 的完整测试套件需要它：Chord 中启动 Node 进程或用 esbuild 打包的测试会从 `dist/` 加载工作区包（其余测试由其 vitest 配置从源码运行），而 Durable 会导入 pi-ai 的 `utils/*`，这些模块没有源码导出。永远不要用它来做类型检查或 lint：那是 `npm run check`，首选的检查。
- 除非用户要求，否则永远不要运行 `npm test`。
- 永远不要直接运行完整的 vitest 套件：它包含 e2e 测试，当存在 endpoint/auth 环境变量时会激活。对于所有非 e2e 测试，从仓库根运行 `./test.sh`。它只运行 `packages/*`。否则从包根运行特定测试：
  - Vitest：`node "$(git rev-parse --show-toplevel)/node_modules/vitest/dist/cli.js" --run test/specific.test.ts`
  - `packages/tui`（`node:test`）：`node --test test/specific.test.ts`
- 如果你创建或修改测试文件，运行它并反复修改测试或实现，直到通过。
- 对于 `packages/coding-agent/test/suite/`，使用 `test/suite/harness.ts` + faux 提供商。不要使用真实提供商 API、密钥或付费 token。
- 当为修复 GitHub issue 添加回归测试时，在测试旁边添加包含该 GitHub issue 编号的注释。
- 对于临时脚本，将它们 `write` 到临时文件（例如 `/tmp`），运行，必要时编辑，完成后删除。不要在 `bash` 命令中嵌入多行脚本。
- 除非用户要求，否则永远不要提交。

## 依赖与安装安全

- 将 npm 依赖和 lockfile 变更视为已审查的代码。直接来自注册表的依赖，包括内部工作区依赖，保持固定到精确版本。
- 更新 `undici` 时，你必须阅读目标版本的变更日志/发行说明，并在应用更新前评估任何变更是否可能影响功能。
- 在本地用 `npm install --ignore-scripts` 安装/更新依赖；用 `npm ci --ignore-scripts` 进行干净/CI 风格安装。除非用户要求，否则不要运行生命周期脚本。
- 如果依赖元数据发生变化，使用 `npm install --package-lock-only --ignore-scripts` 刷新 `package-lock.json`。
- 如果 `packages/coding-agent/install-lock/` 需要重新生成，运行 `node scripts/generate-coding-agent-install-lock.mjs`（使用 `--check` 或 `npm run check` 验证）。带生命周期脚本的新依赖需要审查，并在该脚本中显式加入允许列表条目；永远不要悄悄添加。
- 除非 `PI_ALLOW_LOCKFILE_CHANGE=1`，否则 pre-commit 会阻止 lockfile 提交。除非用户希望提交 lockfile 变更，否则不要绕过。

## Git

同一时间可能有多个 pi 会话在此 cwd 中运行，每个会话修改不同的文件。触及你自己变更之外的未暂存、已暂存或未跟踪文件的 Git 操作会破坏其他会话的工作。遵循以下规则：

提交：

- 只提交你在本次会话中修改的文件。
- 暂存显式路径（`git add <path1> <path2>`）；绝不使用 `git add -A` / `git add .`。
- 提交前运行 `git status`，确认只暂存了你的文件。
- `packages/ai/src/models.generated.ts` 始终可以随你的文件一起包含。
- 提交信息格式：`{feat,fix,docs}[(ai,tui,agent,coding-agent)]: <commit message> (optionally multiple lines)`。信息应翔实且简洁。

绝不运行（会破坏其他 agent 的工作或绕过检查）：

- `git reset --hard`、`git checkout .`、`git clean -fd`、`git stash`、`git add -A`、`git add .`、`git commit --no-verify`。

如果发生 rebase 冲突：

- 只解决你修改过的文件中的冲突。
- 如果冲突发生在你未修改的文件中，中止并询问用户。
- 永远不要强制推送。

## Issue 和 PR

参见 `CONTRIBUTING.md` 了解贡献者门槛（自动关闭工作流、`lgtm`/`lgtmi`、质量标准）。

审查 PR 时：

- 除非用户明确要求，否则不要运行 `gh pr checkout`、`git switch`，或以其他方式将工作树移动到 PR 分支。
- 使用 `gh pr view`、`gh pr diff`、`gh api`，以及针对已获取引用的本地 `git show`/`git diff`，在不切换分支的情况下检查 PR 元数据、提交和补丁。
- 如果你需要 PR 文件内容，将它们获取/读取到临时文件，或使用 `git show <ref>:<path>` 而不切换分支。

创建 issue 时：

- 为受影响的包添加 `pkg:*` 标签（`pkg:agent`、`pkg:ai`、`pkg:coding-agent`、`pkg:tui`）；使用所有适用标签。

发布 issue/PR 评论时：

- 将评论写入临时文件，并使用 `gh issue/pr comment --body-file` 发布（永远不要通过 `--body` 发布多行 markdown）。
- 保持评论简洁、技术性，并符合用户的语气。
- 每条 AI 发布的评论都以来源提示指定的 AI 生成免责声明行结尾（例如 `This comment is AI-generated by `/wr``）。

通过提交关闭 issue 时：

- 在提交信息中包含 `fixes #<number>` 或 `closes #<number>`，以便合并时自动关闭 issue。对于多个 issue，为每个 issue 重复关键字（`closes #1, closes #2`）；共享一个关键字（`closes #1, #2`）只会关闭第一个。

## 编写 p2 插件代码

在编写或审查 `apps/p2` 中的插件代码之前（服务器和 worker facet、契约、存储），完整阅读并遵循 [apps/p2/docs/plugin-practices.md](apps/p2/docs/plugin-practices.md)。

## 处理 p3 (Pi Roam) 包

在 `apps/p3` 中处理 p3（Pi Roam）包时，首先要阅读 [apps/p3/docs/README.md](apps/p3/docs/README.md)，然后按照其顺序完整阅读它列出的指南。遵循这些指南。

## 构建 p2 的 Web UI

要构建或修改 p2 的 Web UI（`apps/p2`），请加载并遵循 [.pi/skills/p2-ui.md](.pi/skills/p2-ui.md)。

## 使用 tmux 测试 pi 交互模式

要测试 pi 的交互模式，请加载并遵循 [.pi/skills/interactive-testing.md](.pi/skills/interactive-testing.md)。

## 变更日志

位置：`packages/*/CHANGELOG.md`（每个包一个）。

`## [Unreleased]` 下的章节：`### Breaking Changes`（需要迁移的 API 变更）、`### Added`、`### Changed`、`### Fixed`、`### Removed`。

规则：

- 所有新条目都放在 `## [Unreleased]` 下。先完整阅读该章节，然后追加到现有子章节；永远不要重复它们。
- 已发布版本章节（例如 `## [0.12.2]`）不可变；永远不要修改它们。
- 当工作针对 `main` 以外的分支时，不要创建变更日志条目

署名：

- 内部（来自 issue）：`Fixed foo bar ([#123](https://github.com/earendil-works/pi/issues/123))`
- 外部贡献：`Added feature X ([#456](https://github.com/earendil-works/pi/pull/456) by [@username](https://github.com/username))`

## 发布

有关发布准备、发布、验证或恢复，请加载并遵循 [.pi/skills/release.md](.pi/skills/release.md)。

## 用户覆盖

如果用户的指令与本文档中的任何规则冲突，请在覆盖前请求明确确认。只有在那之后才执行用户的指令。
