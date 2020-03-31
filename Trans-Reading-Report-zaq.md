# Translating Embeddings for Modeling Multi-relational Data

目标：提出一种易于训练的规范模型，在其中包含少量的参数的同时，可以扩展到非常大的数据库。
解决的问题：在低维向量空间中嵌入实体和多关系数据(multi-relational data)的关系问题。

TransE的直观含义，就是TransE基于实体和关系的分布式向量表示，将每个三元组实例(head, relation, tail)中的关系relation看做从实体head到实体tail的翻译，通过不断调整h、r和t，使得(h+r)尽可能与t相等，即h+r = t.

## 1. 介绍

多关系数据指的是有向图，其节点对应于实体和边的形式(head、label、tail)(h, l, t)，每一个都表示实体的head和tail之间存在name label的关系。
多关系数据模型的应用：如社交网络分析，其中实体是成员，关系是友谊/社交关系链接。
所以，我们的工作目标，是为知识库(Wordnet和Freenase中的知识库)建立多关系数据建模，目的是提供一种有效的工具，通过自动添加新事实来完成这些数据，而无需额外的知识。

### 数据集Wordnet

这个数据集用来产生直观可用的字典和词库，并支持自动文本分析。它的实体(entities)对应词义(word_senses)，关系(relationship)定义了两个词义之间的关系(lexical relations)

### 数据集Freebase

Freebase是一个根据现实生活自更新的庞大数据库。TransE论文基于Freebase创建了两个数据集。首先，基于wikilinks数据库和freebase的部分实体和关系建立了一个小型数据集FB15k，并且溢出了其中可反响的三元组，如’!/people/person/nationality’和’/people/person/nationality’，该数据集包括592,213个三元组，共包括14951个实体和1345个关系。另外还创建了一个高维的数据集FB1M，包含超过170亿个三元组，共1亿个实体和2.5万个关系。

## 2. 基于翻译的模型

给定三元组(h, l, t)的训练集S，该训练集S由两个实体h，t和关系l组成，其中h, t∈E(实体的集合)，l∈L(关系的集合)。
则模型的基本思想是：由标记为l的边表示的基本关系对应于嵌入式翻译，比如，当(h, l ,t)成立时，则h+l ≈ t； 反之，则h+l应当尽量远离t。
![](https://github.com/gitforzaq/pic/blob/master/TransE/transE.png)

要优化的目标函数使用带negative sampling 的 max margin损失函数，即：
L(y, y') = max(0, margin - y + y'),其中y表示正样本的得分，y‘表示负样本的得分。自笑话这个损失函数可以使正样本的得分越来越高而负样本的得分越来越低，但是两个得分差距大到一定距离(margin)就足够了，再大的话得到的loss也只是0.在这里因为正负样本得分用的是距离，所以要加负号，即最终的损失函数为：

![](https://github.com/gitforzaq/pic/blob/master/TransE/L(h, r, t).png)

其中：
![](https://github.com/gitforzaq/pic/blob/master/TransE/d.png)
在实际应用中可以使用L1或L2范数。

在模型的训练过程中，transE采用最大间隔方法，最小化目标函数，目标函数如下：
![](https://github.com/gitforzaq/pic/blob/master/TransE/l.png)
其中，S是知识库中的三元组即训练集，S‘是负采样的三元组，通过替换h或t所得，是人为随机生成的。Y是取值大于0的间隔距离参数，是一个超参数，[x]+表示正值函数，即x > 0，[x]+ = x; 当x <= 0时，[x]+ = 0。算法模型中梯度更新只需要计算距离d(h+r, t)和d(h'+r, t')

训练模型如下：
![](https://github.com/gitforzaq/pic/blob/master/TransE/algorithm.png)


# Learning Entity and Relation Embeddings forKnowledge Graph Completion


由于TransE和TransH等模型通过把关系作为从head到tail的翻译来建立实体和关系嵌入，而事实上，一个实体是多种属性的综合体，不同关系关注不同实体的不同属性，仅仅在同一个空间下对它们进行建模是不够的。
TransR分别在实体空间和关系空间构建实体和关系嵌入。首先将实体投影到对应的关系空间中，然后再建立从head到tail的翻译关系。

# 简介

## TransR

TransR的基本思想如下：
对于每个元组(h, r, t)，首先，将实体空间中的实体同构Mr向关系r投影到hr和tr，然后使得hr+r≈tr。特定的关系投影（圆圈）能够使得头/尾实体在这个关系下真实的靠近；使得不具有此关系（三角）的实体彼此远离。
`hr = hMr`
`tr = tMr`
![transR1](transR/transR1.png)

TransR模型对不同的关系建立各自的关系空间，在计算时先将实体映射到关系空间进行计算。因为是在关系空间做向量叠加，所以这个模型叫做TransR。

## cTransR

TransR还有一个变体叫做CTransR，其中的C是Cluster聚类。CTransR考虑的问题是对一个关系只用一个表示无法体现这一种关系的多义性比如关系(location, location, contains)其实包含country-city, country-university, continent-country等多种含义。因此对于欧某一种关系的全部实体对(h, t)，用h减去t的向量作为它的表示(h, t通过TransE模型得到),对其进行聚类，对于每一类的子关系都学习一个变换矩阵Mr和一个表示向量r， 其余同TransR。

# 相关模型

## transE

当(h, r, t)成立时，TransE希望`h + t ≈ t`，这表明`t`应该是`h + r`最近的邻居。因此，如果(h, r, t)成立时，transE认为分数函数`fr(h,t)=∥h+r−t∥2`结果为低， 否则为高。

transE适用于一对一关系，但对N-1、1-N和N-N关系不适用，所以引入transH。

## trnasH

提出transH是为了使实体在设计不同关系时具有不同的分布式表达。对于关系r，TransH将关系建模为超平面上的向量r，其中Wr为发现向量。对于三元组(h, r, t)，实体嵌入h和t首先投影到Wr的超平面，表示为h⊥ 和 t⊥。分数函数定义为：`fr(h,t)=∥h⊥ +r−t⊥∥2`