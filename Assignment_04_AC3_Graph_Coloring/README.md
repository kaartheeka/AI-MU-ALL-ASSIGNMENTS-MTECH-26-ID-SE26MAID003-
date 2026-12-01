# Assignment 04 – AC-3 Algorithm and Telangana Graph Coloring

## Objective

To implement the Arc Consistency Algorithm (AC-3) and solve the graph coloring problem for all 33 districts of Telangana using a Constraint Satisfaction Problem (CSP).

## Problem Statement

Assign a color to each district such that no two adjacent districts have the same color.

## CSP Representation

| Component | Description |
|---|---|
| Variables | 33 districts of Telangana |
| Domains | Red, Green, Blue and Yellow |
| Constraints | Adjacent districts must have different colors |

## Algorithms Implemented

- Arc Consistency Algorithm (AC-3)
- REVISE function
- Backtracking Search
- Minimum Remaining Values (MRV)
- Degree Heuristic

## Methodology

1. Define all 33 districts.
2. Construct the district adjacency graph.
3. Initialize the color domains.
4. Apply AC-3 to remove inconsistent values.
5. Perform backtracking search with constraint propagation.
6. Assign colors to all districts.
7. Validate the final coloring.
8. Visualize the district adjacency graph.

## AC-3 Algorithm

AC-3 maintains a queue of directed arcs and checks whether each value in a variable's domain has a supporting value in the neighbouring variable's domain.

Unsupported values are removed, and affected arcs are reconsidered until arc consistency is achieved or an empty domain is detected.

## Expected Results

- Total districts colored: 33
- Available colors: 4
- Number of conflicts: 0
- Valid coloring: True

## Output Files

- telangana_district_coloring.csv
- telangana_graph_coloring.png

## Technologies Used

Python, NetworkX, Pandas, Matplotlib and Google Colab.

## Limitations

The visualization represents a district adjacency graph rather than a geographical polygon map. The supplied adjacency relationships require verification against official district boundaries.

## Conclusion

AC-3 combined with backtracking and variable selection heuristics can solve the graph coloring CSP by reducing inconsistent domains and assigning colors without conflicts in the supplied adjacency graph.
