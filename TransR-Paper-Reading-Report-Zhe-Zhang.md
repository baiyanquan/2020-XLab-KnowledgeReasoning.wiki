# TransR Paper Reading Report Zhe Zhang

Table of Contents
=================

   * [TransR Paper Reading Report](#transr-paper-reading-report)
      * [Abstract](#abstract)
      * [Introduction](#introduction)
      * [Model](#model)
         * [TransR](#transr)
         * [Cluster-based TransR(CTransR)](#cluster-based-transrctransr)
         * [Tranining Method and Implementation Details](#tranining-method-and-implementation-details)

------

> 论文地址：[Learning Entity and Relation Embedding from Knowledge Graph Completion](https://www.aaai.org/ocs/index.php/AAAI/AAAI15/paper/viewPaper/9571)

## Abstract

An entity may have multiple aspects and various relations may focus on different aspects of entities, which makes a common space insufficient for modeling.

- TransE和TransH在做实体和关系嵌入的时候把relation视为translation from head entity to tail entity，把entity和relation放在同一个语义环境之下
- TransR在构建实体和关系的嵌入时时将entity spaces 和relation spaces区分对待的

<br/>

## Introduction

- **目标**：predict relations between entities under supervision of the existing knowledge graph(虽然知识图谱中存在很多实体和更多的关系，但是他们间的关系远远不足够)

- **与link prediction的区别**：

  - 知识图谱中的节点时不同类型和属性的
  - 节点间的关系也是不同类型的
  - 不仅需要知道两个节点间是否有联系，还要知道联系的类型

- **基本思想**：embedding a knowledge graph into a continuous vector space while preserving certain information of the graph

- **背景**

  - **TransE**：the relationship between tow entities corresponds to a translation between the embeddings of entities, $h + r \approx t$ (h, r, t)
    - 1-to-N, N-to-1, N-to-N 有问题
  - **TransH**：enable an entity having different representations when involved in various relations
  - 二者都是在一个空间$R^k$下考虑的实体嵌入和关系的，但是some entities are similar and thus close to each other in the entity space, but are comparably different in some specific aspects nd thus far away from each other in the corresponding relatino spaces

- **TranR基本思想**：

  <img src="https://upload-images.jianshu.io/upload_images/12014150-28b2cef727b10100.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240" alt="image.png" width="50%;" />

  	1. 对于每一个三元组(h, r, t)，首先投影到r-relation空间中的$h_r$, $t_r$，投影矩阵为$M_r$，并且仍然使$h_r + r \approx t_r$；这个relation-specific projection can make the head/tail entities that actually hold the relation hold the relation close with each other, and also get far away from those that do not hold the relation
   	2. insufficient to build only a single relation vector to perform all translations from head to tail entities
   	3. **CTransR(cluster-based TransR)**: 参考piecewise linear regression, 扩展TransR by clustering diverse head-tail entity pairs into groups and learning distinct relation vectors for each group

<br/>

## Model

### TransR

- relations and tities are completely different objects, it may be not capable to represent them in a common semantic space

- model entities and relations in distinct spaces: **entity space** and **relation spaces**

- each triple (h, r, t), $h,t \in R^k$, $r \in R^d$，一般entity embeddings 和relation embedding的维度都不等$k \ne d$

- for each relation r, set a **projection matrix** $M_r \in R^{k \times d}$, which projects entities from entity space to relation space
  $$
  h_r=hM_r \\
  t_r = tM_r
  $$

- **score function**
  $$
  f_r(h,t) = ||h_r + r - t_r||_2^2
  $$

- **constraints**
  $$
  ||h||_2 \le 1 \\
  ||r||_2 \le 1 \\
  ||r||_2 \le 1 \\
  ||hM_r||_2 \le 1 \\
  ||tM_r||_2 \le 1 \\
  $$

<br/>

### Cluster-based TransR(CTransR)

- **之前的问题**：learn a unique vector for each relation, which may be under-representative to fit all entity pairs under this relation, because these relations are usually rather diverse

- **解决方案**：引入piecewise linear regression

- **基本思想**：

  - 首先把所有实例分割成多个组，对于一个指定的r，所有训练集中的实体对(h, t)都被集合成组，每组的实体对都希望有一个与r很相似的关系

  - 实体对依据vector offsets进行聚集

  - 每一个组对于每一个relation都会有一个relation vector $r_c$ 和 $M_r$
    $$
    h_{r,c} = hM_r \\
    t_{r,c} = tM_r
    $$

  - score function
    $$
    f_r(h,t) = ||h_{r,c}+r_c-t_{r,c}||_2^2 + \alpha ||r_c-r||_2^2
    $$
    其中$\alpha ||r_c-r||_2^2$用来放缩，确保cluster-spacific relation vector $r_c$不会偏离r太远

<br/>

### Tranining Method and Implementation Details

margin-based score function as objective for training
$$
L=\sum_{(h, r, t) \in S} \sum_{\left(h^{\prime}, r, t^{\prime}\right) \in S^{\prime}} \max \left(0, f_{r}(h, t)+\gamma-f_{r}\left(h^{\prime}, t^{\prime}\right)\right)
$$

- $\gamma$: margin
- $S$: set of correct triples
- $S'$: set of incorrect triples

- routine to corrupt correct by replacing entities and construct incorrect triples, assign different probabilities for head/tail entity replacement
- 1-to-N, N-to-1 and N-to-N relations, 1端游更大几率被替换，这样生成false-negative实例的机会就会减少
- learning process use stochastic gradient desent(SGD)
- to avoid overfitting , initialize entity and relation embeddings with results of TransE and initialize relation matrices as identity matrices