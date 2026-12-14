# Wine and Food Pairing Ontology

## Overview

This project implements a Wine and Food Pairing Ontology using semantic web technologies. It represents relationships between wine varieties and bread types through an ontology-based knowledge representation model.

The ontology allows wine and bread concepts to be represented as classes, individual varieties to be represented as instances, and their pairing relationships to be queried.

## Technologies Used

- Python
- RDFLib
- OWL (Web Ontology Language)
- RDF/XML
- SPARQL
- Google Colab

## Ontology Design

### Classes
- Wine
- Bread

### Object Property
- `pairsWith`

This property represents the relationship between a wine variety and a bread type.

### Individuals and Relationships

| Wine Individual | Bread Pairings |
|---|---|
| Red_Wine | Sourdough, Rye_Bread |
| White_Wine | Baguette, Ciabatta |
| Rose_Wine | Focaccia |
| Sparkling_Wine | Brioche |

## Implementation

1. Created an RDF graph using RDFLib.
2. Defined Wine and Bread classes.
3. Created the `pairsWith` object property.
4. Added individual wine and bread instances.
5. Established pairing relationships.
6. Executed SPARQL queries to retrieve pairing information.
7. Serialized the ontology into RDF/XML format.

## Output

The generated ontology is saved as:

`food_ontology.owl`

It can be opened and explored using Protégé or other compatible semantic web tools.

## How to Run

1. Open the notebook in Google Colab or Jupyter Notebook.
2. Install RDFLib:

```bash
pip install rdflib
```

3. Run the notebook cells.
4. Generate the ontology file.
5. Open `food_ontology.owl` in Protégé.

## Learning Outcomes

- Understanding ontology development.
- Representing concepts and relationships using OWL/RDF.
- Creating semantic relationships between entities.
- Writing SPARQL queries.
- Exporting and exploring ontology files.
