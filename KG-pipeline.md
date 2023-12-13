# Description
KG-pipeline is created to generate a comprehensive knowledge graph from CS documents within two specific archives, 
namely SCPE and CSIS. However, this list may be extended if someone wishes to implement a scraper compatible with 
a different archive and integrate it with our scraper module. Our system relies on the utilization of Docker containers, 
each specifically designed to execute a distinct data processing step. These containers are orchestrated seamlessly through 
a single shell file that is stored within this repository. The solution consists of the components covered in [Modules](KG-pipeline#modules) section.


# Requirements
The solution requires running Docker, we recommend downloading [Docker Desktop](https://docs.docker.com/desktop/)


# Instalation
1. Set your working directory to the location where you want to download this repository.
3. run `git clone https://github.com/OpenCS-ontology/kg-pipeline`


# User guide
1. Make sure your working directory is set to `kg-pipeline` repository folder
2. Make sure Docker Desktop is running (if you are on Windows we recommend using [WSL](https://learn.microsoft.com/en-us/windows/wsl/install))
3. Run `bash ./run_project.sh  csis_volumes=volume_numbers scpe_issues=issue_numbers`, where:
   
   - `volume_numbers` is a string consisting of CSIS archive volumes you want to process in a form of numbers separated by commas (e.g. "1,2,3") 
   - `issue_numbers` is a string consisting of SCPE archive issues you want to process in a form of numbers separated by commas (e.g. "1,2,3")
4. After pipeline run, the final Knowledge Grap will be available at ....

# Solution schema

Here add diagram with solution design

# Modules description

## [Publication scraper](Publication-scraper)

## [Information scraper](Information-scraper)

## [Publication embedder](Publication-embedder)

## [Topical classifier](Topical-classifier)

## [Publication recommender](Publication-recommender)

# Developer guide

## Languages and technologies used
This specific orchestration module exclusively employs [Docker Compose](https://docs.docker.com/compose/) for its functionalities. Comprehensive details about the specific libraries and technologies utilized in KG-pipeline modules can be found in their respective wiki pages, referenced in the preceding section.

## Python libraries used

## Module modification guide
