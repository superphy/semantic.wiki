# Design - Group Builder Modify/Merge Group Page

Form for modifying, merging or deleting existing genome groups

Route: `/update`

## Wireframe

[[images/group_builder_modify.png]]

## Functions

### Main functions

* Remove genomes from existing group
* Delete existing group
* Perform set operations on existing groups to create new selection. Selection is sent to create group form.

### Secondary functions

* List genome names in current selection

## Data models

1. [[GroupModel|introduction-to-front-end#groupmodel]]
1. [[GroupModels|introduction-to-front-end#groupmodels]]
1. [[GroupList|introduction-to-front-end#grouplist]]

## Components

1. [[GroupForm > UpdateGroupForm|introduction-to-front-end#groupform]]
1. [[GroupForm > DeleteGroupForm|introduction-to-front-end#groupform]]
1. [[GenomesList > SelectionGenomesList|introduction-to-front-end#genomeslist]]
1. [[MergeForm|introduction-to-front-end#mergeform]]
