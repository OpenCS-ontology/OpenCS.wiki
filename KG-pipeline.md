# Description
KG-pipeline is created to generate a comprehensive knowledge graph from CS documents within two specific archives, 
namely SCPE and CSIS. However, this list may be extended if someone wishes to implement a scraper compatible with 
a different archive and integrate it with our scraper module. Our system relies on the utilization of Docker containers, 
each specifically designed to execute a distinct data processing step. These containers are orchestrated seamlessly through 
a single shell file that is stored within this repository. Solution consists of the components covered in [Modules](Modules) section
# Modules

## [Publication scraper](https://github.com/OpenCS-ontology/publication-scraper)

## [Information extractor](https://github.com/OpenCS-ontology/information-extractor)

## [Publication embedder](https://github.com/OpenCS-ontology/publication-embeddings)

## [Topical classifier](https://github.com/OpenCS-ontology/topical-classifier-elastic)

## [Publication recommender](https://github.com/OpenCS-ontology/publication-recommender)