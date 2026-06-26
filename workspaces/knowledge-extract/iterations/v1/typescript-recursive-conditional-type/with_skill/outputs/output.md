# TypeScript 递归条件类型 `ts(2589)` 错误排查

## TypeScript 递归条件类型的 `ts(2589)` 报错及完整修复方法

### 问题定义
开发者定义了一个 `DeepReadonly<T>` 递归条件类型，意图将嵌套对象的所有属性递归标记为 `readonly`。但 TypeScript 编译器报错 `Type instantiation is excessively deep and possibly infinite. ts(2589)`，原因是递归条件类型缺少明确的终止条件，编译器对 `object` 分支无限展开导致类型实例化过深。

### 适用场景
- TypeScript 4.1+（引入递归条件类型支持）
- 编写递归工具类型（如 `DeepReadonly`、`DeepPartial`、`DeepRequired` 等）时
- 嵌套层级较深的对象类型

### 最终结论
递归条件类型必须**显式覆盖所有可能的类型分支**（primitive、function、array、object），才能让 TypeScript 编译器找到递归终止点。仅使用 `extends object` 或 `extends Record<string, unknown>` 作为判断条件是不够的——它们无法区分 primitives 和 objects，导致编译器无法确定何时停止递归展开。修复方案是结构化地按**原语 → 函数 → 数组 → 对象**的顺序排列条件分支，并在数组分支使用 `ReadonlyArray<DeepReadonly<U>>` 确保深度只读生效。

### 解决方案
1. **定义原语联合类型作为终止条件**：创建一个包含 `string | number | boolean | null | undefined | bigint | symbol` 的 `Primitive` 类型，任何递归条件类型首先检查是否命中原语，命中则直接返回原类型。
2. **函数类型必须在对象类型之前检查**：因为 `Function extends object` 为 `true`，如果先检查 object，函数会被错误地展开为 object 的递归处理，导致类型异常。函数应直接返回原类型不做递归。
3. **数组类型单独处理，使用 `ReadonlyArray` 包装**：`readonly` 修饰符在 mapped type 中对数组的约束不够彻底，原始写法下数组依然可以 `push`。必须显式匹配数组分支，并用 `ReadonlyArray<DeepReadonly<U>>` 深度包装元素。
4. **对象类型作为最后兜底分支**：经过前三层过滤后，剩余的才是真正需要递归遍历的普通对象。

完整的正确实现：
```typescript
type Primitive = string | number | boolean | null | undefined | bigint | symbol;

type DeepReadonly<T> = {
  readonly [P in keyof T]: T[P] extends Primitive
    ? T[P]
    : T[P] extends (...args: any[]) => any
    ? T[P]
    : T[P] extends Array<infer U>
    ? ReadonlyArray<DeepReadonly<U>>
    : DeepReadonly<T[P]>;
};
```

### 关键推理/修正点
对话中共经历了三次修正：

| 阶段 | 方案 | 问题 |
|------|------|------|
| 初始 | `extends object ? DeepReadonly<T[P]> : T[P]` | 无终止条件，编译器无限展开 |
| 第一次修正 | `extends Record<string, unknown>` 替代 `object` | 仍然被编译器视为可无限展开的结构 |
| 第二次修正 | 增加 Primitive / Function / Array 分支 | ts(2589) 解决，但数组仍可 push——`readonly` 修饰符不保证数组元素的深度只读 |
| 第三次修正 | Array 分支改用 `ReadonlyArray<DeepReadonly<U>>` | 彻底修复，数组变为深度只读 |

核心认知：`readonly` 修饰符在 mapped type 返回值上的语义不等于 `ReadonlyArray`——前者仅保证数组引用不可变，不限制 `push`/`pop` 等操作。

### 注意事项
- 四个分支的顺序不可调换：**primitive → function → array → object**。因为 `Array extends object`、`Function extends object` 均为 `true`，将 object 放在前面会导致数组和函数被错误展开。
- `ReadonlyArray` 只能保证编译期不可变，运行时无法阻止 `push`。如需运行时保护，应使用 `Object.freeze` 等机制。
- 此模式可迁移至 `DeepPartial`、`DeepRequired` 等同类递归工具类型，只需替换修饰符和终止条件。

