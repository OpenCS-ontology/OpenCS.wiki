# [Publication scraper](https://github.com/OpenCS-ontology/publication-scraper)
This component is responsible for scraping information about articles from SCPE and FedCSIS archives and creating Turtle files that include fundamental article details such as authors, title, abstract, publication date, etc. It also downloads the articles in PDF format for possible further processing.

## Module overview
1. Given CSIS volumes and SCPE issues numbers, this module scrapes their sites
2. Save articles' PDF files
3. Save scraped information in the form of a dataclass (one instance for each article)
4. Convert dataclass instance to a Turtle file

## Module output

<img src="https://github.com/OpenCS-ontology/OpenCS/assets/72312243/6f6fa9b9-ac0e-4eba-8c2b-d17decaf3c32" width=150% height=150%>

## Developer guide

### Languages and technologies used
* Python: 3.10.9
* Dockerfile
### Python libraries used
The libraries and their respective versions used in this project are outlined in the [requirements.txt](https://github.com/OpenCS-ontology/publication-scraper/blob/main/requirements.txt) file.
### Module modification guide

### Communication with other KG-pipeline modules

### Module testing