# Design - Genome Analysis: Gene Distribution

High-level visualization of presence / absence of multiple genes across group

Route: `/genes/vis`

## Wireframe

[[images/genome_analysis_gene_dist.png]]

## Functions

### Main functions

* View copy number of multiple genes across genome group in matrix/heatmap format

### Secondary functions

* Refine columns in matrix based on gene ontology category membership
* Refine rows in matrix based on metadata
* Sort columns & rows by frequency or name

## Data models

1. [[Genes|introduction-to-front-end#genes]]
1. [[Group|introduction-to-front-end#group]]

## Components

1. [[GeneList > SelectionGenomesList|introduction-to-front-end#genelist]]
1. [[GeneCategoryFilter|introduction-to-front-end#genecategoryfilter]]

