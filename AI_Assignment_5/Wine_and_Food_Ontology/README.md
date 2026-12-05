# Wine and Food Ontology

## Problem Statement

Study the W3C Wine Ontology and develop a small food ontology that recommends suitable bread for a selected wine.

## Objective

To implement an ontology-based recommendation system using RDF, OWL and SPARQL.

## Tools Used

- Python
- Google Colab
- RDFLib
- Protégé
- OntoGraf
- SPARQL
- W3C Wine Ontology

## Ontology Structure

### Classes

- Wine
- Bread

### Individuals

| Wine | Recommended Bread |
|---|---|
| Red Wine | Sourdough, Rye Bread |
| White Wine | Baguette, Ciabatta |
| Rose Wine | Focaccia |
| Sparkling Wine | Brioche |

### Object Property

- **pairsWith:** Connects wine with suitable bread.
- **Domain:** Wine
- **Range:** Bread

## Methodology

1. Load and study the official W3C Wine Ontology.
2. Create a custom food ontology using RDFLib.
3. Define wine and bread classes and their individuals.
4. Establish relationships using the pairsWith object property.
5. Link custom wine entities with corresponding W3C classes.
6. Retrieve bread recommendations using SPARQL.
7. Export the ontology in OWL format.
8. Visualize the ontology using Protégé and OntoGraf.

## W3C Wine Ontology

The official W3C Wine Ontology was loaded successfully, containing 1,839 RDF triples. It serves as a reference for wine classification and knowledge representation.

The bread recommendations are manually defined in the custom ontology.

## Sample Output

```
Select wine number: 1

Recommended breads:
Sourdough
Rye Bread
```

## Ontology Visualization

![Ontology Graph](ontology_graph.png)

## How to Run

1. Open wine_food_ontology.ipynb in Google Colab.
2. Install RDFLib.
3. Execute all notebook cells.
4. Select a wine to retrieve bread recommendations.
5. Download food_ontology.owl.
6. Open the OWL file in Protégé and visualize it using OntoGraf.

## Conclusion

The ontology-based recommendation system demonstrates how semantic relationships and SPARQL queries can be used to retrieve suitable food recommendations based on a selected wine.

## References

- [W3C Wine Ontology](https://www.w3.org/TR/owl-guide/wine.rdf)
- [RDFLib](https://rdflib.readthedocs.io/)
- [Protégé](https://protege.stanford.edu/)
- [SPARQL](https://www.w3.org/TR/sparql11-query/)
