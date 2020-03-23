[TOC]

# 知识图谱定义

知识图谱：是结构化的语义知识库，用于以符号形式描述物理世界中的概念及其相互关系。其基本组成单位是“实体-关系-实体”三元组，以及实体及其相关属性值对，实体间通过关系相互联结，构成网状的知识结构。

- 知识图谱主要目标是用来描述真实世界中存在的各种实体和概念，以及他们之间的强关系。
- 知识图谱可以通过认为构建与定义，去描述各种概念之间的弱关系。

所以，知识图谱，本质上是一种解释实体之间关系的语义网络。
知识图谱是由一条条知识组成，每条知识表示为一个`SPO三元组`(Subject-Predicate-Object)。

## 构建方法

- 自顶向下的构建方法(top-down)：
    - 自顶向下指的是先为知识图谱定义好本体与数据模式，再将实体加入到知识库。
    - 这种构建方式需要利用一些现有的结构坏知识库作为其基础知识库
- 自底向上的构建方法(bottom-up)：
    - 自底向上指的是从一些开放链接数据(也就是信息)中提取出实体，选择其中置信度较高的加入到知识库，再构建实体与实体之间的联系。
    
## 知识图谱的技术架构

![Technical architecture of knowledge graph](https://github.com/gitforzaq/pic/blob/master/Knowledge-Graph/knowledge_graph.png)
    
## 知识图谱的体系结构

![](https://github.com/gitforzaq/pic/blob/master/Knowledge-Graph/knowledge_graph_2.png)

知识图谱架构主要的部分有：

- 知识抽取：从一些公开的半结构化、非结构化的数据中提取出实体、关系、属性等知识要素
    - 实体抽取(NER,命名实体识别)，指的是从原始语料中自动识别出命名实体。由于实体是知识图谱中的最基本元素，其抽取的完整性、准确、召回率等将直接影响到知识库的质量。因此，实体抽取是知识抽取中最为基础与关键的一步；
    - 关系抽取，目标是解决实体间语义链接的问题。早期的关系抽取主要是通过人工构造语义贵州人以及模板的方法识别实体关系。随后，实体间的关系模型逐渐替代了人工预定义的语法与规则；
    - 属性抽取，主要是针对实体而言的，通过属性课形成对实体的完整勾画。由于实体的属性可以看成是实体与属性值之间的一种名称性关系，因此可以将实体属性的抽取问题转换为关系抽取问题。
![knowledge_extraction](Knowledge_Graph/knowledge_extraction.png)
- 知识融合：消除实体、关系、属性等指称项与事实对象之间的歧义，形成高质量的知识库
    - 实体连接
       - 实体消岐–专门用于解决同名实体产生歧义问题的技术。
       - 实体对齐–主要用于消除异构数据中实体冲突、指向不明等不一致性问题，可以从顶层创建一个大规模的统一知识库，从而帮助机器理解多源异质的数据，形成高质量的知识库。
       - 实体链接技术也可以从整体层面分类如下：
        ![connection](https://github.com/gitforzaq/pic/blob/master/Knowledge-Graph/connection.png)
    - 知识合并
    - 知识加工
    - 知识更新
    - 知识表示
- 知识加工：
    - 知识推理：在已有的知识库基础上进一步挖掘隐含的知识和，从而丰富、扩展知识库
    ![reasoning](https://github.com/gitforzaq/pic/blob/master/Knowledge-Graph/knowledge_reasoning.png)
    - 本体构建
- 知识表现
    - 距离模型
    - 单层神经网络
    - 双线性模型
    - 神经张量模型
    - 矩阵分解模型
        - RESACL模型
    - 翻译模型
        - TransE模型
    - 复杂关系模型：
        - 知识库中的实体关系类型可分为：
            - 1-to-1、
            - 1-to-N、
            - N-to-1、
            - N-to-N 4种类型。
        - 代表性模型有：
            - TransH模型、
            - TransR模型、
            - TransD模型、
            - TransG模型、
            - KG2E模型。
            

![representation](https://github.com/gitforzaq/pic/blob/master/Knowledge-Graph/knowledge_representation.png)

# RDF表现形式

## RDF的基本概念

构建知识图谱的时候，首先是要建立知识表达的数据模型，也就是知识图谱整个的数据组织体系，主要是数据的分类及层次关系，还有属性及属性的关系。数据组织体系建立之后，我们就要考虑数据如何表达的问题，这种表达方式应该是既可以让人们容易理解，也要让计算机能够理解和使用。

RDF(Resource Description Framework)，即资源描述框架，其本质是一个数据模型(Data Model)。它提供了一个统一的标准，用于描述实体/资源。

RDF形式上表示为SPO三元组，有时候也称为一条语句(statement),知识图谱中我们也称其为一条`知识`。

RDF由节点和边组成：
- 节点表示实体/资源、属性
- 边表示了实体和实体之间的关系以及实体和属性的关系

RDF一共有三种类型：

- International Resorce Identifiers(IRIs)
    - 可以看作是URI或者URL的泛化和推广，它在整个网络或者图中唯一定义了一个实体/资源
- blank nodes
- literals
    - 字面量，可以把它看做是带有数据类型的纯文本，如: "Ronaldo Luís Nazário de Lima"^^xsd:string
    

下面是SPO每个部分的类型约束：

- Subject 可以是IRI或blank node
- Predicate 是IRI
- Object 三种类型都可以
  

那么“罗纳尔多的中文名是罗纳尔多·路易斯·纳扎里奥·达·利马”这样一个三元组用RDF形式来表示就是：
![rdf](Knowledge_Graph/rdf.png)

`www.kg.com/person/1`是一个IRI，用来唯一的表示“罗纳尔多”这个实体。"kg:chineseName"也是一个IRI，用来表示“中文名”这样一个属性。"kg:"是RDF文件中所定义的prefix，如下所示。

> `@prefix kg:<http://www.kg.com/ontology/>`

即，kg:chineseName其实就是"`http://www.kg.com/ontology/chineseName`"的缩写。

## RDF的序列化方法

在实际应用中，RDF有几种序列化方法，也就是存储和传输RDF数据的具体实现形式，主要有：

- RDF/XML
- N-Triples
- Turtle
- RDFa
- JSON-LD

这些都是满足RDF规则的数据表现形式，各有特点，适于不同的应用场景。

1. XML格式技术成熟，存储和解析方便，但该格式比较冗长，不便于阅读，知识图谱很少使用这种格式来表示数据。
2. N-Triples，比较直观简单，一行一个三元组表示一条知识，方便解析和处理，在知识图谱中应用较多。
3. Turtle可以看作是N-Triples的全面版本，比N-Triples要复杂一些，但相对原始的RDF要简洁，语法规则也比较严谨清晰，在知识图谱中使用比较广泛。
4. RDFa，RDF in Attributes，是将RDF数据嵌到网页中，对于前端显示没有影响，对于浏览器来说，能够在非结构化数据中较方便的提取结构化信息，有利于数据的获取和共享。
5. JSON-LD，JSON for Linking Data，用键值对的形式存储RDF数据，也是为了网络数据的共享和传播。

### N-Triples例子

```N-Triples
<http://www.kg.com/person/1> <http://www.kg.com/ontology/chineseName> "罗纳尔多·路易斯·纳萨里奥·德·利马"^^string.
<http://www.kg.com/person/1> <http://www.kg.com/ontology/career> "足球运动员"^^string.
<http://www.kg.com/person/1> <http://www.kg.com/ontology/fullName> "Ronaldo Luís Nazário de Lima"^^string.
<http://www.kg.com/person/1> <http://www.kg.com/ontology/birthDate> "1976-09-18"^^date.
<http://www.kg.com/person/1> <http://www.kg.com/ontology/height> "180"^^int.
<http://www.kg.com/person/1> <http://www.kg.com/ontology/weight> "98"^^int.
<http://www.kg.com/person/1> <http://www.kg.com/ontology/nationality> "巴西"^^string.
<http://www.kg.com/person/1> <http://www.kg.com/ontology/hasBirthPlace> <http://www.kg.com/place/10086>.
<http://www.kg.com/place/10086> <http://www.kg.com/ontology/address> "里约热内卢"^^string.
<http://www.kg.com/place/10086> <http://www.kg.com/ontology/coordinate> "-22.908333, -43.196389"^^string.
```

### Turtle例子

用Turtle表示的时候我们会加上前缀（Prefix）对RDF的IRI进行缩写。

```turtle
Example2 Turtle:

@prefix person: <http://www.kg.com/person/> .
@prefix place: <http://www.kg.com/place/> .
@prefix : <http://www.kg.com/ontology/> .

person:1 :chineseName "罗纳尔多·路易斯·纳萨里奥·德·利马"^^string.
person:1 :career "足球运动员"^^string.
person:1 :fullName "Ronaldo Luís Nazário de Lima"^^string.
person:1 :birthDate "1976-09-18"^^date.
person:1 :height "180"^^int. 
person:1 :weight "98"^^int.
person:1 :nationality "巴西"^^string. 
person:1 :hasBirthPlace place:10086.
place:10086 :address "里约热内卢"^^string.
place:10086 :coordinate "-22.908333, -43.196389"^^string.
```

同一个实体拥有多个属性（数据属性）或关系（对象属性），我们可以只用一个subject来表示，使其更紧凑。我们可以将上面的Turtle改为：

```turtle
Example3 Turtle:

@prefix person: <http://www.kg.com/person/> .
@prefix place: <http://www.kg.com/place/> .
@prefix : <http://www.kg.com/ontology/> .

person:1 :chineseName "罗纳尔多·路易斯·纳萨里奥·德·利马"^^string;
         :career "足球运动员"^^string;
         :fullName "Ronaldo Luís Nazário de Lima"^^string;
         :birthDate "1976-09-18"^^date;
         :height "180"^^int;
         :weight "98"^^int;
         :nationality "巴西"^^string; 
         :hasBirthPlace place:10086.
place:10086 :address "里约热内卢"^^string;
            :coordinate "-22.908333, -43.196389"^^string.
```
即，将一个实体用一个句子表示（这里的句子指的是一个英文句号“.”）而不是多个句子，属性间用分号隔开。

## RDFS/OWL

### RDFS——轻量级的模式语言

和RDF一起使用的还有RDFS（RDF Schema），RDF表示的是数据层的内容，RDFS表示的是模型层的内容，RDFS为RDF数据提供一个类型系统，定义了数据的类型、子类型、属性、子属性、主语的范围、宾语的范围等信息，RDFS为数据定义了一个规则范围，RDF数据按照RDFS制定的规则组织数据。

RDFS是最基础的模式语言。下面以罗纳尔多知识图为例，我们在概念，抽象层面对RDF数据进行定义。
下面的RDFS定义了人和地点这两个类，及每个类包含的属性：
```rdfs
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix : <http://www.kg.com/ontology/> .

### 这里我们用词汇rdfs:Class定义了“人”和“地点”这两个类。
:Person rdf:type rdfs:Class.
:Place rdf:type rdfs:Class.

### rdfs当中不区分数据属性和对象属性，词汇rdf:Property定义了属性，即RDF的“边”。
:chineseName rdf:type rdf:Property;
        rdfs:domain :Person;
        rdfs:range xsd:string .

:career rdf:type rdf:Property;
        rdfs:domain :Person;
        rdfs:range xsd:string .
        
:fullName rdf:type rdf:Property;
        rdfs:domain :Person;
        rdfs:range xsd:string .
        
:birthDate rdf:type rdf:Property;
        rdfs:domain :Person;
        rdfs:range xsd:date .

:height rdf:type rdf:Property;
        rdfs:domain :Person;
        rdfs:range xsd:int .
        
:weight rdf:type rdf:Property;
        rdfs:domain :Person;
        rdfs:range xsd:int .
        
:nationality rdf:type rdf:Property;
        rdfs:domain :Person;
        rdfs:range xsd:string .
        
:hasBirthPlace rdf:type rdf:Property;
        rdfs:domain :Person;
        rdfs:range :Place .
        
:address rdf:type rdf:Property;
        rdfs:domain :Place;
        rdfs:range xsd:string .
        
:coordinate rdf:type rdf:Property;
        rdfs:domain :Place;
        rdfs:range xsd:string .
```

#### RDFS的几个常用词汇

1. rdfs:Class 用于定义类
2. rdfs:domain 用于表示该属性属于哪个类别
3. rdfs:range 用于描述该属性的取值类型
4. rdfs:subClassOf 用于描述该类的父类。如运动员类是人的子类
5. rdfs:subProperty 用于描述该属性的父属性。如中文名称和全名是名称的子属性

RDFS其他的词汇及其用法参考：[W3C官方文档](https://www.w3.org/TR/rdf-schema)

#### RDFS在知识图谱中所代表的层面

![](Knowledge_Graph/data_and_rdfs.png)

Data层是我们用RDF对罗纳尔多知识图的具体描述，Vocabulary是我们自己定义的一些词汇（类别，属性），RDF(S)则是预定义词汇。从下到上是一个具体到抽象的过程。
红色圆角矩形表示类
绿色字体表示rdf:type, rdf:domain, rdfs:range三种预定义词汇
虚线表示rdf:type这种所属关系

### OWL本体语言——RDFS的扩展

OWL，即“Web Ontology Language”，是语义网技术栈的核心之一。

#### 描述逻辑

owl语言的逻辑基础：描述逻辑。
描述逻辑(Description Logic)是基于对象的知识表示的形式化，也叫概念表示语言或术语逻辑，是一阶谓词逻辑的一个可判定子集。

一个描述逻辑系统由四个基本部分组成：

- 最基本的元素：概念，关系，个体
    - 概念即解释为一个领域的子集，如 x|student(x)
    - 关系解释为该领域上的二元关系(笛卡尔积)，如 <x,y>|friend(x,y)
    - 个体解释为一个领域内的实例，如小明：{Ming}
- TBox术语集：概念术语的公理集合
    - TBox为术语集，它是泛化的知识，是描述概念和关系的知识，被称之为公理(Axiom)。由于概念之间存在包含关系，TBox 知识形成类似格(Lattice)的结构，这种结构是由包含关系决定的，与具体实现无关。TBox语言有定义和包含，其中定义为引入概念及关系的名称，如Mother、Person、has_child，包含指声明包含关系的公理，例如 Mother⊑∃haschild.Person
- Abox断言集：个体的断言集合
    - ABox是断言集，指具体个体的信息，ABox包含外延知识(又称为断言(Assertion)), 描述论域中的特定个体。**描述逻辑的知识库 K:=<T,A>，T即TBOx， A即ABOx。**ABox 语言包含概念断言和关系断言，概念断言即表示一个对象是否属于某个概念，例如Mother(Alice)、Person(Bob)。关系断言表示两个对象是否满足特定的关系，例如 has_child(Alice, Bob)。
- TBox和ABox上的推理机制

**不同的描述逻辑系统的表示能力与推理机制由于对这四个组分的不同选择而不同。**

下图给出描述逻辑的语义表：

![](https://github.com/gitforzaq/pic/blob/master/Knowledge-Graph/language_table.png)

因为owl采用描述逻辑，因此下图给出了描述逻辑与owl词汇的对应表：

![](https://github.com/gitforzaq/pic/blob/master/Knowledge-Graph/owl_language_table.png)

#### 功能

OWL有两个主要的功能：

- 提供快速、灵活的傻乎乎句建模能力
- 高效的自动推理

#### 例子

```owl
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix : <http://www.kg.com/ontology/> .
@prefix owl: <http://www.w3.org/2002/07/owl#> .

### 这里我们用词汇owl:Class定义了“人”和“地点”这两个类。
:Person rdf:type owl:Class.
:Place rdf:type owl:Class.

### owl区分数据属性和对象属性（对象属性表示实体和实体之间的关系）。词汇owl:DatatypeProperty定义了数据属性，owl:ObjectProperty定义了对象属性。
:chineseName rdf:type owl:DatatypeProperty;
        rdfs:domain :Person;
        rdfs:range xsd:string .

:career rdf:type owl:DatatypeProperty;
        rdfs:domain :Person;
        rdfs:range xsd:string .
        
:fullName rdf:type owl:DatatypeProperty;
        rdfs:domain :Person;
        rdfs:range xsd:string .
        
:birthDate rdf:type owl:DatatypeProperty;
        rdfs:domain :Person;
        rdfs:range xsd:date .

:height rdf:type owl:DatatypeProperty;
        rdfs:domain :Person;
        rdfs:range xsd:int .
        
:weight rdf:type owl:DatatypeProperty;
        rdfs:domain :Person;
        rdfs:range xsd:int .
        
:nationality rdf:type owl:DatatypeProperty;
        rdfs:domain :Person;
        rdfs:range xsd:string .
        
:hasBirthPlace rdf:type owl:ObjectProperty;
        rdfs:domain :Person;
        rdfs:range :Place .
        
:address rdf:type owl:DatatypeProperty;
        rdfs:domain :Place;
        rdfs:range xsd:string .
        
:coordinate rdf:type owl:DatatypeProperty;
        rdfs:domain :Place;
        rdfs:range xsd:string .
```
![](https://github.com/gitforzaq/pic/blob/master/Knowledge-Graph/data_and_owl.png)

数据属性用青色表示，对象属性用蓝色表示

#### 描述属性特征的词汇

1. owl:TransitiveProperty 表示该属性具有传递性质。例如，我们定义“位于”是具有传递性的属性，若A位于B，B位于C，那么A肯定位于C。
2. owl:SymmetricProperty 表示该属性具有对称性。例如，我们定义“认识”是具有对称性的属性，若A认识B，那么B肯定认识。
3. owl:FunctionalProperty 表示该属性取值的唯一性。 例如，我们定义“母亲”是具有唯一性的属性。若A的母亲是B，在其他地方我们得知A的母亲是C，那么B与C指代的是同一个人。
4. owl:inverseOf 定义某个属性的相反关系。例如，定义“父母”的相反关系是“子女”，若A是B的父母，那么B肯定是A的子女。

#### 本体映射词汇

1. owl:equivalentClass. 表示某个类和另一个类是相同的。
2. owl:equivalentProperty. 表示某个属性和另一个属性是相同的。
3. owl:sameAs. 表示两个实体是同一个实体。

本体映射主要用在融合多个独立的Ontology(Schema)。如果其中一个构建的本体结构中定义了Person这样一个类来表示人；另一个定义来Human这个类来表示人，当融合两个本体时，就可以用到owl的本体映射词汇。
```owl
<http://www.zhangsan.com/ontology/Person> rdf:type owl:Class .
<http://www.lisi.com/ontology/Human> rdf:type owl:Class .
<http://www.zhangsan.com/ontology/Person> owl:equivalentClass <http://www.lisi.com/ontology/Human> .
```

[owl官方文档](https://www.w3.org/TR/2004/REC-owl-features-20040210/)

# 知识推理

所谓推理就是通过各种方法获取新的知识或者结论，这些知识和结论满足语义。其具体任务可分为：

- 可满足性(satisfiability)——检验某一实例或本体的可满足性
    - 本体上：检查本体是否可满足，即检查该本体是否有模型。如果本体不满足，说明存在不一致
    - 概念上：检查某一概念的可满足性，即检查是否具有模型，使得针对该概念的解释不是空集
- 分类(classification)——计算新的概念的包含关系
- 实例化(materialization)
    - 即计算属于某个概念或关系的所有实例的集合
- 不一致性检测

## 知识推理分类

- 基于逻辑的推理
- 基于规则的推理
- 基于分布式的推理

### 逻辑推理与本体推理

传统的符号逻辑推理中主要与知识图谱有关的推理手段是基于描述逻辑的本体推理。
描述逻辑主要被用来对事物的本体进行建模和推理，用来描述和推断概念分类及其概念之间的关系

#### 主要方法：

- 基于表运算(Tableaux)及其改进的方法： FaCT++, Racer, Pellet Hermit等
- 基于Datalog转换的方法如KAON， RDFox等
- 基于产生式规则的算法(如reta)：Jena、Sesame、OWLIM等

#### 核心算法：Tableaux算法

Tableaux，适用于检查某一本体概念的可满足性，以及实例检测，基本思想是通过一系列规则构建Abox，以检测可满足性，互殴者检测某一实例是否存在于某概念，基本思想类似于一阶逻辑的归结反驳。

![tableaux](https://github.com/gitforzaq/pic/blob/master/Knowledge-Graph/tableaux.png)

![](https://github.com/gitforzaq/pic/blob/master/Knowledge-Graph/tableaux_eg.png)

本体推理的局限：

- 仅支持本体公理上的推理(无法针对自定义的词汇支持灵活推理)
- 无法定义自己的推理过程

因此，引入规则推理：

(1) 可以根据特定的场景定制规则，以实现用户自定义的推理过程
(2) Datalog语言可以结合本体推理和规则推理

[Datalog](#基于逻辑编程改写的方法——Datalog)

### 规则推理

#### 基于逻辑编程的方法

原理：逻辑编程是一种编程典范，它设定答案须符合的规则来解决问题，而非设定步骤来解决问题。

编写方法： Prolog语言(SWI-Prolog)

```
friend (X,Z) :- friend(X,Y), friend(Y,Z).
friend(jack, peter).
friend(peter, sam).
?- friend(john, sam)

true.
```

不足：Prolog并没有得到广泛应用；形式过于规范，很可能两条规则的出现顺序兑换，程序就陷入死循环

#### 基于逻辑编程改写的方法——Datalog

Datalog的语法：

- 原子（atom）
    - p(t1,t2,...,tn)
    - p是谓词，n是目数，ti是项
    - 例如has_child(x,y)
- 规则（rule）
    - H:-B1,B2,...,Bm
    - has_child(X, Y) :−has_son(X, Y)
- 事实(Fact)
    - F(c1,c2,...cn):-
    - 没有体部且没有变量的规则
    - 例如：has_child(Alice,Bob):-
    

Datalog程序是规则的集合：

```
has_child(X, Y) : −has_son(X, Y).
has_child(Alice, Bob) : −
```

Datalog 推理举例

![](https://github.com/gitforzaq/pic/blob/master/Knowledge-Graph/datalog_eg.png)

相关工具

![](https://github.com/gitforzaq/pic/blob/master/Knowledge-Graph/datalog_tool.png)

#### Jena， Drools， RDF4J等

Jena是一个开源的Java语义网框架，提供了RDFS、OWL和通用规则推理机
Fuseki是Jena提供的SPARQL服务器，也就是SPARQL endpoint

#### 基于一阶查询重写的方法

常见思路：以Datalog为中间语言，先将SPARQL语言转化为Datalog，然后再将Datalog重写为SQL
如基于neo4j进行查询重写

#### 分布式推理

##### 经典翻译模型： Trans系列

TransE(见TransE文档)

TransH: 针对一对多、多对一、多对多关系。TransH模型对于每一个关系 ，假设有一个对应的超平面，实体在不同平面内有不同的投影，即同一实体在不同关系下有不同的表示，解决一对多等问题

TransR: 一个实体是多种属性的综合体，不同关系对应实体的不同属性，即头尾节点和关系可能不在一个向量空间中。为了解决这个问题，提出了TransR。TransH模型是为每个关系假定一超平面，将实体投影到这个超平面上进行翻译；而TransR模型是为每个关系假定一语义空间 ，将实体映射到这个语义空间上进行翻译。

TransD: 关系r可能代表不同的含义，location 来讲，它既可以表示山脉-国家之间的关系，又可以表示为地区-国家之间的关系，本质上还是由实体语义空间和关系语义空间两个空间构成。

##### 张量分解的模型

基本原理：张量分解算法是将整个知识图谱看作一个大的张量，通过张量分解技术分解为很多个小的张量片，即将高维的知识图谱进行降维处理

不足：不考虑知识图谱的路径特点，无法深层次挖掘实体的关系

经典算法： RESCAL

##### 距离模型

经典算法： SE模型

##### 其他模型：双线性模型、单层神经网络模型

##### 开源工具: OpenKE

清华大学自然语言处理实验室近日发布了OpenKE平台，整合了 TransE、TransH、TransR、TransD、RESCAL、DistMult、HolE、ComplEx 等算法的统一接口高效实现，以及面向 WikiData 和 Freebase 预训练知识表示模型

### 路径推理

是基于图结构和统计规则挖掘的推理。

基本原理：根据知识图谱图形结构的特点，利用实体间的路径关系进行推理计算，其实质是摒弃人为编写规则的模式，让机器借助模式识别等方式自助的学习规则和特征

- 基于路径排序学习方法：
    经典算法: PRA(Path Panking Algorithm)
    PRA改进： SEF模型
- 基于关联规则挖掘方法(AMIE)