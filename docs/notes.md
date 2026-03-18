### DPO VS PPO VS ORPO

- PPO 需要 SFT model + Reward Model + RL训练
- DPO 需要 SFT model + 偏好对数据
- ORPO 需要 model + 偏好对数据，通常不需要参考模型



### QLora

**“在量化模型上做 LoRA 微调”**。

也就是：

- 先把大模型用 4bit 之类的方式压缩加载，减少显存占用
- 再不去全量训练原模型参数
- 只训练少量的 LoRA 参数

所以它本质上是：

**Quantization + LoRA**



### 精度

在大模型里，显存主要被几类东西占用：

1. 模型参数 weights
2. 前向传播中间结果 activations
3. 反向传播梯度 gradients
4. 优化器状态 optimizer states

但当你说：

- load_in_4bit
- load_in_8bit

通常最直接的意思是：

**把模型参数权重用 4bit / 8bit 的方式存进显存。**

常见的加载精度/量化方式大致有这几类：

- `float32`
- `float16`
- `bfloat16`
- `int8`
- `int4 / 4bit`

它们最核心影响 4 件事：

1. 显存占用  
2. 训练/推理速度  
3. 数值稳定性  
4. 模型效果损失

---

**一、先从最直观的理解开始**

模型参数本质上就是一大堆数字。  
“精度”就是这些数字用多少位来存。

- 位数越高：
  - 表示越精细
  - 占用显存越大
- 位数越低：
  - 更省显存
  - 但更容易丢信息

所以 4bit 的核心价值就是：

**非常省显存，但会带来一定近似误差。**

---

**二、常见精度分别是什么**

**1. float32**
也叫 `fp32`

特点：
- 最标准的高精度
- 数值最稳定
- 显存占用最大
- 训练最贵

适合：
- 小模型实验
- 数值敏感场景
- 调试

不适合：
- 大模型训练/部署，太吃显存

---

**2. float16**
也叫 `fp16`

特点：
- 比 fp32 省一半显存左右
- 大模型训练/推理很常见
- 速度通常不错
- 但数值范围比 bf16 更窄，有时不够稳

适合：
- 大多数 GPU 训练/推理
- 常规混合精度训练

---

**3. bfloat16**
也叫 `bf16`

特点：
- 也是 16bit
- 显存占用和 fp16 接近
- 数值稳定性通常比 fp16 更好
- 在新一点的 GPU 上非常常见

适合：
- 训练大模型
- 想兼顾显存和稳定性

**fp16**

- 更偏向“保留更多小数细节”
- 但能表示的数值范围没那么大

**bf16**

- 更偏向“保留更大的数值范围”
- 但小数细节没 fp16 那么细

所以：

- fp16 更容易出现数值溢出/下溢

- bf16 通常更稳定，特别适合大模型训练

  很多现代训练都更偏向：

- `bf16 > fp16`

前提是你的卡支持。

---

**4. int8**
也叫 `8bit` 量化

特点：
- 比 16bit 更省显存
- 推理和微调都可能用到
- 会有一定精度损失
- 一般比 4bit 更稳

适合：
- 显存有点紧，但又不想压太狠
- 量化推理
- 一些低成本 LoRA 微调

---

**5. int4 / 4bit**
也叫 `4bit` 量化

特点：
- 显存占用很低
- 非常适合 QLoRA
- 误差比 8bit 更大
- 对量化方案和实现比较敏感

适合：
- 小显存设备
- 大模型低成本微调
- 云端省钱训练

---

**三、这些精度主要影响什么**

**1. 影响显存**
这是最明显的。

大致规律：

- `fp32` 最大
- `fp16 / bf16` 中等
- `int8` 更小
- `int4` 最小

所以如果你从 `bf16` 换到 `4bit`，显存通常会明显下降。

---

**2. 影响训练稳定性**
一般来说：

- `fp32` 最稳
- `bf16` 通常也很稳
- `fp16` 有时会出现数值不稳定
- `int8/int4` 因为是量化近似，会更依赖实现方式

所以训练时常见经验是：

- 有条件优先 `bf16`
- 显存不够再考虑 `4bit + LoRA`

---

**3. 影响模型效果**
通常位数越低，信息损失风险越高。

