# Design - Genome Explorer

Entry point for selecting group for downstream analysis or creating new groups

Route: `/start`

## Wireframe

[[images/genome_explorer.png]]

## Functions

### View

* Select individual user genome by name - route to group page with genome highlighted
* Select user genome group by name - route to group page with group genomes highlighted
* Click on AMR Determinates / Virulence Factors / Meta-data etc - route to page with precomputed groups based on these properties. Selecting group from these pages will route to group page with group genomes highlighted

### Build
* Click on AMR Determinates / Virulence Factors / Meta-data / Phylogenetic tree / Map / Genome Properties - route to page with selectable components displaying the property or view (e.g. tree), where users can create new groups from the view.

## Data models

1. [[GroupModel|introduction-to-front-end#groupmodel]]
1. [[GroupModels|introduction-to-front-end#GroupModels]]
1. [[GroupList|introduction-to-front-end#GroupList]]
1. [[GenomeNames|introduction-to-front-end#genomenames]]

## Components

1. [[GroupMenu|introduction-to-front-end#groupmenu]]
2. [[BuildMenu|introduction-to-front-end#buildmenu]]

