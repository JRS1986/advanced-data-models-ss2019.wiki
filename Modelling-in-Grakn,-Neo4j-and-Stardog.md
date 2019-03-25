`Technology Review`
#### Estimated Effort: 
250 h
## Abstract
Several knowledge graph platforms exists. However they differ in their underlying data representation as well as means to  query and reason over the graph. Your task is to a knowledge model from the industrial automation domain in each tool and compare the approaches.

Note, this task is suitable for group work. E.g. you may explore the domain together, then separatly implement the model in one of the tools and together again compare the approaches.

## The facts

*Platforms*

* [neo4j](https://neo4j.com/) is a popular and robust graph database based on a property graph model. It provides the Cypher query to query graph patterns.
* [Grakn](https://grakn.ai/) uses a hypergraph model that allows for stronger abstraction. Being geared towards AI applications it provides means for automatic reasoning and distributed analytics.
* [Stardog](https://www.stardog.com/) is a knowledge graph platform build on the Semantic Web standard knowledge graph standard [RDF](https://www.w3.org/RDF/). Knowledge schemas and inferences can be expressed using [OWL](https://www.w3.org/TR/owl2-overview/) ontologies and [SWRL](https://www.w3.org/Submission/SWRL/) rules. 

*Knowledge Domain*

Using components of electrical automation products (motors, motor controllers) a first knowledge model should be created. Focus are technical product features. The model should include compatibilities between components.  Relevant information on products can be found [here](https://www.festo.com/cat/en_en/products).

## Expected results

Demonstration of knowledge modelling in the resp. technology

* knowledge model of relevant product information and relationships between products 
* queries on the knowledge model, e.g. query for compatible components
* ideally, demonstration of reasoning to infer additional knowledge, e.g. by means of rules

Description of the taken approach

Technology comparision 
* Qualitative comparision of in Grakn, Neo4j and Stardog w.r.t. the product modelling task.

## Literature

*Grakn*
* http://grakn.ai/
* https://blog.grakn.ai/knowledge-graph-representation-grakn-ai-or-owl-506065bd3f24
* https://dev.grakn.ai/docs/schema/rules

*Neo4j*
* https://neo4j.com

*Stardog*
* Ontology editor: https://protege.stanford.edu/
* 

*Product knowledge*
* https://www.festo.com/cat/en_en/products