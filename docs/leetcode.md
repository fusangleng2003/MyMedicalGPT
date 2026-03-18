# 二分查找

# 🧠 总纲（一句话记住）

> ❗二分查找本质 = 在单调空间中找边界

------

# 🧩 模板总览（6大类）

| 类别                | 目标               | 推荐区间        |
| ------------------- | ------------------ | --------------- |
| 1️⃣ 查找元素          | 找 target 是否存在 | `[left, right]` |
| 2️⃣ 左边界            | 第一个 ≥ target    | `[left, right)` |
| 3️⃣ 右边界            | 最后一个 ≤ target  | `[left, right)` |
| 4️⃣ 插入位置          | 插入 target 的位置 | `[left, right)` |
| 5️⃣ 答案空间          | 找最小满足条件     | `[left, right)` |
| 6️⃣ 变形（旋转/峰值） | 局部有序/特殊结构  | `[left, right]` |

------

# 1️⃣ 模板：查找某个值（最基础）

👉 **适用：普通 search**

```python
def binary_search(nums, target):
    left, right = 0, len(nums) - 1   # [left, right]

    while left <= right:
        mid = (left + right) // 2

        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1

    return -1
```

✅ 特点：

- `while left <= right`
- **mid 必须丢掉 → ±1**

------

# 2️⃣ 模板：左边界（lower_bound）

👉 找第一个 `>= target`

```python
def lower_bound(nums, target):
    left, right = 0, len(nums)   # [left, right)

    while left < right:
        mid = (left + right) // 2

        if nums[mid] < target:
            left = mid + 1
        else:
            right = mid

    return left
```

✅ 特点：

- `while left < right`
- `right = mid`（保留 mid）

------

# 3️⃣ 模板：右边界（upper_bound - 1）

👉 找最后一个 `<= target`

```python
def upper_bound(nums, target):
    left, right = 0, len(nums)

    while left < right:
        mid = (left + right) // 2

        if nums[mid] <= target:
            left = mid + 1
        else:
            right = mid

    return left - 1
```

------

# 4️⃣ 模板：插入位置（Search Insert Position）

👉 其实就是 lower_bound

```python
return lower_bound(nums, target)
```

------

# 5️⃣ 模板：答案空间二分（最重要🔥）

👉 不在数组里找，而是在“答案范围”里找

------

## 结构

```python
def binary_search_answer():
    left, right = 最小可能值, 最大可能值

    while left < right:
        mid = (left + right) // 2

        if check(mid):   # 满足条件
            right = mid
        else:
            left = mid + 1

    return left
```

------

## 核心

👉 `check(mid)` 必须是：

```python
False False False True True True
```

------

## 例子

- Koko 吃香蕉
- 最小速度
- 最小容量
- 最短时间

------

# 6️⃣ 模板：旋转数组 / 特殊结构

👉 比如你刚做的题

```python
while left <= right:
    mid = ...

    if nums[mid] == target:
        return mid

    if nums[left] <= nums[mid]:   # 左边有序
        if nums[left] <= target < nums[mid]:
            right = mid - 1
        else:
            left = mid + 1
    else:                         # 右边有序
        if nums[mid] < target <= nums[right]:
            left = mid + 1
        else:
            right = mid - 1
```

------

# 🔥 不等号终极总结（重点背这个）

## ✅ 找值（闭区间）

```python
[left, right]
while left <= right
→ mid 一定要丢 → ±1
```

------

## ✅ 找边界（左闭右开）

```python
[left, right)
while left < right
→ mid 保留 → right = mid
```

------

# 🎯 一张终极对照表

| 场景     | 区间     | while | 更新             |
| -------- | -------- | ----- | ---------------- |
| 找值     | `[l, r]` | `<=`  | `±1`             |
| 左边界   | `[l, r)` | `<`   | `right = mid`    |
| 右边界   | `[l, r)` | `<`   | `left = mid + 1` |
| 答案空间 | `[l, r)` | `<`   | `right = mid`    |

------

# 🧠 最重要的直觉

## 找值：

> ❗“mid 是不是答案？”

👉 所以 mid 要丢掉

------

## 找边界：

> ❗“mid 可能是答案”

👉 所以 mid 要保留

------

# 🚀 面试通用回答模板

> 二分查找不仅适用于有序数组，本质是利用单调性。根据问题类型可以分为查找元素、查找边界和答案空间二分三类。查找元素使用闭区间并排除 mid，而查找边界使用左闭右开区间并保留 mid，从而逐步逼近边界。

------

# 🎁 给你的建议（非常关键）

你现在阶段建议：

👉 **只用两套模板就够了：**

### ✔ 模板 A（找值）

```python
while left <= right
```

### ✔ 模板 B（找边界/答案）

```python
while left < right
```

------

# 如果你想进阶（很推荐）

我可以给你一套：

✅ **LeetCode 二分 15 题清单（从 easy → meta 高频）**
👉 直接帮你形成“肌肉记忆”

你现在已经到了可以系统刷一轮的阶段了 🔥