大致趋势：
- `fp32 / bf16 / fp16` 影响较小
- `int8` 一般还能接受
- `int4` 更容易有精度损失

但注意：
在 QLoRA 这种方案里，虽然 base model 是 4bit 加载，很多关键计算不会真的全都用 4bit 粗暴做，所以实际效果常常比你想象中好。

也就是说：

**4bit 不等于模型一定废掉，而是“以更低资源换取尽量少的效果损失”。**

---

**4. 影响速度**
这个没那么简单，不是位数越低一定越快。

因为实际速度还取决于：

- GPU 是否支持这种计算
- 底层库是否优化得好
- 是训练还是推理
- 是否有量化/反量化开销

通常：
- `fp16 / bf16` 在现代 GPU 上往往很快
- `4bit` 虽然省显存，但不一定总比 16bit 更快
- 有时它是“省显存优先”，不是“速度优先”

---

**四、你在这个项目里最常见的选择**
在这个仓库里，常见几种用法是：

**训练**
- `bf16`
- `fp16`
- `4bit + QLoRA`

**推理**
- `fp16/bf16`
- `8bit`
- `4bit`

比如：
- `--torch_dtype bfloat16`
- `--load_in_4bit True`
- `--load_in_8bit True`

这些参数就是在控制模型加载精度/量化方式。

---

**五、不同精度适合什么场景**

**如果你显存很够**
- 优先 `bf16`
- 或 `fp16`

原因：
- 稳
- 简单
- 效果更放心

**如果你显存一般**
- 先考虑 `LoRA + bf16/fp16`

**如果你显存紧张**
- 考虑 `QLoRA + 4bit`

**如果你做部署推理，想省显存**
- 可以用 `8bit` 或 `4bit`

---

**六、一个很好记的经验**
你可以这样记：

- `fp32`：最稳，最贵
- `bf16`：训练最推荐的折中
- `fp16`：老牌常用方案
- `8bit`：省显存，损失较小
- `4bit`：最省显存，最适合 QLoRA

---

**七、对你现在最实用的结论**
如果你以后在云端跑这个项目：

- 小模型 + 显存够：
  用 `bf16`
- 中等模型 + 显存一般：
  用 `LoRA + bf16`
- 大一点模型 + 显存不够：
  用 `QLoRA + 4bit`

---

**一句总结**
4bit、8bit、fp16、bf16 这些“加载精度”，本质上是在权衡：

- 显存
- 稳定性
- 速度
- 效果

位数越低越省显存，但通常越可能带来数值误差和效果损失。



### DeepSpeed

DeepSpeed 是微软出的一个 **大模型训练加速和显存优化框架**。

在这个项目里，它的作用可以简单理解成：

**让你能用更少的显存、更高的效率去训练更大的模型。**

---

**一、它是干什么的**
DeepSpeed 主要解决这些问题：

- 模型太大，单卡放不下
- 多卡训练效率不高
- 优化器和梯度太占显存
- 全参训练成本太高

所以它提供了一套训练优化方案，帮助你：

- 节省显存
- 提高训练吞吐
- 更容易做多卡训练
- 支持更大模型

---

**二、在这个项目里它体现在哪里**
你会看到这些文件：

- [`zero1.json`](/Users/lengfusang/Desktop/working/项目/MedicalGPT-main/zero1.json)
- [`zero2.json`](/Users/lengfusang/Desktop/working/项目/MedicalGPT-main/zero2.json)
- [`zero3.json`](/Users/lengfusang/Desktop/working/项目/MedicalGPT-main/zero3.json)

还有 README 里会写类似：

```bash
--deepspeed zero2.json
```

这就表示：
- 训练时启用 DeepSpeed
- 并且使用某个 ZeRO 配置

---

**三、ZeRO 是什么**
DeepSpeed 最常见的核心功能就是 **ZeRO**。

ZeRO = Zero Redundancy Optimizer

你可以粗糙理解成：

**把原本每张 GPU 都重复存一份的大量训练状态，拆开分摊到多张卡上。**

这样就能大幅减少单卡显存压力。

---

**四、zero1 / zero2 / zero3 有什么区别**
项目里的这三个配置文件，就是 DeepSpeed 的不同显存优化等级。

**zero1**
- 主要切分优化器状态
- 节省一部分显存
- 改动相对小

