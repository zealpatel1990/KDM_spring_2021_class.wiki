## Name: Zeal Patel

## ICP 8:
Perform triplet extraction on the Abstracts by using python and have Triplets ready for ontology <S,P,O>

### Create the ontologies from the triplet using Protégé tool and:

> List the unique Predicates

> List the unique Subjects

> List the unique Objects


## Implementation:

For this ICP we need to extract three text abstracts from online news articles, blogs, etc. I saved random three articles text in file `input1.txt`, `input2.txt`, and `input3.txt`

Then using a similar program from previous ICP where using spacy we can tokenize and label whether the word is a verb, noun subject, object, etc. From this data and using `textacy` library we can get sub, predicate, obj triplet pairs.
![image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%208/screenshots/create_spo_pair.JPG)

## Description:

Subject, predicate, and objects are the three different components when breaking down a sentence. The subject is the "who" or "what" of the sentence, the predicate is the verb, and the object is any noun or concept that is part of the action of the subject. 

Now, using subject-predicate-object triplets from some text abstracts, construct their ontologies in Protégé, and view them using WebVOWL.

### Output for abstract 1:

![image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%208/screenshots/out1.JPG)


### Output for abstract 2:

![image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%208/screenshots/out2.JPG)


### Output for abstract 3:

![image not found](https://raw.githubusercontent.com/zealpatel1990/KDM_spring_2021_class/main/ICP%208/screenshots/out3.JPG)


## Challenges:

It was an interesting ICP where we needed to go back and refer to previous ICPs for creating ontology and get subject-predicate-object triplets.

## Conclusion:

Good ICP to combined previous ICPs task into one task on real-world text data.