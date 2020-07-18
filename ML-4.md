# Image Classification with CNN

### NAME : HARIKA NETHA

### Objective:

The aim here is to learn about Image classification with CNN. i.e., about training the model and also evaluating the model. 
 
### Programming Elements:

1. About CNN

2. Hyperparameters of CNN

3. Imageclassification with CNN

### In-Class Programming:

### Task-1:

1. Follow the instruction below and then report how the performance changed.(apply all at once)

Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.

Dropout layer at 20%.Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.

Max Pool layer with size 2×2.Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.

Dropout layer at 20%.

Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.

Max Pool layer with size 2×2.

Convolutional layer, 128 feature maps with a size of 3×3 and a rectifier activation function.

Dropout layer at 20%.

Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.

Max Pool layer with size 2×2.Flatten layer.Dropout layer at 20%.

Fully connected layer with 1024 units and a rectifier activation function.

Dropout layer at 20%.Fully connected layer with 512 units and a rectifier activation function.

Dropout layer at 20%.

Fully connected output layer with 10 units and a Soft max activation function

Did the performance change?

### Code:

Initially for the given source code, we read the cifar10 data and then split the data into train and test datasets. We then normalize the data and change the categorical data to numerical data. Then initialization of the model is done followed by compiling it, fitting it and evaluating the model. The output is as shown below.

![image](https://user-images.githubusercontent.com/60166586/87726731-3e6b0400-c785-11ea-909b-3b7ec565de0f.png)

![image](https://user-images.githubusercontent.com/60166586/87726772-4f1b7a00-c785-11ea-8e9d-d40b7915dc99.png)

Now as for the assignment, another model is created to which additional layers are added:

* Conv2D layer is activation: Relu output-shape 64 feature maps with a size of 3×3
* Dropout layer 0.2
* Conv2D layer is activation: Relu output-shape 128 feature maps with a size of 3×3
* MaxPooling2D layer of pool size (2,2)
* Flatting the layer
* 1024 neurons in the dense layer, activation: Relu and dropout of 0.2
* 512 neurons in the dense layer, activation: Relu and dropout of 0.2
* output layer of activation function softmax to generate the predicted outputs.

![image](https://user-images.githubusercontent.com/60166586/87726798-5b073c00-c785-11ea-894d-a7735a2a8026.png)

![image](https://user-images.githubusercontent.com/60166586/87726809-635f7700-c785-11ea-847e-d4c55a7968d8.png)

After adding the layers, the accuracy have reduced by approximately. It can be deduced that, with addition of extra layers which map different features, the complexity of model increases, that reduces the accuracy.

### Task-2,3:

2. predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not.

3.Visualize Loss and Accuracy using the history object

### Code: For this, we are using predict_classes() to preditct the test image that is passed and we run a a loop to take 4 test images and print their prediction.

![image](https://user-images.githubusercontent.com/60166586/87726821-6a868500-c785-11ea-9f20-864aaeecf67a.png)

![image](https://user-images.githubusercontent.com/60166586/87726856-783c0a80-c785-11ea-8532-eab2bd56ccf3.png)

![image](https://user-images.githubusercontent.com/60166586/87726876-7eca8200-c785-11ea-973c-1cb1da553944.png)

![image](https://user-images.githubusercontent.com/60166586/87726888-84c06300-c785-11ea-9d02-4dcb6c683e3c.png)

![image](https://user-images.githubusercontent.com/60166586/87726906-8a1dad80-c785-11ea-9d5e-82d48b90feb7.png)

![image](https://user-images.githubusercontent.com/60166586/87726926-943fac00-c785-11ea-8825-fcfa1e470887.png)

![image](https://user-images.githubusercontent.com/60166586/87726947-9d307d80-c785-11ea-94f0-c136d209496b.png)

### Bonus:

Program the question 2 using the saved model (.h5 model)

### Code:

![image](https://user-images.githubusercontent.com/60166586/87726968-a7527c00-c785-11ea-9462-36a51ff9c8fb.png)

![image](https://user-images.githubusercontent.com/60166586/87726986-afaab700-c785-11ea-9558-814421728b76.png)

![image](https://user-images.githubusercontent.com/60166586/87726995-ba654c00-c785-11ea-9591-5dc05aafe7dd.png)

![image](https://user-images.githubusercontent.com/60166586/87727009-c0f3c380-c785-11ea-85e7-8bccf3f0c665.png)

![image](https://user-images.githubusercontent.com/60166586/87727014-c7823b00-c785-11ea-8215-4318cb9699cc.png)

![image](https://user-images.githubusercontent.com/60166586/87727033-cd781c00-c785-11ea-83ba-47ba3764c347.png)

![image](https://user-images.githubusercontent.com/60166586/87727045-d49f2a00-c785-11ea-8f06-a0209f6dcca7.png)