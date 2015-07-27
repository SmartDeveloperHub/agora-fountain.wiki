## Intro

The Agora aims to build a graph based on the concepts and properties contained in the POSTed ontologies. Thus, concepts become nodes and properties become edges (of the generated graph).

## What the Agora currently understands (and is able to extract...)

### Vocabulary identifier
It tries to find a triple like: ```?s a owl:Ontology .``` and seeks in the prefixes list an identifier that applies to the subject of the aforementioned triple pattern.

### Graph nodes (types)
All URIs obtained as a result of the following patterns are considered as nodes:
* ```?s a owl:Class . (if ?s is a URI)```