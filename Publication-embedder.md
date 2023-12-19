# [Publication embedder](https://github.com/OpenCS-ontology/publication-embeddings)
This component creates embeddings for abstracts and titles of academic research papers. It takes the articles' Turtle files and enriches them with embedding vectors. Additionally, this module generates embeddings for keywords extracted from the OpenCS ontology and saves them in JSON format.

## Module overview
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

## Module output

<img src="https://github.com/OpenCS-ontology/OpenCS/assets/72312243/3338dc6f-38c5-4495-ba09-257674b031eb" width=30% height=30%>

## Developer guide

### Languages and technologies used
* Python: 3.10.9
* Shell
* Dockerfile
* [allenai specter2 aug 2023 refresh base model](https://huggingface.co/allenai/specter2_aug2023refresh_base)

### Python libraries used
The libraries and their respective versions used in this project are outlined in the [requirements.txt](https://github.com/OpenCS-ontology/publication-embeddings/blob/main/requirements.txt) file.
### Module modification guide
In the realm of potential modifications, the following files stand out as central to the module's functionality:
* `embed_concepts.py`
* `embed_papers.py`
### Communication with other KG-pipeline modules
This module integrates with other components of KG-pipeline through Docker volumes. It efficiently utilizes the following volumes:
* `ttl_files_for_every_run` volume for storing input Turtle files. This folder is not cleared before each run to preserve every file processed by specific users across multiple runs and offer accessibility to historical data in order to match it with data from newest runs. These Turtle files are taken from [Information extractor](https://github.com/OpenCS-ontology/OpenCS/wiki/Information-extractor)
* `concepts_embeddings` volume used for storing JSON files containing information (such as prefered label or embedding vector) about OPENCS ontology concepts. These concepts are then further processed by [Topical classifier](https://github.com/OpenCS-ontology/OpenCS/wiki/Topical-classifier)
* `embedded_ttls` volume used for storing output Turtles containg embedding vectors. These Turtle files are then further processed by [Topical classifier](https://github.com/OpenCS-ontology/OpenCS/wiki/Topical-classifier)
### Module testing