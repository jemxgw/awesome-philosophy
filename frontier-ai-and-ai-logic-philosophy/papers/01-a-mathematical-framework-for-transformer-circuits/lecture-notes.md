# 讲稿：A Mathematical Framework for Transformer Circuits

本文是学习笔记，不是论文译文。事实以 [sources.md](./sources.md) 中的原文为准。

## 1. 问题与主张

大模型会做出训练者和使用者事先不知道的行为。论文走的是机制可解释性：把 transformer 的内部计算拆成可读的算法，类似把二进制程序还原成源码。

作者没有直接拆 GPT-3。他们先研究最多两层、只有注意力、没有 MLP 的玩具模型，目标是找到以后还能用到更大模型上的模式。

核心主张有三条：

1. 残差流是通信通道。各层读取它、把结果加回去。
2. 一个注意力头可以拆成两件几乎独立的事：QK 决定从哪个位置取信息，OV 决定取到什么、怎样写回。
3. 两层模型会用注意力头的组合做出 induction head，从而实现比查表更强的上下文学习。

## 2. 机制讲解：例子与图

### 2.1 残差流

每个 token 先变成向量，进入残差流。每一层不覆盖这个向量，只把增量加回去。最后用 unembedding 得到下一个 token 的 logits。

```mermaid
flowchart LR
  tok[Token] --> emb[Embedding]
  emb --> rs[Residual stream]
  rs --> attn[Attention heads]
  attn --> rs
  rs --> unemb[Unembedding]
  unemb --> logits[Next-token logits]
```

因为加法可交换，层与层之间可以隔空相乘，形成 virtual weights。残差流没有特权基底：整体旋转所有读写矩阵，模型行为不变。所以直接盯着某一个坐标，往往不如追踪“谁写了哪个子空间、谁又读走了”。

### 2.2 注意力头的两套电路

标准写法是先算 Q、K、V，再 softmax，再乘 `W_O`。论文改写成：

- QK 电路：`W_QK = W_Q^T W_K`，决定注意力落在哪些位置。
- OV 电路：`W_OV = W_O W_V`，决定若关注某个位置，会把什么信息写到当前 token。

```mermaid
flowchart TB
  src[Source token residual] --> qk[QK: where to read]
  dst[Current token residual] --> qk
  src --> ov[OV: what to copy and how to write]
  qk --> mix[Attention pattern]
  ov --> mix
  mix --> out[Add result into current residual]
```

例子：当前 token 是 `Potter`。QK 可能让它回头看前面的 `Potter`；OV 再决定这次回看是在提高 `s` 的概率，还是在做别的事。位置选择和内容搬运被拆开后，权重就可以直接读。

### 2.3 零层模型：只能做 bigram

零层模型没有注意力，路径只有：

`token -> W_E -> W_U -> logits`

也就是矩阵 `W_U W_E`。它只能根据当前 token 预测下一个 token，最优情况是逼近 bigram 统计。例如看到 `Barack`，提高 `Obama` 的概率。它看不到更早的上下文。

### 2.4 一层模型：bigram 加 skip-trigram

一层注意力模型可以回头看。论文把它写成 bigram 与 skip-trigram 的叠加。skip-trigram 的形状是：

`A ... B -> C`

意思是：当前 token `B` 关注到更早的 `A`，于是改变下一个 token `C` 的概率。

具体例子，来自论文对复制行为的描述：

- 文本里先出现 ` Ralph`
- 后面出现被拆开的 `R`
- 一层复制头从 `R` 回看 ` Ralph`，提高后续 `alph` 的概率

这已经是一种很粗的上下文学习：见过的片段可以再被续写。但它主要依赖“这个 token 本身该被复制”，还不知道这个 token 上次后面跟的是什么。

一层模型的局限也可以直接从权重里看到。skip-trigram 是因子分解的，QK 和 OV 各自匹配，可能拼出训练分布里并不合理的组合。论文称之为 skip-trigram bugs。

### 2.5 两层模型：induction head

两层之后，后一层的头可以读前一层头已经写入残差流的信息。论文区分 Q、K、V 三种组合。 induction head 主要靠 K-composition：

1. 第一层有一个 previous-token head，把前一个 token 的信息写到当前 residual。
2. 第二层 induction head 用这份“前一个 token”的信息做 key。
3. 当前 token 若是 `a`，它去找过去出现过的 `a`；因为 key 被错开了一位，它实际对齐到的是上次 `a` 后面的那个 token。
4. OV 电路把那个后续 token 复制过来，提高它再次出现的概率。

算法可以写成：

`[a][b] ... [a] -> [b]`

对照一层复制头：

`[b] ... [a] -> [b]`

一层是“看到类似片段就重复这个 token”；两层是“找到上次这个 token 出现的地方，复制它后面的 token”。

论文用《哈利·波特与魔法石》第一段做演示。短例子：

```text
The Dursleys had a small son. The Potters had a small son, too.
```

当模型再次看到 `small` 时，induction head 可以回到第一次的 `small`，并提高 `son` 的概率。看到第二次的名字片段时，也可以回到前文同一名字后面的内容。论文特别提到 `Dursley` 和 `Potter` 被拆成多个 token 时的行为。

