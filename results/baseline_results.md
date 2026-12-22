# Experiment 001 — Nearest Centroid Classification

## Objective

Establish a baseline for handwritten digit classification without using neural networks.

## Experimental Configuration

- Dataset: MNIST
- Input dimensions: 784
- Number of classes: 10
- Training samples: 60000
- Testing samples: 10000
- Random seed: TBD
- Normalization: TBD
- Distance metric: Euclidian
- Prototypes per class: 1

## Methodology

1. Generate a representative centroid for each digit class by calculating the pixel-wise mean.
2. Calculate the distance between each test image and the class centroids.
3. Assign the class corresponding to the nearest centroid.
4. Compare predicted labels with actual labels.

## Results

| Metric | Value |
|---|---:|
| Accuracy | 82.1% |
| Error rate | 17.9% |

## Limitations

- A single centroid may not represent all handwriting styles within a class.
- Pixel-based distances may be sensitive to image translation and rotation.
- Averaging images may remove important distinguishing features.
- The classifier does not learn complex feature representations.

## Future Experiments

- Compare alternative distance metrics.
- Generate a confusion matrix.
- Analyze incorrectly classified samples.
- Investigate multiple centroids per class.
- Compare performance with dimensionality reduction.
- Establish comparisons with neural network architectures.

---

# Experiment 002 — Effect of Distance Metrics

## Research Question

How does the choice of distance or similarity
measure affect the performance of a nearest
centroid classifier on MNIST?

## Experimental Configuration

- Dataset: MNIST
- Input dimensions: 784
- Prototypes per class: 1
- Classifier: Nearest Centroid
- Independent variable: Distance/similarity metric
- Dependent variable: Classification accuracy

## Metrics Investigated

- Euclidean distance
- Manhattan distance
- Cosine similarity

## Methodology

1. Generate class centroids using training images.
2. Evaluate test images using each metric.
3. Assign the closest or most similar class.
4. Calculate classification accuracy.
5. Compare performance against the baseline.
6. Visualize incorrectly classified samples.

## Results

| Metric | Accuracy | Error Rate |
|---|---:|---:|
| Euclidean | 82.1% | 17.9% |
| Cosine | TBD | TBD |
| Manhattan | TBD | TBD |

## Observations

- Cosine similarity marginally outperformed
  Euclidean distance.
- Manhattan distance performed substantially
  worse than the original baseline.
- The choice of metric influences classification
  performance even when class prototypes remain
  unchanged.

## Error Analysis

Incorrectly classified test images were
identified and visualized to investigate
the limitations of centroid-based classification.

Further class-wise analysis is required to
identify systematic misclassification patterns.

## Conclusion

The choice of distance metric affects the
performance of pixel-based classification.
Further experiments are required to explain
the observed differences between metrics.

## Future Experiments

- Confusion matrix analysis
- Class-wise accuracy
- Comparison of misclassification patterns
- Effect of normalization
- Multiple centroids per class
- Dimensionality reduction