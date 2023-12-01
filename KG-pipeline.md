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
1. The solution presupposes the existence of a running ElasticSearch container on port 9200, a service facilitated by KG-pipeline orchestration. It endeavors to establish a connection with the container by attempting a GET request to localhost:9200. In the event that this attempt proves unsuccessful, the process halts temporarily and retries after a few seconds. This delay is implemented to account for the time required by the ES container to complete its setup process.

## [Publication recommender](https://github.com/OpenCS-ontology/publication-recommender)
This component is responsible for finding similar articles based on their embeddings. It also merges the articles' Turtle files into one knowledge graph. The component takes articles' Turtle files with embeddings as input and creates Turtle file linking similar papers and a folder with merged knowledge graph.

### Solution overview
1. The solution establishes a connection to the milvus-standalone container, operating under the assumption that the containers milvus-standalone, milvus-etcd, and milvus-minio are already running. This prerequisite is anticipated and integrated into the KG-pipeline, ensuring the seamless execution of the solution by leveraging the presence of these specified containers.
2. It creates a Milvus collection within a database with following schema:
```python
Collection(
  name=collection_name,
  schema=collection_schema,
  using='default',
  shards_num=2
)
```

where

```python
paper_id = FieldSchema(
  name="paper_id",
  dtype=DataType.VARCHAR,
  is_primary=True,
  max_length=200
)
paper_title = FieldSchema(
  name="paper_title",
  dtype=DataType.VARCHAR,
  max_length=200
)
embedding_field = FieldSchema(
  name="embedding_field",
  dtype=DataType.FLOAT_VECTOR,
  dim=768
)
```
3. For each scraped article it extracts their id (`uri`), `title` and `abstract` and insert this into created collection
4. Solution creates index for this collection with following parameters:
```json
{
    "metric_type":"COSINE",
    "index_type":"FLAT"
}
```
5. For each article solution queries the index to find the most related to it papers. It uses following query:
```python
collection.search(
            data=[embedding], 
            anns_field="embedding_field", 
            param=search_params,
            limit=16,
            expr=None,
            output_fields=['paper_title', 'distance']
        )
```

where

```python
search_params = {
    "metric_type": "COSINE", 
    "offset": 1, 
    "ignore_growing": False
}
```
We employ offset: 1 to skip the most closely related article. This is done intentionally, as the queried article itself is considered, and we aim to exclude it from the results by introducing an offset of 1.
6. The solution generates an output file that comprises each scraped article along with a list of related papers, accompanied by their respective relation scores.

Note that:
To determine the number of articles to be saved as related papers for each paper, the solution leverages the KneeLocator from the [kneed](https://kneed.readthedocs.io/en/stable/) library. This approach helps identify a suitable threshold or "knee point" in the relation scores, aiding in the determination of the optimal number of related papers to be included in the output file.
