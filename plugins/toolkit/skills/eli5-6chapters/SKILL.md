---
name: eli5-6chapters
description: 面向技术背景有限的实习生解释设计、方案或技术问题时使用。创建一份自包含 HTML 成品，以大尺寸视觉元素和极少文字讲清核心内容，并按六章结构给出结论与验收条件。
---

Explain to interns with a limited technical background.
Create a self-contained HTML artifact with large visuals and few words.

## 要求：
- 第一次出现不可避免的专业术语时，用Tooltip标记一句话解释。
- 最后额外输出一张总表，只包含：
    - 问题；
    - 核心原则；
    - 最关键验收条件；
    - 优先级。

## 输出格式：
```
## 问题是什么
<当前设计哪里自相矛盾>

## 必须保证什么
<不管怎么实现，都不能违反的原则>

## 核心解决方法
<只讲核心思路，不讲内部技术>

## 怎么证明解决了
<测试、验收条件、质量门>

## 红线
<红线 / failure conditions>

## 一句话记忆
<通俗易懂的总结整个方案>
