# TypeScript 递归条件类型：ts(2589) 报错与 DeepReadonly 实现

## 问题概述

在 TypeScript 中定义深层递归类型（如 `DeepReadonly`）时，编译器报错：

```
Type instantiation is excessively deep and possibly infinite. ts(2589)
```

## 根本原因

TypeScript 的递归条件类型在缺少明确的终止条件时，编译器会无限展开类型导致溢出。典型的触发场景是对泛型对象类型做递归映射，但没有区分基础类型（primitive）、函数、数组和普通对象，导致编译器在每一层都试图继续展开。

## 错误写法

```typescript
// ❌ 没有终止条件，会在任意嵌套层级无限展开
type DeepReadonly<T> = {
  readonly [P in keyof T]: T[P] extends object ? DeepReadonly<T[P]> : T[P];
};
```

## 最终正确方案

```typescript
type Primitive = string | number | boolean | null | undefined | bigint | symbol;

type DeepReadonly<T> = {
  readonly [P in keyof T]: T[P] extends Primitive
    ? T[P]                                          // 基础类型直接返回
    : T[P] extends (...args: any[]) => any
    ? T[P]                                          // 函数类型直接返回
    : T[P] extends Array<infer U>
    ? ReadonlyArray<DeepReadonly<U>>                // 数组：递归包装元素并返回只读数组
    : DeepReadonly<T[P]>;                           // 普通对象：递归应用
```

## 关键要点

### 1. 分支覆盖必须完整

TypeScript 递归条件类型必须覆盖所有可能的分支，包含四个检查层级：

| 检查顺序 | 类型       | 处理方式           |
|----------|------------|-------------------|
| 1        | Primitive  | 直接返回，终止递归  |
| 2        | Function   | 直接返回，终止递归  |
| 3        | Array      | 递归包装元素        |
| 4        | Object     | 递归应用修饰符      |

### 2. Function 必须排在 Object 之前

这是 **极易出错** 的关键顺序约束。因为 `Function extends object` 在 TypeScript 中为 `true`，如果先检查 `object`，函数类型会被当作普通对象进入递归分支，导致类型异常。正确的判断顺序必须是：**primitive -> function -> array -> object**。

### 3. 数组的只读处理

仅靠 mapped type 的 `readonly` 修饰符无法彻底阻止数组的变异性操作（如 `push`）。必须显式使用 `ReadonlyArray<U>` 包装元素类型，并结合元素级别的 `DeepReadonly<U>` 递归以实现深层只读。

### 4. 为什么 `Record<string, unknown>` 不够

`Record<string, unknown>` 只在类型结构的浅层生效，嵌套深度较大时仍然会触发无限展开。正确的做法是先收敛到基础分支（primitive/function），确保递归有明确的终点。

## 适用场景

该模式适用于所有需要在 TypeScript 中定义深层递归工具类型的场景，例如：

- `DeepReadonly<T>` — 深层只读
- `DeepPartial<T>` — 深层可选
- `DeepRequired<T>` — 深层必填
- `DeepNonNullable<T>` — 深层非空

核心原则一致：按 primitive -> function -> array -> object 顺序检查并覆盖所有分支。
