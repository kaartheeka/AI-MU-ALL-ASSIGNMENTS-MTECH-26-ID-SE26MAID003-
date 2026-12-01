# Informed Search Algorithms

## Objective

To implement and understand various search algorithms that use evaluation functions and heuristic information to explore a search space.

## Algorithms Implemented

1. Greedy Best-First Search
2. Best-First Search
3. Dijkstra's Algorithm
4. A* Search
5. Beam Search
6. Recursive Best-First Search (RBFS)
7. Iterative Deepening A* (IDA*)
8. Weighted A*

## Evaluation Functions

- g(n): Actual path cost from the start node.
- h(n): Estimated cost from the current node to the goal.
- f(n): Evaluation function used to select nodes.

| Algorithm | Evaluation Function |
|---|---|
| Greedy Best-First | h(n) |
| Best-First | f(n) |
| Dijkstra | g(n) |
| A* | g(n) + h(n) |
| Beam Search | Best k candidates |
| RBFS | g(n) + h(n) |
| IDA* | g(n) + h(n) |
| Weighted A* | g(n) + w × h(n) |

Dijkstra's algorithm is included for comparison, although it belongs to uninformed search.

## Applications

- Route finding
- Puzzle solving
- State-space exploration
- Natural language processing
- Optimization problems

## Output

The program compares the paths, path costs and number of nodes processed by different algorithms.

## Technologies Used

Python, Pandas and Google Colab.

## Conclusion

Heuristic information helps guide the search towards promising states. Different search algorithms provide different trade-offs between solution quality, computational effort and memory usage.
