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
In the realm of potential modifications, the following files stand out as central to the module's functionality:
* `fig_tab_ie.py` - Python file, responsible for extracting crucial information from input PDF files, consider expanding the scope by incorporating data from the GROBID output XML file. To achieve this, it is recommended to implement a custom function. This function should take the graph and the relevant XML file as inputs, integrate the additional information into the graph, and finally, return the updated graph. Place this custom function after the section that extracts XML data from PDFs to ensure a systematic flow in the information extraction process.
* `merge_ttle_files.py` - This Python file is responsible for merging input Turtle files from certain scientific papers with Turtle files generated within this module. Within this module, you have the flexibility to modify either the method of merging Turtle files, specifically the merge_ttl function, or the process of identifying corresponding input and output Turtle files, as indicated by the for loops inside the main function.
* `container_run.sh` - The shell script, container_run.sh, runs important scripts in sequence, handling tasks like data extraction and Turtle file merging. It's not expected to change unless someone wants to modify the main functionalities of this module. In such cases, it's suggested to add a new Python file with the necessary functionality and call it from within the shell script.

### Communication with other KG-pipeline modules
This module integrates with other components of KG-pipeline through Docker volumes. It efficiently utilizes the following volumes:
* `ttl_folder` volume for storing input Turtle files. Folder undergoes clearing before every run, ensuring that previously processed data is not reprocessed.
* `pdf_folder` volume for storing input PDF files. Folder undergoes clearing before every run, ensuring that previously processed data is not reprocessed.
* `ttl_files_for_every_run` volume for storing output Turtle files. This folder is not cleared before each run to preserve every file processed by specific users across multiple runs and offer continuity and accessibility to historical data.
### Module testing
Test for this module are automated and integrated with CI thanks to the Github Workflows. The workflow is triggered after each push to the main branch and consists of the following steps:
TU OBRAZEK

#### build-and-push-image
![build_and_push_image](https://github.com/OpenCS-ontology/OpenCS/assets/72541790/3df81b34-026f-49f9-953a-3d76418ca945)
#### container-test

