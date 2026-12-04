---
title: "大模型中 Attention 机制的演进（Part One）"
date: 2026-12-03T22:17:00+08:00
math: true
---

Attention 机制，无疑是大模型中最核心的机制之一，我已经有一年多的时间没有碰模型推理相关的工作，并且过去只是一段段地、分散地去看各家模型的 Attention 机制，并没有按照一个完整的演进路径去理解，难免隔靴搔痒，于是花时间按照演进的脉络去重新梳理一下 Attention 机制在过去几年中的变化，希望能够加深自己的理解。

## Scaled Dot-Product Attention 与 Multi-Head Attention

要理解 Attention 机制，必须得回到源头，回到 Attention Is All You Need 这篇论文中。

在这篇论文中，最核心的是 Scaled Dot-Product Attention 算法，这个算法的核心是计算当前位置从历史位置中需要读取多少的信息。

在模型的训练过程中，会得到 QKV 的投影权重，在计算过程中，输入是上一层的 hidden state，这个 hidden state 和 QKV 的投影权重进行投影之后就得到了进入 Scaled Dot-Product Attention 需要的 QKV，算法的第一步是 QK 做 MatMul，然后 Scale，再进行 Mask，最后再做 Softmax，这样就得到了对于特定的 Q 对 K 的打分，对于每一个位置的打分，和为一，然后再和 V 进行 MatMul，得到新的表示，最后还会进行一个 $W^O$ 的投影计算（$W^O$ 的投影权重也是训练得到的）。

如果一个 Attention 层仅仅只有一个这样的 Scaled Dot-Product Attention，那么就是一个 Single Head Attention，Single Head Attention 只有一组 QKV 的投影，表示的维度信息较为有限，为了扩展表达力，就有了 Multi-Head Attention（多头注意力）的机制，通过 Multi-Head Attention，存在多组一一对应的 QKV 投影权重，hidden state 分别乘以每组 QKV 的投影权重得到各个头的 QKV，然后再进行 Scaled Dot-Product Attention 计算，最后再将结果 concat 到一起，最后再和 $W^O$ 做投影计算。

![Scaled Dot-Product Attention 和 Multi-Head Attention](/blog/llm-attention-evolution-part-one/1.webp)

对于 Multi-Head Attention 而言，它的结构信息可以以下图来表示：

![Multi-Head Attention 结构示意图](/blog/llm-attention-evolution-part-one/2.webp)

在大模型推理里面，最核心的资源包括 GPU 的 FLOPS，显存的容量以及显存的带宽，如果我们去看 MHA 它所占用的显存容量的话，我们可以用如下的公式来计算权重的显存容量以及计算过程中所产生的 KVCache 的显存容量：

- **MHA 单层的权重的显存容量 = Hidden Size * Head Count * Head Dimension * 4(Q + K + V + O) * 2（假设为 BF16）**：因此假设一个模型的 Hidden Size 是 8192，Head Count 是 64，Head Dimension 是 128，以 BF16 精度加载到显存中，单层的容量差不多是 512MiB。对于一个 80 层的模型来讲，仅仅 Attention 层的权重差不多就是 40GiB。
- **MHA 单层 Attention 计算过程所产生的 KVCache 的显存容量 = Sequence Length * Head Count * Head Dimension * 2(K + V) * 2（假设依旧为 BF16）**：依旧采用上面的假设，假设 Sequence Length 为 4096，所有 Attention 层的 KVCache 的容量就是 10GiB。

而一台 H20 服务器的单卡显存大小是 96GB，上面的显存占用还仅仅包含了 Attention 的权重，整个推理系统中还有 FFN 的权重，Embedding，LM Head 等等权重，显存的开销远远不止这些。上述还只是一个 4K 的请求，如果请求数再多，显存的占用就更加高了，因此可以看到对于 MHA 这样的 Attention 结构，很难支持大尺寸的大模型的推理，为了解决这个问题，才有了后续对于 Attention 机制的各种优化。

## Grouped-Query Attention

为了解决上述遇到的权重显存以及 KVCache 显存过大的问题，2023 年 Google 的研究团队提出了一种新的 Attention 的架构：Grouped-Query Attention。

Grouped-Query Attention 顾名思义，就是在 MHA 上加入了分组的机制，其结构如下：

![Grouped-Query Attention 结构示意图](/blog/llm-attention-evolution-part-one/3.webp)

如上图所示，GQA 让 Query 分组，每个 Query 分组对应一对 KV，当 Query 分组数量等于 1 的时候，GQA 就等于 MQA（Multi-Query Attention），当 Query 分组数量等于 Query 头的数量的时候，GQA 就等于 MHA。

通过设置合适的 Group Size（这里指的是多少个 Query Head 共享同一组 KV），GQA 可以把 KVCache 的大小减少到 1/(Group Size) 倍，相应 KV 的权重也有所降低。

我们依旧采用在 MHA 中的模型的尺寸来进行计算，只是假设 Group Size 为 8：

- **GQA 单层的权重的显存容量 = Hidden Size * Head Dimension * (Head Count * 2(Q + O) + Head Count/Group Size * 2(K + V)) * 2（假设为 BF16）**：单层的容量差不多是 288MiB。对于一个 80 层的模型来讲，仅仅 Attention 层的权重差不多就是 22.5GiB。
- **GQA 单层 Attention 计算过程所产生的 KVCache 的显存容量 = Sequence Length * Head Dimension * (Head Count/Group Size * 2(K+V)) * 2（假设依旧为 BF16）**：依旧采用上面的假设，假设 Sequence Length 为 4096，所有 Attention 层的 KVCache 的容量就是 1.25GiB。

