# Adversarial Search Algorithms

## Problem Statement

Implement Minimax, Alpha-Beta Search, Heuristic Alpha-Beta Search and Monte Carlo Tree Search with suitable test cases to evaluate their working and correctness.

## Objective

To understand and compare adversarial search algorithms using a two-player Tic-Tac-Toe game.

## Algorithms

### 1. Minimax

Minimax explores possible game states and selects an optimal move by assuming that both players play optimally.

### 2. Alpha-Beta Pruning

Alpha-Beta Pruning improves Minimax by eliminating branches that do not affect the final decision.

### 3. Heuristic Alpha-Beta Search

Heuristic Alpha-Beta Search uses a depth limit and an evaluation function to estimate the quality of non-terminal game states.

### 4. Monte Carlo Tree Search

Monte Carlo Tree Search uses repeated simulations to estimate promising moves. It consists of four stages:

- Selection
- Expansion
- Simulation
- Backpropagation

## Game Representation

- The game board consists of nine positions.
- X represents the maximizing player.
- O represents the minimizing player.
- Empty positions are represented using a hyphen.

## Utility Function

| Game Result | Utility |
|---|---:|
| X wins | +100 |
| O wins | -100 |
| Draw | 0 |

## Algorithm Comparison

| Algorithm | Approach |
|---|---|
| Minimax | Complete game tree search |
| Alpha-Beta | Search with branch pruning |
| Heuristic Alpha-Beta | Depth-limited heuristic search |
| MCTS | Simulation-based search |

## Test Cases

The algorithms are evaluated using different board configurations, including:

- Immediate winning moves.
- Blocking opponent winning moves.
- Selecting valid moves.
- Comparing algorithm execution times.

Monte Carlo Tree Search is stochastic, and its results may vary depending on the number of simulations.

## Tools Used

- Python
- Google Colab
- Math
- Random
- Time

## Files

- `adversarial_search.ipynb` – Algorithm implementations and test cases.

## Conclusion

The implementation demonstrates different approaches to decision-making in competitive environments. Alpha-Beta Pruning reduces unnecessary exploration, while heuristic search and Monte Carlo Tree Search provide alternative approaches to game-tree exploration.
