<img src="https://github.com/superphy/version-1/blob/master/App/Pictures/blazegraph.png" width="150", align="left">

Blazegraph™ is high performance graph database platform that provides supports RDF/SPARQL APIs and the Apache TinkerPop™ stack with scalable solutions including embedded, HA, scale-out, and GPU-acceleration. It is a standards-based, high-performance, scalable graph database written entirely in Java. 

According to the website, the database is an open source platform that supports multi-tenancy and can be deployed as an embedded database, or as a standalone server. It has been under development since 2006 and it offers support subscriptions for both commercial and open-source users. [1]


### How do we store data in Blazegraph?

For the SuperPhy project, our deployment mode is a standalone database, and our operating mode is triples. We use Blazegraph (triple store, graph database) to store all the information on *Escherichia coli* genomes) which is needed for the project. (We also store analysis done on them).


### How do we add new data?



### How do we query data from Blazegraph?


### Graph Databases

If you have any database experience, it is very likely that you have worked on relational databases which are far more common than graph databases. Graph databases are databases that use graph structures such as nodes, edges, and other graph properties to represent and store data. 

Graph databases are defined as any storage system that provides index-free adjacency. This means that every element in the database contains a direct link to its adjacent element. This also means that no index lookups are required and every node knows what node or nodes it is connected with, this connection is called an edge. Due to this design, graph databases make use of [graph theory](http://world.mathigon.org/Graph_Theory) to very rapidly find the connections between nodes.



##### References

[1] [Blazegraph website](https://wiki.blazegraph.com/wiki/index.php/About_Blazegraph)

[2] [Graph Databases] (http://www.seguetech.com/blog/2013/02/04/what-are-the-differences-between-relational-and-graph-databases)

[3] []()