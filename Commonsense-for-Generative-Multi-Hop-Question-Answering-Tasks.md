Commonsense for Generative Multi-Hop Question Answering Tasks论文解读

# Problem：

## 1.出现了较为复杂的多段落数据集NarrativeQA ，此数据集一般需要生成式的模型来处理。
## 2.缺少能有效利用知识库作为外部知识的模型。

# contribution：

## 1.针对第一个问题提出了适合处理NarrativeQA的生成式阅读理解模型Multi-Hop Pointer-Generator Baseline

## 2.针对第二个问题在baseline模型中引入了外部知识，体现在推理层结构于加入额外训练数据两点上。推理层结构称为Necessary and Optional Information Cell (NOIC)

# model：

## 1.本文定下baseline模型需要做到：


### •在长而复杂的段落中执行几次推理
### •在提出关键词的同时做出连贯的陈述


故模型在推理层采用了多层attention，在答案输出层采用了截取原文span和输出生成式答案结合的模式。整体的模型结构和MRC-QA的通常模型没有太大的区别，还是分为词向量嵌入层（Embedding Layer），编码层（Encoding Layer），匹配层（Matching Layer），自匹配层（Self-Matching Layer）和答案输出层（AnswerPointerLayer）。模型结构如下图所示：
![](https://ss.csdn.net/p?https://mmbiz.qpic.cn/mmbiz_png/GNpj5fw72ErBKTfJDd8RsIjgR6YCjyPqA1eJw1cDHvK57tpu1RMXxpoFgnkibVK5DnAzsgOJesfvxsGDibL0HOVQ/640?wx_fmt=png)
### •词向量嵌入层使用了预训练词向量和elmo的拼接

### •编码层无差别

### •匹配层采用了类似co-attention的多层attention加权，文中将一次attention计算称为一个Reasoning cell，加入外部知识的称为NOIC Reasoning cell

### •自匹配层无差别

### •答案输出层加入了生成式的输出结果



前半部分是计算此位置输出此表中词概率的大小（生成式），后半部分为从原文中复制词的概率

## 2.加入外部知识首先要在conceptnet中找到对原文有补充作用的路径，然后将这些路径当做训练数据或与context做attention。路径表现为<lady, AtLocation, church, RelatedTo,
house, RelatedTo, child, RelatedTo, their>的形式。

### ·以问题中的concept为根节点词c1

### ·通过r1直连c1的c2（在context中）

### ·通过r2直连c2的c3（在context中）

### ·c3的邻居c4（在这步使用外部知识）

### ·通过r4直连c4的c5（在context中）

得到路径后再计算得分筛选出16条路径，对于一个根节点从上到下选择累计得分最高的两个子节点（故16条）。

