## Intro

The Agora aims to build a graph based on the concepts and properties contained in the POSTed ontologies. Thus, concepts and properties become the nodes and edges respectively of the generated graph.

## What the Agora currently understands (and is able to extract...)

### Vocabulary identifier
It tries to find a triple like: ```?s a owl:Ontology .``` and seeks in the prefixes list an identifier that applies to the subject of the aforementioned triple pattern.

### Graph nodes (types)
Given an ontology, all URIs obtained as a result of the following queries are considered as graph nodes:
* ```SELECT DISTINCT ?c ?x WHERE { { { ?c a owl:Class FILTER(isURI(?c)) } UNION { ?c a rdfs:Class FILTER(isURI(?c)) } } OPTIONAL { ?c rdfs:subClassOf ?x FILTER(isURI(?x)) } }```
* ```SELECT DISTINCT ?r ?d WHERE { ?p a owl:ObjectProperty. { ?p rdfs:range ?r FILTER (isURI(?r)) } UNION { ?p rdfs:domain ?d FILTER(isURI(?r)) } }```
* ```SELECT DISTINCT ?c WHERE { {?r owl:allValuesFrom ?c} UNION {?a owl:someValuesFrom ?c} UNION {?b owl:onClass ?c} FILTER (isURI(?c)) }```

### Graph edges (properties)
All URIs obtained as a result of the following query are considered as graph edges:
* ```SELECT DISTINCT ?o ?d WHERE { { ?o a owl:ObjectProperty } UNION { ?d a owl:DatatypeProperty } UNION { ?r a owl:Restriction . ?r owl:onProperty ?o } }```

#### Edge sources (domain of P)
All concept URIs (**plus** all their superclasses) obtained as a result of the following query are considered as the domain of a given property (P):
* ```SELECT DISTINCT ?c WHERE { { <P> rdfs:domain ?c } UNION { ?c rdfs:subClassOf [ owl:onProperty <P> ] } FILTER (isURI(?c)) }```

#### Edge targets (range of P)
All concept URIs (**plus all their superclasses) obtained as a result of the following query are considered as the range of a given property (P):
* ```SELECT DISTINCT ?r WHERE { {%s rdfs:range ?r} UNION { ?d owl:onProperty %s. ?d owl:allValuesFrom ?r. FILTER (isURI(?r)) } UNION { ?d owl:onProperty %s. ?d owl:someValuesFrom ?r. FILTER (isURI(?r)) } UNION { ?d owl:onProperty %s. ?d owl:onClass ?r. FILTER (isURI(?r)) } UNION { ?d owl:onProperty %s. ?d owl:onDataRange ?r. FILTER (isURI(?r)) } }```

#### Inverse properties
All those properties whose inverse it is defined in the ontology are correctly interpreted after getting the result of the following query:
* ```SELECT ?i WHERE { { %s owl:inverseOf ?i } UNION { ?i owl:inverseOf %s } }```

The effect of this is that the domain and range of the inverse property follows the information obtained about P; the range and domain are inverted accordingly.