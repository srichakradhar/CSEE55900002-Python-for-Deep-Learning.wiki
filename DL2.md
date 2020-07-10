## CSEE 5590 0002 Python for Deep Learning
### Deep Learning 1
> **No.** 49 <br>
> **Group** 12

> **Name**: Srichakradhar Reddy <br>
> **student ID**: 16298670 <br>
> **email**: snp8b@umsystem.edu <br>

## Task 1:
Using the history object in the source code, plot the loss and accuracy for both training data and validation data
```py
plt.plot(history.history['loss'], color="red")
plt.plot(history.history['accuracy'], color="green")
plt.plot(history.history['val_loss'], color="black")
plt.plot(history.history['val_accuracy'], color="brown")
plt.title('Loss & Accuracy')
plt.xlabel('Epoch')
plt.legend(['train loss', 'train acc', 'val loss', 'val acc'], loc='center right')
plt.show()
```
### Output
![loss-acc-plot](https://user-images.githubusercontent.com/1732922/87103164-46c1bd00-c222-11ea-9cb0-2ca2033f30b3.png)

## Task 2
Plot one of the images in the test data, and then do inferencing to check what is the prediction of the model on that single image in the test data.

```py
random_index = np.random.randint(100)
predict_test = model.predict_classes(test_data[[random_index], :])
print("The prediction for the {} image in the test dataset is: {}".format(random_index, predict_test))

plt.imshow(test_images[random_index, :, :], cmap='gray')
plt.title('Ground Truth : {}'.format(test_labels[random_index]))
plt.show()
```
### Output:
The prediction for the 44 image in the test dataset is: [3]
![random_image](https://user-images.githubusercontent.com/1732922/87103267-88526800-c222-11ea-9acb-75d2ad6c0b49.png)

## Task 3
We had used 2 hidden layers and Relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens
```py
model2 = Sequential()
model2.add(Dense(256, activation='relu', input_shape=(dimData,)))
model2.add(Dense(128, activation='sigmoid'))
model2.add(Dense(10, activation='softmax'))
```
### Report
tanh

|layer1|layer2|loss|accuracy|
|-----|------|-----|------|
|500| 446| 2.37 | 93%|
|256| 128| 2.4 |90%|
|1024| 512| 3.6 |94%|

sigmoid

|layer1|layer2|loss|accuracy|
|-----|------|-----|------|
|500| 446| 3.7 | 92%|
|256| 128| 2.6 |89%|
|1024| 512| 4.6 |90%|

relu

|layer1|layer2|loss|accuracy|
|-----|------|-----|------|
|500| 446| 2.1 | 94%|
|256| 128| 3.4 |92%|
|1024| 512| 2.6 |93%|

## Task 4
Run the same code without scaling the images, how the accuracy changes?

### Output:
![new_acc](https://user-images.githubusercontent.com/1732922/87103365-c9e31300-c222-11ea-871c-36ae48853a66.png)

Accuracy dropped to 96.4% from 98% without scaling.