## Name: Zeal Patel

## ICP 6:
*  LDA (Latent Dirichlet Allocation)
*  Coherence Scores
*  Hyperparameters in Machine Learning

### Objective : 
> a. Pick 3 hyperparameters and change their values (you may need to find the allowable values for those hyper parameters).

> b. Find the coherence score and record it.

> c. show your pyLDAvis visualization.


## Implementation

![](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%206/screenshots/code1.JPG)

![](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%206/screenshots/code2.JPG)


![](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%206/screenshots/code3.JPG)


![](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%206/screenshots/code4.JPG)


## Description:

**Latent Dirichlet Allocation** (LDA) is a process used to generate a list of topics from a text corpus. To use LDA, the user must specify the number of topics they are initially looking for. LDA will infer what topic each word belongs to based on that word's appearance near other related words throughout the documents. The model relies on the probability to determine whether a word belongs in one topic or another, and concocts a probability distribution relating to the percentage of each topic reflected in each document. In this exercise, we'll use LDA to find topic trends among a large corpus of text.

Reducing the number of topics and words resulted in greater separation of topic bubbles. Here my parameters were `num_topics = 3`, `passes = 8` and `num_words = 5`. The goal here is to derive more disparate, concentrated topics. The topics themselves are similar to the ones derived in the first trial above.

## Coherence values

![](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%206/screenshots/c1.JPG)

![](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%206/screenshots/c1.JPG)

![](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%206/screenshots/c1.JPG)

![](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%206/screenshots/c1.JPG)



Hyperparameters:

The pyLDAvis library is incredibly effective at conveying the trends between words and the topic distribution among documents in the corpus. We'd like to further adjust the parameters for this code and see what other topics we can generate. Since we were pleased with the results after lowering `no_above`, we might try increasing the number of topics. We would guess that more, distinct topics would arise as a result. The hyperparameters we have used have the value of `no_below = 1`, `num_topics = 4`, `passes = 10`, and `num_words =3`.

## Output

![](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%206/screenshots/1.JPG)

![](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%206/screenshots/2.JPG)

![](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%206/screenshots/3.JPG)

![](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%206/screenshots/4.JPG)


## Challenges:

This ICP was pretty straightforward to work and understand. Got a good idea of how parameters are affecting output.

## Vizualizing

![image](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%206/screenshots/d1.JPG)

![image](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%206/screenshots/d2.JPG)

![image](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%206/screenshots/d3.JPG)

![image](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%206/screenshots/d4.JPG)

## Conclusion:

Learned about LDA (Latent Dirichlet Allocation),  Hyperparameters in Machine Learning, and Coherence Scores.