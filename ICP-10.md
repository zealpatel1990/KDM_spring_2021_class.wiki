## Name: Zeal Patel

## ICP 10: Sentimental Analysis

### Objective : 
> 1) Make sure that you can run the source code.

> 2) Change the following hyperparameters in the source code and compare your results with the original model:

>     a.change the train/test ratio and compare your findings with the original train/test split (70/30). Explain why you are observing these changes (if any).
>     b.Change the number of layers in the model by adding a layer and dropping a layer (you need to do both) and compare the results with original settings.
>     c.Change the dropout ratio in the model and compare results with the original configuration (drop out =0.5). Explain any observed changes.
>     d.Reduce the sampling of negative and neutral tweets and train the model again and compare its performance with the original model. 
>     e.Change the batch size and report the difference in model performance if any. 
>     f.Report all the changes into a tabular form for easy comparison.


### Implementation:

## Task 1:

Running original provided source code is shown below

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2010/screenshots/original_model_arch.JPG)

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2010/screenshots/fit_original_model.JPG)

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2010/screenshots/original_model.JPG)

## Task 2: 
Change the following hyperparameters in the source code and compare your results with the original model

### a. Change the train/test ratio and compare your findings with the original train/test split (70/30).

Here, for train-80% and test 20%, we observed that losses are lower because of more training data. Also, the model is fitting more closely to data which is reflected in val_accuracy.

And for train 60% and test 40% quite opposite results are seen.

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2010/screenshots/task_a_80_20.JPG)

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2010/screenshots/task_a_80_20_result.JPG)

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2010/screenshots/task_a_60_40.JPG)

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2010/screenshots/task_a_60_40_result.JPG)

### b. Change the number of layers in the model by adding a layer and dropping a layer (you need to do both)

For adding and removing layers not very strong changes are observed. But there is a slight increase in accuracy for adding layer and removing a layer. Also, one important thing to observe is removing the layer make the model easier to overfit as you can see its accuracy is high.

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2010/screenshots/task_b_added_layer.JPG)

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2010/screenshots/task_b_added_layer_result.JPG)

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2010/screenshots/task_b_removed_layer.JPG)

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2010/screenshots/task_b_removed_layer_result.JPG)

### c. Change the dropout ratio in the model and compare results with original configuration (drop out =0.5).
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%203/screenshots/task23.JPG)

### d. Reduce the sampling of negative and neutral tweets and train the model again and compare it performance with original model. 
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%203/screenshots/task24.JPG)

### e. Change the batch size and report the difference in model performance if any. 
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%203/screenshots/task25.JPG)

### f. Report all the changes into a tabular form for easy comparison. 
| Command | Description |
| --- | --- |
| `git status` | List all *new or modified* files |
| `git diff` | Show file differences that **haven't been** staged |

## Video link 
[https://youtu.be/uswgp9qldPc](https://youtu.be/uswgp9qldPc)

## Conclusion 
> ### What you have learned from the ICP:
Learned about Wordnet and Synsets. Also understood Triplet information extraction which gives us clear information about subject relation and object.

> ### What challenge you have faced:
For task one, it is so hard to find the library. After 5-6 hours of searching and understanding found a bunch of functions based on the Spacy library which combined can help us find the triplet of a given sentence.