### 标签
TypeScript, 条件类型, ts(2589), 递归类型, DeepReadonly, 类型体操

---

## `ReadonlyArray` 与 `readonly` 修饰符在数组深度只读场景下的差异

### 问题定义
在 mapped type 中使用 `readonly` 修饰符作用于数组属性时，TypeScript 仅保证数组引用不可重新赋值，无法阻止 `push`、`pop` 等变异操作。开发者误以为 `readonly` 修饰符能让数组变为深度只读，实际并未生效。

### 适用场景
- 在 mapped type（如 `{ readonly [P in keyof T]: ... }`）中处理数组属性时
- 需要递归深度只读的场景

### 最终结论
`readonly` 修饰符在 mapped type 的返回值位置上，对数组类型的效果仅限于禁止重新赋值（`arr = [...]`），不影响数组方法（`push`/`pop`/`splice` 等）。实现数组的深度只读，必须显式匹配数组分支，并用 `ReadonlyArray<T>` 或 `readonly T[]` 包装元素类型。

### 解决方案
在递归条件类型中，为数组分支显式返回 `ReadonlyArray<DeepReadonly<U>>`，其中 `U` 是数组元素类型：
```typescript
: T[P] extends Array<infer U>
? ReadonlyArray<DeepReadonly<U>>
```

### 关键推理/修正点
无。此结论在第一次被指出后即被验证成立，未经历修正。

### 注意事项
- `ReadonlyArray<U>` 等价于 `readonly U[]`，两者效果相同
- 只对编译期有效，运行时无约束

### 标签
TypeScript, ReadonlyArray, 深度只读, mapped type, 数组不可变

---

## 递归条件类型中函数类型检查顺序必须优先于对象

### 问题定义
在递归条件类型中，`Function` 类型的检查顺序与 `object` 的先后关系直接影响类型推断结果。如果将 object 检查放在 function 之前，函数类型会被当作普通对象递归展开，引发类型异常。

### 适用场景
- 编写包含多分支的递归条件类型时
- 涉及 `Function` 和 `object` 两种分支的场景

### 最终结论
在 TypeScript 的类型系统中，`Function extends object` 为 `true`。因此 function 分支**必须**排在 object 分支之前，否则函数类型会被 object 分支捕获并递归展开，破坏类型系统。正确的顺序为：**primitive → function → array → object**。

### 解决方案
按照以下顺序排列条件分支：
1. `Primitive` — 立即返回，不递归
2. `(...args: any[]) => any` — 返回原类型，不递归
3. `Array<infer U>` — 递归处理元素
4. 剩余的 `object` — 递归处理属性

### 关键推理/修正点
无。此结论在第一次被指出后即被验证成立，未经历修正。

### 注意事项
- 此规则不仅适用于 `DeepReadonly`，任何需要区分函数和对象的递归条件类型都必须遵守
- `Array extends object` 同样成立，因此数组分支也必须排在 object 之前

### 标签
TypeScript, 条件类型, 类型层次, Function, 类型检查顺序

---

| 编号 | 问题标题 | 是否值得沉淀 | 原因 | 标签 |
|------|---------|-------------|------|------|
| 1 | TypeScript 递归条件类型的 ts(2589) 报错及完整修复方法 | 是 | 涉及 TypeScript 递归条件类型的核心机制，包含三次有价值的修正迭代，对编写任何递归工具类型都有参考价值 | TypeScript, 条件类型, ts(2589), 递归类型, DeepReadonly, 类型体操 |
| 2 | ReadonlyArray 与 readonly 修饰符在数组深度只读场景下的差异 | 是 | 这是 mapped type 的一个隐蔽陷阱，很多开发者会误以为 readonly 修饰符足够 | TypeScript, ReadonlyArray, 深度只读, mapped type, 数组不可变 |
| 3 | 递归条件类型中函数类型检查顺序必须优先于对象 | 是 | TypeScript 类型层次中的基础原理，适用于所有多分支递归条件类型 | TypeScript, 条件类型, 类型层次, Function, 类型检查顺序 |
