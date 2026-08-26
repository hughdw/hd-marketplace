# Skill 开发规范

本文档定义本项目 Skill 的目录结构规范，基于 [Skill Creator](https://github.com/claude-plugins/skill-creator) 的约定。

## 目录结构

每个 Skill 遵循以下标准布局：

```
skill/
├── SKILL.md                  ← 技能本体（YAML frontmatter + Markdown 指令）
├── evals/
│   └── evals.json            ← 测试用例定义（prompts + assertions）
├── scripts/                  ← 可执行脚本（可选）
├── references/               ← 参考文档（可选）
└── assets/                   ← 资源文件（可选）
```

### SKILL.md

技能本体，包含 YAML 前置元数据和 Markdown 指令。

前置元数据字段：

| 字段 | 必填 | 说明 |
|------|------|------|
| `name` | 是 | 技能标识符，短横线命名 |
| `description` | 是 | 技能描述，用于触发匹配（建议写充分以便准确触发） |

### evals/evals.json

测试用例定义，随 Skill 版本管理。

```json
{
  "skill_name": "example-skill",
  "evals": [
    {
      "id": 1,
      "prompt": "用户输入的测试 prompt",
      "expected_output": "预期结果的文字描述",
      "files": [],
      "expectations": [
        "可验证的断言语句 1",
        "可验证的断言语句 2"
      ]
    }
  ]
}
```

## 运行结果目录

运行结果存放在 Skill 同级的 `<skill-name>-workspace/` 目录下，**不提交到 git**。

```
<skill-name>-workspace/       ← 与 skill 目录同级
├── iteration-1/
│   ├── eval-1/
│   │   ├── with_skill/       ← 使用 Skill 的运行结果
│   │   │   └── run-1/
│   │   │       ├── outputs/
│   │   │       ├── grading.json
│   │   │       └── timing.json
│   │   └── without_skill/    ← 基线（无 Skill）运行结果
│   │       └── run-1/
│   ├── eval-2/
│   ├── ...
│   ├── benchmark.json        ← 聚合基准数据
│   ├── benchmark.md          ← 基准报告
│   └── feedback.json         ← 用户反馈
├── iteration-2/
└── ...
```

### 每次迭代

- `iteration-N/` — 第 N 轮迭代
- `eval-<id>/` — 每个测试用例一个目录，id 与 evals.json 中的 id 对应
- `with_skill/` — 使用 Skill 的执行结果
- `without_skill/` — 基线（新 Skill）或旧版本（改进已有 Skill）的执行结果
- `run-N/` — 同一配置的多次运行（当前每次仅 run-1）

### 关键文件

| 文件 | 路径 | 说明 |
|------|------|------|
| `grading.json` | `<run>/grading.json` | 断言评分结果（passed / failed），含证据 |
| `timing.json` | `<run>/timing.json` | 执行耗时和 token 消耗 |
| `benchmark.json` | `<iteration>/benchmark.json` | 聚合统计（通过率、耗时、token 的均值/标准差） |
| `feedback.json` | `<iteration>/feedback.json` | 用户对每个测试用例的反馈 |

## 工作流程

1. **Skill 开发**：编辑 `SKILL.md` 和 `evals/evals.json`
2. **测试运行**：对每个 eval，同时跑 with_skill 和 without_skill
3. **评分**：根据 evals.json 中的 expectations 评分
4. **聚合**：生成 benchmark.json
5. **查看**：使用 Skill Creator 的 `eval-viewer/generate_review.py` 启动查看器
6. **迭代**：根据反馈改进 Skill，进入下一轮迭代

## 当前 Skill 清单

| Skill | 目录 | 说明 |
|-------|------|------|
| [extract-knowledge](./extract-knowledge/) | `skills/extract-knowledge/` | 对话知识提炼，可选调用 knowledge-save 保存 |
| [condense-knowledge](./condense-knowledge/) | `skills/condense-knowledge/` | 将知识条目精简为中文速查版，保留核心结论与可执行步骤 |
| [knowledge-save](./knowledge-save/) | `skills/knowledge-save/` | 将知识提炼结果保存到本地文件 |
| [skill-explainer](./skill-explainer/) | `skills/skill-explainer/` | 详细介绍指定 skill 的结构化中文说明 |
| [git-diff-translate](./git-diff-translate/) | `skills/git-diff-translate/` | 将 Git diff 中的文档/文本变更逐行译成中文并总结改动 |
