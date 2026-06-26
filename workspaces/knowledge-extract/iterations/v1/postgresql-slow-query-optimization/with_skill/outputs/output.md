## LEFT JOIN + WHERE 右表过滤条件导致隐式 INNER JOIN 与索引失效

### 问题定义
在 PostgreSQL 中使用 LEFT JOIN 关联两张表，同时在 WHERE 子句中对右表字段做非 NULL 过滤（如 `o.created_at > '2025-01-01'`）。这个 WHERE 条件会把所有 LEFT JOIN 未匹配的行（右表字段全为 NULL）直接排除，语义上等价于 INNER JOIN。查询规划器可能因此选择全表扫描（Seq Scan），即使右表过滤列上已有索引也不会使用。

### 适用场景
- PostgreSQL 14（理论上所有 SQL 数据库均受影响）
- 涉及 LEFT JOIN + WHERE 对右表列做 `>`, `<`, `=`, `IS NOT NULL` 等非 NULL 过滤
- 查询性能从毫秒级突变至秒级，EXPLAIN 显示对右表做 Seq Scan

### 最终结论
WHERE 子句中 `o.created_at > '2025-01-01'` 过滤掉了 NULL 值，LEFT JOIN 退化为 INNER JOIN，导致查询规划器选择了不利的执行计划。修正方法：要么将过滤条件移入 ON 子句（保留真正的 LEFT JOIN 语义），要么将 LEFT JOIN 显式改为 INNER JOIN（语义一致但帮助规划器做出正确判断）。改为 INNER JOIN 后索引被正常使用，但整体性能仍可能不理想，需结合下文子查询预聚合方案进一步优化。

### 解决方案

1. **检查 EXPLAIN 输出**：确认是 Seq Scan 而非 Index Scan，观察 `Filter` 行是否作用于右表
2. **修正 JOIN 类型**：如果业务逻辑确实不需要保留左表无匹配的行（即 WHERE 已经过滤掉了这些行），将 `LEFT JOIN` 改为 `INNER JOIN`
3. **或将条件移入 ON**：如果确实需要 LEFT JOIN 语义但部分过滤条件不应破坏外连接，将非必需的条件移入 ON 子句：
   ```sql
   LEFT JOIN orders o
     ON o.user_id = u.id AND o.created_at > '2025-01-01'
   ```
4. **验证索引使用**：修正后重新运行 `EXPLAIN ANALYZE`，确认右表使用了预期的索引（如 `idx_orders_created_at`）

### 关键推理/修正点

| 阶段 | 结论 | 状态 |
|------|------|------|
| 初始判断 | LEFT JOIN 是慢查询的直接原因 | 部分正确，修正 JOIN 类型后索引恢复使用，cost 减半 |
| 修正 | 仅改 JOIN 类型不够，仍需 1.5s | 根因是 JOIN 全量数据后再聚合，而非单纯的 JOIN 类型问题 |
| 最终方案 | 子查询预聚合（见下一条目） | 从 1.5s 降至 300ms |

### 注意事项
- 仅修改 JOIN 类型不一定解决所有性能问题——执行计划 cost 减半但仍可能很慢，取决于数据量
- 如果左表行数极大且大部分满足 status 过滤，仅靠 JOIN 类型修正不足以达到生产可用延迟
- 需配合子查询预聚合（下一条目）才能实现数量级优化

### 标签
PostgreSQL, LEFT JOIN, INNER JOIN, 索引失效, 查询优化, Seq Scan

---

## 子查询预聚合——先聚合再 JOIN 的高性能查询改写模式

### 问题定义
需要关联两张表并做聚合（如 COUNT）后排序取 TOP N。直接在主查询中 JOIN 全量数据再 GROUP BY + LIMIT 的方式效率极低：数据库必须先对全量数据完成 JOIN，再对海量中间结果做 GROUP BY，最后才截取 TOP N。即使索引正常使用，执行时间仍可能达到秒级。

### 适用场景
- 查询模式：`JOIN 两表 → GROUP BY → 聚合函数 → ORDER BY 聚合结果 → LIMIT N`
- 事实表（如 orders）行数远大于维度表（如 users）
- 最终结果只需少量行（TOP 50），但中间过程处理了全量数据

### 最终结论
核心优化：**将聚合操作推入子查询，在子查询内完成 GROUP BY + 排序 + LIMIT，外层只做简单的 JOIN 获取维度字段**。子查询在较小的结果集（已聚合、已截断）上运行，外层 JOIN 仅需关联 N 行数据到维度表，避免了全量 JOIN 后再聚合的巨大开销。

### 解决方案