**zero2**

- 切分优化器状态 + **梯度**
- 比 zero1 更省显存
- 是比较常用的折中方案

**zero3**
- 连模型参数也切分
- 最省显存
- 也最复杂
- 通常适合特别大的模型

所以大致可以记成：

- `zero1`：轻度省显存
- `zero2`：中度省显存，常用
- `zero3`：重度省显存，适合大模型

---

**五、为什么要用 DeepSpeed**
因为普通训练时，显存不只是模型参数占掉，还包括：

- 模型参数
- 梯度
- 优化器状态
- 激活值

尤其是全参训练时，优化器状态和梯度非常大。

DeepSpeed 的意义就是：
**把这些显存开销压下去。**

---

**六、它和 LoRA / QLoRA 的关系**
它们不是一回事，但可以一起用。

- `LoRA / QLoRA`
  是从“少训练参数”这条路省显存
- `DeepSpeed`
  是从“训练过程怎么分配显存”这条路省显存

所以你可以同时有：

- LoRA
- QLoRA
- DeepSpeed ZeRO

只是不同场景组合不一样。

---

**七、什么时候你会需要 DeepSpeed**
适合这些情况：

- 多卡训练
- 模型比较大
- 全参训练
- 显存紧张
- 训练容易 OOM

如果你只是：
- 小模型
- 单卡
- LoRA 微调

那不一定非要上 DeepSpeed。

---

**八、在这个项目里怎么用**
比如你训练时加：

```bash
--deepspeed ./zero2.json
```

意思就是：
- 启动 DeepSpeed
- 使用 zero2 方案优化训练显存

如果显存压力更大，可以尝试：
```bash
--deepspeed ./zero3.json
```

但 zero3 也更复杂，排错成本更高。

---

**九、你现在先这样理解最够用**
DeepSpeed = 一个帮你训练大模型时节省显存、提升多卡效率的工具

ZeRO = DeepSpeed 里最常见的一套显存优化方案

`zero1 / zero2 / zero3` = 三档显存优化强度



### Epoch

**一个 epoch** 可以理解成：

**把整个训练集按 batch 切开，让模型完整训练一遍。**

但这里面还要区分：

- `batch`
- `step`
- `epoch`
- `gradient accumulation`

这几个很容易混。我们慢慢拆。

---

# 1. 一个 epoch 是什么

假设你有：

- 训练数据总数：`1000`
- `batch_size = 10`

那 dataloader 会把这 1000 条数据分成：

- `1000 / 10 = 100` 个 batch

如果完整把这 100 个 batch 都跑完一次，就叫：

**1 个 epoch**

所以你可以理解成：

- epoch = 全部训练样本完整看一遍
- batch = 其中一小份数据
- step = 更新一次参数

---

# 2. 如果没有梯度累积，会发生什么

假设：

- batch size = 10
- 没有梯度累积，即 `gradient_accumulation_steps = 1`

那么流程就是：

1. 取一个 batch
2. 前向传播
3. 算 loss
4. 反向传播
5. 更新参数
6. 这就算 1 个 step

所以这时候：

- **1 个 batch = 1 个 step**

如果一个 epoch 有 100 个 batch，
那一个 epoch 就大约有：

- `100 step`

---

# 3. 梯度累积是什么

梯度累积的本质是：

**先用多个小 batch 分别算梯度，但不立刻更新参数，而是把梯度先累起来，攒够几次再统一更新一次。**

为什么要这样做？

因为有时显存不够，放不下一个很大的 batch。  
那就只能：

- 每次喂小 batch
- 但是想模拟“大 batch”的效果

这时就用梯度累积。

---

# 4. 举一个直观例子

假设你本来希望：

- 一次训练用 `batch_size = 32`

但显存不够，只能每次放：

- `batch_size = 4`

那你可以这样：

- 每次先跑 4 条
- 累积 8 次梯度
- 再更新一次参数

因为：

```text
4 × 8 = 32
```

这就近似实现了“大 batch=32”的训练效果。

---

# 5. `gradient_accumulation_steps = 8` 时是什么意思

意思是：

**连续处理 8 个 mini-batch 后，才做 1 次 optimizer.step()。**

也就是：

- 前 7 个 batch：只算梯度，不更新参数
- 第 8 个 batch：算完梯度后，一起更新参数

