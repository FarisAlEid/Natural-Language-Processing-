# Natural-Language-Processing-
This Repository includes our NLP Sentiment Analysis Project using IMDB reviews 
By Faris Mohammed AlEid 2240006339 and Sajad Abdulkareem AlSalem 2240007190

The main target for this project is to accurately be able to clasify movie reviews as negative or positive with strong emphasis on negation words while comparing DistilBert (Lighter version of BERT Pre-trained model)
and a traditional classifier 

## Dataset
the public IMDb Large Movie Review Dataset released by Maas et al. through Stanford
(ai.stanford.edu/-amaas/data/sentiment/). It contains approximately 50,000 labeled reviews: 25,000 positive and 25,000
negative. The Original training and test sets each contain reviews, with 12,500 per class.

## Our Methods
Method 1: TF-IDF word unigrams and bigrams with Logistic Regression.
For the baseline, development experiments Will assess lowercasing, contraction expansion,
tokenization, lemmatization, and stopword removal that preserves negation words such as "not," "no," and "never."

Method 2 fine-tunes pretrained DistilBERT
With a classification head. 
DistilBERT will retain contextual wording and use its pretrained tokenizer, checkpo (It-specific casing, and a documented
maximum input length.
