In Class Programming on how to use word embedding for natural language processing.

Marcus Wong Ken Ji

4/9/2021

Description of ICP: Learning about how to use word embedding for natural language processing, how to identify mistakes in order for code to run, and using code on previous datasets.

# Question 1.

I began by importing the appropriate libraries and modules from Keras. Then, I identified the three mistakes that were found in the given source code:
Mistake 1) The input dimension was not provided, therefore I changed it to 2000 in order to match the 2000 words in the tokenizer.
Mistake 2) The layer size given was 3, I changed it to 6000 in order to represent the dimensions and the number of words.
Mistake 3) I changed the activation from 'sigmoid' to 'softmax' as it is better for classifying our text input based on our use case. 
After running the program I was able to obtain an accuracy of 0.6380 and a loss value of 0.7273. 

Question 1 Code.

![image](https://user-images.githubusercontent.com/72952948/114258214-a6542100-998a-11eb-9326-85c5fed9b23e.png)

Question 1 Output

![image](https://user-images.githubusercontent.com/72952948/114258553-d3093800-998c-11eb-871c-4c0c57c08bcb.png)


# Question 2.

For Question 2, I added the embedding layer in order to see if there were any improvements. After adding the embedding layer, I was not able to observe any significant changes or improvements. I was able to obtain an accuracy of 0.6021 and a loss of 0.7521.
Question 2 Code.

![image](https://user-images.githubusercontent.com/72952948/114258317-6e011280-998b-11eb-9be7-b312ca6a7bd0.png)

Question 2 Output 

![image](https://user-images.githubusercontent.com/72952948/114258970-2466f680-9990-11eb-8c13-696ac73555dd.png)


# Question 3.

For Question 3, I used the given source code on a different dataset that we have used in the previous classes named '20_newsgroup'. By doing this I was able to obtain an accuracy of 0.9779 and a loss of 0.1110 which was very similar to Questions 1 and 2 but slightly lower.

Question 3 Code.

![image](https://user-images.githubusercontent.com/72952948/114258657-bb7e7f00-998d-11eb-85a1-b84ddb3e184f.png)
![image](https://user-images.githubusercontent.com/72952948/114258668-d650f380-998d-11eb-98e1-51a09cf7c632.png)

Question 3 Output.

![image](https://user-images.githubusercontent.com/72952948/114258731-55462c00-998e-11eb-98eb-10cc125dfdd7.png)

Question 3 Model Accuracy.

![image](https://user-images.githubusercontent.com/72952948/114258682-f97ba300-998d-11eb-818b-e79c7007316e.png)

Question 3 Model Loss.

![image](https://user-images.githubusercontent.com/72952948/111859034-ceacaa80-890b-11eb-8ac0-5ea5a90b4cbd.png)


Video Link: https://umkc.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=2363a305-abe0-4137-b098-acf100504019

# Conclusion

This week I was able to learn about how the number of dense layers can affect the accuracy score of a given source code. I also learning that scaling a dataset will help increase the accuracy and decrease the loss of a dataset.
