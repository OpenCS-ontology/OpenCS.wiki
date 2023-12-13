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

### Communication with other KG-pipeline modules

### Module testing