## Name: Zeal Patel

## ICP 3: Information Extraction OpenIE, WordNet, Spacy

### Objective : 
> IE: Triplet ExtractionPerform triplet extraction on input sentences of your choice.
> WordNet Task:(use the nltk wordnet library provided in the source code) Perform the following lexical relations:
> 1.  Hyponym (a more specific concept)
> 2. Hypernym (a more general concept)
> 3. Meronym (denotes a part of something)
> 4. Holonym (denotes membership to something)
> 5. Entailment (denotes how verbs are involved)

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


