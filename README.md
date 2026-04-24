# Learning Stable Robotic Skills on Riemannian Manifolds

## Overview

This project studies learning and generalization of robotic trajectories that lie on non-Euclidean spaces, particularly unit quaternions representing orientation. Standard Euclidean learning methods are not suitable for such data as they can violate inherent geometric constraints.

We implement and analyze methods that operate on Riemannian manifolds to ensure geometric consistency while enabling learning from demonstrations.

## Methods

The following approaches are implemented and evaluated:

- **SDS-RM (GMM/GMR-based):**  
  Learns stable dynamical systems on the unit quaternion manifold. It accurately reproduces demonstrated trajectories but has limited ability to generalize to new goals.

- **TP-GPT (Original):**  
  Learns a transport map between source and target tasks using affine and nonlinear transformations. Position generalizes well, but orientation is derived from the Jacobian and does not generalize independently.

- **TP-GPT (Modified):**  
  Extends the original formulation by explicitly learning orientation in tangent space, enabling improved generalization under changes in target orientation.

## Geometric Framework

Learning is performed using Riemannian geometry tools:

- Tangent space representation for local linearization  
- Logarithmic map to project manifold data to tangent space  
- Exponential map to reconstruct data back on the manifold  

This allows the use of standard learning methods while preserving geometric constraints.

## Dataset

Experiments are conducted on the Riemannian LASA dataset:

https://gitlab.com/geometry-aware/riemannianlasa-dataset

## Results Summary

- SDS-RM achieves accurate reproduction of demonstrated trajectories.
- TP-GPT successfully generalizes position across tasks.
- Orientation derived from the Jacobian fails under independent target changes.
- The modified TP-GPT improves orientation generalization by learning it explicitly.

## Code Structure
