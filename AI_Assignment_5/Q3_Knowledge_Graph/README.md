# University Academic Knowledge Graph

## Problem Statement

Describe Knowledge Graphs and explore different tools used for knowledge graph construction, storage, querying, ontology modelling and visualization.

## Objective

To construct a university academic knowledge graph and explore graph databases, semantic reasoning and network visualization using Neo4j, Protégé and Gephi.

## Introduction

A knowledge graph is a structured representation of entities, their attributes and semantic relationships.

Knowledge can be represented using triples consisting of a subject, predicate and object.

Example:

Anu → ENROLLED_IN → Artificial Intelligence

## Knowledge Graph Architecture

Data Collection → Entity Identification → Relationship Modelling → Graph Construction → Storage and Querying → Semantic Reasoning → Visualization

## Tools Used

| Tool | Purpose |
|---|---|
| Neo4j | Graph construction, storage and querying |
| Cypher | Graph query language |
| Protégé | Ontology modelling |
| HermiT | Semantic reasoning |
| Gephi | Graph visualization and network analysis |
| RDFLib | RDF and OWL ontology generation |
| NetworkX | Graph representation and analysis |
| Matplotlib | Python-based visualization |
| Google Colab | Implementation environment |

## Graph Entities

- Student
- Professor
- Course
- Department
- ResearchArea

## Graph Relationships

| Relationship | Description |
|---|---|
| ENROLLED_IN | Student enrolled in a course |
| TEACHES | Professor teaches a course |
| GUIDED_BY | Student guided by a professor |
| RESEARCHES | Professor works in a research area |
| BELONGS_TO | Person belongs to a department |
| OFFERED_BY | Course offered by a department |

## Part 1 – Neo4j

Neo4j is a property graph database used to store entities and relationships.

The university graph is constructed using nodes, labels, properties and directed relationships.

Cypher queries are used to retrieve:

- Students and their courses.
- Professors and their research areas.
- Students and their mentors.
- Department information.
- Indirect relationships between students and research areas.

## Part 2 – Protégé

Protégé is an ontology modelling tool used to represent semantic knowledge using OWL.

The university ontology contains the following classes:

- Person
- Student
- Professor
- Course
- Department
- ResearchArea

Student and Professor are subclasses of Person.

Object properties define relationships between ontology individuals.

The HermiT reasoner is used to perform semantic reasoning, and DL queries are used to retrieve knowledge from the ontology.

## Ontology Results

| Parameter | Count |
|---|---:|
| Classes | 6 |
| Object properties | 6 |
| Named individuals | 14 |
| Total OWL axioms | 79 |
| Logical axioms | 53 |
| Declaration axioms | 26 |
| Subclass axioms | 2 |

## Part 3 – Gephi

Gephi is an open-source tool for graph visualization and network analysis.

The university graph is imported using two CSV files containing nodes and edges.

ForceAtlas2 layout and category-based node coloring are used to visualize the relationships between academic entities.

## Graph Statistics

| Parameter | Value |
|---|---:|
| Nodes | 14 |
| Edges | 25 |
| Expected directed graph density | 0.1374 |
| Expected weakly connected components | 1 |

## Relationship Distribution

| Relationship | Count |
|---|---:|
| ENROLLED_IN | 4 |
| TEACHES | 4 |
| GUIDED_BY | 4 |
| RESEARCHES | 3 |
| BELONGS_TO | 6 |
| OFFERED_BY | 4 |
| Total | 25 |

## Part 4 – Python Visualization

NetworkX and Matplotlib provide an additional approach for constructing, visualizing and analyzing the university knowledge graph.

## Other Knowledge Graph Tools

| Category | Tools |
|---|---|
| Graph databases | Neo4j, Memgraph, JanusGraph |
| Cloud graph databases | Amazon Neptune, Azure Cosmos DB |
| RDF triple stores | AllegroGraph, GraphDB |
| Automated knowledge extraction | LlamaIndex, LangChain, GliNER, Infernotus, ContextClue |
| Ontology modelling | Protégé, TopBraid Composer |
| Graph visualization | Gephi, Kumu, Linkurious |
| Personal knowledge graphs | Obsidian, TheBrain |

The primary practical tools selected for this project are Neo4j, Protégé and Gephi.

## Files

- `university_knowledge_graph.ipynb` – Python implementation.
- `university.owl` – University ontology.
- `nodes.csv` – Graph node dataset.
- `edges.csv` – Graph relationship dataset.
- `university_gephi.gephi` – Gephi project.
- `university_graph.png` – Python graph visualization.
- `university_gephi_graph.png` – Gephi visualization.
- `screenshots/` – Implementation screenshots.

## Conclusion

The project demonstrates knowledge representation through property graphs and semantic ontologies. Neo4j supports graph storage and querying, Protégé supports ontology modelling and semantic reasoning, and Gephi provides network visualization.
