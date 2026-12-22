# Micrograd — Understanding Neural Networks from First Principles

**A tiny automatic differentiation engine and neural network library built from scratch in Python.**

Inspired by [Andrej Karpathy's Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html), this project explores the inner workings of neural networks by implementing the fundamental mechanisms behind automatic differentiation, backpropagation, and gradient-based optimization.

Rather than treating neural networks as black boxes, the goal was to understand how mathematical operations connect, how gradients flow through computational graphs, and how a network learns from data.

---

## Overview

At its core, Micrograd implements a scalar-valued autograd engine.

Every mathematical operation creates a computational graph that records how values depend on one another. Using reverse-mode automatic differentiation, the engine calculates gradients by applying the chain rule and propagating derivatives backward through the graph.

These gradients are then used to train a small neural network through gradient descent.

## Core Concepts

| Concept | Implementation |
|---|---|
| Computational Graphs | Tracks dependencies between mathematical operations |
| Automatic Differentiation | Computes derivatives automatically |
| Backpropagation | Propagates gradients through the graph |
| Chain Rule | Calculates derivatives of composed functions |
| Neurons & Layers | Builds neural network components |
| Multi-Layer Perceptron | Combines layers into a trainable network |
| Gradient Descent | Updates parameters to minimize loss |

## Architecture

The implementation is built around a few fundamental components:

**1. Value**

The core building block of the autograd engine. Each Value object stores:
- Numerical data
- Gradient
- Previous nodes in the computational graph
- The operation that produced the value
- A backward function for gradient propagation

**2. Computational Graph**

Mathematical operations construct a directed acyclic graph (DAG), allowing the engine to track dependencies between values.

**3. Backpropagation**

Starting from the output, gradients are propagated backward through the graph using the chain rule.

**4. Neural Network**

The autograd engine is used to construct:
- Neurons
- Layers
- Multi-Layer Perceptrons (MLPs)

**5. Training**

The network learns through forward passes, loss calculation, backward passes, and gradient-based parameter updates.

## Tech Stack

- **Language:** Python
- **Environment:** VS Code / Jupyter Notebook
- **Visualization:** Graphviz

## Project Structure

```text
micrograd/
│
├── micrograd.py       # Automatic differentiation engine
├── README.md          # Project documentation
└── .gitignore
```

## Getting Started

### Clone the repository

```bash
git clone https://github.com/diyonixdev/micrograd.git
cd micrograd
```

### Install dependencies

```bash
pip install graphviz
```

For computational graph visualization, install the Graphviz system application separately:

https://graphviz.org/download/

### Run

```bash
python micrograd.py
```

*Note: If your implementation uses a Jupyter Notebook for training or experimentation, open it in VS Code or Jupyter Notebook.*

## What I Learned

Building Micrograd helped me develop a deeper understanding of:

- How computational graphs represent mathematical expressions.
- How derivatives are calculated using the chain rule.
- How reverse-mode automatic differentiation works.
- How backpropagation enables neural networks to learn.
- How neurons and layers combine to form an MLP.
- How gradient descent optimizes network parameters.

The biggest takeaway was understanding what actually happens behind a neural network's learning process instead of relying entirely on high-level deep learning libraries.

## Learning Resources

This project was inspired by:

- [Andrej Karpathy — Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html)
- [Original Micrograd Repository](https://github.com/karpathy/micrograd)

---

**Built as part of my journey into Deep Learning and understanding neural networks from first principles.**


