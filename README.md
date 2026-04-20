# ML Math Labs

Hands-on implementations of the mathematics behind machine learning and deep learning. Each lab is a self-contained Jupyter notebook that builds a concept from scratch using NumPy, then compares with PyTorch.

## What's inside

| Lab | Topic | Key Concepts |
|-----|-------|--------------|
| 01 | [Vectors, Dot Products, Norms](lab01_vectors/lab01.ipynb) | Vector operations, cosine similarity, L1/L2/L∞ norms |
| 02 | [Matrices as Transformations](lab02_matrices/lab02.ipynb) | Matrix × vector, transpose, inverse, determinant |
| 03 | [Eigenvalues and SVD](lab03_eigen_svd/lab03.ipynb) | Diagonalization, SVD, low-rank approximation, image compression |
| 04 | [Gradient Descent](lab04_gradient_descent/lab04.ipynb) | Numerical gradients, gradient descent, linear regression |
| 05 | [Mini Autograd Engine](lab05_autograd/lab05.ipynb) | Build your own PyTorch-style autograd from scratch |
| 06 | [Neural Network from NumPy](lab06_neural_net/lab06.ipynb) | Forward + backward pass, cross-entropy, classification |
| 07 | [Attention Mechanism](lab07_attention/lab07.ipynb) | Scaled dot-product attention, multi-head attention, causal masking |
| 08 | [Mini Language Model](lab08_mini_llm/lab08.ipynb) | Tiny GPT from scratch, character-level generation |

## Prerequisites

- Python 3.8+
- Jupyter Notebook or JupyterLab (or VS Code with Jupyter extension)
- Basic Python knowledge (loops, functions, classes)

## Installation

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/ml-math-labs.git
cd ml-math-labs

# Install dependencies
pip install -r requirements.txt

# Start Jupyter
jupyter notebook
```

Then open any `labNN/labNN.ipynb` file and run the cells.

## How to use these labs

1. Run cells in order
2. Read the comments carefully — they explain what's happening
3. Modify values and re-run — experimentation is where learning happens
4. Attempt the exercises before looking at solutions
5. Break things on purpose — that teaches the most

## Learning progression

The labs are designed to build on each other:

- Labs 1–3: Linear algebra foundations
- Lab 4: Optimization (how models learn)
- Lab 5: Autograd (automatic differentiation)
- Lab 6: Full neural network training
- Lab 7: The attention mechanism
- Lab 8: Everything together — a mini language model

By Lab 8, you have a working character-level transformer trained from scratch.

## License

MIT — use freely.
