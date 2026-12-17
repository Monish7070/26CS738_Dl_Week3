# Lab 03 – Perceptron Learning and Framework Analysis

## 1. Student Information

- **Name:** Monish Kumar T K
- **Roll Number:** CB.SC.P2CSE26036
- **Course Code:** 26CS738 – Deep Learning
- **Lab Number:** 03

## 2. Overview

The objective of this laboratory exercise was to understand how a classical Perceptron learns to classify data and how its implementation behaves across different deep learning frameworks.

The same Perceptron learning principle was implemented using Scikit-learn, TensorFlow/Keras, and PyTorch. Various experiments were conducted to study classification performance, decision boundaries, convergence, and the limitations of linear classification.

## 3. Implementation and Experiments

### Experiment 1: Perceptron Across Frameworks

- Developed binary classification models using all three frameworks.
- Used a common synthetic dataset containing two input features.
- Applied the mistake-based weight and bias correction rule.
- Evaluated the models using accuracy, precision, recall, and F1-score.
- Compared the learned parameters and predictions.

### Experiment 2: Understanding Decision Boundaries

- Generated graphical representations of the classification boundaries.
- Examined how different starting weights affect the final model.
- Tested multiple learning rates and training limits.
- Compared sequential, reversed, and randomized sample orders.
- Investigated the influence of standardisation on feature values.

### Experiment 3: XOR Classification

- Created a four-point XOR dataset.
- Evaluated the ability of a single-layer Perceptron to classify XOR.
- Compared predictions from the three frameworks.
- Explored the impact of different learning rates and training durations.
- Introduced the interaction feature (x_1x_2) to obtain a linearly separable representation.

### Experiment 4: Robustness and Convergence

The Perceptron was evaluated under different dataset conditions:

- Clearly separated classes.
- Classes with a narrow separation margin.
- Overlapping and noisy observations.
- Features having different numerical scales.
- Unequal class distributions.

The experiments examined how these conditions influenced model accuracy and convergence.

### Experiment 5: Multiclass Classification

- Extended binary classification using the One-vs-Rest approach.
- Used a winner-takes-all strategy to select the predicted class.
- Compared the multiclass results across the three frameworks.

### Experiment 6: Reproducibility

- Used consistent experimental settings for framework comparison.
- Examined the effects of initialisation and sample ordering.
- Repeated experiments to check whether the results remained consistent.

## 4. Framework Comparison

| Framework        | Implementation    |
| ---------------- | ----------------- |
| Scikit-learn     | `Perceptron`      |
| TensorFlow/Keras | `Dense`           |
| PyTorch          | `torch.nn.Linear` |

All three implementations followed the classical Perceptron learning principle.

To maintain consistency, the TensorFlow and PyTorch parameters were explicitly initialised instead of relying on their default random initialisation. Sample ordering, learning rates, and training limits were also controlled.

For the custom implementations, weights and bias were updated manually whenever a sample was incorrectly classified. Scikit-learn used its built-in Perceptron implementation.

Under the matched experimental conditions, the binary implementations produced identical learned parameters and predictions. The multiclass comparison also produced matching confusion matrices and an accuracy of 0.90.

## 5. Results and Key Findings

### Decision Boundary Analysis

Different initial parameters and sample orders could produce different decision boundaries. However, these boundaries could still classify the test observations correctly when the dataset was linearly separable.

### Learning Rate and Epochs

Changing the learning rate affected the magnitude of the learned parameters. Increasing the epoch limit did not overcome the limitations of a linear classifier on overlapping or nonlinearly separable datasets.

### XOR Experiment

The XOR dataset achieved 50% accuracy with a single-layer Perceptron across the tested learning rates and epoch limits. This occurs because the positive and negative classes cannot be divided by a single straight line.

Adding the interaction feature (x_1x_2) provided an additional dimension that allowed the XOR observations to be separated.

### Feature Scaling

Standardisation reduced the number of training passes from 5 to 2 for the unequal-scale dataset while maintaining 100% test accuracy.

For the small-margin dataset, test accuracy improved from 0.975 to 1.00. However, on noisy data, standardisation reduced accuracy from 0.80 to 0.725.

### Noise and Class Imbalance

The experiments showed that noise and overlapping classes make classification more difficult.

In the noisy and imbalanced experiment, accuracy was approximately 0.825, which was lower than the 0.90 majority-class baseline. Minority-class performance was also weak:

- Precision: 0.286
- Recall: 0.50
- F1-score: 0.364

The test set contained only four minority-class observations.

### Convergence

The clearly separated, small-margin, and unequal-scale datasets converged under the tested settings. XOR, noisy, and imbalanced datasets reached the specified training limit without eliminating all classification errors.

## 6. Summary of Experimental Results

| Experiment                   | Main Result                                      |
| ---------------------------- | ------------------------------------------------ |
| Binary classification        | 100% test accuracy                               |
| XOR classification           | 50% accuracy                                     |
| XOR with interaction feature | Linearly separable                               |
| Unequal-scale data           | Passes reduced from 5 to 2 after standardisation |
| Small-margin data            | Accuracy improved to 1.00                        |
| Noisy data                   | Standardisation reduced accuracy to 0.725        |
| Multiclass classification    | 0.90 accuracy                                    |

## 7. Limitations

- Experiments were conducted using synthetic datasets rather than real-world datasets.
- The test datasets were relatively small.
- Only one random seed was used for the primary experiments.
- Results may vary with different datasets, initial parameters, and experimental configurations.
- A single-layer Perceptron cannot learn nonlinear decision boundaries without an appropriate feature transformation.

## 8. Conclusion

The experiments demonstrated the working principles of the Perceptron algorithm and its implementation in three different frameworks. They also showed that consistent initialisation and training configurations are important when comparing implementations.

The XOR experiment highlighted the limitation of linear decision boundaries, while feature scaling, noise, and class imbalance demonstrated how dataset characteristics influence learning and classification performance.

Overall, the laboratory provided practical understanding of Perceptron training, framework differences, convergence behaviour, and the need for more advanced models when solving nonlinear classification problems.

## 9. Responsible Use of AI Tools

AI-based coding assistance was used as a learning aid to clarify implementation steps, understand mathematical operations, troubleshoot errors, and compare the behaviour of the three frameworks.

The generated explanations and code were reviewed and tested as part of the laboratory work. The student is responsible for understanding the algorithms, experimental settings, and reported results.

## 10. Student Declaration

I declare that I have reviewed and executed the submitted notebook and understand the implementation, mathematical concepts, experimental observations, and conclusions presented in this laboratory exercise. I am prepared to explain the work during evaluation.
