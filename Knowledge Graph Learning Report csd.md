# Knowledge Graph Learning Report

### Contents
- [Knowledge Graph](https://github.com/baiyanquan/2020-XLab-KnowledgeReasoning/wiki/Knowledge-Graph-Learning-Report-csd#knowledge-graph)

- [RDF & RDFS](https://github.com/baiyanquan/2020-XLab-KnowledgeReasoning/wiki/Knowledge-Graph-Learning-Report-csd#rdf--rdfs)
- [OWL ( Web Ontology Language )](https://github.com/baiyanquan/2020-XLab-KnowledgeReasoning/wiki/Knowledge-Graph-Learning-Report-csd#owl--web-ontology-language-)
- [Turtle Grammer](https://github.com/baiyanquan/2020-XLab-KnowledgeReasoning/wiki/Knowledge-Graph-Learning-Report-csd#turtle-grammer)
- [Jena-Fuseki Environment](https://github.com/baiyanquan/2020-XLab-KnowledgeReasoning/wiki/Knowledge-Graph-Learning-Report-csd#jena-fuseki-environment)
- [SPARQL](https://github.com/baiyanquan/2020-XLab-KnowledgeReasoning/wiki/Knowledge-Graph-Learning-Report-csd#sparql)

***

### Knowledge Graph

> A knowledge graph is a set of typed entities (with attributes) which relate to one another by typed relationships. 

知识图谱是一组通过**类型化关系**彼此关联的**类型化实体(带有属性)**。

***

### RDF & RDFS

#### RDF ( Resource Description Framework )

1. RDF-SPO三元组： `[subject predicate object .]`

   <img src="images/csd/Knowledge Graph Learning Report.assets/graph1.png" alt="RDF Triples" style="zoom:50%;" />

   - Subject：IRI / blank node；
   - Predicate：IRI；
   - Object：IRI / literal / blank node；

     > IRIs (  Internationalised Resource Identiﬁers )：**唯一标识资源**的字符串；
     >
     > - namespace IRI -- short name --> namespace prefix
     >
     >   > prefix dbpedia: http://dbpedia.org/resource/
     >   >
     >   > prefix dbpedia-owl: http://dbpedia.org/ontology/
     >   >
     >   > <img src="images/csd/Knowledge Graph Learning Report.assets/turtle-example.png" alt="turtle-example" style="zoom:50%;" />
     >
     > Literals：带有数据类型的纯文本；
     >
     > - lexical form：Unicode String；
     > - datatype IRI：标识一种数据类型，决定了lexical form如何构成literal value；
     >
     > Blank Node：RDF图中表示未给定IRI或文字的资源的节点（匿名资源）; 

2. RDF序列化方式：Turtle

#### RDFS

##### rdfs:Class

```turtle
# declaring dbpedia:PRC as a class
org:PRC rdf:type rdfs:Class .
```

##### rdf:Property

```turtle
# declaring dbpedia-owl:fullname as a property
org:fullname rdf:type rdf:Property .
```

##### rdfs:subClassOf

```turtle
# [C1 rdfs:subClassOf C2 .]
# PRC is a subclass of the Country
org:PRC rdfs:subClassOf org:Country .
```

##### rdfs:subProperty

```turtle
# [P1 rdfs:subPropertyOf P2 .]
# en-fullname is a subproperty of fullname
org:en-fullname rdfs:subproperty org:fullname .
```

##### rdfs:domain

```turtle
# [P domain C .]
# every resource that has property P is an instance of the class C

# the property fullname has domain Country
org:fullname rdfs:domain org:Country .
```

##### rdfs:range

```turtle
# [P range E.]
# every value of the property P is an instance of the E
# E can be either a class or a datatype

# the datatype of the full name must be a string
org:fullname rdfs:range xsd:string

```

#### Example

> Reference：Exploiting Linked Data and Knowledge Graphs in Large Organisations. Page24

<img src="images/csd/Knowledge Graph Learning Report.assets/rdf-with-rdfs.png" alt="rdf-with-rdfs" style="zoom:50%;" />

```turtle
@prefix org: <http://www.w3.org/ns/org#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix data: <http://data.lab.expertsystem.com/> .

# 'a' is the abbreviation of 'rdf:type'
org:Organization a rdfs:Class .	

org:InternationalOrg rdf:type rdfs:Class ;
					 rdfs:subClassOf org:Non-GovOrganization .

org:hasFullName rdf:type rdf:Property ;
				rdfs:domain org:Organization ;
				rdfs:range rdfs:Literal .

data:IBM rdf:type org:InternationalOrg ;
		 org:hasFullName "International Business Machines Corporation" .
```

***

### OWL ( Web Ontology Language )

> RDFS的扩展，有模式预定义的额外词汇表，具有更好的语义表达能力；

#### Vocabulary

##### Property

1. owl:TransitiveProperty：传递性；
2. owl:SymmetricProperty：对称性；
3. owl:FunctionalProperty：函数性；
4. owl:inverseOf：互斥性；

##### Ontology

1. owl:equivalentClass：类-等价性；
2. owl:equivalentProperty：属性-等价性；
3. owl:sameIndivisualAs：同一性；

***

### Turtle Grammer

#### Comment

```turtle
# comment statement
```

#### Prefix

```turtle
# @prefix [short name]: <namespace IRI>
# the short name can be null
@prefix : <http://dbpedia.org/resource/>
@prefix dbpedia: <http://dbpedia.org/resource/>
@prefix dbpedia-owl: <http://dbpedia.org/ontology/>
@prefix xsd: <https://www.w3.org/2001/XMLSchema#>
```

#### Suffix

```turtle
# suffix
# language suffix: @
"People's Republic of China"@en

# datatype suffix: ^^
"12"^^xsd:integer
"2020-3-17"^^xsd:date
"dbpedia"^^<http://dbpedia.org/resource/>
```

#### Literal

```turtle
# literal
# a short literal: two ways
"a short literal"
"""a short literal"""

# a long literal
"""a long literal with			
more than one line
should be enclosed in
three double-quotes\"\"\""""
```

#### Triples

```turtle
# triples
# ended with a "."
:subject1 :predicate1 :object1 .

# "," to seperate different values for triples with the same subject and predicate
:subject1 :predicate1 :object1 .
:subject1 :predicate1 :object2 .
# the above two statement can be abbreviated as the following
:subject1 :predicate1 :object1, :object2 .

# ";" to seperate different predicate-values pairs for triples with the same subject
:subject1 :predicate1 :object1 .
:subject1 :predicate2 :object2 .
# the above two statement can be abbreviated as the following
:subject1 :predicate1 :object1 ; :predicate2 :object2 .
```

#### Datatype

```turtle
# following suffixes can be omitted
xsd:integer			# 10
xsd:double			# 10e1
xsd:decimal			# 10.0
xsd:boolean			# true / false
```

#### Example

<img src="images/csd/Knowledge Graph Learning Report.assets/turtle-example.png" alt="turtle-example" style="zoom:50%;" />

```turtle
@prefix dbpedia: <http://dbpedia.org/resource/>
@prefix dbpedia-owl: <http://dbpedia.org/ontology/>

depdia:PRC depdia-owl:fullname "People's Republic of China"@en .
```

***

### Jena-Fuseki Environment

> System：CentOS7 (Aliyun)
>
> Java：jdk11
>
> Jena-Fuseki Package：[apache-jena-fuseki-3.14.0.tar.gz](http://apache.communilink.net/jena/binaries/apache-jena-fuseki-3.14.0.tar.gz)

```shell
tar -zxvf apache-jena-fuseki-3.14.0.tar.gz

# comment out this statement: /$/** = localhostFilter
# otherwise, the dataset cannot be built normally
cd apache-jena-fuseki-3.14.0/run
vim shiro.ini
# run fuseki
# DEFAULT_PORT = 3030
# ./fuseki-server –port= PORT_NUMBER
# good luck!
./fuseki-server
```

***

### SPARQL

#### Query Format

```SPARQL
PREFIX prefix_name: <prefix_iri>
SELECT ?item1, ?item2, ...							# DISTINCT\COUNT|SUM|MIN|MAX|AVG\AS
FROM <dataset_iri>
WHERE {
    spo-triples .    								# property path
    OPTIONAL{  spo-triples . FILTER (expression) }
    FILTER ( expression )							#>/</=/date/numeric/regex
}
ORDER BY (...)
LIMIT X
OFFSET Y
```

#### INSERT Format

```SPARQL
PREFIX prefix_name: <prefix_url>
INSERT DATA { spo-triples . }
```

#### DELETE Format

```SPARQL
PREFIX prefix_name: <prefix_url>
DELETE DATA { spo-triples . }
WHERE{ ... }
CLEAR ALL		# delete all triples		
```

#### Example

##### Sample ttl

- Please save as `xxxxx.ttl`.

- Number of triples: `40`.

- Graph（Some unnecessary presentations were omitted）.

  <img src="images/csd/Knowledge Graph Learning Report.assets/sparql-graph.png" alt="sparql-graph" style="zoom:100%;" />

```turtle
@prefix item: <http://example.org/item> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix xsd: <https://www.w3.org/2001/XMLSchema#> .

item:Weapon rdf:type rdfs:Class .

item:Damage rdf:type rdf:Property ;
			rdfs:domain item:Weapon ;
			rdfs:range rdfs:Literal .

item:Durability rdf:type rdf:Property ;
				rdfs:domain item:Weapon ;
				rdfs:range rdfs:Literal .

item:MasterSword rdf:type rdfs:Class ;
				 rdfs:subClassOf item:Weapon ;
				 item:Damage 30 ;
				 item:Durability 40 .

item:TreeBeanch rdf:type rdfs:Class ;
				rdfs:subClassOf item:Weapon ;
				item:Damage 2 ;
				item:Durability 4 .

item:Torch 	rdf:type rdfs:Class ;
			rdfs:subClassOf item:Weapon ;
			item:Damage 2 ;
			item:Durability 8 .

item:RoyalBroadswrd rdf:type rdfs:Class ;
				 	rdfs:subClassOf item:Weapon ;
				 	item:Damage 36 ;
				 	item:Durability 36 .

item:Cloth rdf:type rdfs:Class .

item:Price 	rdf:type rdf:Property ;
			rdfs:domain item:Cloth ;
			rdfs:range rdfs:Literal .

item:Part rdf:type rdf:Peoperty ;
		  rdfs:domain item:Cloth .

item:BarbarianHelm  rdf:type rdfs:Class ;
					rdfs:subClassOf item:Cloth ;
					item:Price 600 ;
					item:Part "Head" .

item:ChampionStunic rdf:type rdfs:Class ;
					rdfs:subClassOf item:Cloth ;
					item:Part "Body" .

item:StealthChestGuard  rdf:type rdfs:Class ;
						rdfs:subClassOf item:Cloth ;
						item:Price 175 ;
						item:Part "Body" .
```

##### Query

1. Query for all weapons with damage greater than 10 in descending order of damage:

   ```SPARQL
   PREFIX item: <http://example.org/item/>
   PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
   PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
   PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
   
   SELECT ?object ?damage
   WHERE {
       ?object rdfs:subClassOf item:Weapon .
       ?object item:Damage ?damage .
       filter(?damage > 10)
   }
   ORDER BY DESC(?damage)
   ```
   
2. Query for all clothes and their prices in ascending order of price:

  ```SPARQL
  PREFIX item: <http://example.org/item/>
  PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
  PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
  PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
  
  select ?object ?price
  where {
    ?object rdfs:subClassOf item:Cloth .
    OPTIONAL {?object item:Price ?price}
  }
  ORDER BY ASC(?price)
  ```
  

##### INSERT

- Insert a weapon named BokoClab:

  ```SPARQL
  PREFIX item: <http://example.org/item/>
  PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
  PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
  PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
  
  INSERT DATA {
      item:BokoClab rdf:type rdfs:Class ;
                    rdfs:subClassOf item:Weapon .
  }
  ```

##### DELETE

- Delete weapons with less than 10 damage:

  ```SPARQL
  PREFIX item: <http://example.org/item/>
  PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
  PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
  PREFIX xsd: <http://www.w3.org/2001/XMLSchema#>
  
  DELETE {?item ?predicate ?object .}
  where {
    ?item ?predicate ?object .
    ?item item:Damage ?damage .
    FILTER (?damage < 10)
  }
  ```
