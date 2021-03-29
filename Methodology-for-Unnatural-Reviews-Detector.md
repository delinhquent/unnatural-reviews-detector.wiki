# 1. Introduction to Use Case

![](https://dl.dropboxusercontent.com/s/tv5wtmzpfug5u2p/fake_fact.jpg?dl=0)

The scope of the use case is to develop a model to sift out reviews that seem unnatural for L'Oréal based on their products. Anomaly Detection models such as One-Class Support Vector Machine and Isolation Forests are experimented. Evaluation of the models are done mainly using F1, Recall & Precision. We also included Excess Mass & Mass Volumes.

A scoring algorithm is then used to assign each review an impact score. The aim of such a scoring algorithm is to help users to quickly prioritize which reviews should they investigate or take actions against based on its severity (could be in terms of money or brand).


# 2. Methodology of Use Case
## 2.1. Summarized Methodology before Use Case
Data is scrapped using scrapy and can be found via [my teammate's github repository](https://github.com/fatberryz/amazonreviews). After getting the data from Amazon, the data are preprocessed via the [base data generator](https://github.com/junronglau/base-data-generator) where common, basic preprocessing methods are performed before processing in this use case.

## 2.2. Summarized Methodology for Use Case
![Summarized Diagram of Use Case's Methodology](https://dl.dropboxusercontent.com/s/gu64aavt4jh5o8h/summarized_methodology.PNG?dl=0)

The above diagram shows a summarized methodology for this use case. After getting the processed data from the [base data generator](https://github.com/junronglau/base-data-generator), we would conduct feature engineering to help our model to sift out unnatural reviews. As we do not have the ground truth for our dataset, we will need to do labelling before we can train our model. Lastly, we will then assess the impact each reviews has to the business.


# 3. Definition of Unnatural Reviews
![Fake Reviews](https://dl.dropboxusercontent.com/s/7867yg2w2ms1h2b/fact_reviews.jpg?dl=0)

Before we proceed to explain the methodology in-depth, it is important to what is an unnatural review. 

In our use case, we define unnatural reviews as reviews which do not have any predictable pattern that can be easily identified. They can be fake, written by a representative or they might show signs of manipulation (ReviewMeta, 2016).

# 4. Datasets Required

| Dataset  | Source |
| ------------- | ------------- |
| **Reviews**  | Obtained from [Teammate's github repository](https://github.com/fatberryz/amazonreviews)  |
| **Profiles**| Obtained from [Teammate's github repository](https://github.com/fatberryz/amazonreviews)   |
| **Product Information**  | Obtained from [Teammate's github repository](https://github.com/fatberryz/amazonreviews)   |
| **Review Activity**  | Obtained from **reviewer_contributions** column from **Profiles** dataset  |

The dataset required for this use case are as shown in the table above.

# 5. Feature Engineering
## 5.1. Document Representation

| Document Representation | Remarks | Chosen |
| ------------- | ------------- | ------------- |
| **Doc2Vec**  | Each review is treated as a unique document  | :white_check_mark: |
| **TFIDF**  | Importance of identifying important words to a document in a collection or corpus might not be useful for our solution  | :negative_squared_cross_mark: |
| **GloVe**| Took too long to map vector values back to documents (Estimated duration to finish ~4 days)   | :negative_squared_cross_mark: |
| **fastText**  | Took too long to map vector values back to documents (Estimated duration to finish ~4 days)   | :negative_squared_cross_mark: |
| **Word2Vec**  | Took too long to map vector values back to documents (Estimated duration to finish ~4 days)  | :negative_squared_cross_mark: |

One of the features we would like to input into our model is the text of the reviews. Hence, we would need to convert the text into vector values and map it back to their respective documents. Above table shows the different document representation methods which we have tried as well as the remarks on why a document representation method was chosen or not.

## 5.2. Fake Features Framework

```
Fake Features Framework
  ├── Review-Centric Features
  │
  │
  ├── Reviewer-Centric Features
  │   ├── Personal Information 
  │   ├── Review Activity
  │   └── Trust
  │
  └── Product-Centric Features
```

Other than using the reviews' text as features for our model, we followed frameworks from various researches to conduct feature engineering. One of the interesting frameworks which we have replicated was the **Fake Features Framework**. The idea of this framework is to capture contextual and behavioural features. It mainly used **review-centric**, **reviewer-centric** and **product-centric** features. The diagram above shows the structure as well as its components.



# References
ReviewMeta. (2016). Unnatural Reviews and Why We Don’t Use the Word “Fake” - ReviewMeta Blog. Retrieved 29 March 2021, from https://reviewmeta.com/blog/unnatural-reviews-and-why-we-dont-use-the-word-fake/