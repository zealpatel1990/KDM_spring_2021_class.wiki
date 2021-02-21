## Name: Zeal Patel

## ICP 5: Completed a total of six TF-IDF task on 5 text files of articles or text blob

### Objective : 
> Create 5 separate text files containing text data (blogs, news articles, etc)and perform the following 
> a.Find out the top10 TF-IDF words for the above input.
> b.Find out the top10 TF-IDF words for the lemmatized input.
> c.Find out the top10TF-IDF words for the n-gram based input.
> 2.Write a simple spark program to read a dataset and find the W2V similar words (words with higher cosine similarity) for the Top10 TF-IDF Words
> a.Try without NLP
> b.Try with Lemmatization
> c.Try with NGrams

### Implementation:

## Task 1: Perform TF-IDF tasks:

### 1. First created file text files named as t1.txt, t2.txt, t3.txt, t4.txt, t5.txt. Now, these files stored in a list named documents. Using sklearn library which has an inbuilt Tfidf vectorizer class that can generate tfidf for a given corpus. Also added one more row named total in order to filter the top ten tfidf words from these corpora. I used the same methodology in the other two subtasks too.
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%205/screenshots/task111.JPG)
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%205/screenshots/task112.JPG)
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%205/screenshots/task113.JPG)

### 2. Using same method as above. Just changed input of .fit_transform() method of TfidfVectorizer() class with lemmatized input. Using this `' '.join([lemmatizer.lemmatize(w) for w in words1])` line we can get lemmatized sentence as output. Lemmatizer library is called from nltk.WordNetLemmatizer class.
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%205/screenshots/task121.JPG)
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%205/screenshots/task122.JPG)

### 3. For these tasks defined function named `ngrams(inp, n)`. These functions will return a list of n-grams. But luckily TfidfVectorizer class has the inbuilt attribute called ngram_range which can automatically return TF-IDF values for the given input range ngram.
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%205/screenshots/task131.JPG)
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%205/screenshots/task132.JPG)



## Task 2: Tasks using pyspark

![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%205/screenshots/task2.JPG)

### 1. Using same classes as shown in class and lecture like HashingTF, IDF which are contained in pyspark library to get TF-IDF of corpus. First created spark data frame of the document as a string then passed into tokenizer and then in hashingTF object and then IDF object to get the final result.
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%205/screenshots/task211.JPG)
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%205/screenshots/task212.JPG)

### 2. Following the same technique as above again just replacing input with lemmatized input document in the spark data frame.
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%205/screenshots/task221.JPG)
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%205/screenshots/task222.JPG)

### 3. Following the same technique as mentioned above to get tfidf. Here also used a feature inbuilt to pyspark called NGram which can directly generate ngram data frame from spark dataframe.
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%205/screenshots/task231.JPG)
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%205/screenshots/task232.JPG)
![Image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%205/screenshots/task233.JPG)

## Video link 
[https://youtu.be/NDibAwRqGIg](https://youtu.be/NDibAwRqGIg)

## Conclusion 
> ### What you have learned from the ICP:
Learned about Spark data frames and TF-IDF. also learned about sklearn library and some of its functions like TF-IDF vectorizing.


> ### What challenge you have faced:
Understanding TFIDF took some time and manipulating input to lemmatized input and ngram input was quite challenging.


