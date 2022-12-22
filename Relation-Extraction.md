# Relation Extraction
The Relation Extraction from Greek Government Gazette documents is one of the two main tasks we aim to tackle.

We provide two options for the user.  
One, solely based on rules that we manually extracted after carefully studied the structure and writing style of such documents.  
The second one is a machine learning approach that is also subject to a few simple rules.

## Short Description
### Rule-based
The first problem we need to overcome is to extract the parts of text that describe the relations between organizational units and subunits.
For that reason, based on the articles (pointer to PreParser page) that have been already extracted, we further split each of them into paragraphs. 

Τhe key factor of this approach is the existence of a universal rule, i.e. the existence of a colon (:) in paragraphs describing the structure of an organizational unit.

In addition we also apply some [keyword existence](https://github.com/dorg-ihu/gg-extraction-2022/blob/testing/src/kw_dictionary.py) rules on each paragraph so as to create a set of paragraphs that we expect to contain information regarding relations.

Having this set of paragraphs,  
we also utilize a [rule-based named-entity recogntition](https://github.com/dorg-ihu/gg-extraction-2022/blob/testing/rbner/rbNER.py) module that mainly consists of a specific regular expression.
This expression actually describes the following rule:  
* Keep consecutive words that have their first letter capitalized and may contain in-between words like (και)(του)(της)(των)

To ensure that the results from the above regex are valid we also filter them out to contain words like (Διεύθυνση)(Τμήμα) etc.

**EXAMPLE**
```
2.Η Διεύθυνση Ευρωπαϊκής και Διεθνούς Συνεργασίας συγκροτείται από τα ακόλουθα Τμήματα:  
α. Τμήμα Ευρωπαϊκών Υποθέσεων και  
β. Τμήμα Διεθνών Σχέσεων.
```

On the above paragraph which is a typical example, we apply straightforward rules to extract pairs.
* Check if the part of text until the colon contains an entity
* Split the part of text after the colon to individual instances (in this case 2)

If those instances contain words like (Διεύθυνση)(Τμήμα) etc. then are considered as subunits. Thus, we finally form pairs with the initial unit that regex matched and the instances the follow the colon character.

### Machine Learning
* Based on Greek Legal Bert Language Model
* Custom NER
* Custom RE
* Pipeline => Paragraphs/Ner/Clf/PostProcessingRules

## Comparison

Testing both approaches on a custom testset that contains examples from different documents shows that the former can correctly identify around 75-80% of described pairs while the later is measured to perform around 85-90%.

The execution time of RB method is considered inconsequential. However the ML method is expected to grow its execution time based on the number of entities that are recognized. The next figure highlights that for paragraphs with more than 10 entities the ML requires some significant amount of time.

![plot](https://github.com/dorg-ihu/gg-extraction-2022/blob/testing/docs/readme_pics/exec_time.PNG)