# A* Search Algorithm for Indian Cities

## Objective

To implement the A* search algorithm for finding the shortest path between selected Indian cities using road distances and geographical coordinates.

## Problem Representation

- Nodes: Indian cities
- Edges: Road connections
- Edge weights: Approximate road distances
- Heuristic: Geographical distance between cities

## Evaluation Function

f(n) = g(n) + h(n)

Where:

- g(n): Actual distance travelled from the source city.
- h(n): Estimated remaining distance to the destination.
- f(n): Estimated total path cost.

## Heuristic Calculation

The Haversine formula is used to estimate the great-circle distance between cities using their latitude and longitude values.

The heuristic is scaled when necessary to maintain consistency with the supplied road graph.

## Features

- User-defined source and destination
- Priority queue-based search
- Geographic heuristic calculation
- Shortest-path calculation
- Total route distance
- Number of nodes processed

## Technologies Used

Python, Heapq, Math and Google Colab.

## Limitations

The program uses a limited set of Indian cities and approximate road distances. It does not represent live traffic conditions or the complete Indian road network.

## Conclusion

A* combines accumulated path cost and heuristic information to guide the search towards the destination efficiently.
