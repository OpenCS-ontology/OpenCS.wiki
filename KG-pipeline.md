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

### Module overview
1. Given CSIS volumes and SCPE issues numbers, this module scrapes their sites
2. Save articles' PDF files
3. Save scraped information in the form of a dataclass (one instance for each article)
4. Convert dataclass instance to a Turtle file

### Module output

<img src="https://github.com/OpenCS-ontology/OpenCS/assets/72312243/6f6fa9b9-ac0e-4eba-8c2b-d17decaf3c32" width=150% height=150%>

## [Information extractor](https://github.com/OpenCS-ontology/information-extractor)
This component, for a given research article, extracts various structured information such as figures, labels, formulas, sections and bibliographies using the `GROBID` Docker container. It takes articles' PDFs and Turtle files as input and returns new Turtle files enriched with the extracted information.

### Module overview
The solution performs the following steps on each paper:
1. Take PDF files of the given paper from the input folder
2. Process it using `GROBID` library which extracts many information from these files (`input`: PDF file, `output`: XML)
3. Parse XML and convert it into a dictionary using `xmltodict` library
4. Extract needed information from dictionaries
5. Save the extracted information in the form of a Turtle file using `rdflib` library
6. Merge the basic Turtle file of the original article with the one created during the processing in this module using `rdflib` library

### Module output