可以看到，相比于 MHA，GQA 在显存的占用上实现了大幅度的下降。

## Multi-head Latent Attention

在 DeepSeek V2 的架构里面，DeepSeek 走了和 GQA 不同的方案，GQA 是把 Query 做分组，使得一个 Query 分组对应到一组 KV，以此来减少 KVCache。而 Multi-head Latent Attention（MLA）则假设实际上 KV 里面的有效信息没有这么多，通过对 KV 进行低秩维度压缩，来减少 KVCache 占用的显存大小。

具体的示例图如下：

![Multi-head Latent Attention 示例图](/blog/llm-attention-evolution-part-one/4.webp)

可以看到，MLA 是在 MHA 的基础上，对 KV 进行低秩压缩。其具体的算法过程如下：

![Multi-head Latent Attention 算法过程](/blog/llm-attention-evolution-part-one/5.webp)

算法的主体部分依旧是 Scaled Dot-Product Attention，主要做了如下调整：

- 引入 $W^{DQ}$，作为 Query 的降维权重，引入 $W^{UQ}$ 作为 Query 的升维权重，将计算 Hidden State 对 Query 的投影改成一个降维操作和一个升维操作。
- 引入 $W^{DKV}$ 作为 Key 和 Value 的降维权重，分别引入 $W^{UK}$，$W^{UV}$ 作为 Key 和 Value 的升维权重。
- 当计算输入的 Hidden State 的 KVCache 的时候，使用 $W^{DKV}$ 进行降维即可。
- 在实际使用 KV 的时候，使用 $W^{UK}$，$W^{UV}$ 再对 KVCache 进行升维即可。
- 在整个过程中，为了能够让 $W^{UK}$ 可以和 $W^{UQ}$ 通过矩阵乘法结合律结合，需要处理 QK 的位置编码问题，MLA 中引入了两个小矩阵 $W^{QR}$ 和 $W^{KR}$，对 $C^Q_t$ 和 $h_t$ 做投影计算，然后再施加 RoPE 位置编码，得到 $q^R_t$ 和 $k^R_t$，再分别和升维之后的 Query 和 Key 进行 Concat，将位置编码放到 Query 和 Key 中去。这样实际 QK 做点积的时候，$W^{UK}$ 可以直接通过结合律吸收到 $W^{UQ}$ 中，$W^{UK}$ 在计算过程中甚至不用出现。而 $W^{UV}$ 没有 RoPE 的约束存在，直接可以被吸收到 $W^O$ 中，同样不用在计算中出现。

我们看一下和前面 MHA 类似的模型结构，看看假设使用了 MLA，显存会发生什么变化，我们假设 KV 的压缩维度为 1024，Q 的压缩维度为 2048，RoPE Head 的维度为 32。

MLA 单层的权重的显存容量：

```text
MLA 单层的权重显存容量 = 
  ((Hidden Size * (KV 压缩维度 + Q 压缩维度 + RoPE Head 维度)) // Wdq + Wdkv + Wkr
  + (Head Count * Head Dimension * (KV 压缩维度 * 2 + Q 压缩维度)) // Wuk + Wuv + Wuq
  + (Head Count * Head Dimension * Hidden Size) // Wo
  + (Head Count * Q 压缩维度 * RoPE Head 维度)) // Wqr
  * 2 // BF16
```

得到 Attention 层的权重大小为：19.41GiB。

MLA 单层的 KVCache 的显存容量为：

```text
MLA 单层的 KVCache 容量 = 
  Sequence Length * (KV 压缩维度 + RoPE Head 维度) * 2
```

假设 Sequence Length 为 4096，得到所有的 Attention 层的 KVCache 容量为：660MiB，这个数字无论是对于 MHA，还是 GQA，都大幅减少了。

### MLA 的 MQA 和 MHA 模式

在后续的演进中（DeepSeek V3.2），MLA 又演化出两种不同的模式，分别是 MQA 和 MHA，对应是否对 $W^{UV}$ 和 $W^{UK}$ 做吸收，两种模式在数学上完全等价，但是在算力以及显存上的消耗不太一样，所以可以在不同的场景下选择不同的方式。

MLA 的 MHA 和 MQA 模式的详细算法过程如下：

![MLA 的 MHA 与 MQA 模式](/blog/llm-attention-evolution-part-one/6.webp)

对于 MHA 模式来说，$c^{KV}$ 分别通过 $W^{UK}$ 以及 $W^{UV}$ 升维成多个 KV 组，这样和 Query 一起送入到 Core Attention 中，形式上就类似于 MHA 的多头方式，每个 Query 对应一个 KV 组。这种模式比较耗显存，但是在算力上比较节约，更加适合在 Prefill 或者训练的阶段用。

对于 MQA 模式来讲，$W^{UK}$ 通过矩阵乘法结合律直接和 $W^{UQ}$ 结合到了一起，而右边的 $c^{KV}$ 不做升维，最后的升维放到了和 $W^O$ 的投影计算中，$W^{UV}$ 吸收到了 $W^O$ 中。这种模式比较耗费算力，更加适合在 Decode 阶段使用。
