<img src="https://github.com/superphy/version-1/blob/master/App/Pictures/blazegraph.png" width="150", align="left">

Blazegraph is high performance [graph database](https://github.com/superphy/semantic/wiki/Blazegraph#graph-databases) platform that provides supports RDF/SPARQL APIs and the Apache TinkerPop™ stack with scalable solutions including embedded, HA, scale-out, and GPU-acceleration. It is a standards-based, high-performance, scalable graph database written entirely in Java. 

According to the website, the database is an open source platform that supports multi-tenancy and can be deployed as an embedded database, or as a standalone server. It has been under development since 2006 and it offers support subscriptions for both commercial and open-source users. [1]




##### How do we store data in Blazegraph?

For the SuperPhy project, our deployment mode is a standalone database, and our operating mode is [triples](https://github.com/superphy/semantic/wiki/Blazegraph#triplestore). We use Blazegraph to store all the information on *Escherichia coli* genomes) which is needed for the project. (We also store analysis done on them).

Turtle uploaded the triples

- a different language called turtle was used to *upload the triples*. 




##### How do we add new data?

- Scripts handle the data upload

- Sparql is an option but not required. The database needs to be running to submit any turtle Sparql or other request

- [Scripts](https://github.com/superphy/semantic/blob/master/superphy/src/upload/python/sequence_upload.py) handle the upload

- The superphy platform, at this time, is the only component that uploads genomes.

- In the new version- the semantic git repository, the upload functionality consists of a bulk upload script that initially populates the database with select data (ask Bryce about the location of this script, its moved and i can't find it).  

- To my knowledge, there are no functions to upload / add new genomes on the fly. The data at this time consists of genomes, their metadata and sequences.  More will be added as we work on the upload process




##### How do we query data from Blazegraph?

- Example query
- Explain  backend
- There are also python libs for retrieval that internally use sparql
- The sparql query- an example to show how the data is organized in the db




#### Graph Databases

If you have any database experience, it is very likely that you have worked on relational databases which tend to be more common than graph databases. However, due to the limitations of relational databases (such as the difficulty that arises from trying to query complex information from columns), graph databases are becoming increasingly popular.

Graph databases are databases that use graph structures such as nodes, edges, and other graph properties to represent and store data. 

Graph databases are defined as any storage system that provides index-free adjacency. This means that every element in the database contains a direct link to its adjacent element. This also means that no index lookups are required and every node knows what node or nodes it is connected with, this connection is called an edge. Due to this design, graph databases make use of [graph theory](http://world.mathigon.org/Graph_Theory) to very rapidly find the connections between nodes.

The query language we use to retrieve data is SPARQL, which stands for SPARQL Protocol and RDF Query Language). It is an RDF query language, meaning a semantic query language for databases, able to retrieve and manipulate data stored in Resource Description Framework (RDF) format. [4]


#### Triplestore
 
Is a type of graph database... [3]

A triplestore is a purpose-built database for the storage and retrieval of triples through semantic queries. A triple is a data entity composed of subject-predicate-object, like "Bob is 35". [5]

For example, one way to represent the notion "The sky has the color blue" in RDF is as the triple: a subject denoting "the sky", a predicate denoting "has the color", and an object denoting "blue". Therefore, RDF swaps object for subject that would be used in the classical notation of an entity–attribute–value model within object-oriented design; Entity (sky), attribute (color) and value (blue). 

A triple is a 

Semantic queries are




#### Ontologies





##### References

[1] [Blazegraph website](https://wiki.blazegraph.com/wiki/index.php/About_Blazegraph)

[2] [Graph Databases] (http://www.seguetech.com/blog/2013/02/04/what-are-the-differences-between-relational-and-graph-databases)

[3] [Ontotext](https://ontotext.com/documents/white_papers/The-Truth-About-Triplestores.pdf)

[4] [SPARQL](https://en.wikipedia.org/wiki/SPARQL)

[5] [Triplestore](https://en.wikipedia.org/wiki/Triplestore)