# Intro
**Publication KG ontology** is a custom ontology that helps to describe the knowledge graph about research papers. During the creation of the Publication KG we encountered relations that we wanted to describe but that were not possible to model with encountered publishing ontologies. Therefore, we created a new ontology which we present on this page.

* **RelatedObjectRelation** - a helper class used to better describe a relation between a given research paper and another object e.g. another paper or a concept.
* **hasRelated** - property representing a relation between a research paper and another object. Points to RelatedObjectRelation class. Other properties are then used to further describe the relation.

## Publication embedding
<img src="https://github.com/OpenCS-ontology/OpenCS/assets/72312243/1e327bf7-5a09-4d44-ad70-9b2830ce9b1b" width="500">

* **hasWordEmbedding** - property representing the embedded vector of the title and abstract of a given research paper.


## Relation with topics
<img src="https://github.com/OpenCS-ontology/OpenCS/assets/72312243/8d67ad0e-b1c4-420b-83b9-dc0bed120978" width="800">

* **RelatedTopicRelation** - a helper class to better describe the relation between a given research paper and a relevant concept.
* **hasRelatedTopic** - property specifying a list of topics or concepts that are related to the given research paper.
* **hasRelationTarget** - property pointing to the target of the relation. An object that is associated with a given research paper.
* **hasRelationScore** - property quantifying how much the target of the relationship is related to a given research paper.

## Relation with other papers
<img src="https://github.com/OpenCS-ontology/OpenCS/assets/72312243/5aa6bef9-3be7-4ad6-969e-4eabfe5ae750" width="800">

* **RelatedPaperRelation** - a helper class to better describe the relationship between two research papers.
* **hasRelatedPaper** - property indicating that a research paper has similar content to another research paper, determined by the cosine similarity of their embeddings.
