# [Information extractor](https://github.com/OpenCS-ontology/information-extractor)
This component, for a given research article, extracts various structured information such as figures, labels, formulas, sections and bibliographies using the `GROBID` Docker container. It takes articles' PDFs and Turtle files as input and returns new Turtle files enriched with the extracted information.

## Module overview
The solution performs the following steps on each paper:
1. Take PDF files of the given paper from the input folder
2. Process it using `GROBID` library which extracts many information from these files (`input`: PDF file, `output`: XML)
3. Parse XML and convert it into a dictionary using `xmltodict` library
4. Extract needed information from dictionaries
5. Save the extracted information in the form of a Turtle file using `rdflib` library
6. Merge the basic Turtle file of the original article with the one created during the processing in this module using `rdflib` library

## Module output

![info_out](https://github.com/OpenCS-ontology/OpenCS/assets/72312243/4c9b1992-565b-43ac-a0b9-a4c989e653d9)

## Developer guide

### Languages and technologies used
* Python: 3.10.9
* Shell
* Dockerfile
* [jq](https://jqlang.github.io/jq/): newest version possible
* [git](https://git-scm.com/): newest version possible
* [Grobid](https://github.com/kermitt2/grobid_client_python) 
### Python libraries used
* [rdflib](https://rdflib.readthedocs.io/en/stable/): newest version possible
* [xmltodict](https://pypi.org/project/xmltodict/0.6.0/): newest version possible
* [rapidfuzz](https://github.com/maxbachmann/RapidFuzz): newest version possible

### Module modification guide

### Communication with other KG-pipeline modules

### Module testing

