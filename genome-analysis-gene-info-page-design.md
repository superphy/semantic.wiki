# Design - Genome Analysis: Gene Information

Detailed information about the presence / absence of single genes across group

Route: `/genes/info`

## Wireframe

[[images/genome_analysis_gene_info.png]]

## Functions

### Main functions

* View copy number of multiple genes across genome group in matrix/heatmap format

### Secondary functions

* Refine columns in matrix based on gene ontology category membership
* Refine rows in matrix based on metadata
* Sort columns & rows by frequency or name
* Search for individual columns or rows by name
* Launch gene info page showing distribution of single gene combined with genome metadata

## Data models

1. [[Group > GroupPlus|introduction-to-front-end#group]]

## Components

1. [[GeneMatrix|introduction-to-front-end#genematrix]]
1. [[MetadataFilterControl|introduction-to-front-end#metadatafiltercontrol]]
1. [[GeneCategoryFilter|introduction-to-front-end#genecategoryfilter]]

