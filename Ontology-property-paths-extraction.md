## Intro

The Agora aims to build a graph based on the concepts and properties contained in the POSTed ontologies. Thus, concepts become nodes and properties become edges (of the generated graph).

## What the Agora currently understands (and is able to extract...)

### Vocabulary identifier
It tries to find a triple like: ```?s a owl:Ontology .``` and seeks in the prefixes list an identifier that applies to the subject of the aforementioned triple pattern.

### Graph nodes (types)
All URIs obtained as a result of the following queries are considered as nodes:
* ```SELECT ?s WHERE {?s a owl:Class } (if ?s is an URI)```
* ```SELECT ?o WHERE {?s rdfs:subClassOf ?o } (if ?s is an URI)```
* ```SELECT ?r ?d WHERE {?p a owl:ObjectProperty. ?p rdfs:range ?r . ?p rdfs:domain ?d} (if ?r and ?o are URIs)```
* ```SELECT DISTINCT ?c WHERE {{?r owl:allValuesFrom ?c} UNION {?a owl:someValuesFrom ?c} UNION {?b owl:onClass ?c}}```