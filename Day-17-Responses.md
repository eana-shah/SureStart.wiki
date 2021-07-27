## DAY 17 (7/22) - IMAGE CLASSIFICATION AND ML (NOTES) 

### What is Image Classification?
Image classification is a really important task within the field of computer vision. It refers to the labeling of images into one of a number of predefined classes. Manually checking and classifying images could be a tedious task especially when they are massive in number (say 10,000) and therefore it will be very useful if we could automate this entire process using computer vision.

### Structure of an Image Classification Task
1. Image Preprocessing - Improving the quality of an image by removing distractions. 
2. Detection of an object - Identifying the position of an object and the segmentation of an image. 
3. Feature extraction and Training - Identifying important patterns in an image or features that may point to a specific class. 
4. Classification of the object - Categorizing the data into the predefined classes by comparing the image patterns with the target patterns. 


### Image Pre-processing
Steps for image pre-processing:
* Read image
* Resize image
* Data Augmentation
* Gray scaling of image
* Reflection
* Gaussian Blurring
* Histogram Equalization
* Rotation
* Translation

### Image Classification Techniques
1. Support Vector Machines: Supervised machine learning algorithm used for both regression and classification problems. When used for classification purposes, it separates the classes using a linear boundary.
2. Decision Trees: It is also a supervised machine learning algorithm, which at its core is the tree data structure only, using a couple of if/else statements on the features selected. Decision trees are based on a hierarchical rule-based method and permits the acceptance and rejection of class labels at each intermediary stage/level.
3. K Nearest Neighbor: The most simple machine learning algorithm. This algorithm simply relies on the distance between feature vectors and classifies unknown data points by finding the most common class among the k-closest examples.
4. Artificial Neural Networks: ANNs are implemented as a system of interconnected processing elements, called nodes, which are functionally analogous to biological neurons.The connections between different nodes have numerical values, called weights, and by altering these values in a systematic way, the network is eventually able to approximate the desired function.
5. Convolutional Neural Networks: Convolutional neural networks (CNN) is a special architecture of artificial neural networks. CNNs uses some of its features of visual cortex and have therefore achieved state of the art results in computer vision tasks. Convolutional neural networks are comprised of two very simple elements, namely convolutional layers and pooling layers.






