 ### 1. Use the source code for CNN and run it on a different data set and report the following

 ### a)accuracy of the model

###  b)Describe the Data set

###  c)Hyper parameters that you have used 

###  d)Any other observation that you have made


## Introduction:

In this ICP I used CIFAR100 dataset, run it on a different data set and reported.



### a)accuracy  model







![](https://user-images.githubusercontent.com/78043893/115302291-e43e0b80-a127-11eb-91ba-f800b8926a1c.PNG)



![](https://user-images.githubusercontent.com/78043893/115302319-edc77380-a127-11eb-9aca-2b1ba1069c1e.PNG)







![](https://user-images.githubusercontent.com/78043893/115302362-f91a9f00-a127-11eb-98bd-1709f37cae23.PNG)




![](https://user-images.githubusercontent.com/78043893/115302397-02a40700-a128-11eb-9c8f-7cfdd69ec969.PNG)


![](https://user-images.githubusercontent.com/78043893/115302414-0899e800-a128-11eb-8afe-2d03e1a6817b.PNG)



 Accuracy of the model is comparatively less when we use the cifar100 data set.



![](https://user-images.githubusercontent.com/78043893/115302429-0cc60580-a128-11eb-8fa9-d74961017ae3.PNG)


![](https://user-images.githubusercontent.com/78043893/115302452-12235000-a128-11eb-97c4-ec69d4f1fc2c.PNG)


![](https://user-images.githubusercontent.com/78043893/115302471-15b6d700-a128-11eb-8c1e-47aad47f0967.PNG)



### b)Describe the Data set

CIFAR 100 is a dataset of 50,000 32x32 color training images and 10,000 test images, labeled over 100 fine-grained classes that are grouped into 20 coarse-grained classes, CIFAR-100 are labeled subsets of the 80 million tiny images dataset. They were collected by Alex Krizhevsky, Vinod Nair, and Geoffrey Hinton. 

CIFAR 100 is divided into five training batches and one test batch, each with 10000 images. The test batch contains exactly 1000 randomly-selected images from each class. The training batches contain the remaining images in random order, but some training batches may contain more images from one class than another. Between them, the training batches contain exactly 5000 images from each class.



### c)Hyper parameters that you have used 


 I changed input shapes and reshaping parameters to make the model work for my dataset.


![](https://user-images.githubusercontent.com/78043893/115302327-f0c26400-a127-11eb-956a-7f8e17576c19.PNG)


modified CNN model filter size to 5 and pool size to 3 for better results.


![](https://user-images.githubusercontent.com/78043893/115302471-15b6d700-a128-11eb-8c1e-47aad47f0967.PNG)



![](https://user-images.githubusercontent.com/78043893/115302319-edc77380-a127-11eb-9aca-2b1ba1069c1e.PNG)



![](https://user-images.githubusercontent.com/78043893/115302471-15b6d700-a128-11eb-8c1e-47aad47f0967.PNG)


### d) observation that you have made


![](https://user-images.githubusercontent.com/78043893/115311105-ae535400-a134-11eb-8f84-934a17912c55.PNG)



![](https://user-images.githubusercontent.com/78043893/115311454-4c471e80-a135-11eb-9510-d9f0fa29c357.PNG)




**Video link **


https://drive.google.com/drive/u/0/folders/1qtx6Gq-0X6ljP5gY47JH9KfsR5DszTAi



**Conclusion **

i. What you have learned from the ICP


I Learned in this ICP about the conduct of various hyperparameters for the Auto Encoders model and furthermore figured out what they mean for model misfortunes and exactness. An extraordinary method to utilize profound figuring out how to arrange pictures is to assemble a convolutional neural organization . The Keras library in Python makes it pretty easy to assemble a CNN.


ii. What the challenge you have faced.


On the off chance that we are Predicting 20 Images, Corresponding marks are not coordinating with the forecast naming.







