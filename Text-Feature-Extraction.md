# Text Feature Extraction

- [Ref paper](http://www.ijaerd.com/papers/finished_papers/A_review_of_feature_extraction_methods_for_text_classification-IJAERDV05I0489982.pdf)
- [Ref geekforgeeks](https://www.geeksforgeeks.org/feature-extraction-techniques-nlp/)

### Bag of Words
**Bag of words** is a feature extraction method used to train machine learning models. It is one of the fundamental method to convert tokens into features.
- **text-preprocessing** : 
  - convert entire text into lowercase characters
  - remove all punctuations and unnecessary symbols
- **Vocabulary creation** : 
  - from the text create a set of unique word
- **Text vectorization** : 
  - create a matrix of features by assigning a separate column for each word, while each row corresponds to a sentence
  - assign 1 if the word is present in the sentence, and 0 if it is not present 
