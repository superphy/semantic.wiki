# Design - Group Builder for Metadata Table

Create new group by selecting from table display metadata properties

Route: `/meta`

## Wireframe

[[images/group_builder_metatable.png]]

## Functions

### Main functions

* Selecting genomes in table by clicking on row, adds genomes to the current selection
* Clicking create group button, opens group creation dialog with current selection

### Secondary functions

* Filter/search for rows in table based on metadata
* Sort metadata columns
* Page through large metadata sets
* Select individual genome in row or selecting all genomes in table 
* Change the metadata columns displayed in the table
* All selected genomes locations listed in separate table along with metadata (current selection). Individual genomes in this table can be removed by clicking delete on table entry

## Data models

1. [[GenomeMetaPage|introduction-to-front-end#genomemetapage]]
1. [[GroupModel|introduction-to-front-end#groupmodel]]
1. [[GroupModels|introduction-to-front-end#groupmodels]]

## Components

1. [[GenomeWidget > SelectionGenomeWidget|introduction-to-front-end#genomewidget]]
1. [[Metatable > SelectionMetatable|introduction-to-front-end#metatable]]
1. [[GenomesList > SelectionGenomesList|introduction-to-front-end#genomeslist]]
1. [[MetadataDisplayControl|introduction-to-front-end#metadatadisplaycontrol]]
1. [[MetadataFilterControl|introduction-to-front-end#metadatafiltercontrol]]

