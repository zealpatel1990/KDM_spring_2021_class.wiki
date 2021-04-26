## Name: Zeal Patel

## ICP 12: Recurrent Neural Network - LSTM

### Objective : 
> For this ICP we used text data to train the model for text generation, however RNN (including LSTM) are well known for time series data.

> Find time-series data (for example a company’s stock report etc.) and create an RNN (or LSTM) to train on that data and make predictions (for example predicting the stocks for that company).

> This will be a supervised regression problem, so compare the model prediction with actual values and report on model performance (accuracy and other evaluation parameters). 


### Implementation:


For this ICP-11 I used the CIFAR-10 dataset. It consists of 60000 32x32 color images in 10 classes, with 6000 images per class. There are 50000 training images and 10000 test images.

The dataset is divided into five training batches and one test batch, each with 10000 images. The test batch contains exactly 1000 randomly selected images from each class. The training batches contain the remaining images in random order, but some training batches may contain more images from one class than another. Between them, the training batches contain exactly 5000 images from each class.

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2011/screenshots/dataset.JPG)

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2011/screenshots/test_train_shape.JPG)

### a. Accuracy:

Here, Loss of Cifar-10 dataset is higher compare to Minst dataset. 

CIFAR-10 dataset

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2011/screenshots/my_model_loss.JPG)

MINST dataset

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2011/screenshots/ori_encoder_loss.JPG)


The output of images from Autoencoders:

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2011/screenshots/my_encoder_output.JPG)

Accuracy of CNN model is too low compare to MINST data set because Autoencoders smooth out images so details of images were lost which were needed bu CNN to get better results for model accuracy.


![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2011/screenshots/my_cnn_model_acc.JPG)

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2011/screenshots/ori_cnn_acc.JPG)



### b. About dataset

The CIFAR-10 dataset consists of 60000 32x32 color images in 10 classes, with 6000 images per class. There are 50000 training images and 10000 test images.

The dataset is divided into five training batches and one test batch, each with 10000 images. The test batch contains exactly 1000 randomly selected images from each class. The training batches contain the remaining images in random order, but some training batches may contain more images from one class than another. Between them, the training batches contain exactly 5000 images from each class.

### c. Mainly I changed all the input shapes and reshaping parameters to make the model work for my dataset.

Also added layer to autoencoders because of bigger image size compare to MINST.

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2011/screenshots/changed_model.JPG)


Also, modified CNN model `filter_size` to 5 and `pool_size` to 3 for better results.

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2011/screenshots/my_cnn_model.JPG)

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2011/screenshots/test_train_shape.JPG)

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2011/screenshots/no_dimension_change.JPG)

### d. Other observations

Predictions for 10 images from the data set. Two of them were predicted wrong by the CNN model.

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2011/screenshots/my_model_prediction.JPG)


Accuracy of CNN model is too low compare to MINST data set because Autoencoders smooth out images so details of images were lost which were needed bu CNN to get better results for model accuracy.

## Video link 
[https://youtu.be/P4jqcBFQejk](https://youtu.be/P4jqcBFQejk)

## Conclusion 
> ### What you have learned from the ICP:
Learned about the behavior of different hyperparameters for the Auto Encoders model. Also learned how they affect model losses and accuracy.

> ### What challenge you have faced:
Easy to understand with already given code. Tried different machines to get faster model training speeds. I used google Colab GPU for faster performances.


