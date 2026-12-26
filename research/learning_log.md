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
| ------------: | ----------------: |
|         0.001 |            44.48% |
|          0.01 |            78.93% |
|           0.1 |            87.11% |
|           0.5 |            90.17% |
|           1.0 |            90.93% |
|           5.0 |            86.04% |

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

## Session 04 — Multilayer Perceptron and Weight Initialization

**Date:** 24–26 December 2026

### Concepts Explored

- Multilayer perceptron (MLP)
- Hidden layers and hidden representations
- Nonlinear activation functions
- Rectified Linear Unit (ReLU)
- Forward propagation through multiple layers
- Backpropagation through multiple computational paths
- Application of the chain rule in neural networks
- Gradient computation for hidden and output layers
- Vectorized representation of gradient equations
- Weight initialization strategies
- Xavier (Glorot) initialization
- He (Kaiming) initialization
- Variance propagation during forward and backward passes
- Influence of network depth on optimization

### Programming Concepts Learned

- Implementation of multilayer neural networks using NumPy
- Management of weight matrices across multiple layers
- Vectorized forward and backward propagation
- Element-wise multiplication of gradients
- Initialization of weight matrices using fan-in and fan-out
- Visualization of hidden-layer weight vectors
- Tracking loss and accuracy across training epochs

### Practical Work Completed

- Studied and derived the mathematical foundations of a multilayer perceptron.
- Derived gradients for hidden-layer and output-layer parameters.
- Implemented a multilayer perceptron from scratch.
- Implemented Xavier weight initialization.
- Studied the mathematical intuition behind Xavier and He initialization.
- Evaluated the MLP across six different learning rates.
- Visualized learned weight representations.
- Generated accuracy-versus-epoch plots.
- Generated loss-versus-epoch plots.
- Compared classification performance with the previously implemented linear classifier.

### Network Architecture

- Input layer: 784 features
- Hidden layer: 128 neurons
- Hidden activation: ReLU
- Output layer: 10 neurons
- Weight initialization: Xavier
- Total trainable parameters: 101,770

### Experimental Results

| Learning Rate | Recorded Accuracy |
| ------------: | ----------------: |
|         0.001 |            18.81% |
|          0.01 |            68.82% |
|           0.1 |            88.83% |
|           0.5 |            92.56% |
|           1.0 |            93.69% |
|           5.0 |            11.35% |

### Important Observations

- Hidden layers combined with nonlinear activation functions allow neural networks to represent nonlinear decision boundaries.
- Gradients of hidden-layer parameters depend on multiple downstream computational paths.
- Weight initialization influences the propagation of activation and gradient variance.
- A learning rate of 1.0 produced the highest recorded accuracy among the tested configurations.
- The MLP exhibited a considerably larger decline in accuracy at a learning rate of 5.0 than the linear classifier.
- Increasing model complexity does not guarantee improved performance under every optimization configuration.
- The highest recorded MLP accuracy exceeded that of the linear classifier by 2.76 percentage points.

### Hypotheses

- The additional trainable layer may make optimization more sensitive to large learning rates.
- Smaller learning rates may require additional training epochs to achieve comparable performance.
- He initialization may provide better variance preservation when using ReLU activation functions.
- Hidden-layer representations may capture useful combinations of pixel-level features that cannot be represented by a single linear transformation.

These hypotheses require further experimental verification.

### Questions for Future Exploration

- How does He initialization compare with Xavier initialization under identical training conditions?
- How does activation variance change across layers during forward propagation?
- How does gradient variance change during backpropagation?
- Why does the MLP perform poorly at a learning rate of 5.0?
- How does the number of hidden neurons affect classification performance?
- What features are represented by individual hidden neurons?
- How does adding additional hidden layers affect optimization and generalization?
- How can convolutional layers exploit spatial relationships between pixels?