## DAY 21 (7/26) - UPSAMPLING AND AUTOENCODERS
In class today I familiarized myself with upsampling and downsampling. I also learned about Autoencoders.

###  What are autoencoders:
An autoencoder is a neural network that learns data representations in an unsupervised manner.

### Autoencoders consist of: 
* An **encoder**, which learns the compact (or compressed) representation of input data
* A **decoder**, which reconstructs the input data by decompressing the compact representation
* A **distance function** is used to calculate the loss between the compressed representation and the decompressed representation of data.

### Three main features of autoencoders:
1. It is data specific: They are only able to compress data similar to what they have been trained on. They work well when there are correlations between inputs features.  
2. It is lossy: The quality of decompressed outputs is often deegraded.
3. It learns automatically: Autoencoders learn automatically but need appropriate training data. 

### Why we should use autoencoders: 
* Dimensionality reduction - the process of reducing the number of random variables under consideration by obtaining a set of principal variables.
* Data denoising: Receives a corrupted data point as input and is trained to predict the original, uncorrupted data point as its output. (ex. images and audio).
* Feature estimation: Autoencoders help to learn important hidden features in the process to reduce reconstruction error. During encoding, a new set of combinations of original features are generated.
* Generation of synthetic data: Autoencoders are capable of randomly generating new data that looks
very similar to training data (e.g., Generative Adversarial Networks, or GANs).

