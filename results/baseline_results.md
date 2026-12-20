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