# Learning Journal

## Session 01 — Image Representation and Baseline Classification

**Date:** 20 December 2026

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

## Session 02 — Distance Metrics and Error Analysis

**Date:** 21 December 2026

### Concepts Explored

- Euclidean distance (L2 norm)
- Manhattan distance (L1 norm)
- Cosine similarity
- Vector magnitude and orientation
- Model error analysis
- Limitations of pixel-based classification

### Practical Work Completed

- Identified incorrectly classified test images.
- Visualized misclassified samples alongside their actual and predicted labels.
- Evaluated the nearest centroid classifier using three different distance/similarity measures.
- Compared classification accuracies against the original baseline.

### Important Observations

- Changing the distance metric can significantly affect classification performance without changing the classifier architecture.
- Cosine similarity produced a marginal improvement over Euclidean distance.
- Manhattan distance produced a substantial reduction in accuracy.
- Overall accuracy alone does not explain why a classifier makes incorrect predictions.

### Hypotheses

- Cosine similarity may be less sensitive to differences in overall pixel intensity.
- Manhattan distance may interact differently with sparse pixel representations and averaged class prototypes.
- A single centroid may not adequately represent different handwriting styles.

These hypotheses require further experimental verification.

### Questions for Future Exploration

- Why did Manhattan distance perform significantly worse?
- Which digit pairs are most frequently confused?
- Do different distance metrics misclassify the same images?
- How does image normalization affect each metric?
- Can multiple centroids represent handwriting variations more effectively?
- Can dimensionality reduction improve classification?