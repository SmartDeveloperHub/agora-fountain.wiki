## Intro

The Agora aims to build a graph based on the concepts and properties contained in the POSTed ontologies. Thus, concepts and properties become the nodes and edges respectively of the generated graph.

## What the Agora currently understands (and is able to extract...)

### Vocabulary identifier
It tries to find a triple like: ```?s a owl:Ontology .``` and seeks in the prefixes list an identifier that applies to the subject of the aforementioned triple pattern.

### Graph nodes (types)
All URIs obtained as a result of the following queries are considered as graph nodes:
* ```SELECT DISTINCT ?c ?x WHERE { { ?c a owl:Class FILTER(isURI(?c)) } OPTIONAL { ?c rdfs:subClassOf ?x FILTER (isURI(?x)) } }```
* ```SELECT DISTINCT ?r ?d WHERE { ?p a owl:ObjectProperty. { ?p rdfs:range ?r FILTER (isURI(?r)) } UNION { ?p rdfs:domain ?d FILTER(isURI(?r)) } }```
* ```SELECT DISTINCT ?c WHERE { {?r owl:allValuesFrom ?c} UNION {?a owl:someValuesFrom ?c} UNION {?b owl:onClass ?c} FILTER (isURI(?c)) }```

### Graph edges (properties)
All URIs obtained as a result of the following query are considered as graph edges:
* ```SELECT DISTINCT ?o ?d WHERE { { ?o a owl:ObjectProperty } UNION { ?d a owl:DatatypeProperty } UNION { ?r a owl:Restriction . ?r owl:onProperty ?o } }```

#### Edge sources (domain)
All concept URIs obtained as a result of the following query as considered as the domain of a given property (edge) **plus** all their superclasses:
* ```SELECT DISTINCT ?c WHERE { { %s rdfs:domain ?c } UNION { ?c rdfs:subClassOf [ owl:onProperty %s ] } FILTER (isURI(?c)) }```

#### Edge targets (range)