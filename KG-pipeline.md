# Description
KG-pipeline is created to generate a comprehensive knowledge graph from CS documents within two specific archives, 
namely SCPE and CSIS. However, this list may be extended if someone wishes to implement a scraper compatible with 
a different archive and integrate it with our scraper module. Our system relies on the utilization of Docker containers, 
each specifically designed to execute a distinct data processing step. These containers are orchestrated seamlessly through 
a single shell file that is stored within this repository. Solution consists of the components covered in [Modules](KG-pipeline#modules) section.


# Requirements
Solution requires running Docker, we recommend downloading [Docker Desktop](https://docs.docker.com/desktop/)


# Instalation
1. Set your working directory to the location where you want to download this repository.
3. run `git clone https://github.com/OpenCS-ontology/kg-pipeline`


# Usage
1. Make sure your working directory is set to `kg-pipeline` repository folder
2. Make sure Docker Desktop is running (if you are on Windows we recommend using [WSL](https://learn.microsoft.com/en-us/windows/wsl/install))
3. Run `bash ./run_project.sh  csis_volumes=volume_numbers scpe_issues=issue_numbers`, where:
   
   - `volume_numbers` is a string consisting of CSIS archive volumes you want to process in a form of numbers separated by commas (e.g. "1,2,3") 
   - `issue_numbers` is a string consisting of SCPE archive issues you want to process in a form of numbers separated by commas (e.g. "1,2,3")
4. After pipeline run, the final Knowledge Grap will be available at ....


# Modules

## [Publication scraper](https://github.com/OpenCS-ontology/publication-scraper)
This component is responsible for scraping information about articles from SCPE and FedCSIS archives and creating Turtle files that include fundamental article details such as authors, title, abstract, publication date, etc. It also downloads the articles in PDF format for possible further processing.

### Solution overview
1. Given CSIS volumes and SCPE issues numbers, this module scrape their sites
2. Save articles' PDF files
3. Save scraped information in form of a dataclass (one instance for each article)
4. Convert dataclass instance to a Turtle file

## [Information extractor](https://github.com/OpenCS-ontology/information-extractor)
This component, for a given research article, extracts various structured information such as figures, labels, formulas, sections and bibliographies using the `GROBID` Docker container. It takes articles' PDFs and Turtle files as input and returns new Turtle files enriched with the extracted information.

### Solution overwiev
Solution performs following steps on each paper:
1. Take PDF files of given paper from input folder
2. Process it using `GROBID` library which extracts many information from these files (`input`: PDF file, `output`: XML)
3. Parse XML and convert it into dictionary using `xmltodict` library
4. Extract needed information from dictionaries
5. Save the extracted information in the form of a Turtle file using `rdflib` library
6. Merge the basic Turtle file of the original article with the one created during the processing in this module using `rdflib` library


## [Publication embedder](https://github.com/OpenCS-ontology/publication-embeddings)
This component creates embeddings for abstracts and titles of academic research papers. It takes the articles' Turtle files and enriches them with embedding vectors. Additionally, this module generates embeddings for keywords extracted from the OpenCS ontology and saves them in JSON format.

### Solution overview
For each input article following operations are executed:
1. Extract article title and abstract form its Turtle file
2. Create a single embedding vector using title and abstract using [allenai specter](https://huggingface.co/allenai/specter2_aug2023refresh_base) model for longer sequences.
3. Add created vector to input Turtle file

After that our solution splits concepts from [OpenCS ontology](https://github.com/OpenCS-ontology/OpenCS) into batches and for every batch it creates `json` file containing concepts with information about them in a format:
```json 
{
   "OpenCS_ID_1": {
      "prefLabel": "string or list of strings"
      "related": "string or list of strings"
      "broader": "string or list of strings"
      "embedding": "list with embedding vector"
   },
}
```
Embedding vectors are created using [allenai specter](https://huggingface.co/allenai/specter2_aug2023refresh_base) model for short sequences

## [Topical classifier](https://github.com/OpenCS-ontology/topical-classifier-elastic)
This component assigns the best matching concepts from the [OpenCS ontology](https://github.com/OpenCS-ontology/OpenCS) to given scientific articles based on their titles, abstracts, and embeddings. Although the name contains the word 'classifier,' the task is unsupervised, and the solution employs the `ElasticSearch` search engine. This tool takes articles' turtle files as input and creates an `ElasticSearch` index
that encompasses both text and vector search to identify the most relevant concepts for each paper, facilitating the association of papers with pertinent ontology terms.

### Solution overview
1. Solution assumes there is a running `ElasticSearch` container on port `9200` (provided by KG-pipeline orchestration) and it tries to establish connection with it. When it can not successfuly send GET to `localhost:9200` it stops and tries again after few seconds due to the fact that `ES` container need a while to fully 

## [Publication recommender](https://github.com/OpenCS-ontology/publication-recommender)
This component is responsible for finding similar articles based on their embeddings. It also merges the articles' Turtle files into one knowledge graph. The component takes articles' Turtle files with embeddings as input and creates Turtle file linking similar papers and a folder with merged knowledge graph.

### Solution overview
