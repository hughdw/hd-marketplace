# PostgreSQL 慢查询优化 — 知识提炼

## 知识点 1：LEFT JOIN + WHERE 右表过滤导致语义退化与索引失效

**问题场景**

```sql
SELECT u.*, COUNT(o.id) as order_count
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE u.status = 'active' AND o.created_at > '2025-01-01'
GROUP BY u.id
ORDER BY order_count DESC
LIMIT 50;
```

查询意图是"取活跃用户中订单数最多的 50 人"，使用了 `LEFT JOIN`。但 WHERE 子句中 `o.created_at > '2025-01-01'` 是一个对右表（orders）的非 NULL 过滤条件——`LEFT JOIN` 未匹配时 `o.created_at` 为 NULL，该条件会把所有未匹配行滤掉。

**本质原因**

- `WHERE` 对右表列做非 NULL 约束等价于将 `LEFT JOIN` 退化为 `INNER JOIN`。
- PostgreSQL 优化器在这种退化场景下可能无法正确估算基数，倾向于选择全表扫描（Seq Scan）而非索引扫描，即使右表过滤列上已有索引（如 `idx_orders_created_at`）。

**修正方法**

将右表过滤条件从 WHERE 移到 ON 子句（如果确实需要 LEFT JOIN 语义），或者显式声明为 INNER JOIN。

---

## 知识点 2：子查询预聚合 — 先聚合再 JOIN，避免全量 JOIN 后 GROUP BY

**核心优化模式**

原查询的执行路径是：全量 JOIN → GROUP BY → 排序取 Top N。当 orders 表很大时，JOIN 会膨胀中间结果集，后续的聚合和排序成本极高。

更优路径：先在 orders 表上完成过滤、聚合、排序和 LIMIT，得到一个极小的派生表，再用这个派生表去 JOIN users 表。查询改写如下：

```sql
SELECT u.*, o.order_count
FROM users u
INNER JOIN (
    SELECT user_id, COUNT(*) as order_count
    FROM orders
    WHERE created_at > '2025-01-01'
    GROUP BY user_id
    ORDER BY order_count DESC
    LIMIT 50
) o ON o.user_id = u.id
ORDER BY o.order_count DESC;
```

**优化原理**

| 步骤 | 原查询 | 优化后 |
|---|---|---|
| 1 | 全量 JOIN users 与 orders | orders 表按 created_at 索引过滤 |
| 2 | 对全量结果 GROUP BY | 对过滤后的 orders 子集 GROUP BY |
| 3 | 排序取 50 条 | 排序取 50 条（此时数据量已大幅缩小） |
| 4 | — | 拿 50 条结果与 users 做 JOIN（极低成本） |

**效果**：从 3000ms 降至 300ms（约 10 倍提升）。

**适用模式**

凡是在聚合查询中需要"按聚合结果排序取 Top N"的场景，且聚合的维度表（users）远小于事实表（orders），都适合先对事实表做子查询预聚合 + LIMIT，再回连维度表。

---

## 知识点 3：Django ORM 中 save() 触发额外 SELECT 的常见原因

以下为讨论中提及但未深入排查的方向，可作为排查清单：

1. **外键延迟加载**：访问 `obj.foreign_key`（对象属性）会触发一次 SELECT 查询；直接使用 `obj.foreign_key_id`（数据库列值）则不会。
2. **`update_or_create()` vs `get()` + `save()`**：前者仅一次数据库往返，后者需要两次（先查后写）。
3. **`select_related()` / `prefetch_related()`**：仅在查询时生效，用于预加载关联对象以减少后续访问时的 N+1 查询。与 `.save()` 无直接关系，但若 save 后的逻辑需要遍历关联对象，可提前在查询时预加载。

---

## 方法论总结

| 排查步骤 | 工具/方法 |
|---|---|
| 定位慢查询 | `EXPLAIN ANALYZE` |
| 确认索引使用情况 | 观察执行计划中的节点类型（Seq Scan / Index Scan / Bitmap Heap Scan） |
| 检查 JOIN 语义 | 确认 WHERE 中对右表列的过滤是否与 JOIN 类型矛盾 |
| 重写查询 | 子查询预聚合先缩小数据范围，再连接其余表 |
| 验证优化效果 | 再次执行 `EXPLAIN ANALYZE`，对比 actual time 和 rows |
