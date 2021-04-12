## Name: Zeal Patel

## ICP 10: Sentimental Analysis

### Objective : 
> 1) Make sure that you can run the source code.

> 2) Change the following hyperparameters in the source code and compare your results with the original model:

>     a.change the train/test ratio and compare your findings with original train/test split (70/30). Explain why you are observing these changes (if any).
>     b.Change the number of layers in model by adding a layer and dropping a layer (you need to do both) and compare the results with original settings.
>     c.Change the dropout ratio in the model and compare results with original configuration (drop out =0.5). Explain any observed changes.
>     d.Reduce the sampling of negative and neutral tweets and train the model again and compare it performance with original model. 
>     e.Change the batch size and report the difference in model performance if any. 
>     f.Report all the changes into a tabular form for easy comparison.

### Implementation:

## Task 1:
Used Spacy library to implement triplet extraction. getSentences() function used to import text data and splitting words. Combining all functions in [this](https://colab.research.google.com/drive/1NUyquWuIgxOz568VFfz2H7SC3x8v4dh0#scrollTo=owYP5i1jVgyq&line=3&uniqifier=1) cell to one function called processSentence(). Calling processSentence and giving out input statement to get following output. 
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%203/screenshots/task1.JPG)

## Task 2: 
First Downloaded all required packages from nltk
### 1. Using synset function of wordnet got synset for `vehicle.n.01`. Then printing hyponyms of that synset.
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%203/screenshots/task21.JPG)

### 2. Using synset function of wordnet got synset for `projectile`. Then printing Hypernumof that synset.
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%203/screenshots/task22.JPG)

### 3. Using synset function of wordnet got synset for `animal`. Then printing Meronym of that synset.
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%203/screenshots/task23.JPG)

### 4. Using synset function of wordnet got synset for `human`. Then printing holonyms of that synset.
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%203/screenshots/task24.JPG)

### 5. Using synset function of wordnet got synset for `stand`. Then printing Entailmetns of that synset.
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%203/screenshots/task25.JPG)

## Video link 
[https://youtu.be/uswgp9qldPc](https://youtu.be/uswgp9qldPc)

## Conclusion 
> ### What you have learned from the ICP:
Learned about Wordnet and Synsets. Also understood Triplet information extraction which gives us clear information about subject relation and object.

> ### What challenge you have faced:
For task one, it is so hard to find the library. After 5-6 hours of searching and understanding found a bunch of functions based on the Spacy library which combined can help us find the triplet of a given sentence.


