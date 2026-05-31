# Dimensionality Reduction

This repository contains a Jupyter notebook exploring common dimensionality
reduction techniques in Python. It focuses on reducing high-dimensional data
while preserving as much useful structure as possible for visualization,
compression, and machine learning workflows.

## Contents

- `notebooks/dimensionality_reduction.ipynb` - Main notebook covering:
  - Principal Component Analysis (PCA) from SVD
  - PCA with scikit-learn
  - Explained variance and choosing the number of dimensions
  - MNIST compression and reconstruction with PCA
  - Incremental PCA using memory-mapped arrays
  - Gaussian and sparse random projection
  - Locally Linear Embedding (LLE) on swiss roll data
- `datasets/` - Optional location for local datasets
- `models/` - Optional location for saved models or outputs

## Requirements

Install the core Python packages used by the notebook:

```bash
pip install numpy scipy scikit-learn matplotlib jupyter
```

The notebook downloads MNIST from OpenML through scikit-learn, so the first run
requires an internet connection.

## Usage

Start Jupyter from the project root:

```bash
jupyter notebook
```

Then open:

```text
notebooks/dimensionality_reduction.ipynb
```

Run the cells from top to bottom. Some cells create large temporary files, such
as `my_mnist.mmap`, for incremental PCA experiments. These generated files are
ignored by Git and can be recreated by rerunning the notebook.

## Notes

This project is intended as a hands-on learning notebook for dimensionality
reduction concepts and scikit-learn implementations. It is useful for comparing
how PCA, random projection, and manifold learning methods behave on synthetic
and real datasets.
