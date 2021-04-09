In Class Programming for Neural Network, Backpropagation, Activation Function, Linear Regression, Cost/Loss Functions, Gradient Descent (Optimization Algorithm) and Learning Rate.

Marcus Wong Ken Ji

3/19/2021

Description of ICP: Learning about the composition of neural networks discussing their structure, backpropagation with cost and loss functions, and methods of optimization for neural networks. 

# Question 1.

I began by importing the appropriate libraries and modules from Keras. Then, I modified the source code given by first adding hidden layers and using a history variable that would help me obtain the accuracy for the dataset. After running the program I was able to obtain an accuracy of 0.9819 and a loss value of 0.0924. Lastly I plotted the Accuracy graph and Loss graph in order to visualize the accuracy and loss for the dataset.

Question 1 Code.

![image](https://user-images.githubusercontent.com/72952948/111858690-d159d080-8908-11eb-8bbb-fa46b0df495f.png)
![image](https://user-images.githubusercontent.com/72952948/111858710-f77f7080-8908-11eb-80dc-97c7e86bf840.png)

Question 1 Output

![image](https://user-images.githubusercontent.com/72952948/111858767-6e1c6e00-8909-11eb-9674-8cc41226cddc.png)

Model Accuracy

![image](https://user-images.githubusercontent.com/72952948/111858775-82f90180-8909-11eb-86f5-195f576cb1e5.png)

Model Loss

![image](https://user-images.githubusercontent.com/72952948/111858783-92784a80-8909-11eb-9bb8-3593971ca23d.png)

# Question 2.

For Question 2, I repeated most of the steps in Question 1 such as adding hidden layers and also using the history variable to obtain the accuracy and loss for the dataset. In addition to that, I also plotted one of the test images from the dataset and used inferencing in the code to predict the value of the test image. I was able to obtain an accuracy of 0.9830 and a loss of 0.0953 and had accurately predicted the value of the test image as shown.

Question 2 Code.

![image](https://user-images.githubusercontent.com/72952948/111858908-8f318e80-890a-11eb-9da1-aa5f20ba7561.png)
![image](https://user-images.githubusercontent.com/72952948/111858912-a40e2200-890a-11eb-9c31-b55aefddc37f.png)

Question 2 Test Image.

![image](https://user-images.githubusercontent.com/72952948/111858866-33670580-890a-11eb-93c1-0c8f5747234b.png)

Question 2 Output and Test Image prediction.

![image](https://user-images.githubusercontent.com/72952948/111858928-c2741d80-890a-11eb-998a-0e9f6ef91739.png)


# Question 3.

For Question 3, I repeated most of the steps in Question 1 and 2 but I changed the number of hidden layers and also changed the activation to tanh and observed the changes to the result. By doing this I was able to obtain an accuracy of 0.9779 and a loss of 0.1110 which was very similar to Questions 1 and 2 but slightly lower.

Question 3 Code.

![image](https://user-images.githubusercontent.com/72952948/111858989-68278c80-890b-11eb-9b1c-7697831dada1.png)
![image](https://user-images.githubusercontent.com/72952948/111858996-783f6c00-890b-11eb-8da7-ad555eb4bf33.png)

Question 3 Output.

![image](https://user-images.githubusercontent.com/72952948/111859015-a6bd4700-890b-11eb-909f-440ac98b6e50.png)

Question 3 Model Accuracy.

![image](https://user-images.githubusercontent.com/72952948/111859022-b3da3600-890b-11eb-9704-ed500ee563d8.png)

Question 3 Model Loss.

![image](https://user-images.githubusercontent.com/72952948/111859034-ceacaa80-890b-11eb-8ac0-5ea5a90b4cbd.png)

# Question 4.
For Question 4, all I did was repeat the steps taken in Questions 1,2 and 3 but made sure not scale any of the images to observe any changes to the performance. After omitting the scaling, I was able to obtain an accuracy of 0.9621 and a loss of 0.4061 which was significantly lower than the previous scores. I attribute the decrease in accuracy to not scaling the images.

Question 4 Code.

![image](https://user-images.githubusercontent.com/72952948/111859129-788c3700-890c-11eb-8579-454a7d337918.png)
![image](https://user-images.githubusercontent.com/72952948/111859134-880b8000-890c-11eb-93e4-ca324b09d907.png)

Question 4 Output.

![image](https://user-images.githubusercontent.com/72952948/111859146-a96c6c00-890c-11eb-9fcb-483990c38b15.png)

Question 4 Model Accuracy.

![image](https://user-images.githubusercontent.com/72952948/111859153-b5f0c480-890c-11eb-803c-a44e4a2c0cbe.png)

Question 4 Model Loss.

![image](https://user-images.githubusercontent.com/72952948/111859157-cb65ee80-890c-11eb-8a74-7b88d27362b2.png)


Video Link: https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=2363a305-abe0-4137-b098-acf100504019

# Conclusion

This week I was able to learn about how the number of dense layers can affect the accuracy score of a given source code. I also learning that scaling a dataset will help increase the accuracy and decrease the loss of a dataset.
