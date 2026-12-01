# AI-Based Personalized Travel Planner

## Problem Statement

Design an AI-based travel planner that reuses existing knowledge bases to provide personalized tourist recommendations, food recommendations, travel plans and cost assessment.

## Objective

To develop a knowledge-based travel recommendation system for Hyderabad using Wikidata and Neo4j.

## Tools and Technologies

- Python
- Google Colab
- Wikidata
- SPARQL
- Neo4j Aura
- Cypher Query Language
- Pandas
- Requests

## Methodology

1. Retrieve tourist attraction information from Wikidata using SPARQL queries.
2. Convert the retrieved information into a structured dataset.
3. Connect Google Colab to the Neo4j graph database.
4. Construct a tourism knowledge graph.
5. Add food recommendations and estimated travel costs.
6. Retrieve user preferences.
7. Generate a personalized itinerary within the available budget.
8. Visualize the knowledge graph using Neo4j.

## Knowledge Graph Representation

### Entities

- City
- TouristPlace
- Category
- Food

### Relationships

| Relationship | Description |
|---|---|
| HAS_PLACE | Connects a city to tourist attractions |
| BELONGS_TO | Connects tourist attractions to categories |
| FAMOUS_FOR | Connects a city to popular food items |

## System Architecture

Wikidata → SPARQL Query → Data Extraction → Neo4j Knowledge Graph → Recommendation Engine → Personalized Travel Plan

## User Inputs

- Total travel budget
- Number of travel days
- Tourist interests
- Vegetarian or non-vegetarian food preference

## System Output

- Recommended tourist attractions
- Daily travel itinerary
- Food recommendations
- Estimated transportation cost
- Estimated food expenditure
- Total estimated expenditure
- Remaining budget

## Knowledge Graph Results

| Component | Count |
|---|---:|
| City | 1 |
| Tourist places | 15 |
| Categories | 4 |
| Food items | 6 |
| Total nodes | 26 |
| Total relationships | 36 |

## Relationship Distribution

| Relationship | Count |
|---|---:|
| HAS_PLACE | 15 |
| BELONGS_TO | 15 |
| FAMOUS_FOR | 6 |

## Knowledge Source

Tourist attraction information is retrieved from Wikidata, an existing public knowledge base.

https://www.wikidata.org/

Food information and travel costs are manually added for demonstration purposes.

## Files

- `travel_planner.ipynb` – Travel planner implementation.
- `hyderabad_tourist_places.csv` – Tourism dataset retrieved from Wikidata.
- `screenshots/` – Neo4j graph visualizations and implementation outputs.

## Limitations

The system uses estimated travel costs and rule-based recommendations. It does not provide live ticket prices, real-time availability, accommodation costs or optimized travel routes.

## Conclusion

The project demonstrates how existing knowledge bases and graph databases can be combined to construct a personalized travel recommendation system.
