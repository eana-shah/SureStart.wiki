##  Overview
Today I learned about what activation functions are and their benefits. When learning good features from images, a kew factor is introducing nonlinearity through activation functions. In a neural network, an activation function defines how the weighted sum of the input is transformed into an output from nodes in a layer of the network.

## Different activations functions: 
### Linear: 
A straight line function where activation is proportional to input ( which is the weighted sum from neuron ).
* It gives a range of activations, so it is not binary activation.
* We can definitely connect a few neurons together and if more than 1 fires, we could take the max ( or softmax) and decide based on that.

### ELU:
Exponential Linear Unit, known as ELU, is a function that tend to converge cost to zero faster and produce more accurate results. Different to other activation functions, ELU has a extra alpha constant which should be positive number.
* ELU becomes smooth slowly until its output equal to -α whereas RELU sharply smoothes.
* ELU is a strong alternative to ReLU.
* Unlike to ReLU, ELU can produce negative outputs.

### ReLU:
A recent invention which stands for Rectified Linear Units. The formula is deceptively simple: 𝑚𝑎𝑥(0,𝑧). Despite its name and appearance, it’s not linear and provides the same benefits as Sigmoid but with better performance. However, it should only be used in the hidden layers of a Neural Network Model.
* It avoids and rectifies vanishing gradient problem.
* ReLu is less computationally expensive than tanh and sigmoid because it involves simpler mathematical operations.

### Sigmoid: 
Sigmoid takes a real value as input and outputs another value between 0 and 1. It’s easy to work with and has all the nice properties of activation functions: it’s non-linear, continuously differentiable, monotonic, and has a fixed output range.
* It is nonlinear in nature. Combinations of this function are also nonlinear!
* It will give an analog activation unlike step function.
* It has a smooth gradient too.
* It’s good for a classifier.
* The output of the activation function is always going to be in range (0,1) compared to (-inf, inf) of linear function. So we have our activations bound in a range. Nice, it won’t blow up the activations then.

### Tanh:
Tanh squashes a real-valued number to the range [-1, 1]. It’s non-linear. But unlike Sigmoid, its output is zero-centered. Therefore, in practice the tanh non-linearity is always preferred to the sigmoid nonlinearity.
* The gradient is stronger for tanh than sigmoid ( derivatives are steeper).

### Softmax:
Softmax function calculates the probabilities distribution of the event over ‘n’ different events. In general way of saying, this function will calculate the probabilities of each target class over all possible target classes. Later the calculated probabilities will be helpful for determining the target class for the given inputs.