![info_out](https://github.com/OpenCS-ontology/OpenCS/assets/72312243/4c9b1992-565b-43ac-a0b9-a4c989e653d9)


## [Publication embedder](https://github.com/OpenCS-ontology/publication-embeddings)
This component creates embeddings for abstracts and titles of academic research papers. It takes the articles' Turtle files and enriches them with embedding vectors. Additionally, this module generates embeddings for keywords extracted from the OpenCS ontology and saves them in JSON format.

### Module overview
For each input article following operations are executed:
1. Extract the article title and abstract from its Turtle file
2. Create a single embedding vector using title and abstract using [allenai specter2](https://huggingface.co/allenai/specter2_aug2023refresh_base) model for longer sequences.
3. Add created vector to input Turtle file

After that our solution splits concepts from [OpenCS ontology](https://github.com/OpenCS-ontology/OpenCS) into batches and for every batch, it creates `json` file containing concepts with information about them in a format:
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
Embedding vectors are created using [allenai specter2](https://huggingface.co/allenai/specter2_aug2023refresh_base) model for short sequences

### Module output

<img src="https://github.com/OpenCS-ontology/OpenCS/assets/72312243/3338dc6f-38c5-4495-ba09-257674b031eb" width=30% height=30%>

## [Topical classifier](https://github.com/OpenCS-ontology/topical-classifier-elastic)
This component assigns the best matching concepts from the [OpenCS ontology](https://github.com/OpenCS-ontology/OpenCS) to given scientific articles based on their titles, abstracts, and embeddings. Although the name contains the word 'classifier,' the task is unsupervised, and the solution employs the `ElasticSearch` search engine. This tool takes articles' turtle files as input and creates an `ElasticSearch` index
that encompasses both text and vector search to identify the most relevant concepts for each paper, facilitating the association of papers with pertinent ontology terms.

### Module overview
1. The solution presupposes the existence of a running ElasticSearch container on port 9200, a service facilitated by KG-pipeline orchestration. It endeavors to establish a connection with the container by attempting a GET request to localhost:9200. If this attempt proves unsuccessful, the process halts temporarily and retries after a few seconds. This delay is implemented to account for the time required by the ES container to complete its setup process.
2. It creates `ES index` for concepts taken from `OpenCS ontology` repository using the following mapping:
```json
{
    "mappings": {
        "properties": {
            "prefLabel": {"type": "text"},
            "broader": {"type": "text"},
            "related": {"type": "text"},
            "embedding": {
                "type": "dense_vector",
                "dims": 768,
            },
            "opencs_uid": {"type": "text"},
        }
    }
}
```

where

* `prefLabel`: [skos:prefLabel]() property which means the preferred lexical label for a resource, in a given language (english)
* `broader`: [skos:broader](https://www.w3.org/2009/08/skos-reference/skos.html#broader) property used for storing papers which are more general than a subjecr
* `related`: [skos:related](https://www.w3.org/2009/08/skos-reference/skos.html#related) property used for storing papers related to a subject
* `embedding`: embedding vector for a concept created in [Publication embedder](https://github.com/OpenCS-ontology/OpenCS/wiki/KG-pipeline/_edit#publication-embedder)
* `opencs_uid`: ID of a concept taken from the `OpenCs ontology` repository
3. Now it is possible to query each input paper to created index to find the most related concepts for them. We use the following query:
```json
{
    "size": 20,
    "query": {
        "bool": {
            "should": [
                {
                    "function_score": {
                        "query": {
                            "dis_max": {
                                "queries": [
                                    {
                                        "multi_match": {
                                            "query": "title",
                                            "type": "most_fields",
                                            "analyzer": "standard",
                                            "fields": [
                                                "prefLabel^3",
                                                "related",
                                                "broader",
                                            ],
                                            "tie_breaker": 0.5,
                                        }
                                    },
                                    {
                                        "multi_match": {
                                            "query": "abstract",
                                            "type": "most_fields",
                                            "analyzer": "standard",
                                            "fields": [
                                                "prefLabel^3",
                                                "related",
                                                "broader",
                                            ],
                                            "tie_breaker": 0.5,
                                        }
                                    },
                                ]
                            }
                        },
                        "boost": 0.1,
                    }
                },
                {
                    "function_score": {
                        "query": {
                            "script_score": {
                                "query": {"match_all": {}},
                                "script": {
                                    "source": "cosineSimilarity(params.query_vector, 'embedding')*500",
                                    "params": {"query_vector": "embedding"},
                                },
                            }
                        },
                        "boost": 1,
                    }
                },
            ]
        }
    },
}
```

where

* `title`: queried paper's title
* `abstract`: queried paper's abstract
* `embedding`: queried paper's embedding vector created in [Publication embedder](https://github.com/OpenCS-ontology/OpenCS/wiki/KG-pipeline/_edit#publication-embedder) module

To put it more simply this query for every paper and concept calculates [multi_match](https://www.elastic.co/guide/en/elasticsearch/reference/current/query-dsl-multi-match-query.html) query for both queried paper's title and abstract using `most_fields` type for concept's `prefLabel`(score to the power of 3), `related` and `broader` traits with 0.5 `tie_breaker`. It also calculates cosine similarity between the paper's embedding vector and the one from a given concept

4. Final score for each concept is calculated using the formula `500*cosine_similarity + 0.1*MAX(multi_match_title_score, multi_match_abstract_score)`
5. The solution saves the most related concepts for each paper to the corresponding paper's Turtle file, including their associated relation scores.

Note that:
* Multiplying the cosine similarity by 500 is crucial as it serves to recalibrate this score, typically ranging between 0 and 1. This adjustment aligns the cosine similarity scores with those generated by the 'multi-search' query, which typically yields scores falling within the range of 300 to 500. It's noteworthy that the algorithm employed within the 'multi_match' query makes it challenging to establish precise upper and lower limits for these scores.
* The final score for the maximum of 'multi_match' queries is scaled down by a factor of 0.1. This adjustment is made because raw scores derived from text similarity aren't an optimal means of identifying the most fitting concepts, a conclusion supported by empirical evidence. The utilization of such scores is necessitated by the potential inaccuracies in embeddings for certain concepts, particularly those that are unique and lack broader or related counterparts. In such cases, 'cosine_similarity' may yield erroneously low scores, but 'multi_match' can provide a higher score if the concept is indeed referenced in the title or abstract.
* To determine the number of concepts to be saved as related for each paper, the solution leverages the KneeLocator from the [kneed](https://kneed.readthedocs.io/en/stable/) library. This approach helps identify a suitable threshold or "knee point" in the relation scores, aiding in the determination of the optimal number of related concepts to be included in the output file.

### Module output

## [Publication recommender](https://github.com/OpenCS-ontology/publication-recommender)
This component is responsible for finding similar articles based on their embeddings. It also merges the articles' Turtle files into one knowledge graph. The component takes articles' Turtle files with embeddings as input and creates a Turtle file linking similar papers and a folder with a merged knowledge graph.

### Module overview
1. The solution establishes a connection to the milvus-standalone container, operating under the assumption that the containers milvus-standalone, milvus-etcd, and milvus-minio are already running. This prerequisite is anticipated and integrated into the KG-pipeline, ensuring the seamless execution of the solution by leveraging the presence of these specified containers.
2. It creates a Milvus collection within a database with the following schema:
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
3. For each scraped article it extracts their id (`uri`), `title`, and `abstract` and inserts this into the created collection
4. The solution creates an index for this collection with the following parameters:
```json
{
    "metric_type":"COSINE",
    "index_type":"FLAT"
}
```
5. For each article solution queries the index to find the most related to its papers. It uses the following query:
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
* To determine the number of articles to be saved as related papers for each paper, the solution leverages the KneeLocator from the [kneed](https://kneed.readthedocs.io/en/stable/) library.

7. During the KG-pipeline run, every Turtle file generated is now utilized to construct a unified knowledge graph. To ensure efficient data management and avoid creating excessively large files, the final graph is divided into separate files, each containing specific information categories such as
* articles
* authors
* bibliography
* conference papers
* papers
* organizations
* other information

### Module output