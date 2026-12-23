# Image Classification — A Deep Learning Exploration

## Objective

To understand how neural networks learn visual representations and classify images through implementation, experimentation, and research.

## Learning Objectives

- Understand digital image representation.
- Explore image preprocessing techniques.
- Implement baseline neural network architectures.
- Understand convolutional neural networks.
- Investigate learned features and representations.
- Compare architectures and training strategies.
- Analyse model performance and limitations.

## Technologies

- Python
- PyTorch
- Torchvision
- NumPy
- Matplotlib
- scikit-learn
- Jupyter Notebook
- Conda

## Research and Methodology

This project follows an experimental approach involving theoretical exploration, implementation, hypothesis testing, and analysis of results.


## Dataset

MNIST Handwritten Digit Dataset

- Total samples: 70,000
- Image dimensions: 28 × 28
- Features per image: 784
- Number of classes: 10

## Current Progress

- [x] Dataset acquisition and storage
- [x] Basic exploratory data analysis
- [x] Image visualization
- [x] Class prototype generation
- [x] Nearest Centroid Classifier implementation
- [x] Visual analysis of misclassified samples
- [x] Distance metric comparison
- [x] Confusion matrix and class-wise error analysis
- [ ] Multiple prototypes per class
- [ ] Dimensionality reduction experiments
- [ ] Neural network implementation from scratch
- [ ] Multilayer Perceptron
- [ ] Convolutional Neural Network
- [ ] Comparative model evaluation

## Experimental Results

| Model | Distance/Similarity Metric | Accuracy |
|---|---|---:|
| Nearest Centroid | Euclidean Distance | 82.1% |
| Nearest Centroid | Cosine Similarity | ~82.2% |
| Nearest Centroid | Manhattan Distance | 67.67% |
| Linear Classifier | LR = 1.0 | 90.93% |
| Multilayer Perceptron | — | Pending |
| Convolutional Neural Network | — | Pending |

## Project Structure

- `notebooks/` — Exploration and experimental implementations
- `research/` — Learning notes and research questions
- `results/` — Experimental results and observations
- `src/` — Reusable implementations
- `data/` — Datasets
- `checkpoints/` — Saved model parameters

## Project Status

Under active development as a learning-oriented experimental project.