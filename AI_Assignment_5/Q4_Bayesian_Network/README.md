# Bayesian Network – Burglary Earthquake Alarm System

## Problem Statement

Explore Bayesian Network tools for probabilistic
modelling, knowledge representation and inference
through a practical implementation.

## Objective

To develop a Bayesian Network that determines the
probability of burglary based on observed evidence.

## Introduction

A Bayesian Network is a probabilistic graphical model
that represents random variables and their conditional
dependencies using a Directed Acyclic Graph (DAG).

## Problem Description

A house alarm can be activated by a burglary or an
earthquake. When the alarm rings, two neighbours,
John and Mary, may call the homeowner.

The system estimates the probability of burglary
based on the available evidence.

## Tools and Technologies

- Python
- Google Colab
- pgmpy
- NetworkX
- Matplotlib

## Network Variables

| Variable | Description |
|---|---|
| Burglary | Occurrence of burglary |
| Earthquake | Occurrence of earthquake |
| Alarm | Activation of the alarm |
| JohnCalls | Whether John calls |
| MaryCalls | Whether Mary calls |

## Network Structure

- Burglary → Alarm
- Earthquake → Alarm
- Alarm → JohnCalls
- Alarm → MaryCalls

The network consists of five nodes and four
directed edges.

## Mathematical Representation

P(B,E,A,J,M) = P(B) P(E) P(A|B,E) P(J|A) P(M|A)

## Methodology

1. Construct the Bayesian Network using pgmpy.
2. Define conditional probability distributions.
3. Validate the network structure and probabilities.
4. Visualize the network using Python.
5. Apply Variable Elimination for inference.
6. Collect evidence from the user.
7. Calculate the posterior probability of burglary.
8. Validate the results using test cases.

## Conditional Probability Table

| Burglary | Earthquake | P(Alarm = True) |
|---|---|---|
| True | True | 0.95 |
| True | False | 0.94 |
| False | True | 0.29 |
| False | False | 0.001 |

## Expected Inference Results

| Evidence | Probability of Burglary |
|---|---|
| No evidence | 0.10% |
| Alarm activated | 37.35% |
| Both John and Mary call | 28.42% |

## Inference Algorithm

Variable Elimination is an exact probabilistic
inference technique that calculates posterior
probabilities by marginalizing hidden variables.

## Other Bayesian Network Tools

| Tool | Purpose |
|---|---|
| pgmpy | Probabilistic modelling and inference |
| pyAgrum | Probabilistic graphical models |
| GeNIe | Graphical Bayesian Network modelling |
| Netica | Bayesian modelling and decision analysis |
| bnlearn | Bayesian Network learning and inference |

## Model Validation

- Verify the network structure.
- Validate conditional probability distributions.
- Check probability normalization.
- Compare inference results with expected values.

## Repository Files

- `bayesian_network.ipynb` - Python implementation
- `bayesian_network.png` - Network visualization

## Limitations

The model uses predefined textbook probabilities
rather than real-world statistical information.

## Conclusion

The project demonstrates probabilistic reasoning
under uncertainty using Bayesian Networks and
Variable Elimination. The probability of burglary
is updated according to the observed evidence.
