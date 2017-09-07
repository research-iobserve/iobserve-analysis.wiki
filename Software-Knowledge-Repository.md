Until now, the analysis uses files to store information about the observed system. This has the disadvantage that when different analyses want to read and modify the information simultaneously, information might get lost or is overwritten. To solve this issue, we need a knowledge repository which is able to handle concurrent access and different versions of the system. This article presents a solution created by Lars Erik Blümke during the 2017 master project at Kiel University which uses Neo4j to serialize and query the information.

# Development Log

## Development Goals

### 1. Set up and Get Familiar with the Technologies to Be Used
The goal is to gain a general idea of the technologies to be used. Inspect the Palladio metamodel and iObserve analysis, get familiar with Neo4J and set everything up. A small prototype (can be found [here](https://github.com/LarsBluemke/neo4j-repository-prototype)) was implemented to get familiar with Neo4J and to get a first impression of how models could be mapped to graphs. This prototype can be expanded in the future to test features in a small environment.

### 2. Implementation of a First Version of an Embedded Neo4J Database to Store PCM Models
In this step the main focus is on
1. serializing the different types of Palladio models in a Neo4J graph
2. deserializing such a graph back to a model

For this reason a mapping from model to graph must be defined and implemented. The implementation takes place on [this branch](https://github.com/research-iobserve/iobserve-analysis/tree/lbl-knowledgerepository). 

### 3. Design and Implementation of a Database API
The API shall provide access to the Neo4J graph database and provide an alternative approach to the existing implementation which uses files to store the models and ModelProvider classes to access them. Key features of the new API will be:
1. CRUD Operations: The API shall provide basic [CRUD](https://en.wikipedia.org/wiki/Create,_read,_update_and_delete) operations.
2. Basic versioning: The database shall include the current version of the models as well as several modified version of this current models resulting from the analysis.
3. Partial access: Instead of always having to read the complete model from the database, requesting single parts shall be possible.

### 4. Test the API
All operations finally provided by the API have to be tested to make sure they work as intended and, for example, do not damage the models.

### Schedule
**Goals:**
* 1.6. 
```diff
+ Implement partial create/read methods for repository model (reading without datatypes)
```
* 8.6. 
```diff 
+ Implement read with datatypes
```
* 15.6. 
```diff 
+ Implement delete
+ Test compatibility to other model types
```
* 22.6.
```diff
+ Fix compatibility to other model types
+ Implement update (using delete and create)
+ Reimplement old providers with new api for compatibility 
```
* 29.6.
```diff
- use emf proxy mechanism for references to other models
+ writing: store uri relative to root in the graph
+ reading: create "proxy object" using the uri stored in the node
- with partial reading no Resource objects are created so emf proxy mechansim is not 100% applicable
+ Come up with a concept for model versioning
```
* 6.7.
```diff
+ Create concept for the basic lock mechanism with read-only and read-and-edit methods we discussed
+ Implement versioning
```
* 13.7.
```diff
+ Implement basic lock mechanism
+ New update method (no longer delete + create) which now also works correctly with partial updates
```
* 20.7.
```diff
+ Learn for exams (17.7. + 21.7.)
```
* 27.7.
```diff
+ Learn for exam (26.7.)
```
* 3.8. until 30.9.
```diff
+ Write tests
- Write wiki
+ Fix bugs
```
