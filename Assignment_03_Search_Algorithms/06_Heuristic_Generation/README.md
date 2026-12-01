# Heuristic Generation and Satisficing Search

## Objective

To understand admissible heuristics, heuristic generation from subproblems and satisficing search using simple state-space problems.

## Concepts Covered

- Heuristic functions
- Admissible heuristics
- Relaxed problems
- Subproblem decomposition
- Maximum heuristic
- Additive heuristic
- Satisficing search

## 8-Puzzle Problem

The 8-puzzle consists of eight numbered tiles and one empty space arranged in a 3 × 3 grid.

The objective is to transform the initial state into the goal state.

## Heuristics Implemented

### Misplaced Tiles

Counts the number of numbered tiles that are not in their goal positions.

### Manhattan Distance

Calculates the sum of horizontal and vertical distances between the current and goal positions of the numbered tiles.

### Subproblem Heuristic

The puzzle is divided into two groups:

- Subproblem 1: Tiles 1, 2, 3 and 4
- Subproblem 2: Tiles 5, 6, 7 and 8

The individual heuristic values are combined using maximum and additive approaches.

## Admissibility Verification

Breadth-First Search is used to calculate the actual solution cost and verify that the heuristic does not overestimate it for the tested state.

## Satisficing Search

Satisficing search returns a solution that satisfies a predefined acceptable cost instead of necessarily finding the optimal solution.

## Technologies Used

Python and Google Colab.

## Conclusion

Heuristics provide estimates that guide search algorithms towards the goal. Combining suitable subproblem heuristics can improve search guidance while preserving admissibility.
