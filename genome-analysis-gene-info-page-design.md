# Design - Genome Analysis: Gene Information

Detailed information about the presence / absence of single genes across group

Route: `/genes/info`

## Wireframe

[[images/genome_analysis_gene_info.png]]

## Functions

### Main functions

* View copy number of single genes across genome group in table and histogram format
* View background info on gene

### Secondary functions

* Change the metadata columns displayed in the table
* Filter/search for rows in table based on metadata
* Sort metadata rows in table
* Launch epidemiological visualisation for genome group

## Data models

1. [[GroupModel > GroupModelPlus|introduction-to-front-end#groupmodel]]
1. [[GroupModels|introduction-to-front-end#groupmodels]]

## Components

1. [[GeneHistogram|introduction-to-front-end#genematrix]]
1. [[GenomeWidget > DisplayGenomeWidget|introduction-to-front-end#genomewidget]]
1. [[MetadataFilterControl|introduction-to-front-end#metadatafiltercontrol]]
1. [[MetadataDisplayControl|introduction-to-front-end#metadatadisplaycontrol]]

