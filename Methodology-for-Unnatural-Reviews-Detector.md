# 1. Introduction to Use Case

![](https://dl.dropboxusercontent.com/s/tv5wtmzpfug5u2p/fake_fact.jpg?dl=0)

The scope of the use case is to develop a model to sift out reviews that seem unnatural for L'Oréal based on their products. Anomaly Detection models such as One-Class Support Vector Machine and Isolation Forests are experimented. Evaluation of the models are done mainly using F1, Recall & Precision. Excess Mass & Mass Volumes are also included as part of the evaluation metrics.

A scoring algorithm is then used to assign each review an impact score. The aim of such a scoring algorithm is to help users quickly prioritize which reviews they should investigate or take actions against based on its severity (could be in terms of money or brand).


# 2. Methodology of Use Case
## 2.1. Summarized Methodology before Use Case
Data is scrapped using scrapy and can be found via [my teammate's github repository](https://github.com/fatberryz/amazonreviews). After getting the data from Amazon, the data are preprocessed via the [base data generator](https://github.com/junronglau/base-data-generator) where the common and basic preprocessing methods are performed before being used in this use case.

## 2.2. Summarized Methodology for Use Case
![Summarized Diagram of Use Case's Methodology](https://dl.dropboxusercontent.com/s/gu64aavt4jh5o8h/summarized_methodology.PNG?dl=0)

The above diagram shows a summarized methodology for this use case. After getting the processed data from the [base data generator](https://github.com/junronglau/base-data-generator), feature engineering was conducted to help the model to sift out unnatural reviews. As there is a lack of ground truth for the dataset, an additional step of labelling is required before training the model. After training the model, each review will be accessed a score based on the impact it has to the business.


# 3. Definition of Unnatural Reviews
![Fake Reviews](https://dl.dropboxusercontent.com/s/7867yg2w2ms1h2b/fact_reviews.jpg?dl=0)

Before we proceed to explain the methodology in-depth, it is important to what is an unnatural review. 

In this use case, unnatural reviews are reviews which do not have any predictable pattern that can be easily identified. They can be fake, written by a representative or they might show signs of manipulation (ReviewMeta, 2016). The goal of such unnatural reviews is to misguide the review readers. Unnatural reviews can be classified into three categories, untruthful reviews, brand reviews and non-reviews. Untruthful reviews are involved in
promoting or demoting false reputation of the particular target product. The content of untruthful reviews may contain statement about different features of product. Brand reviews are posted to assault the product provider, manufacturer or distributor. Content of non-reviews is irrelevant to
product on which the review is posted. Content of non-reviews may contain question-answers or advertisements (Kumar & Khattak, 2018).

# 4. Datasets Required

| Dataset  | Source |
| ------------- | ------------- |
| **Reviews**  | Obtained from [Teammate's github repository](https://github.com/fatberryz/amazonreviews)  |
| **Profiles**| Obtained from [Teammate's github repository](https://github.com/fatberryz/amazonreviews)   |
| **Product Information**  | Obtained from [Teammate's github repository](https://github.com/fatberryz/amazonreviews)   |
| **Review Activity**  | Obtained from **reviewer_contributions** column from **Profiles** dataset  |

All of the datasets are scrapped via the Amazon.com platform. They are mainly obtained using [my teammate's github repository](https://github.com/fatberryz/amazonreviews) as mentioned above. Details of the dataset required for this use case are as shown in the table above.

# 5. Feature Engineering
## 5.1. Document Representation

| Document Representation | Remarks | Chosen |
| ------------- | ------------- | ------------- |
| **Doc2Vec**  | Each review is treated as a unique document  | :white_check_mark: |
| **TFIDF**  | Importance of identifying important words to a document in a collection or corpus might not be useful for our solution  | :negative_squared_cross_mark: |
| **GloVe**| Took too long to map vector values back to documents (Estimated duration to finish ~4 days)   | :negative_squared_cross_mark: |
| **fastText**  | Took too long to map vector values back to documents (Estimated duration to finish ~4 days)   | :negative_squared_cross_mark: |
| **Word2Vec**  | Took too long to map vector values back to documents (Estimated duration to finish ~4 days)  | :negative_squared_cross_mark: |

One of the features we would like to incorporate into the model is the text of the reviews. Hence, there is a need to convert the text into their vector values and map it back to their respective documents. Above table shows the different document representation methods experimented along with the reasons on why a document representation method was chosen or not.

## 5.2. Fake Features Framework

```
Fake Features Framework
  ├── Review-Centric Features
  │
  ├── Reviewer-Centric Features
  │   ├── Personal Information 
  │   ├── Review Activity
  │   └── Credibility/Trust
  │
  └── Product-Centric Features
```

Other than using the reviews' text as features for the model, frameworks from various researches were followed and replicated for feature engineering. The **Fake Features Framework** was one of such interesting frameworks. The main idea of this framework is to capture contextual and behavioral features (Kumar & Khattak, 2018) by helping to organize and characterize feature. It considers information from both the user (personal profile, reviewing activity, trusting information and social interactions) and elements from the review (review text) (Barbado, Araque & A. Iglesias, 2019). It mainly used **review-centric**, **reviewer-centric** and **product-centric** features. The diagram above shows the structure as well as its components.

### 5.2.1. Review-Centric Features

### 5.2.2. Reviewer-Centric Features
#### 5.2.2.1. Personal Information
#### 5.2.2.2. Review Activity
#### 5.2.2.3. Credibility/Trust

### 5.2.3. Product-Centric Features

# 6. Labelling Dataset
One of the key challenge for this use case is the absence of a ground of truth that could be used to compare against. Several researchers solved this problem by employing a manual assessment approach to create a ground of truth labeled dataset. A research has also shown that it is difficult for a human to judge whether a review is unnatural or not (Ott, Cardie & T. Hancock, 2013). However, this research is done based on a review-centric approach only. To mitigate this, other researchers carried out their manual assessment approaches by integrating all dimensions (Pieper, 2016).



# 7. Train Model


# References
Barbado, R., Araque, O., & A. Iglesias, C. (2019). A Framework for Fake Review Detection in Online Consumer Electronics Retailers [Ebook] (p. 2). Universidad Politecnica de Madrid. Retrieved from https://arxiv.org/pdf/1903.12452.pdf

Kumar, J., & Khattak, A. (2018). Fake Review Detection Using Behavioral and Contextual Features [Ebook] (pp. 17, 18). Islamabad, Pakistan: Quaid-i-Azam University. Retrieved from https://arxiv.org/pdf/2003.00807.pdf

Ott, M., Cardie, C., & T. Hancock, J. (2013). Negative Deceptive Opinion Spam [Ebook] (p. 3). Cornell University. Retrieved from https://www.aclweb.org/anthology/N13-1053.pdf

Pieper, A. (2016). Detecting Review Spam on Amazon with ReviewAlarm [Ebook] (p. 4). Netherlands: University of Twente. Retrieved from https://essay.utwente.nl/70037/1/Pieper_BA_BMS.pdf

ReviewMeta. (2016). Unnatural Reviews and Why We Don’t Use the Word “Fake” - ReviewMeta Blog. Retrieved 29 March 2021, from https://reviewmeta.com/blog/unnatural-reviews-and-why-we-dont-use-the-word-fake/