# UGV Static Obstacle Navigation

## Objective

To study grid-based search and understand the effect of different static obstacle densities on a robot navigation environment.

## Environment

A 70 × 70 grid is used to represent an abstract navigation environment containing randomly generated static obstacles.

## Obstacle Density Levels

| Level | Probability |
|---|---|
| Low | 15% |
| Medium | 25% |
| High | 35% |

## Search Concept

A* search uses the following evaluation function:

f(n) = g(n) + h(n)

Where:

- g(n) is the accumulated path cost.
- h(n) is the estimated remaining cost.
- f(n) is the estimated total cost.

Manhattan distance can be used as a heuristic for four-directional grid movement.

## Measures of Effectiveness

- Path length
- Search time
- Number of nodes expanded
- Obstacle density
- Success rate

## Implementation

The program generates and visualizes grid environments with three different obstacle densities.

## Technologies Used

Python, NumPy, Matplotlib and Google Colab.

## Limitations

The current implementation demonstrates obstacle generation and visualization. It does not implement complete robot navigation or calculate all the proposed path-planning performance measures.

## Conclusion

Obstacle density affects the availability of free space in a grid environment. This simulation provides a basic representation for studying static obstacle search problems.
