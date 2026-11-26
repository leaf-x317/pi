# 技能

技能为 Pi 提供特定类型工作所需的专门指令和支持文件。Pi 按名称和描述展示每个可用技能，然后仅在任务需要时加载其完整指令。

当工作流需要的上下文多于提示词模板，但不需要新的可执行集成点时，使用技能。技能可以将脚本、参考资料和资源与其指令捆绑在一起。

Pi 实现 [Agent Skills 规范](https://agentskills.io/specification)。大多数无效字段会产生警告，而不是阻止启动。

## 创建技能

技能是包含 `SKILL.md` 的目录：

```text
pdf-tools/
├── SKILL.md
├── scripts/
│   └── extract.sh
├── references/
│   └── formats.md
└── assets/
    └── template.json
```

`SKILL.md` 以 frontmatter 开头，后接直接指令：

```markdown
---
name: pdf-tools
description: Extract text and tables from PDF files. Use when reading, converting, or inspecting PDFs.
---

# PDF tools

Read `references/formats.md` before converting a document. Run scripts relative to this skill directory.
```

描述决定模型何时考虑加载技能。同时说明技能做什么以及何时适用。避免使用“帮助处理 PDF”之类的描述，这类描述没有提供足够的路由信息。

引用捆绑文件时，使用相对于技能目录的路径。Pi 会告诉模型技能所在位置，以便它解析这些路径。

## 了解技能如何加载

启动时，Pi 扫描配置的技能位置，并将每个技能的名称、描述和路径添加到系统提示词中。它不会添加完整指令。

当任务匹配时，模型读取 `SKILL.md` 并遵循其指令。这使详细指导在需要之前不进入上下文。模型可能无法加载相关技能，因此需要强制加载时，使用 `/skill:name`。

`/skill:name` 后的参数会作为用户请求追加到已加载的指令中：

```text
/skill:pdf-tools extract report.pdf
```

当技能只应通过其显式命令提供时，在 frontmatter 中设置 `disable-model-invocation: true`。`enableSkillCommands` [设置](settings.md) 控制技能命令是否出现在交互式命令发现中；手动输入的 `/skill:name` 命令仍然有效。

<a id="choose-where-it-loads"></a>

## 将其添加到 Pi

将技能放在用户或项目技能目录中。包含 `SKILL.md` 的目录会被递归发现。

Pi 还支持 Agent Skills 位置 `~/.agents/skills/` 和 `.agents/skills/`。项目 `.agents/skills/` 目录从工作目录开始，逐级向上发现，如果存在仓库根目录则在该处停止。

Pi 接受一些独立的 Markdown 技能，但包含 `SKILL.md` 的目录是可移植形式，应优先采用。其他位置参见[设置](settings.md#resources)和 [Pi 包](packages.md)。

项目技能可以指示模型运行脚本或修改文件。授予项目信任前，请检查不熟悉的技能及其支持文件。

## 编写可移植的 frontmatter

Agent Skills 规范定义了以下字段：

| 字段 | 用途 |
|---|---|
| `name` | 命令和显示名称 |
| `description` | 向模型显示的路由描述 |
| `license` | 许可证名称或捆绑的许可证文件 |
| `compatibility` | 环境要求 |
| `metadata` | 附加键值元数据 |
| `allowed-tools` | 实验性的预批准工具列表 |
| `disable-model-invocation` | 从模型自动选择中隐藏该技能 |

名称使用小写字母、数字和连字符，不得有前导、尾随或连续连字符。名称最多可包含 64 个字符；描述最多可包含 1024 个字符。

Pi 不要求声明的名称与父目录一致，也不会为此发出警告。其他 Agent Skills 实现可能强制执行该要求，因此名称一致仍是可移植的选择。

格式错误的 `SKILL.md` 文件以及没有描述的已声明技能不会被加载。名称冲突时保留第一个发现的技能，并产生警告。

## 验证和分享技能

从技能可被发现的位置运行 Pi，然后检查启动诊断信息和 `/skill:name` 命令。在活动会话中编辑技能后，运行 `/reload`。

使用 [Pi 包](packages.md)通过 npm 或 git 分发一个或多个技能。将环境设置保留在技能内部，并在包中声明任何必需的运行时依赖。

示例参见 [Anthropic 技能集合](https://github.com/anthropics/skills)和 [Pi 技能集合](https://github.com/badlogic/pi-skills)。
