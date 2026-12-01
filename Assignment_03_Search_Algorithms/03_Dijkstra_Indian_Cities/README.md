# Dijkstra's Algorithm for Indian Cities

## Objective

To implement Dijkstra's shortest-path algorithm using a weighted graph representing Indian cities and their road distances.

## Problem Representation

- Nodes: Indian cities
- Edges: Road connections between cities
- Weights: Approximate road distances in kilometres
- Source: User-selected starting city
- Destination: User-selected goal city

## Algorithm

Dijkstra's algorithm uses a priority queue to select the node with the minimum accumulated path cost. The distances of neighbouring nodes are updated whenever a shorter path is discovered.

## Features

- User-defined source and destination
- Shortest-path calculation
- Total road distance calculation
- Number of road segments
- Road network visualization
- CSV dataset generation

## Dataset

The dataset contains selected major Indian cities and approximate road distances between them.

## Sample Result

Source: Hyderabad

Destination: Mumbai

Shortest Route: Hyderabad → Mumbai

Total Distance: 708 km

## Technologies Used

Python, Pandas, NetworkX, Matplotlib and Google Colab.

## Limitations

The dataset represents selected Indian cities rather than the complete Indian road network. The distances are approximate and are not intended for real-time navigation.

## Conclusion

Dijkstra's algorithm finds the minimum-cost path between cities in the supplied weighted graph.
