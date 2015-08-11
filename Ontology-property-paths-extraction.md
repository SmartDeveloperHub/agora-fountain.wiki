## Intro

The Agora aims to build a graph based on the concepts and properties contained in the POSTed ontologies. Thus, concepts and properties become the nodes and edges respectively of the generated graph.

## What the Agora currently understands (and is able to extract...)

### Vocabulary identifier
It tries to find a triple like: ```?s a owl:Ontology .``` and seeks in the prefixes list an identifier that applies to the subject of the aforementioned triple pattern.

### Graph nodes (types)
All URIs obtained as a result of the following queries are considered as graph nodes:
* ```SELECT DISTINCT ?c ?x WHERE {\n
             {?c a owl:Class FILTER(isURI(?c))}
             OPTIONAL
             {?c rdfs:subClassOf ?x FILTER(isURI(?x))}
           }```
* ```SELECT DISTINCT ?r ?d WHERE { ?p a owl:ObjectProperty. { ?p rdfs:range ?r } UNION { ?p rdfs:domain ?d } } (if ?r and ?d are URIs)```
* ```SELECT DISTINCT ?c WHERE { { ?r owl:allValuesFrom ?c }
                                                    UNION { ?a owl:someValuesFrom ?c }
                                                    UNION { ?b owl:onClass ?c } } (if ?c is an URI)```

### Graph edges (properties)
All URIs obtained as a result of the following queries are considered as graph edges:
* ```SELECT ?c ?d WHERE { { ?c a owl:ObjectProperty } UNION { ?d a owl:DatatypeProperty } }```
* ```SELECT ?p WHERE { ?r a owl:Restriction. ?r owl:onProperty ?p }```

#### Edge sources (domain)
All concept URIs obtained as a result of the following queries as considered as the domain of a given property (edge):
* ```SELECT ?c WHERE { ?p rdfs:domain ?c.  OPTIONAL {?s rdfs:subClassOf ?c }  }```

#### Edge targets (range)