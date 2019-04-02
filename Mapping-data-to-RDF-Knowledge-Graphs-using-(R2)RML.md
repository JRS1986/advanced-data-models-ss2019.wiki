`Technology Review`

#### Estimated Effort: 
250 h

## Abstract
Given is a relational database that should be mapped to an OWL ontology. 
The W3C Standard R2RML or extensions like RML are languages to express a mapping from relational database entities to knowledge graph instances. Define a target graph model (classes, relations etc.) for ER-model. Then define an R2RML mapping and execute it using an available R2RML mapper.


## Expected results
What is expected as the outcome of this project?
## Literature

*Mapping Languages/Standards*:
* R2RML: https://www.w3.org/TR/r2rml/
* RML: http://rml.io/   http://rml.io/spec.html 

*Tools*:
* Implementation of an R2RML Mapping tool: https://github.com/nkons/r2rml-parser/
* RML test : http://rml.io/yarrrml/matey/
* Visual RML editor: [Karma](http://usc-isi-i2.github.io/karma/)   (note: from our experience it is easier to use a handcrafted R2RML file but the editor may be useful to get initial results and ideas on how to create mappings in difficult cases.)

## Getting started with R2RML-Parser

Prerequises on your system: git, java 8, maven 

The mapping tool r2rml-parser is available on github. You can clone it like 

```bash
git clone https://github.com/nkons/r2rml-parser
```

Build the program using Maven: 
```bash
mvn clean package
```

If the build was successful you have a subfolder target/ with all files necessary to run r2rml-parser. 

```bash
./target/r2rml-parser-0.8-alpha/r2rml-parser.sh -p /path/to/example.properties
```

As parameter you have to specify property~file that contains all configuration information such as which input, output and r2rml files are used. A template for a mapping file can be found here: 
[r2rml.properties](https://github.com/nkons/r2rml-parser/blob/master/r2rml.properties)

An example of a R2RML file:

```turtle
@prefix rr:   <http://www.w3.org/ns/r2rml#> .
@prefix foaf: <http://xmlns.com/foaf/0.1/> .
@prefix ex:   <http://example.com/> .
@prefix xsd:  <http://www.w3.org/2001/XMLSchema#> .
@prefix rdf:  <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix fsp:  <http://www.festo.com/edrive#>.
@base <http://example.com/base/> .

<TriplesMap1>
    a rr:TriplesMap;

    rr:logicalTable [ rr:tableName "achsentest" ];

    rr:subjectMap [
        rr:template "http://www.festo.com/edrive#{ID}";
        rr:class fsp:Axis;];
    rr:predicateObjectMap [
        rr:predicate rdfs:label ;
        rr:objectMap [ rr:column "TYPECODE" ]; ];
    rr:predicateObjectMap [
        rr:predicate fsp:max-velocity ;
        rr:objectMap [ rr:column "MAX_HUB"; rr:datatype xsd:double ]; ].


<#TriplesMap2>
    rr:logicalTable [ rr:sqlQuery
        """SELECT ID, TYPECODE FROM achsentest
             WHERE TYPECODE REGEXP('-GK');""" ];
    rr:subjectMap [ rr:template "http://www.festo.com/edrive#{ID}"; ];
    rr:predicateObjectMap [
      rr:predicate rdf:type;
      rr:objectMap [ rr:template "http://www.festo.com/edrive#StandardSlide" ]; ].
```
