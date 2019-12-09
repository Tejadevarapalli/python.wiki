1.### **Sequential model using Keras to implement Linear Regression**

Using Boston dataset we have constructed a Keras Sequential Model
Activation functions 'Sigmod','tanh'
The optimizer used are SGD, ADAM
Epoch used 50 to 75
Batch Size 50 to 100.

**Code**
![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/task1code.JPG)

![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/task1output.JPG)

![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/tensorboard.JPG)

**TensorBoard**

**learning rate from 0.1 to 0.5 and observed that loss has been Increased slightly.**
![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/learning%20rate1.JPG)

**batch size from 70 to 20 and observed that loss has been decreased**
![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/batchsize1.JPG)

**optimizer from sgd to adam, loss has been increased.**
![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/optimizer1.JPG)

**activation function from  sigmoid to tanh decreased loss**
![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/tanh1.JPG)

2. **Logistic Regression**

Using heart dataset.
We normalized the data before fitting it to model.
Keras sequential model is created with 3 dense layers with activation function as 'relu' and 'sigmoid'.

**Code**
![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/code2.JPG)

**Output**
![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/output2.JPG)

**TensorBoard**

**Changed epoch to 30 from 50. Loss decreased, accuracy Increased**
![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/epoch2.JPG)

**Changed batch size from 30 to 200. Loss increased and accuracy decreased.**

**Changed activation function from sigmoid to Softmax. The loss increased, accuracy decreased.**
![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/sigmod2.JPG)

**3.Implement the image classification with CNN model**

1. Loaded the training dataset and the validation dataset into the pandas.
2. Created the CNN model and used the softmax activation function.

**code**
![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/code3.JPG)

![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/code3.1.JPG)


**Output**

![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/Task_3_acc.png)

![](https://raw.githubusercontent.com/Tejadevarapalli/Pythonpic/master/lab/Task_3_loss.png)
