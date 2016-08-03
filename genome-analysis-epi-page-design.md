# Design - Genome Analysis: Epidemiological Visualisation

View genome group context in map, tree and metadata summary

Route: `/visualise`

## Wireframe

[[images/genome_analysis_epi.png]]

## Functions

### Main functions

* 

### Secondary functions

* Currently selected countries/regions/cities listed.  Unselecting these can be achieved by clicking same location in map (i.e. toggle with possible notification/pop-up), or by clicking `remove` from selected list
* Change from country-level to state/province-level to city-level resolution
* Search for individual locations or genome names
* Zoom, pan and return to starting layout
* Genomes matching selected locations listed in table along with metadata. Individual genomes can be removed by clicking `delete` on table entry
* Metadata in current genome selection table can be changed
* Genomes available in map and in current genome selection can be filtered based on metadata


## Data models

1. [[GenomeLocations|introduction-to-front-end#genomelocations]]

## Components

1. [[GenomeWidget > SelectionGenomeWidget|introduction-to-front-end#genomewidget]]
1. [[Map > SelectionMap|introduction-to-front-end#map]]
1. [[GenomesList > SelectionGenomesList|introduction-to-front-end#genomeslist]]
1. [[MetadataDisplayControl|introduction-to-front-end#metadatadisplaycontrol]]
1. [[MetadataFilterControl|introduction-to-front-end#metadatafiltercontrol]]

