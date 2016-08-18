# Design - Genome Analysis: Select Genes

Select genes for visualisation with group

Route: `/genes/select`

## Wireframe

[[images/genome_analysis_select_genes.png]]

## Functions

### Main functions

* Select a set of genes from available list for further analysis
* Clicking launch analysis button, opens gene distribution page with current group and gene selection

### Secondary functions

* Refine rows in gene table based on gene ontology category membership
* Sort columns
* Page through large gene sets
* Select individual gene in row or selecting all genes in table 
* All selected genes llisted in separate table (current selection). Individual genomes in this table can be removed by clicking delete on table entry


## Data models

1. [[Genes|introduction-to-front-end#genes]]
1. [[GroupModel|introduction-to-front-end#groupmodel]]
1. [[GroupModels|introduction-to-front-end#groupmodels]]

## Components

1. [[GeneList > SelectionGenomesList|introduction-to-front-end#genelist]]
1. [[GeneCategoryFilter|introduction-to-front-end#genecategoryfilter]]

