a. Run the source code is showing below.


![](https://user-images.githubusercontent.com/78043893/114517213-bd517800-9c03-11eb-9f28-f7863aad9257.PNG)




![](https://user-images.githubusercontent.com/78043893/114472980-f44e6c00-9bb8-11eb-9d81-75352330e6a1.PNG)





![](https://user-images.githubusercontent.com/78043893/114473180-5f983e00-9bb9-11eb-899a-eea4d413fb52.PNG)


**Task::2**




**Change the following hyper parameters in the source code and compare your results with the original model:**




**a. change the train/test ratio and compare your findings with original train/test split (70/30). Explain why you are observing these changes (if any).**




Channing the results


 ratio train 80% and test 20%. Also, the model is fitting more closely to data which is reflected in val accuracy, the model is fitting more closely to data which is reflected in val_accuracy.




![](https://user-images.githubusercontent.com/78043893/114473882-b3575700-9bba-11eb-9252-e58b227817e6.PNG)






![](https://user-images.githubusercontent.com/78043893/114474001-f0234e00-9bba-11eb-89c8-59ea75576128.PNG)




![](https://user-images.githubusercontent.com/78043893/114500043-ee727e00-9bec-11eb-99b6-0f06747fab4f.PNG)



And also train 60% and 40% less accuracy.





![](https://user-images.githubusercontent.com/78043893/114474087-1a750b80-9bbb-11eb-88e9-39a6ebf22f2a.PNG)




![](https://user-images.githubusercontent.com/78043893/114474186-4c866d80-9bbb-11eb-908b-6f6ce99ad7e7.PNG)




![](https://user-images.githubusercontent.com/78043893/114474256-717ae080-9bbb-11eb-80f0-4ab34a94b137.PNG)




![](https://user-images.githubusercontent.com/78043893/114474325-98391700-9bbb-11eb-8964-f9481930c027.PNG)





![](https://user-images.githubusercontent.com/78043893/114474402-c0c11100-9bbb-11eb-8bc2-3f236d72ad31.PNG)




**b. Change the number of layers in model by adding a layer and dropping a layer (you need to do both) and compare the results with original settings.**

  **Task::1**
 
**Adding layer **


There is a increase in accuracy for adding layer.


![](https://user-images.githubusercontent.com/78043893/114477180-66c34a00-9bc1-11eb-8ee8-5007ba5ec496.PNG)




![](https://user-images.githubusercontent.com/78043893/114477249-8c505380-9bc1-11eb-9826-5a36e0406bcf.PNG)




![](https://user-images.githubusercontent.com/78043893/114477491-e18c6500-9bc1-11eb-9687-8fd0d0a4d023.PNG)





**Dropping a layer::**



important point is removing the layer make the model easier to overfit as you can see its accuracy is slight decrease.





![](https://user-images.githubusercontent.com/78043893/114479515-4fd32680-9bc6-11eb-93f3-e146d184ab54.PNG)



![](https://user-images.githubusercontent.com/78043893/114479633-83ae4c00-9bc6-11eb-88d7-e32e21269a10.PNG)



![](https://user-images.githubusercontent.com/78043893/114479709-ab9daf80-9bc6-11eb-8280-61f3b7a3bce2.PNG)




**c. Change the dropout ratio in the model and compare results with original configuration (drop out =0.5). Explain any observed changes.**
 


**Task-::1**


There is not much difference when we changed decreased dropout from 0.5 to 0.2, but  increased the dropout to 0.8 training losses increased .





![](https://user-images.githubusercontent.com/78043893/114500043-ee727e00-9bec-11eb-99b6-0f06747fab4f.PNG)




![](https://user-images.githubusercontent.com/78043893/114500122-15c94b00-9bed-11eb-88b0-1301a94c65f4.PNG)




![](https://user-images.githubusercontent.com/78043893/114500202-3396b000-9bed-11eb-8db1-844a5bfafc1d.PNG)



**Task::2**



![](https://user-images.githubusercontent.com/78043893/114503232-950d4d80-9bf2-11eb-90e2-e537e9ce4075.PNG)




![](https://user-images.githubusercontent.com/78043893/114503333-bd954780-9bf2-11eb-8d2e-3b71f2274d92.PNG)




![](https://user-images.githubusercontent.com/78043893/114503402-df8eca00-9bf2-11eb-8782-84509b174793.PNG)




**d. Reduce the sampling of negative and neutral tweets and train the model again and compare it performance with original model. **



**Task ::1**


Decreasing sampling size didn't change much for training loss and training accuracy but test_loss doubled and test accuracy decreased to 0.9008 compared to the original model with a test accuracy of 0.9500.




![](https://user-images.githubusercontent.com/78043893/114506037-dc95d880-9bf6-11eb-8507-9e354d2219ec.PNG)




![](https://user-images.githubusercontent.com/78043893/114506117-f505f300-9bf6-11eb-8ca3-33615ecda534.PNG)




![](https://user-images.githubusercontent.com/78043893/114506216-18c93900-9bf7-11eb-8b06-bf9f2ba051fd.PNG)




![](https://user-images.githubusercontent.com/78043893/114506306-34344400-9bf7-11eb-9c2f-26c0f1045e63.PNG)



**Task::2**


![](https://user-images.githubusercontent.com/78043893/114511707-e111bf80-9bfd-11eb-9288-a1c18ef005c8.PNG)





![](https://user-images.githubusercontent.com/78043893/114511922-21713d80-9bfe-11eb-94b4-4c8f3334fea5.PNG)







![](https://user-images.githubusercontent.com/78043893/114511922-21713d80-9bfe-11eb-94b4-4c8f3334fea5.PNG)






**e. Change the batch size and report the difference in model performance if any. **





Task::1


Increase in accuracy for increased batch size is decreases. 




![](https://user-images.githubusercontent.com/78043893/114517213-bd517800-9c03-11eb-9f28-f7863aad9257.PNG)



![](https://user-images.githubusercontent.com/78043893/114517404-effb7080-9c03-11eb-8b51-1144b395a3cd.PNG)



Task::2


Decreases the accuracy slight increase in accuracy for increased batch size.




![](https://user-images.githubusercontent.com/78043893/114521858-6c904e00-9c08-11eb-8548-593f4fa0019c.PNG)





![](https://user-images.githubusercontent.com/78043893/114521987-87fb5900-9c08-11eb-8061-e9526975cfd8.PNG)



**f. Report all the changes into a tabular form for easy comparison. **





![](https://user-images.githubusercontent.com/78043893/114624731-c29bda80-9c76-11eb-86d0-36d48fa17d7c.PNG)



****Video link.****

https://drive.google.com/drive/folders/1qtx6Gq-0X6ljP5gY47JH9KfsR5DszTAi

****e. Conclusion ****


i. What you have learned from the ICP?


I learned in this ICP Sentiment analysis is a natural language processing technique used to determine whether data is positive, negative, or neutral and Also learned how they affect model losses and accuracy.


ii.	What the challenge you have faced?

  Tried different machines to get faster model training speeds.