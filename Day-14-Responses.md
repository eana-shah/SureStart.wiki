Today I learned about what loss functions are and how they can be used to check if a CNN is generating false predictions. For different target tasks, different loss functions are used. 

Here are brief summaries of various loss functions: 
* Cross-Entropy: Also known as log loss, this loss function measures the performance of a classification model whose output is a probability value between 0 and 1. Cross-entropy loss increases as the predicted probability is further than the actual label. A perfect model has a cross-entropy loss of 0. 
* Hinge: Used for classification.
* Huber: Used for regression. Less sensitive to outliers than MSE (Mean Squared Error) 
* MAE (Mean Absolute Error): Also known as L1 loss. 
* MSE (Mean Squared Error): Also known as L2 loss. 