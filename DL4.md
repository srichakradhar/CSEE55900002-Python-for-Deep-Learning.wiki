## CSEE 5590 0002 Python for Deep Learning
### Deep Learning 1
> **No.** 49 <br>
> **Group** 12

> **Name**: Srichakradhar Reddy <br>
> **student ID**: 16298670 <br>
> **email**: snp8b@umsystem.edu <br>

### Task 1:
1. Follow the instruction below and then report how the performance changed. (apply all at once)
* Convolutional input layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.
* Convolutional layer, 32 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.
* Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.
* Convolutional layer, 64 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.
* Convolutional layer, 128 feature maps with a size of 3×3 and a rectifier activation function.
* Dropout layer at 20%.
* Convolutional layer,128 feature maps with a size of 3×3 and a rectifier activation function.
* Max Pool layer with size 2×2.
* Flatten layer.
* Dropout layer at 20%.
* Fully connected layer with 1024 units and a rectifier activation function.
* Dropout layer at 20%.
* Fully connected layer with 512 units and a rectifier activation function.
* Dropout layer at 20%.
* Fully connected output layer with 10 units and a Softmax activation function

Did the performance change?

## Task 3:
3. Visualize Loss and Accuracy using the history object

## Output:
### Before:
![Screenshot (419)](https://user-images.githubusercontent.com/1732922/87711101-d3193600-c774-11ea-8c25-4df1aceef597.png)
### After:
![Screenshot (420)](https://user-images.githubusercontent.com/1732922/87711100-d2809f80-c774-11ea-8b93-dab681aa83c1.png)

### Observation:
The model was over-fitting before regularization. We can observe the validation accuracy lower than the training loss.
After adding dropout regularization, the validation accuracy has increased and became better than training loss suggesting that the model is more generalized.

## Task 2:
Predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not.

### Output:
![Screenshot (421)](https://user-images.githubusercontent.com/1732922/87713800-cbf42700-c778-11ea-99b9-4e3dd715e619.png)

**Note**: The **xlabel** is actual class, **ylabel** is the predicted class and the **title** is the prediction probability associated with the item.

