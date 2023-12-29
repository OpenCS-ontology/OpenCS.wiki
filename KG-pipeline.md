# Description
KG-pipeline is created to generate a comprehensive knowledge graph from CS documents within two specific archives, 
namely SCPE and CSIS. However, this list may be extended if someone wishes to implement a scraper compatible with 
a different archive and integrate it with our scraper module. Our system relies on the utilization of Docker containers, 
each specifically designed to execute a distinct data processing step. These containers are orchestrated seamlessly through 
a single shell file that is stored within this repository. The solution consists of the components covered in [Modules](KG-pipeline#modules) section.


# Requirements
To use our solution, we recommend a Linux system or installing [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) on Windows. The solution relies on Docker containers, making it essential to have a running Docker engine. For optimal performance, we recommend installing [Docker Desktop](https://docs.docker.com/desktop/). To ensure smooth operation, it is advised to allocate at least 30 GB of disk space for the Docker Desktop installation, as the containers for the modules will be stored there. There is no need for a specific Python version or the download of any libraries, as the entire environment for each pipeline component will be set up inside their respective containers. Users are not required to perform any additional configurations before running our solution; everything will be automated for them.

# Instalation
1. Set your working directory to the location where you want to download this repository.
3. run `git clone https://github.com/OpenCS-ontology/kg-pipeline`

1. Open Linux/WSL terminal,
2. choose the directory where you want to store the main pipeline repository and `cd` to it,
3. run `git clone https://github.com/OpenCS-ontology/kg-pipeline` to clone the main pipeline repository
4. run `cd kg-pipeline`
5. Download Docker Desktop from the [official page](https://www.docker.com/products/docker-desktop/) and follow the installation guide

# User guide
1. Make sure your working directory is set to `kg-pipeline` repository folder
2. Make sure Docker Desktop is running
3. Run `bash ./run_project.sh  csis_volumes=volume_numbers scpe_issues=issue_numbers`, where:
   
   - `volume_numbers` is a string consisting of CSIS archive volumes you want to process in a form of numbers separated by commas (e.g. "1,2,3"). If you don't specify this variable, every volume from archive web page will be taken for the final graph. 
   - `issue_numbers` is a string consisting of SCPE archive issues you want to process in a form of numbers separated by commas (e.g. "1,2,3"). If you don't specify this variable, every issue from archive web page will be taken for the final graph.

After invoking this script, containers will be initialized. This process that might take a dozen minutes on a slower device. Following initialization, the pipeline will process the provided papers, and the final knowledge graph will be visible within the container of the Publication Recommender module in a folder `output/knowledge_graph`. Due to the file size limitations we divide a Turtle file containing the final graph into few sub-files describing information about:
* articles,
* authors,
* bibliography,
* conference papers,
* papers
* organizations
* other entities

To download these files to your local device, you can simply right-click each file and choose the save option.

# Solution schema

Here add diagram with solution design

# Modules description

* [Publication scraper](Publication-scraper)
* [Information extractor](Information-extractor)
* [Publication embedder](Publication-embedder)
* [Topical classifier](Topical-classifier)
* [Publication recommender](Publication-recommender)

# Developer guide

## Environment
Environment configuration:
* (recommendation) use Linux system or [WSL](https://learn.microsoft.com/en-us/windows/wsl/install) while using Windows,
* have at least 30 GB of free disk space

Requirements:
* Bash: 5.1.16(1)-release
* Docker engine: 24.0.6, download one of the following:
  * [Docker Desktop](https://www.docker.com/products/docker-desktop/) from the official page 7 following the installation guide (recommended if
you want UI for containers),
  * [Docker engine](https://docs.docker.com/engine/install/ubuntu/) from the official page 8 following the installation guide.
* git: 2.34.1

## Module modification guide
In order to modify majority of KG-pipeline it is the best to refer to developer guides in specific module. However, if there is a need to customize the entire pipeline orchestration, an analysis of the following components is recommended:
* [run_project.sh](https://github.com/OpenCS-ontology/kg-pipeline/blob/main/run_project.sh) script which plays a crucial role in activating Docker Compose and executing the main scripts within the containers,
* [compose.yaml](https://github.com/OpenCS-ontology/kg-pipeline/blob/main/compose.yaml) which is a Composer configuration file responsible for setting up containers and volumes.

For instance, when incorporating a new module into the pipeline, it is vital to follow these steps:
* update `compose.yaml`: Integrate the new module's Docker container into the `compose.yaml` file, specifying any required volumes.
* modify `run_project.sh`: Include a `docker run` line within `run_project.sh` to execute a script inside the newly added container. This script should encompass all the functionalities desired for the new module.