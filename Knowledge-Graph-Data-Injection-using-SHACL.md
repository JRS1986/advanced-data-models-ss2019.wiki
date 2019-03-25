# Knowledge Graph Data Injection using SHACL
`Technology Review`
#### Estimated Effort: 
120 h
## Abstract
SHACL is the short form for Shape Constraint Language. It can be used to define what kind of structure (or shape) a Set of RDF data is supposed to have. The constraints contained in the so called shapes graph are applied to the data set that is to be validated (data graph).

A possible application for SHACL might therefore be in the area of data ingestion into a Knowledge Graph. SHACL could be used to validate the data and check it's conformance with the Knowledge Graph Schema.
For example a Knowledge Graph containing information about electrical drivetrains contains different individuals that need to have a certain shape for them to be useful to the Knowledge Graph.

[Example](http://shacl.org/playground/)

In the example, it was defined, that the death date of a person has to be after (larger) the birth date.
Moreover a ZIP-Code is supposed to have five digits. 
Both of those Shapes are violated and therefore detected and reported in the validation report.

For the electrical drivetrain domain similar Shapes could be of use to improve data quality.


Step 1: Extract shapes from Ontology Schema
Step 2: Translate shapes into SHACL
Step 3: Apply shapes to a set of test data
## The facts
The students will be provided with:
* A Data Graph
* A Ontology Schema
## Expected results
SHACL Shapes, lessons learned, opinion if SHACL is useful for Data clearence
## Literature
[An Overview of SHACL   Shapes Constraint Language](https://www.youtube.com/watch?v=_i3zTeMyRzU)   
http://ceur-ws.org/Vol-2195/research_paper_3.pdf   
http://ceur-ws.org/Vol-2195/research_paper_2.pdf   
https://rd.springer.com/chapter/10.1007/978-3-030-03667-6_16

### SHACL vs OWL
http://spinrdf.org/shacl-and-owl.html


