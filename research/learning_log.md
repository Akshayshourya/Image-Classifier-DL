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

## Session 03 — Linear Classification and Optimization

**Date:** 22–23 December 2026

### Concepts Explored

- Linear classifiers
- Weight matrices and bias vectors
- Linear transformation of input features into class scores
- Softmax function and probability distributions
- Classification loss functions
  - Softmax cross-entropy loss (log loss)
  - SVM hinge loss
- Gradient descent
- Learning rate and its influence on optimization
- Partial derivatives and the chain rule
- Gradient computation with respect to weights and biases
- Interpretation of learned weight representations

### Programming Concepts Learned

- Vectorized implementation of linear classifiers using NumPy
- Matrix multiplication in forward propagation
- Handling matrix dimensions during gradient computation
- Aggregation of gradients across training samples
- Implementation of an iterative training loop
- Updating weights and biases using computed gradients
- Visualization of learned weight vectors as images
- Plotting and analysing training performance

### Practical Work Completed

- Studied the mathematical foundations of linear classification.
- Explored the mathematical formulation of log loss and SVM loss.
- Derived gradients required for parameter optimization.
- Implemented a linear classifier from scratch.
- Conducted experiments using different learning rates.
- Visualized learned weight vectors as 28 × 28 images.
- Analysed training behaviour through graphical representations.
- Compared classification performance across learning rates.

### Experimental Results

| Learning Rate | Recorded Accuracy |
|---:|---:|
| 0.001 | 44.48% |
| 0.01 | 78.93% |
| 0.1 | 87.11% |
| 0.5 | 90.17% |
| 1.0 | 90.93% |
| 5.0 | 86.04% |

### Important Observations

- Classification accuracy does not increase indefinitely with the learning rate.
- Very small learning rates produced considerably lower accuracy within the experimental training duration.
- Accuracy progressively improved as the learning rate increased from 0.001 to 1.0.
- A learning rate of 1.0 produced the highest recorded accuracy among the tested configurations.
- Increasing the learning rate further to 5.0 resulted in a decline in accuracy.
- Learned weight representations were visualized to investigate the effect of learning rate on the parameters learned by the classifier.

### Hypotheses

- Smaller learning rates may require more training iterations to converge.
- Excessively large learning rates may cause parameter updates to overshoot regions of lower loss.
- Different learning rates may influence both the convergence behaviour and the learned weight representations.

### Questions for Future Exploration

- Can smaller learning rates achieve comparable accuracy when trained for more iterations?
- Does a learning rate of 5.0 cause oscillations in the loss function?
- Would learning rates between 0.5 and 5.0 produce better results?
- How does learning rate affect the visual structure of learned weights?
- Can adaptive learning rates improve convergence?