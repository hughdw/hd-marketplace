# knowledge-extract 技能工作空间

从编码助手对话中提取结构化知识条目。

## 演进历史

| 版本 | 日期 | Benchmark | 关键变更 |
|------|------|-----------|---------|
| [v1](iterations/v1/) | 2025-12-26 | 带技能 100% vs 无技能 55.6% | 从 `commands/knowledge_extract.md` 转为技能，3个测试用例 |

## 测试覆盖

- Docker volume UID 权限排查
- TypeScript ts(2589) 递归类型修复
- PostgreSQL LEFT JOIN 退化与子查询预聚合优化

## 描述优化

v1 的描述经优化循环从冗长的触发短语列表精简为行动导向的描述，但受限于所用模型不支持技能触发机制，优化循环未能得出有统计意义的改进。