所以这时：

- **8 个 batch = 1 个 step**

---

# 6. 现在来对应 step、batch、global batch size

这是最关键的部分。

先定义：

## `batch`
通常你在命令里看到的：

```bash
--per_device_train_batch_size 4
```

它表示：

- **每张 GPU 每次前向传播处理 4 条样本**

这是最小的物理 batch 单位，也常叫：

- micro batch
- per-device batch

---

## `step`
在有梯度累积时：

**step = 一次真正的参数更新**

如果：

```bash
gradient_accumulation_steps = 8
```

那么：

- 你要先处理 8 个 batch
- 才发生 1 个 optimizer step

所以：

- batch 是“喂一次数据”
- step 是“更新一次模型”

---

## `global batch size`
global batch size 通常指：

**一次参数更新，相当于总共看了多少条样本**

公式通常是：

```text
global batch size
= per_device_train_batch_size
× GPU数量
× gradient_accumulation_steps
```

---

# 7. 代入你这个项目里常见的例子

假设配置是：

- `per_device_train_batch_size = 4`
- GPU 数量 = `2`
- `gradient_accumulation_steps = 8`

那么：

## 每个 batch
每张卡处理 4 条，
2 张卡一起就是：

```text
4 × 2 = 8 条样本
```

也就是说：

- 每次前向/反向，整个系统实际处理 8 条样本

## 累积 8 个 batch
因为累积 8 次才更新参数，所以：

```text
8 × 8 = 64 条样本
```

所以：

- **1 个 optimizer step = 等效看了 64 条样本**

也就是：

```text
global batch size = 64
```

---

# 8. 这三者的对应关系总结

假设：

- `per_device_train_batch_size = 4`
- GPU 数 = 2
- `gradient_accumulation_steps = 8`

那么：

- **单卡 batch** = 4
- **全局每次前向处理样本数** = 8
- **8 个 batch 才更新一次参数**
- **1 个 step = 64 条样本的等效 batch**

所以：

```text
global batch size
= 4 × 2 × 8
= 64
```

---

# 9. 一个 epoch 下 step 怎么算

假设训练集有：

- `6400` 条样本

global batch size 是：

- `64`

那么一个 epoch 大约会有：

```text
6400 / 64 = 100 step
```

注意这里的 step 是：
- 参数更新步数

虽然实际前向传播的 batch 次数会更多，因为还要乘上梯度累积。

如果你从 batch 角度看：

- 每次前向总共 8 条样本
- 那就有 `6400 / 8 = 800` 个 batch
- 每 8 个 batch 更新一次参数
- 所以 `800 / 8 = 100 step`

和上面一致。

---

# 10. 为什么要区分 batch 和 step

因为很多日志参数是按 `step` 来算的，比如：

- `logging_steps`
- `eval_steps`
- `save_steps`

这些通常都指：

**参数更新步数**
不是 dataloader 取 batch 的次数。

所以如果你开了梯度累积，训练会出现一个现象：

- 看起来已经跑了很多 batch
- 但 step 增长没那么快

这是正常的。

---

# 11. 一句特别实用的判断

如果你看到：

```bash
per_device_train_batch_size = 1
gradient_accumulation_steps = 16
GPU = 4
```

那就立刻能算：

global batch size = 1 × 4 × 16 = 64

这就是最常用的算 global batch size 的方法。

---

# 12. 回到你最开始那句一句总结

- **epoch**：整个训练集完整过一遍
- **batch**：一次送进模型的一小批数据
- **step**：一次真正的参数更新
- **gradient_accumulation_steps=8**：8 个 batch 才对应 1 个 step
- **global batch size**：
  `per_device_train_batch_size × GPU数 × gradient_accumulation_steps`

如果你愿意，我下一步可以继续帮你把这个项目里 [`run_pt.sh`](/Users/lengfusang/Desktop/working/项目/MedicalGPT-main/run_pt.sh) 和 [`run_sft.sh`](/Users/lengfusang/Desktop/working/项目/MedicalGPT-main/run_sft.sh) 的 global batch size 直接算给你看。



**run_pt.sh -> run_sft.sh -> run_rm.sh -> run_ppo.sh -> run_dpo.sh -> run_orpo.sh**