1. **识别查询模式**：确认查询结构为 `JOIN → GROUP BY → ORDER BY agg → LIMIT`
2. **提取聚合子查询**：将聚合逻辑（GROUP BY + 聚合函数 + WHERE 过滤 + ORDER BY + LIMIT）放入子查询
3. **外层简化为 JOIN**：外层查询只做 INNER JOIN 将聚合结果关联到维度表获取展示字段
4. **最终改写形式**：
   ```sql
   SELECT u.*, agg.order_count
   FROM users u
   INNER JOIN (
       SELECT user_id, COUNT(*) as order_count
       FROM orders
       WHERE created_at > '2025-01-01'
       GROUP BY user_id
       ORDER BY order_count DESC
       LIMIT 50
   ) agg ON agg.user_id = u.id
   ORDER BY agg.order_count DESC;
   ```
5. **验证**：`EXPLAIN ANALYZE` 确认执行计划中子查询优先在 orders 表上使用索引过滤、聚合、LIMIT，外层仅对 50 行做 JOIN

### 关键推理/修正点

本次排查的迭代过程：

| 步骤 | 操作 | 耗时 | 说明 |
|------|------|------|------|
| 1 | 原始查询（LEFT JOIN + WHERE） | ~3s | Seq Scan，索引未使用 |
| 2 | 改为 INNER JOIN | ~1.5s | 索引恢复，cost 减半，但仍慢 |
| 3 | 子查询预聚合改写 | ~300ms | 10x 优化，达到生产可用延迟 |

旧结论"改 JOIN 类型就够了"不成立的原因：即使索引正常、cost 下降，在全量数据上 JOIN 再聚合的算法复杂度没有本质变化。新结论的核心洞察是**减少 JOIN 涉及的行数**，而非优化 JOIN 本身的执行方式。

### 注意事项
- 确保子查询中的 WHERE 条件与原始查询一致，避免语义偏差
- 如果维度表（users）非常小且常驻内存，外层 JOIN 的 50 行开销几乎可忽略
- 此模式适用于"取聚合排名 TOP N"的场景；若需返回全部用户则此优化不适用
- 对于极高频率访问的 TOP N 查询，可考虑物化视图作为进一步优化手段

### 标签
PostgreSQL, 子查询优化, 预聚合, GROUP BY, LIMIT 下推, 查询改写

---

## Django ORM save() 触发的额外 SELECT 查询

### 问题定义
Django 应用中每次调用模型实例的 `.save()` 方法时，会伴随触发多次额外的 SELECT 查询，增加了数据库往返次数和整体延迟。

### 适用场景
- Django ORM（版本未提及）
- 模型存在外键关联字段
- `.save()` 调用频繁的业务场景（如批量更新、API 写入路径）

### 最终结论
对话在此处中断，未完成深入排查，**信息不足**。已给出的排查方向：

1. **外键延迟加载**：访问 `obj.foreign_key` 对象属性（而非 `obj.foreign_key_id` 数值字段）会触发隐式 SELECT 加载关联对象。赋值时应优先使用 `_id` 后缀字段直接赋值
2. **update_or_create() > get() + save()**：`update_or_create()` 在单次数据库往返中完成查找或写入，比先 `.get()` 再 `.save()` 少一次 SELECT
3. **查询时预加载**：对于查询集，使用 `.select_related()`（正向外键/一对一）和 `.prefetch_related()`（反向关联/多对多）可避免后续访问关联对象时的 N+1 查询

### 解决方案
信息不足——对话未深入具体触发额外查询的字段和代码路径，无法给出针对性方案。上述三个方向可作为初步排查清单。

### 关键推理/修正点
无——对话中断，无验证结论。

### 注意事项
- 本条目不完整，仅作为排查方向的备忘，不可直接作为解决方案引用
- 实际根因需结合具体模型定义和 `.save()` 调用上下文进一步排查

### 标签
Django, ORM, N+1, save, 外键, 延迟加载

---

| 编号 | 问题标题 | 是否值得沉淀 | 原因 | 标签 |
|------|---------|-------------|------|------|
| 1 | LEFT JOIN + WHERE 右表过滤条件导致隐式 INNER JOIN 与索引失效 | 是 | 高频易错点，根因清晰，有可执行修正步骤，直接复用于任何涉及外连接+过滤的场景 | PostgreSQL, LEFT JOIN, INNER JOIN, 索引失效, 查询优化, Seq Scan |
| 2 | 子查询预聚合——先聚合再 JOIN 的高性能查询改写模式 | 是 | 通用查询改写模式，10x 性能提升有实测数据支撑，适用于所有 TOP N 聚合排名场景 | PostgreSQL, 子查询优化, 预聚合, GROUP BY, LIMIT 下推, 查询改写 |
| 3 | Django ORM save() 触发的额外 SELECT 查询 | 部分 | 提供了有价值的排查方向清单，但对话中断、无最终根因和验证结论，不可直接作为解决方案引用 | Django, ORM, N+1, save, 外键, 延迟加载 |
