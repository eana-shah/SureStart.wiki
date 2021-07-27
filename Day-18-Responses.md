## DAY 18 (7/23) - DATA OVERFITTING AND REGULARIZATION
Today I learned about overfitting and how it can be avoided in Deep Learning neural networks. A model with too little capacity cannot learn the problem, whereas a model with too much capacity can learn it too well and overfit the training dataset. Both cases result in a model that does not generalize well.
* **Underfit Model.** A model that fails to sufficiently learn the problem and performs poorly on a training dataset and does not perform well on a holdout sample.
* **Overfit Model.** A model that learns the training dataset too well, performing well on the training dataset but does not perform well on a hold out sample.
* **Good Fit Model.** A model that suitably learns the training dataset and generalizes well to the old out dataset.

There are two ways to approach an overfit model: 
1. Reduce overfitting by training the network on more examples.
2. Reduce overfitting by changing the complexity of the network.

To reduce the complexity of a neural network to reduce overfitting, there are two options: 
1. Change network complexity by changing the network structure (number of weights).
2. Change network complexity by changing the network parameters (values of weights).

### Regularization Methods for Neural Networks
* **Weight Regularization (weight decay)**: Penalize the model during training based on the magnitude of the weights.
* **Activity Regularization**: Penalize the model during training base on the magnitude of the activations.
* **Weight Constraint**: Constrain the magnitude of weights to be within a range or below a limit.
* **Dropout**: Probabilistically remove inputs during training.
* **Noise**: Add statistical noise to inputs during training.
* **Early Stopping**: Monitor model performance on a validation set and stop training when performance degrades.