更强的检验是随机 token：把一段随机 token 重复三遍。若 induction head 仍能在第二次、第三次重复时预测下一个随机 token，就说明它抓住的是“重复序列会再次出现”这一抽象规则，而不是英语搭配。

```mermaid
sequenceDiagram
  participant T1 as First "... a b ..."
  participant Now as Current "a"
  participant Head as Induction head
  Now->>Head: query from current a
  Head->>T1: match previous a, key shifted to b
  Head->>Now: copy b into residual
  Now->>Now: raise logit of b
```

## 3. 论文没有证明的事

- 模型没有 MLP，和真实大模型不同。
- 忽略了 bias 和 layer norm，作者认为多数情况下可以折进权重，但这仍是简化。
- 两层玩具模型里的 induction head，不能直接等同于大模型里的全部上下文学习。
- 作者明确说，完整逆向大模型仍然很远。

## 4. 相关演讲

指定视频是 Geoffrey Hinton 在 2026 年维也纳哥德尔讲座的演讲 *Is AI Like Us and Will It Like Us?*，不是这篇论文的官方讲解。中文译文见微信文章。它和论文相关，因为两者都在谈：词义、transformer、以及符号逻辑路线与神经网络路线的差别。

演讲里和本次学习直接有关的内容：

1. 符号 AI 把智能的本质放在推理和符号操作上；神经网络路线把本质放在连接强度的学习上。
2. 词义可以看成一大组特征的激活。`cat` 和 `dog` 的特征向量相近，所以能做相似和类比。
3. Hinton 认为 1985 年那个靠预测下一个词来学习词义的小模型，是后来大语言模型的祖先。
4. 他用乐高来比喻：词是高维、可变形的积木。理解一个句子，就是微调各词的特征向量，让它们以多头注意力的方式互相契合。他自己反复说，这个比喻并不精确。
5. 他把这种契合比作蛋白质折叠，而不是把句子翻译成一种无歧义的逻辑语言。
6. 他反对把大模型只说成“廉价统计把戏”。若完全不理解，很难解释它为何能回答问题。

讲座后半还谈到数字计算与 mortal computation、蒸馏、生存风险和主观体验。这些不是本篇论文的对象，笔记里只保留和“模型如何表示与使用语言”有关的部分。

## 5. 用演讲重读论文

### 5.1 特征向量就是残差流里的工作记忆

Hinton 说，理解句子时，每个词先有一个默认特征向量，再被上下文改写。论文把这件事写成残差流：embedding 给出初始向量，注意力头不断把别的位置的信息加进来。Hinton 的“词会变形”，对应论文里 residual stream 被逐层改写。

### 5.2 手和手套，对应 QK 与 OV

Hinton 说，词伸出手和手套，红手只进红手套，这就是多头注意力。论文把同一个机制拆得更细：

- 手和手套能否对上，接近 QK：当前 token 该看哪里。
- 对上之后传递什么，接近 OV：从被关注位置读取并写入什么。

演讲给的是直觉，论文给的是可从权重读取的电路。

### 5.3 下一个词预测，从 bigram 走到 induction

Hinton 回顾早期模型靠短语表预测 `fish and chips`。论文的零层模型就是 bigram 表。一层模型增加 skip-trigram，已经能利用更早的 token。两层模型的 induction head 则能执行“上次这个词后面是什么，这次还接什么”。这比单纯的共现统计更像一个可重复执行的程序。

Hinton 的 `scrom` 例子说明，人可以从一句上下文里迅速固定一个新词的用法。论文没有直接解释这种一次性学习，但它给出一种相关机制：上下文中的重复结构可以被头电路抓住，而不必先把所有搭配写进静态表。

### 5.4 逻辑翻译与机制还原不是同一件事

符号路线希望把句子翻译成明确的逻辑形式。Hinton 认为神经网络不是这样做的。这篇论文也不是把 transformer 翻译成逻辑公式，而是把已经学成的权重还原成算法片段：bigram、skip-trigram、induction。

对本仓库的两条学习路线，可以这样对接：

- 语言哲学关心意义如何随使用和上下文确定。
- 逻辑关心规则、有效推理和形式结构。
- 这篇论文提供一个中间对象：意义和预测被实现为残差流中的向量运算，其中一部分运算已经能被还原成可读规则。

### 5.5 演讲的简化，要用论文校正

Hinton 自己列出了比喻的不准确处：注意力不是全有或全无，各层权重也不同。论文进一步表明：

- 头与头是相加关系，不是互相覆盖。
- 真正关键的是低秩矩阵 `W_QK` 和 `W_OV`，Q、K、V 向量只是中间量。
- 两层模型的能力跃迁来自头的组合，尤其是 induction，而不是“层数变多所以更懂了”这一句空话。

因此，学习顺序应是：先用演讲建立图像，再用论文把图像校正成可检查的机制，最后回到例子，看这个机制在具体 token 上是否真的发生。

## 6. 复述检查

合上材料后，应能回答：

1. 为什么零层模型只能表示 bigram？
2. skip-trigram `A ... B -> C` 里，QK 和 OV 各管哪一段？
3. induction head 为什么必须至少两层？
4. `The Dursleys had a small son. The Potters had a small son` 中，再次看到 `small` 时，induction head 在找什么？
5. Hinton 的“手和手套”比喻，分别对应论文里的哪两个电路？它漏掉了什么？
