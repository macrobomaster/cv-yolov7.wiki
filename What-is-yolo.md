# What is YOLO?
You only look once(YOLO) is a type of RCNN neural network using convolution to quickly identify the object.




# Convolution
I guess you guys all study ELECENG 3TP3?\
If you are not, just follow Wikipedia about the convolution (https://en.wikipedia.org/wiki/Convolution).




# Convolutional Neural Network
Convolutional neural networks are a specialized type of artificial neural networks that use a mathematical operation called convolution in place of general matrix multiplication in at least one of their layers.They are specifically designed to process pixel data and are used in image recognition and processing.\
A convolutional neural network consists of an input layer, hidden layers and an output layer. In any feed-forward neural network, any middle layers are called hidden because their inputs and outputs are masked by the activation function and final convolution. In a convolutional neural network, the hidden layers include layers that perform convolutions. Typically this includes a layer that performs a dot product of the convolution kernel with the layer's input matrix. This product is usually the Frobenius inner product, and its activation function is commonly ReLU. As the convolution kernel slides along the input matrix for the layer, the convolution operation generates a feature map, which in turn contributes to the input of the next layer. This is followed by other layers such as pooling layers, fully connected layers, and normalization layers.\
![]([https://1.cms.s81c.com/sites/default/files/2021-01-06/ICLH_Diagram_Batch_02_17A-ConvolutionalNeuralNetworks-WHITEBG.png)\](https://1.cms.s81c.com/sites/default/files/2021-01-06/ICLH_Diagram_Batch_02_17A-ConvolutionalNeuralNetworks-WHITEBG.png)/)
![](https://miro.medium.com/max/1400/1*vkQ0hXDaQv57sALXAJquxA.jpeg)




# What is YOLO different?
Prior detection systems repurpose classifiers or localizers to perform detection. They apply the model to an image at multiple locations and scales. High scoring regions of the image are considered detections.



YOLO use a totally different approach. YOLO apply a single neural network to the full image. This network divides the image into regions and predicts bounding boxes and probabilities for each region. These bounding boxes are weighted by the predicted probabilities.



# Advantages
Speed (45 frames per second — better than realtime)\
Network understands generalized object representation (This allowed them to train the network on real world images and predictions on artwork was still fairly accurate).\
faster version (with smaller architecture) — 155 frames per sec but is less accurate.\
open source: [https://pjreddie.com/darknet/yolo/](https://pjreddie.com/darknet/yolo/)



# More Material
[[https://towardsdatascience.com/yolo-you-only-look-once-real-time-object-detection-explained-492dc9230006](https://towardsdatascience.com/yolo-you-only-look-once-real-time-object-detection-explained-492dc9230006)\](https://towardsdatascience.com/yolo-you-only-look-once-real-time-object-detection-explained-492dc9230006](https://towardsdatascience.com/yolo-you-only-look-once-real-time-object-detection-explained-492dc9230006)/)
[[https://pjreddie.com/darknet/yolo/](https://pjreddie.com/darknet/yolo/)\](https://pjreddie.com/darknet/yolo/](https://pjreddie.com/darknet/yolo/)/)
[[https://en.wikipedia.org/wiki/Convolutional_neural_network](https://en.wikipedia.org/wiki/Convolutional_neural_network)\](https://en.wikipedia.org/wiki/Convolutional_neural_network](https://en.wikipedia.org/wiki/Convolutional_neural_network)/)
[https://www.ibm.com/cloud/learn/convolutional-neural-networks](https://www.ibm.com/cloud/learn/convolutional-neural-networks)