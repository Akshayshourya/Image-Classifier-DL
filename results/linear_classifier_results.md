# Experiment 003 — Linear Classification and Learning Rate Analysis

## Objective

Investigate the effectiveness of a trainable linear classifier for handwritten digit classification and evaluate the influence of learning rate on classification performance and learned weight representations.

## Experimental Configuration

- Dataset: MNIST
- Input dimensions: 784
- Number of classes: 10
- Architecture: Single-layer linear classifier
- Weight matrix dimensions: 784 × 10
- Bias vector dimensions: 1 × 10
- Learning rates: 0.1, 0.5, 1.0
- Independent variable: Learning rate
- Evaluation metric: Classification accuracy

## Methodology

1. Initialize the classifier's weights and biases.
2. Compute class scores through forward propagation.
3. Calculate classification loss.
4. Compute gradients with respect to trainable parameters.
5. Update weights and biases through gradient descent.
6. Repeat the optimization process for different learning rates.
7. Record classification accuracy throughout training.
8. Reshape learned weight vectors into 28 × 28 matrices for visualization.
9. Compare training behaviour and learned representations.

## Experimental Results

| Learning Rate | Accuracy | Error Rate |
|---:|---:|---:|
| 0.001 | 44.48% | 55.52% |
| 0.01 | 78.93% | 21.07% |
| 0.1 | 87.11% | 12.89% |
| 0.5 | 90.17% | 9.83% |
| 1.0 | 90.93% | 9.07% |
| 5.0 | 86.04% | 13.96% |

## Findings and Analysis

Six learning rates spanning multiple orders of magnitude were investigated to evaluate their influence on linear classification performance.

Increasing the learning rate from 0.001 to 1.0 improved classification accuracy by 46.45 percentage points. However, increasing it further to 5.0 resulted in a decline of 4.53 percentage points.

The results indicate a non-monotonic relationship between learning rate and recorded classification accuracy within the tested configurations.

The highest recorded accuracy of 90.93% was achieved using a learning rate of 1.0.

## Limitations

- Only six discrete learning rates were investigated.
- The globally optimal learning rate has not been established.
- Lower accuracy at smaller learning rates may be influenced by insufficient training iterations.
- Additional loss curve analysis is required to determine whether larger learning rates cause optimization instability.
- Repeated experiments with different initializations are required to assess result consistency.

## Conclusion

The experiment demonstrated the importance of learning rate selection in gradient-based optimization. Both excessively small and comparatively large learning rates produced lower recorded accuracy than intermediate configurations under the tested experimental conditions.

Further investigation is required to distinguish the effects of convergence speed, training duration and optimization stability.