# Bayesian Network – Burglary Earthquake Alarm System

## Problem Statement

Explore tools for modelling, problem representation and inferencing using Bayesian Networks and implement a suitable example.

## Objective

To implement a Bayesian Network that calculates the probability of burglary based on uncertain evidence using probabilistic inference.

## Introduction

A Bayesian Network is a probabilistic graphical model that represents random variables and their conditional dependencies using a Directed Acyclic Graph (DAG).

## Problem Description

A house alarm may be activated due to a burglary or an earthquake. When the alarm rings, two neighbours, John and Mary, may call the homeowner.

The network calculates the probability of burglary based on observed evidence.

## Tools Used

- Python
- Google Colab
- pgmpy
- NetworkX
- Matplotlib

## Network Variables

| Variable | Description |
|---|---|
| Burglary | Whether a burglary occurred |
| Earthquake | Whether an earthquake occurred |
| Alarm | Whether the alarm was activated |
| JohnCalls | Whether John called |
| MaryCalls | Whether Mary called |

## Network Structure

- Burglary → Alarm
- Earthquake → Alarm
- Alarm → JohnCalls
- Alarm → MaryCalls

The network consists of five nodes and four directed edges.

## Mathematical Representation

The joint probability distribution is represented as:

P(B,E,A,J,M) = P(B) P(E) P(A|B,E) P(J|A) P(M|A)

## Methodology

1. Construct the Bayesian Network using pgmpy.
2. Define the conditional probability distributions.
3. Validate the model.
4. Visualize the network.
5. Perform probabilistic inference using Variable Elimination.
6. Accept user-provided evidence.
7. Calculate the posterior probability of burglary.
8. Validate the results using test cases.

## Conditional Probability Table

| Burglary | Earthquake | P(Alarm = True) |
|---|---|---:|
| True | True | 0.95 |
| True | False | 0.94 |
| False | True | 0.29 |
| False | False | 0.001 |

## Expected Inference Results

| Evidence | Probability of Burglary |
|---|---:|
| No evidence | 0.10% |
| Alarm activated | 37.35% |
| Both John and Mary call | 28.42% |

## Inference Algorithm

Variable Elimination is an exact probabilistic inference algorithm that calculates posterior probabilities by eliminating hidden variables through marginalization.

## Other Bayesian Network Tools

| Tool | Purpose |
|---|---|
| pgmpy | Bayesian Network modelling and inference |
| pyAgrum | Probabilistic graphical models |
| GeNIe | Graphical Bayesian Network modelling |
| Netica | Bayesian modelling and decision analysis |
| bnlearn | Bayesian Network learning and inference |

The practical implementation uses pgmpy in Google Colab.

## Test Cases

- Validate the Bayesian Network structure.
- Verify the number of nodes and edges.
- Verify probability normalization.
- Compare posterior probabilities with expected values.

## Files

- `bayesian_network.ipynb` – Bayesian Network implementation.
- `bayesian_network.png` – Network visualization.

## Limitations

The implementation uses predefined textbook probabilities rather than real-world burglary or earthquake statistics.

## Conclusion

The Bayesian Network demonstrates probabilistic reasoning under uncertainty. The probability of burglary is updated based on observed evidence using conditional probability distributions and Variable Elimination.
