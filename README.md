# Micrograd — Neural Networks from Scratch

A minimal implementation of a scalar-valued automatic differentiation engine and a small neural network library, inspired by [Andrej Karpathy's Micrograd](https://github.com/karpathy/micrograd).

This project explores how neural networks work internally by implementing the core concepts behind automatic differentiation, backpropagation, and gradient-based learning using Python.

## 🧠 What is Micrograd?

Micrograd is a tiny autograd engine that performs automatic differentiation on scalar-valued expressions.

It builds a computational graph that tracks mathematical operations and calculates gradients using the chain rule and reverse-mode automatic differentiation.

## ✨ Features

- **Value Class:** Stores numerical values, gradients, and computational graph information.
- **Computational Graph:** Tracks relationships between mathematical operations.
- **Automatic Differentiation:** Computes derivatives automatically.
- **Backpropagation:** Propagates gradients backward through the computational graph.
- **Neural Network Components:** Implements neurons, layers, and a Multi-Layer Perceptron (MLP).
- **Gradient Descent:** Trains neural networks by updating weights and biases.

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- Graphviz (for computational graph visualization)

## 📂 Project Structure

```text
micrograd/
│
├── micrograd.py
├── README.md
└── .gitignore
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/diyonixdev/micrograd.git
```

### 2. Navigate to the project directory

```bash
cd micrograd
```

### 3. Install dependencies

```bash
pip install graphviz
```

For computational graph visualization, install the Graphviz system application as well:
https://graphviz.org/download/

### 4. Run the implementation

```bash
python micrograd.py
```

## 📚 Concepts Explored

Through this project, I explored:

1. Scalar-valued computational graphs.
2. Derivatives and the chain rule.
3. Reverse-mode automatic differentiation.
4. Backpropagation.
5. Neural network architecture.
6. Loss calculation and gradient descent.
7. Training a simple Multi-Layer Perceptron.

## 🎯 Learning Objective

The main objective was to understand the mathematical and computational foundations of neural networks rather than treating deep learning frameworks as black boxes.

Building this implementation helped me understand how gradients flow through a network and how parameters are optimized during training.

## 🙏 Acknowledgements

Inspired by **Andrej Karpathy's** excellent [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html) educational series and his original [Micrograd repository](https://github.com/karpathy/micrograd).

---

⭐ If you find this project useful, feel free to explore and learn from it!
