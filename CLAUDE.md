# CLAUDE.md

本文件为Claude Code（claude.ai/code）在处理此仓库中的代码时提供指导。

## 概述

这是一个本地**Claude Code插件市场**（`hd-dev-tools`）。它托管可通过插件市场配置加载的Claude Code插件。该市场是自包含的——所有插件均位于`plugins/`目录下，并通过相对路径引用。

## 仓库结构

```
.claude-plugin/marketplace.json    # 市场定义（名称、所有者、插件注册表）
plugins/
  <插件名称>/
    .claude-plugin/plugin.json     # 插件元数据（名称、版本、作者）
    commands/                      # 斜杠命令（可选附带前置元数据的Markdown文件）
    agents/                        # 自定义子代理定义
    hooks/                         # 事件钩子处理器
    skills/                        # 自定义技能定义
.claude/                           # 本地Claude Code配置（被git忽略）
```

## 插件系统架构

- **市场层**（`.claude-plugin/marketplace.json`）：声明市场身份及其包含的插件。每个插件条目包含`name`和`source`（指向插件目录的相对路径）。
- **插件层**（每个插件的`.claude-plugin/plugin.json`）：每个插件声明自己的元数据——名称、版本、描述、作者。
- **能力目录**：每个插件可贡献`commands/`、`agents/`、`hooks/`和`skills/`目录。空目录是为未来能力预留的框架。
- **命令文件**使用带可选YAML前置元数据的Markdown格式：
  - `title`：命令显示名称
  - `read_only: true`：声明该命令不会修改文件
  - `type: 'command'`：将文件标识为命令定义

## 当前插件：development-tools

提供两个与提交相关的斜杠命令：

| 命令 | 文件 | 行为 |
|---------|------|----------|
| `/commit` | `commands/commit.md` | 分析暂存区差异，建议带表情符号的常规提交信息，支持拆分为多个提交。交互式——让用户选择。 |
| `/commit_fast` | `commands/commit_fast.md` | 相同的差异分析，但自动选择第一条建议并立即提交，无需确认。无Claude共同作者脚注。 |

两个命令均使用**中文**编写提交信息，并使用带表情符号的常规提交格式（例如：`✨ feat: 添加用户认证`）。

## 创建新插件

1. 在`plugins/<插件名称>/`下创建目录
2. 添加包含`name`、`version`、`description`、`author`的`.claude-plugin/plugin.json`文件
3. 在`.claude-plugin/marketplace.json`的`plugins[]`下注册插件，包含`name`和`source`
4. 在`commands/`、`agents/`、`hooks/`或`skills/`中添加Markdown格式的能力文件

## 重要提示

- `.claude/`位于`.gitignore`中——其中的配置仅限本地使用，不会被提交
- `.claude/commands/`中的命令镜像插件命令，在开发期间作为仓库级别的默认值
- `plugins/*/agents/`、`hooks/`和`skills/`目录仅作为框架存在，目前没有活跃内容