# Experiment 004 — Multilayer Perceptron with Xavier Initialization

## Objective

Investigate the classification performance of a multilayer perceptron implemented from scratch and analyse the influence of learning rate on optimization, learned weight representations and classification accuracy.

## Experimental Configuration

- Dataset: MNIST
- Input dimensions: 784
- Number of classes: 10
- Hidden layers: 1
- Hidden neurons: 128
- Hidden activation: ReLU
- Weight initialization: Xavier
- Learning rates: 0.001, 0.01, 0.1, 0.5, 1.0, 5.0
- Independent variable: Learning rate
- Evaluation metric: Classification accuracy
- Number of epochs: TBD
- Evaluation dataset: TBD
- Random seed: TBD

## Network Architecture

784 → 128 → 10

| Parameter | Dimensions | Parameter Count |
| --------- | ---------- | --------------: |
| W1        | 784 × 128  |         100,352 |
| b1        | 1 × 128    |             128 |
| W2        | 128 × 10   |           1,280 |
| b2        | 1 × 10     |              10 |
| Total     | —          |         101,770 |

## Methodology

1. Initialize the weight matrices using Xavier initialization.
2. Perform forward propagation through the hidden and output layers.
3. Compute classification loss.
4. Compute output-layer gradients.
5. Propagate gradients backward through the hidden layer using the chain rule.
6. Update trainable parameters using gradient descent.
7. Record classification accuracy and loss across training epochs.
8. Repeat the training process for different learning rates.
9. Visualize learned weight representations.
10. Compare the results with the previously implemented linear classifier.

## Experimental Results

| Learning Rate | Accuracy | Error Rate |
| ------------: | -------: | ---------: |
|         0.001 |   18.81% |     81.19% |
|          0.01 |   68.82% |     31.18% |
|           0.1 |   88.83% |     11.17% |
|           0.5 |   92.56% |      7.44% |
|           1.0 |   93.69% |      6.31% |
|           5.0 |   11.35% |     88.65% |

## Comparison with Linear Classification

| Learning Rate | Linear Classifier |    MLP |
| ------------: | ----------------: | -----: |
|         0.001 |            44.48% | 18.81% |
|          0.01 |            78.93% | 68.82% |
|           0.1 |            87.11% | 88.83% |
|           0.5 |            90.17% | 92.56% |
|           1.0 |            90.93% | 93.69% |
|           5.0 |            86.04% | 11.35% |

## Findings and Analysis

- The highest recorded classification accuracy was 93.69%, achieved using a learning rate of 1.0.
- The highest recorded MLP accuracy exceeded that of the linear classifier by 2.76 percentage points.
- The MLP outperformed the linear classifier at learning rates of 0.1, 0.5 and 1.0.
- At smaller learning rates, the MLP achieved lower recorded accuracy than the linear classifier.
- Increasing the learning rate from 1.0 to 5.0 resulted in an accuracy decline of 82.34 percentage points.
- The observed accuracy of 11.35% at a learning rate of 5.0 was close to the expected accuracy of uniform random guessing across ten classes.
- These results suggest that optimization configuration becomes particularly important when introducing additional trainable layers.

## Weight Representation Analysis

Learned weight vectors were visualized as images to investigate the representations learned by the hidden layer.

Unlike the linear classifier, where each output weight vector is directly associated with a digit class, hidden-layer weight vectors represent intermediate transformations of the input.

Further analysis is required to determine the functional roles of individual hidden neurons.

## Training Dynamics Analysis

Accuracy-versus-epoch and loss-versus-epoch plots were generated for different learning rates to investigate:

- Convergence behaviour
- Optimization speed
- Training stability
- Relationship between loss and classification accuracy

## Limitations

- Only one hidden-layer configuration was investigated.
- Only Xavier initialization was experimentally evaluated in this experiment.
- A controlled comparison with He initialization remains pending.
- Additional experiments are required to establish the causes of poor performance at large learning rates.
- Repeated experiments with different random seeds are required to evaluate consistency.
- Generalization performance must be assessed using unseen evaluation data.

## Conclusion

The experiment established a functional multilayer perceptron implemented from scratch and achieved a highest recorded accuracy of 93.69%.

The results demonstrate the potential of nonlinear neural network architectures to improve classification performance while highlighting their sensitivity to optimization configurations.

## Future Experiments

- Xavier versus He initialization
- Activation and gradient variance analysis
- Hidden-layer width comparison
- Network depth comparison
- Alternative activation functions
- Class-wise error analysis
- Hidden representation analysis
- Convolutional neural networks