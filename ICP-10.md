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

### c. Change the dropout ratio in the model and compare results with the original configuration (drop out =0.5).

There is not much difference when we changed decreased dropout from 0.5 to 0.3, but when we increased the dropout to 0.8 training losses increased by almost 4 times.

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2010/screenshots/task_c_dropout_3.JPG)

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2010/screenshots/task_c_dropout_3_result.JPG)

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2010/screenshots/task_c_dropout_8.JPG)

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2010/screenshots/task_c_dropout_8_result.JPG)

### d. Reduce the sampling of negative and neutral tweets and train the model again and compare its performance with the original model. 

Decreasing sampling size didn't change much for training loss and training accuracy but test_loss doubled and test accuracy decreased to 0.84 compared to the original model with a test accuracy of 0.91

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2010/screenshots/task_d_sampling_5000.JPG)

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2010/screenshots/task_d_sampling_5000_result.JPG)

### e. Change the batch size and report the difference in model performance if any. 

In this case, a slight increase in accuracy for increased batch size and vice-versa for decreases batch size compared to the original model. But there is a notable difference in training time for each epoch, i.e. for a lower batch size higher training time, and higher the batch size lower the training time.

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2010/screenshots/task_e_batch128.JPG)

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%2010/screenshots/task_e_batch512.JPG)

### f. Report all the changes into a tabular form for easy comparison. 
<table class="tg">
<thead>
  <tr>
    <th class="tg-0pky">Hyper Parameters</th>
    <th class="tg-0pky" colspan="2">Training</th>
    <th class="tg-0pky" colspan="2">Test</th>
    <th class="tg-0lax">Training time per epoch</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-0pky"></td>
    <td class="tg-0pky">Loss</td>
    <td class="tg-0pky">Accuracy</td>
    <td class="tg-0pky">Loss</td>
    <td class="tg-0pky">Accuracy</td>
    <td class="tg-0lax"></td>
  </tr>
  <tr>
    <td class="tg-0pky">Original Model</td>
    <td class="tg-0pky">0.0071</td>
    <td class="tg-0pky">0.9980</td>
    <td class="tg-0pky">0.3709</td>
    <td class="tg-0pky">0.9161</td>
    <td class="tg-0lax">~9 seconds</td>
  </tr>
  <tr>
    <td class="tg-0pky">Train/Test split (80/20)</td>
    <td class="tg-0pky">0.0063</td>
    <td class="tg-0pky">0.998</td>
    <td class="tg-0pky">0.2870</td>
    <td class="tg-0pky">0.9354</td>
    <td class="tg-0lax">~10 seconds</td>
  </tr>
  <tr>
    <td class="tg-0lax">Train/Test split (60/40)</td>
    <td class="tg-0lax">0.0059</td>
    <td class="tg-0lax">0.9985</td>
    <td class="tg-0lax">0.4730</td>
    <td class="tg-0lax">0.8954</td>
    <td class="tg-0lax">~8 seconds</td>
  </tr>
  <tr>
    <td class="tg-0lax">Removed one layer of 500 Units</td>
    <td class="tg-0lax">0.0019</td>
    <td class="tg-0lax">0.9997</td>
    <td class="tg-0lax">0.3401</td>
    <td class="tg-0lax">0.9204</td>
    <td class="tg-0lax">~9 seconds</td>
  </tr>
  <tr>
    <td class="tg-0lax">Added one layer of 1000 Units</td>
    <td class="tg-0lax">0.0085</td>
    <td class="tg-0lax">0.9981</td>
    <td class="tg-0lax">0.3558</td>
    <td class="tg-0lax">0.9257</td>
    <td class="tg-0lax">~9 seconds</td>
  </tr>
  <tr>
    <td class="tg-0lax">Changed Dropout ratio to 0.3</td>
    <td class="tg-0lax">0.0070</td>
    <td class="tg-0lax">0.9986</td>
    <td class="tg-0lax">0.3914</td>
    <td class="tg-0lax">0.9189</td>
    <td class="tg-0lax">~9 seconds</td>
  </tr>
  <tr>
    <td class="tg-0lax">Chnaged Dropout ratio to 0.8</td>
    <td class="tg-0lax">0.0283</td>
    <td class="tg-0lax">0.9913</td>
    <td class="tg-0lax">0.3848</td>
    <td class="tg-0lax">0.9142</td>
    <td class="tg-0lax">~9 seconds</td>
  </tr>
  <tr>
    <td class="tg-0lax">Reduces the sampling of neg <br>and neutral tweets to 5000</td>
    <td class="tg-0lax">0.0075</td>
    <td class="tg-0lax">0.9984</td>
    <td class="tg-0lax">0.6983</td>
    <td class="tg-0lax">0.8480</td>
    <td class="tg-0lax">~5 seconds</td>
  </tr>
  <tr>
    <td class="tg-0lax">Model with batch size of 512</td>
    <td class="tg-0lax">0.0057</td>
    <td class="tg-0lax">0.9987</td>
    <td class="tg-0lax">0.3736</td>
    <td class="tg-0lax">0.9212</td>
    <td class="tg-0lax">~7 seconds</td>
  </tr>
  <tr>
    <td class="tg-0lax">Model with batch size of 128</td>
    <td class="tg-0lax">0.0085</td>
    <td class="tg-0lax">0.9979</td>
    <td class="tg-0lax">0.5434</td>
    <td class="tg-0lax">0.9139</td>
    <td class="tg-0lax">~13 seconds</td>
  </tr>
</tbody>
</table>

## Video link 
[https://youtu.be/uswgp9qldPc](https://youtu.be/uswgp9qldPc)

## Conclusion 
> ### What you have learned from the ICP:
Learned about the behavior of different hyperparameters for sequential model training. Also learned how they affect model losses and accuracy.

> ### What challenge you have faced:
Easy to understand with already given code. Tried different machines to get faster model training speeds. I used google Colab GPU for faster performances.


