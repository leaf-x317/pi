# 提示词模板

提示词模板将 Markdown 文件转换为可复用的 `/` 命令。当你希望复用同一提示词，而不添加可执行行为或更大的一组支持指令时，使用提示词模板。

模板可以接受参数并出现在命令补全中。Pi 可以从个人配置、项目配置、显式路径或 Pi 包中加载模板。项目配置仅在授予项目信任后加载。

## 创建模板

创建 `~/.pi/agent/prompts/review.md`：

```markdown
---
description: Review staged git changes
argument-hint: "[focus]"
---
Review the staged changes. Focus on ${1:-correctness, security, and error handling}.
```

文件名会成为命令名，因此该模板可通过 `/review` 使用。`description` 会出现在命令补全中。如果省略它，Pi 使用第一个非空行。

`argument-hint` 是可选的。使用 `<angle brackets>` 表示必需参数，使用 `[square brackets]` 表示可选参数。

在活动会话中添加或更改模板后，运行 `/reload`。

<a id="invoke-a-template"></a>

## 使用模板

在编辑器中输入模板命令：

```text
/review
/review concurrency
```

Pi 在生成的文本进入 agent（智能体）之前展开模板。除非同名扩展命令处理它，否则扩展会先通过 `input` 事件接收原始输入。

模板支持以下替换：

| 语法 | 结果 |
|---|---|
| `$1`、`$2`、… | 一个位置参数 |
| `$@` 或 `$ARGUMENTS` | 所有参数以空格连接 |
| `${1:-default}` | 第一个参数，或默认值 |
| `${@:-default}` | 所有参数，或默认值 |
| `${@:N}` | 从位置 `N` 开始的参数 |
| `${@:N:L}` | `L` 个从位置 `N` 开始的参数 |

参数遵循类似 shell 的引号规则，因此 `/review "API compatibility"` 提供一个包含空格的参数。引号仅在参数开头才开始引用，因此 `doesn't` 等单词内部的撇号仍作为文本保留，没有闭合匹配的引号也保留为文本。在带引号的参数内，同一引号字符前的反斜杠会使其保留为文本，因此 `/review "the \"fast\" path"` 提供 `the "fast" path`；其他反斜杠按输入原样保留。

<a id="choose-where-it-loads"></a>

## 将其添加到 Pi

将模板放在用户或项目提示词目录中。常规提示词目录只加载其中直属的 `.md` 文件。

设置和包可以选择嵌套的 Markdown 文件；包清单可以通过显式路径和 glob 来收窄发现范围。这些选项参见[设置](settings.md#resources)和 [Pi 包](packages.md)。

项目模板在授予信任后成为编辑器中的命令。在信任不熟悉的项目前，检查其内容。参见[安全](security.md#understand-project-trust)。
