# Learning Journal

## Session 01 — Image Representation and Baseline Classification

**Date:** 20–21 December 2026

### Concepts Explored

- RGB colour representation
- HSV colour representation
- Singular Value Decomposition (SVD)
- Images as numerical matrices and vectors
- Pixel intensity
- Class prototypes and centroids
- Nearest centroid classification

### Programming Concepts Learned

- NumPy array shapes and dimensions
- Boolean masking
- NumPy broadcasting
- Array reshaping and flattening
- Vertical stacking using `np.vstack()`
- Array preallocation
- Dataset persistence using `np.savez()` and `np.load()`
- Matplotlib image visualization and subplots
- Relative file paths
- Jupyter kernel isolation

### Practical Work Completed

- Loaded and stored the MNIST dataset.
- Performed basic exploratory data analysis.
- Visualized handwritten digit samples.
- Generated representative prototype images for each digit class using pixel-wise averaging.
- Implemented a nearest centroid classifier.
- Calculated classification accuracy.

### Results

Nearest Centroid Classifier accuracy: **82.1%**

### Important Observations

- Images can be represented as high-dimensional numerical vectors.
- Classification is possible without neural networks.
- Class averages can act as representative prototypes.
- Incorrect array shapes can cause unintended broadcasting.
- A simple baseline provides a reference for evaluating more complex models.

### Questions for Future Exploration

- Why does the nearest centroid classifier misclassify certain digits?
- Which digit classes are most frequently confused?
- Would multiple prototypes per class improve accuracy?
- How would different distance metrics affect classification?
- Can dimensionality reduction improve classification performance?
- How do neural networks overcome the limitations of centroid-based classification?