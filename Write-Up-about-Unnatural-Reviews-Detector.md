# 1. Introduction to Use Case
![](https://dl.dropboxusercontent.com/s/tv5wtmzpfug5u2p/fake_fact.jpg?dl=0)

The scope of the use case is to develop a model to sift out reviews that seem unnatural for L'Oréal based on their products. Anomaly Detection models such as One-Class Support Vector Machine and Isolation Forests are experimented. Evaluation of the models are done mainly using F1, Recall & Precision.

A scoring algorithm is then used to assign each review an impact score. The aim of such a scoring algorithm is to help users quickly prioritize which reviews they should investigate or take actions against based on its severity (could be in terms of money or brand).

# 2. Literature Review

There are multiple researches which explores different methodology to tackle this problem. Some researchers used feature engineering, some used different types of learning besides supervised approach while some researchers used mathematics. In this use case, 4 interesting papers was focused on and have incorporated their methodology or tool as part of our methodology or analysis.

The first paper, A Framework for Fake Review Detection in Online Consumer Electronics Retailers, is written by Barbado, Araque and A. Iglesias. In this paper, they proposed a feature framework for detecting fake reviews known as Fake Features Framework. The framework mainly aims to extract contexual and behavioral patterns of the reviews or reviewers  (Barbado, Araque & A. Iglesias, 2019). This framework has been adopted as part of our feature engineering process.

The second paper, Fake Reviews Detection through Analysis of Linguistic Features, is written by Abri, Gutierrez, Namin, S. Jones and R. W. Sears. The paper explores a natural language processing approach to identify fake reviews. It also presented a detailed analysis of linguistic features for distinguishing unnatural and natural reviews. 15 linguistic features were measured based on their significance and importance towards the classification schemes employed. They discovered that unnatural reviews tend to include more redundant terms and pauses, and generally contain longer sentences (Abri, Gutierrez, Namin, S. Jones & R. W. Sears, 2020). 

The third paper, Review spam detection using active learning, is written by Hossain and Muhammad Shah. In this paper, they explored opportunities of introducing active learning for detecting unnatural reviews. This approach also produces a labeled dataset from the unlabeled data in the process which might be used as labeled dataset in future exertions (Hossain & Muhammad Shah, 2016).

The last paper, Opinion Fraud Detection in Online Reviews by Network Effects, is written by L. Akoglu, R. Chandy and C. Faloutsos. They proposed a novel framework called FRAUDEAGLE which exploits the network effects to automatically detect fraudulent users and unnatural reviews in online review networks. They developed a scoring algorithm which computes scores for 3 types of objects: reviews (unnatural/natural), users (honest/fraud), and products (good/bad quality). FRAUDEAGLE is general and applicable to several types of review networks. It is also unsupervised which means that users do not require any prior knowledge or side information but can be used if it exists (L. Akoglu, R. Chandy & C. Faloutsos, 2013). This framework has also been used as part of our analysis.

# 3. Methodology of Use Case
## 3.1. Summarized Methodology before Use Case
Data is scrapped using scrapy and can be found via [my teammate's GitHub repository](https://github.com/fatberryz/amazonreviews). After getting the data from Amazon, the data are preprocessed via the [base data generator](https://github.com/junronglau/base-data-generator) where the common and basic preprocessing methods are performed before being used in this use case.

## 3.2. Summarized Methodology for Use Case
![Summarized Diagram of Use Case's Methodology](https://dl.dropboxusercontent.com/s/gu64aavt4jh5o8h/summarized_methodology.PNG?dl=0)

The above diagram shows a summarized methodology for this use case. After getting the processed data from the [base data generator](https://github.com/junronglau/base-data-generator), feature engineering was conducted to help the model to sift out unnatural reviews. As there is a lack of ground truth for the dataset, an additional step of labelling is required before training the model. After training the model, each review will be accessed based on the impact it has to the business.


# 4. Definition of Unnatural Reviews
![Fake Reviews](https://dl.dropboxusercontent.com/s/7867yg2w2ms1h2b/fact_reviews.jpg?dl=0)

Before we proceed to explain the methodology in-depth, it is important to what is an unnatural review. 

In this use case, unnatural reviews are reviews which do not have any predictable pattern that can be easily identified. They can be fake, written by a representative or they might show signs of manipulation (ReviewMeta, 2016f). The goal of such unnatural reviews is to misguide the review readers. Unnatural reviews can be classified into three categories, untruthful reviews, brand reviews and non-reviews. Untruthful reviews are involved in
promoting or demoting false reputation of the particular target product. The content of untruthful reviews may contain statement about different features of product. Brand reviews are posted to assault the product provider, manufacturer or distributor. Content of non-reviews is irrelevant to
product on which the review is posted. Content of non-reviews may contain question-answers or advertisements (Kumar & Khattak, 2018).

# 5. Datasets

| Dataset  | Source | Description | Remarks |
| ------------- | ------------- | ------------- | ------------- |
| **Reviews**  | Obtained from [Teammate's GitHub repository](https://github.com/fatberryz/amazonreviews)  | This dataset contains the metadata scrapped from Amazon | Contains 13 columns with 85,126 records |
| **Profiles**| Obtained from [Teammate's GitHub repository](https://github.com/fatberryz/amazonreviews)   | This dataset contains the metadata scrapped from Amazon | Contains 11 columns with 66,099 records |
| **Product Information**  | Obtained from [Teammate's GitHub repository](https://github.com/fatberryz/amazonreviews)   | This dataset contains the metadata scrapped from Amazon | Contains 9 columns with 102 records |
| **Review Activity**  | Obtained from **reviewer_contributions** column from **Profiles** dataset  | This dataset contains the metadata scrapped from Amazon | Contains 11 columns with 552,656 records |

All of the datasets are scrapped via the Amazon.com platform. They are mainly obtained using [my teammate's github repository](https://github.com/fatberryz/amazonreviews) as mentioned above. Using the base data generator and DVC pipeline, the data are pulled and obtained. Details of the dataset required for this use case are as shown in the table above.
The dataset for the users’ review activity can only be obtained from the `reviewer_contributions` column from the Profiles dataset. The data is in a list of dictionaries and requires data manipulation to transform the data into a structured table.

# 6. Feature Engineering
## 6.1. Document Representation

| Document Representation | Remarks | Chosen |
| ------------- | ------------- | ------------- |
| **Doc2Vec**  | Each review is treated as a unique document  | :white_check_mark: |
| **TFIDF**  | Importance of identifying important words to a document in a collection or corpus might not be useful for our solution  | :negative_squared_cross_mark: |
| **GloVe**| Took too long to map vector values back to documents (Estimated duration to finish ~4 days)   | :negative_squared_cross_mark: |
| **fastText**  | Took too long to map vector values back to documents (Estimated duration to finish ~4 days)   | :negative_squared_cross_mark: |
| **Word2Vec**  | Took too long to map vector values back to documents (Estimated duration to finish ~4 days)  | :negative_squared_cross_mark: |

One of the features which we would like to incorporate into the model is the text of the reviews. Hence, there is a need to convert the text into their vector values and map it back to their respective documents. Above table shows the different document representation methods experimented along with the reasons on why a document representation method was chosen or not.

## 6.2. Fake Features Framework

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

For the full list of features engineered, please visit the [Fake Features Framework](https://github.com/delinhquent/unnatural-reviews-detector/wiki/Fake-Features-Framework) page. Below are some interesting examples for each of the features.

### 6.2.1. Review-Centric Features
![Examples of Review-Centric Features](https://dl.dropboxusercontent.com/s/cuez0hursti15ih/review_centric_features.png?dl=0)

Review-centric features refer to information relating to the review such as length of review and sentiment analysis (Barbado, Araque & A. Iglesias, 2019). Reviews are also evaluated if they are incentivized or are written based on a sample. An example of incentivized reviews would be “I have received this product for a discount in exchange for my honest review” (ReviewMeta, 2016b). How we identify sample reviews are based on the word, “sample” (ReviewMeta, 2016d). The reason why such features are engineered is because these reviews are not as credible as they are not written based on the reviewers’ authentic experience.

### 6.2.2. Reviewer-Centric Features
Reviewer-Centric features consider information related to how users behave in a social network (Barbado, Araque & A. Iglesias, 2019). This features has 3 sub-components, personal, review activity & trust. 

#### 6.2.2.1. Personal Information
| Features | Definition |
| ------------- | ------------- |
| **Brand Repeaters**  | have reviewed more than one product by L’Oréal (ReviewMeta, 2016a) |
| **Brand Loyalists**| have written multiple reviews, of which 50% or more are for L’Oréal (ReviewMeta, 2016a) |
| **Brand Monogamists**  | have reviewed multiple products but all of them are for L’Oréal (ReviewMeta, 2016a)  |
| **One-Hit Wonders**  | users who have written one review (ReviewMeta, 2016e) |
| **Single-Day Reviewers**  | users who have posted multiple reviews but have posted all of them in a single day (ReviewMeta, 2016e) |

This is the first component of the reviewer-centric features, personal information. Personal information refers to the information related to the reviewers' profile, such as the self description written by the user (Barbado, Araque & A. Iglesias, 2019). Other examples of personal information are the ranking & badges found in the reviewers' profiles on Amazon. Features such as whether they are Brand Repeaters, Brand Loyalists, Brand Monogamists, One-Hit Wonders & Single-Day Reviewers are also included. The definitions of these features can be found in ReviewMeta.com. These features can quickly give us a sensing of the reviewers’ characteristic which might also contribute to whether a review is unnatural. For example, single-day reviewers are less credible because they haven’t shown a long term commitment to the reviewing platform. This lack of long-term commitment may be indicative that the reviewer is posting biased reviews (ReviewMeta, 2016e).  

#### 6.2.2.2. Review Activity
![Examples of Reviewer-Centric Features (Review Activity)](https://dl.dropboxusercontent.com/s/0brjdk1ykvbsosd/reviewer_centric_features%28review_activity%29.png?dl=0)

This is the second component of the reviewer-centric features, the Review Activity which is related to the way the user posts his reviews (Barbado, Araque & A. Iglesias, 2019) like number of verified reviews and number of reviews posted. In this example, we can see that the distribution of verified reviews are normally distributed across the reviewers, centering about 7 and 12 verified reviews. This might increase the credibility of the reviews which was posted by the user as the user has been verified in purchasing the product

#### 6.2.2.3. Credibility/Trust
![Examples of Reviewer-Centric Features (Trust)](https://dl.dropboxusercontent.com/s/1u01gldju39az1l/reviewer_centric_features%28trust%29.png?dl=0)

This is the last component of the review-centric features, trust. Trust aims at pointing out inconsistencies or abnormal behavior in the user review activity (Barbado, Araque & A. Iglesias, 2019) like how similarity between the review posted and the product’s information. A feature called Reviewer Ease Score was also engineered as shown above. This is done by calculating the average rating from the reviewers’ past reviews. The higher the score, the easier to please the reviewer. In the screenshot shown in the right, we can observe that this reviewer always post a 1-star review. This indicates that this reviewer is difficult to please. Hence, the reviews which this reviewer has posted might not be trustable (ReviewMeta, 2016c). 


### 6.2.3. Product-Centric Features
![Examples of Product-Centric Features](https://dl.dropboxusercontent.com/s/0vbkk68kq7p4ifj/product_centric_features.png?dl=0)

Product-Centric features are information relating to product information such as name, price and description (Kumar & Khattak, 2018). Other features such as looking into the distribution of One-Hit Wonder for each product are also included. For example,  if a product has a high percentage of One-Hit Wonders, it might indicate that there is review manipulation occurring (ReviewMeta, 2016e).


# 7. Labelling Dataset
One of the key challenge for this use case is the absence of a ground of truth that could be used to compare against. Several researchers solved this problem by employing a manual assessment approach to create a ground of truth labeled dataset. A research has also shown that it is difficult for a human to judge whether a review is unnatural or not (Ott, Cardie & T. Hancock, 2013). However, this research is done based on a review-centric approach only. To mitigate this, other researchers carried out their manual assessment approaches by integrating all dimensions (Pieper, 2016).

|  | Unnatural Reviews | Natural Reviews |
| ------------- | ------------- | ------------- |
|1. | Same reviews posted on the **same** product but from **different** users on the same day | If they are verified purchase, have helpful votes >= 10 & user’s ranking in Amazon is high |
|2. | Same reviews posted on **different** products but from the **same** user on the same day | Verify if they should be unnatural reviews (Screenshot below) |

For this use case, a rule-based approach was used to manually label the dataset. The rules can be seen from the above table. Unnatural reviews are defined as the same reviews being posted on the same product but from different users on the same day or the same reviews being posted on different products but from the same user on the same day. Natural reviews are verified purchases, have more than or equals to 10 helpful votes & the users have a high ranking in Amazon. However, there is still a need to check whether these natural reviews should be labelled as unnatural reviews instead as shown in the screenshot below and boxed in red. Although they have met our criteria of being a **natural review**, they should be labelled as **unnatural review**.

![Examples of Dataset (Labelled) ](https://dl.dropboxusercontent.com/s/fdj87xplqzwxbax/labelling_dataset_example.png?dl=0)

![Distributions of Labels ](https://dl.dropboxusercontent.com/s/2mtv7924iag7t6z/labels_distribution.png?dl=0)

Out of 80,000 records which we have scrapped from Amazon, we only managed to label 1,900 of them as natural or unnatural reviews. About 76% of the 1,900 records are labelled as natural while the remaining 24% are labelled as unnatural.

# 8. Identifying Unnatural Reviews
## 8.1. Anomaly Detection Models
| Type of Model | sklearn | PyOD |
| ------------- | ------------- | ------------- |
| Outlier Ensembles | Isolation Forest  | Isolation Forest |
| Proximity-Based | Local Outlier Factor  | Local Outlier Factor |
| Proximity-Based | N/A  | Histogram-based Outlier Detection |
| Probabilistic-Based | N/A  | Copula Based Outlier Detector |
| Boundary-Based | N/A | One-Class Support Vector Machine |

Various anomaly detection models were experimented from sklearn & [Python Outlier Detection (PyOD)](https://github.com/yzhao062/pyod). All features which have been engineered are used and normalized before fitting into the respective models. More details about the models experimented can be found in the [Anomaly Detection Models](https://github.com/delinhquent/unnatural-reviews-detector/wiki/Anomaly-Detection-Models) page.

## 8.2. Motivation for Using Anomaly Detection Models
In the business world, the application of these techniques to fraud detection is of a special interest, driven by the great losses companies endure because of such fraudulent activities (A. Vasarhely & Issa, 2011).
Furthermore, the hypothesis is that anomalies only occur very rarely in the data, and their features differ from the normal instances significantly. Similar to the outliers in Gaussian distribution where anomalies are the data points which are far away from the mean of the population. A subfield of machine learning focused on this problem is referred to as one-class classification (Zhang, 2020).

## 8.3. Model Pipeline
![Model Pipeline ](https://dl.dropboxusercontent.com/s/cszkw16bfhxs6c8/model_pipeline.png?dl=0)

Above diagram shows how the dataset is being fitted into the model for training.

To summarized, the steps taken to train and evaluate the models are as follows:
1) The dataset should consists of both labelled (Unnatural & Natural) & unlabeled reviews.
2) The dataset would be split into training and testing data. The training data should only contain information about one class and only a small portion of the training data would be used as test dataset for evaluation. This is to allow the model to be trained to identify patterns of that one class. In this use case, data points from the natural reviews are fitted into the model. Hence, when a new data point is introduced to the model, and if that data point does not belong to the training class, it will be classified as 'anomaly' or 'outlier'.
3) Evaluation of the model is based on natural & unnatural reviews, not on the unlabeled data. F1 score, recall and precision are used as evaluation metrics.


## 8.4. Baseline Model Performance
![Baseline Model Performance ](https://dl.dropboxusercontent.com/s/nxcpvh3cvwj1cdm/baseline_model_evaluation.png?dl=0)

After training and evaluating all the models mentioned in [Section 7.1.](https://github.com/delinhquent/unnatural-reviews-detector/wiki/Methodology-for-Unnatural-Reviews-Detector#71-anomaly-detection-models), we analyzed the results.

| Model | F1 | Precision | Recall | Execution Time |
| ------------- | ------------- | ------------- | ------------- |------------- |
| Isolation Forest (sklearn) |  0.04 | 0.22 | 0.02 | 00:17:58 |
| Local Outlier Factor (sklearn) |  0.14 | 0.25 | 0.1 | 00:42:21 |
| Copula Based Outlier Detector (PYoD) | 0.15 | **0.29** | 0.1 | 00:38:27 |
| Histogram-based Outlier Detection (PYoD) |  0.14 | 0.27 | 0.1 | 00:08:42 |
| Isolation Forest (PYoD) |  0.09 | 0.23 | 0.05 | 00:18:32 |
| Local Outlier Factor (PYoD) | 0.18  | 0.25 | 0.14 | 00:42:45 |
| One-Class Support Vector Machine (PYoD) | **0.23** | **0.29** | **0.19** | 00:22:04 |
 
Based on the result, the best baseline model is the One-Class Support Vector Machine (OCSVM). It achieved an F1 of 0.22, Precision of 0.29 & Recall of 0.19. The results were unsatisfactory and there is a need to improve the score. Since OCSVM has the best performance out all of the models, efforts to improve the score were focused to this model.

## 8.5. Final Model Performance
![Full Overview of Labels ](https://dl.dropboxusercontent.com/s/ne6bjwldfy4thx2/labels_distribution_full.png?dl=0)

Previously, the model was only trained with 1,900 records. The above diagram shows the full distribution of the labels used for the dataset. Around 3% of the entire dataset is labelled so there might be a lack of training samples for the model to learn more about the pattern. Using the same rules shared in [Section 7.](https://github.com/delinhquent/unnatural-reviews-detector/wiki/Methodology-for-Unnatural-Reviews-Detector#7-labelling-dataset), 100 more records were labelled. The model was then re-trained has an improved F1 score of 0.38. This shows that the training size might be too small and was not a true representative of the feature distribution of the dataset.

![Final Model Performance ](https://dl.dropboxusercontent.com/s/807h05ox9oxasi1/final_model_evaluation.png?dl=0)

To avoid introducing more human biasness into the model, Synthetic Minority Oversampling TEchnique (SMOTE) was used as a data augmentation technique to create more training samples for the model. This has proven to be effective as various number of training samples were created and experimented. 

![Full Overview of Labels ](https://dl.dropboxusercontent.com/s/qhp00fadr4u9sop/smote.png?dl=0)

SMOTE is a technique in which the minority class is over-sampled by creating 'synthetic' examples rather than by over-sampling with replacement. Synthetic examples are generated in a less application-specific manner, by operating in “feature space” rather than 'data space' (V. Chawla, W. Bowyer, O. Hall & W. Philip, 2002).

| Training Sample Size | F1 | Precision | Recall | Execution Time |
| ------------- | ------------- | ------------- | ------------- |------------- |
| 1,900 |  0.23 | 0.29 | 0.19 | 00:22:04 | 
| 2,000 |  0.379 | 0.369 | 0.390 | 00:36:06 |
| 20,000 | 0.712 | **0.776** | 0.657 | 00:54:15 |
| 40,000 |  0.715 | 0.772 | 0.667 | 01:10:42 |
| 80,000 |  0.714 | 0.769 | 0.667 | 02:40:48 |
| 100,000 | **0.716**  | 0.770 | **0.67** | 03:17:18 |

A range of training sample size were created and experimented with the model (20,000, 40,000, 80,000 and 100,000). Based on the diagram above, 20,000 training samples would be required to train a good and effective model as there are no significant changes in F1, Precision and Recall score as we gradually increased the training sample size

![Feature Importance ](https://dl.dropboxusercontent.com/s/8lqx9dnsaweqkfb/feature_importance.png?dl=0)

The above diagram shows the top 10 features which are has the highest contribution to the model's output. For review-centric features, the number of words used, the number of helpful votes and the sentiment of the reviews highly influenced the model's decision on determining whether a review is natural or unnatural. For profile-centric features, the average helpful votes received by the reviewer, the badges obtained by the reviewer, the proportion of reviews posted on the same day as well as the reviewers' ranking plays a significant role to the model's output. For product-centric features, the total number of reviews and total number of never-verified reviewers contributes significantly to the model's output.

# 9. Impact Scoring Algorithm
| Category | Heuristic | Description |
| ------------- | ------------- | ------------- |
| Review-Centric | Recency of Review  | The more recent the review is, the higher the score. |
| Review-Centric | Model’s Confidence of Review being Unnatural  | A weighted score of the model’s confidence towards its output. |
| Review-Centric | Number of Helpful Votes | The higher the helpful votes for the review, the higher the score. |
| Reviewer-Centric | Suspicious Score of Reviewer | Reviewers who are neither a brand repeater, loyalist or monogamists. They would be even more suspicious if they tend to post more than 1 reviews in a single day or has never written a verified purchaser review or has deleted reviews in their history. |
| Reviewer-Centric | Number of Unnatural Reviews Detected over Total Reviews Posted | The higher the proportion of fake reviews posted by reviewer, the more suspicious the reviewer is. |

The aim of this impact scorer algorithm is to help users to quickly prioritize which reviews should they investigate or take actions against based on its severity. Therefore, a set of heuristics can be used to assess the impact. The heuristic can be divided into two categories, review-centric & reviewer-centric. 

An example of a review-centric heuristic would be to account for the recency of the reviews. A more recent review would have a higher score than a review which is posted 1 year ago in this heuristic. Number of helpful votes is another heuristics which can be used because if a review has lots of helpful votes, it might be seen as credible by other users. However, if the model determines that the review is fake, it would have a huge impact for L'Oréal.

This set of heuristics can be changed depending on what the business values and businesses could also assign weights to this heuristics if they find a heuristic to be more important than the other.

# 10. Interesting Findings & Recommendations
## 10.1. Interesting Findings

After getting the results from the model, an investigation to discover which reviewers are contributing unnatural reviews, what are the common characteristics between these reviewers & what is their posting behavior was conducted to determine if these reviewers or reviews are indeed unnatural.
### 10.1.1. Distribution of Suspicious Reviewers

![Proportion of Suspicious Reviewers ](https://dl.dropboxusercontent.com/s/j8ma7vdepu5egej/suspicious_reviewers_proportion.png?dl=0)

18% of the reviewers are indicated as suspicious and will be focused on to investigate further. Suspicious reviewers are reviewers who posted more than 1 unnatural reviews as deemed by the model. As one of our investigation tasks is to visualize the connections between the suspicious reviewers via network analysis, there is a need to reduce the number of reviewers before generating the network as the number of reviewers in the dataset is too high (12,298 reviewers).

Fraud Eagle Scoring algorithm is used and reviewers who have anomalous score higher than 0.9 were retained, lowering the number to 223 reviewers. The aim of Fraud Eagle is finding fraudsters and fake reviews given by them. The Fraud Eagle algorithm assumes that the review data are represented in a bipartite graph. This bipartite graph has two kinds of nodes; reviewers and products. One reviewer node and one product node are connected if the reviewer posts a review to the product. In other words, an edge in the graph represents a review. Each review has a rating score and is normalized into a range between 0 and 1 (L. Akoglu, R. Chandy & C. Faloutsos, 2013).


### 10.1.2. Profiles of Suspicious Reviewers

![Features of Reviewers in Clusters ](https://dl.dropboxusercontent.com/s/fslnkbmn1wo79gd/suspicious_reviewers_clusters_characteristics.png?dl=0)

From the above diagram, all of the reviewers are neither brand monogamists, loyalist nor repeats. Furthermore, they do not have any verified purchases in their review history. These characteristics show signs of potential brand haters with malicious intent. A network will be generated to investigate further.

# 10.1.3. Network Analysis of Suspicious Reviewers

![Reviewers Network ](https://dl.dropboxusercontent.com/s/y772tdw4fei4ba3/suspicious_reviewers_network.png?dl=0)

Suspicious reviewers are connected to one another if they have reviewed 2 or more products in common. Above diagram shows a network which mostly comprises of two types of nodes, blue and red. Red nodes indicates a few common reviews with one another, less than or equals to average number of common reviews. Blue nodes indicates multiple common reviews with one another, more than average number of common reviews. Blue nodes might be masterminds behind the unnatural reviews.

# 10.1.4. Time Series Analysis of Reviews Posted

![Reviewers Time Series ](https://dl.dropboxusercontent.com/s/m1fa34jysm18iro/suspicious_reviewers_time_series.png?dl=0)

A time-series analysis was then conducted to analyze how the two types of nodes are posting their reviews for the past three years. There are not much activity for the blue nodes which could indicate that this accounts might be legitimate accounts and the users are afraid of having their accounts getting banned. However, based on the red nodes, a spike in June 2018, July 2019 and July 2020 can be observed. These spikes happens to fall around Amazon Prime Day. Amazon Prime Day refers to a Black Friday-like discount day that provides members-only access to special deals for Amazon Prime customers. Amazon Prime Day typically occurs each summer on the second Tuesday in July (Stroud, n.d.). On the other hand, there is not much activity happening for the blue nodes.

This finding is in line with Fakespot which is a New York-based startup that tracks fraudulent reviews on Amazon and other e-commerce sites. They also found that fake, promotional, paid, or otherwise inauthentic reviews has constantly been increasing from 2017 to 2018 (Z. Morris, 2019). Hence, L'Oréal could pay more attention when Amazon Prime Day is getting closer.

# 10.1.5. Ratings Given by Suspicious Reviewers during Amazon Prime Day

![Red Nodes' Statistics ](https://dl.dropboxusercontent.com/s/5ymob6mezfir40i/suspicious_reviewers_stats.png?dl=0)

The above table shows the total stars given, number of reviews, average stars given, minimum stars given and maximum starrs given by the red nodes during June 2018, July 2019 and July 2020 respectively. The stars given were negative as they mainly consists of 1 and 2 stars. This further support that these reviewers could be potential brand haters with malicious intents. These reviewers could be "bot" or "fake" accounts as they could be hired by L'Oréal's competitors to demote false reputation of L'Oréal.

# 10.1.6. Products Posted by Suspicious Reviewers during Amazon Prime Day

![Products Posted by Suspicious Reviewers during Amazon Prime Day](https://dl.dropboxusercontent.com/s/00v9f87qdpkugbs/unnatural_reviews_products.png?dl=0)

The bar chart shows the number of unnatural reviews posted for each product over 2018, 2019 and 2020. The table shows the ranking of the products in terms of reviews during 2018, 2019 and 2020. There are two key observations which can be deduced from the above diagrams. The first observation is that the number of unnatural reviews posted during 2019 and 2020 happens to be top 10 in review ranking in their respective years. This further supports that L'Oréal could indicate be facing an attack by their competitors to demote their reputation. The second observation is that the Revitalift series seems to be under attack recently. However, it is still too quick to conclude that these reviews are indeed unnatural.


# 10.1.7. Reviews Posted by Suspicious Reviewers during Amazon Prime Day

![Reviews Posted by Suspicious Reviewers during Amazon Prime Day](https://dl.dropboxusercontent.com/s/h16hjsyg5r35ffb/suspicious_reviewers_wordcloud.png?dl=0)

Each word cloud represents a product from 2018, 2019 or 2020. Each row represents a product and each column represent 2018, 2019 and 2020 respectively. A quick observation is that most of the reviews seem to suggest that the products seemed to have defects which leads to its poor star rating. However, there is still a need to investigate further and confirm if these products truly have defects during these periods. This can also be leveraged by the other [use case](ttps://github.com/junronglau/product-defects-identificatio) where we try to identify defects amongst the reviews. 

However, there is only 1 product (L'Oréal Paris Revitalift Moisturizer Hyaluronic) which seems suspicious as it only mentioned not to waste money on this product but did not specify any reasons to support this statement. Therefore, these reviews could indeed be unnatural.


## 10.2. Recommendations to Take Against Suspicious Reviewers
![Recommendations ](https://dl.dropboxusercontent.com/s/a8b3t4yu1m85gvu/recommendations.PNG?dl=0)

After analyzing the reviews and confirming that the reviews are unnatural, actions could be taken against the reviews or reviewers. Some recommendations of actions which can be taken could be to report these suspicious reviewers or reviews to Amazon. If it is possible to identify who is responsible, legal lawsuit can be taken. Working closely with Amazon to mitigate against unnatural reviews when detected early is also another possibility as this could potentially prevent negative experiences and increase the likelihood of legitimate positive reviews (Dalpiaz, 2020).

# 11. Error Analysis
![Error Analysis ](https://dl.dropboxusercontent.com/s/2uf5zjz9xcf3vkp/error_analysis.PNG?dl=0)

The above diagram shows the word cloud of the results from the models against the actual label. The word clouds are arranged in according to their True Positive, False Positive, False Negative & True Negative.

From the above diagram, there is no distinctive or specific words used by the users across the reviews as a lot of common words ('use, 'skin', 'like' and 'feel') can be observed. These common words might have introduced noise into the model which could have contributed to the misclassification of the reviews. In one of the experiments, Doc2Vec values were not fitted into the model. However, the F1 and Recall has dropped to 0.671 and 0.565 respectively.  On the other hand, Precision has increased to 0.825. This indicates that although the results are not interpretable to humans, there are still some sort of patterns in the text which can help the model differentiate between natural and unnatural reviews. An alternative would be to remove these common words as stop words during the preprocessing stage. 

The uninterpretable results (visualized from the wordcloud) could also be caused by how advanced bots has become as it is becoming more increasingly difficult to differentiate from humans. Researchers from University of Chicago has managed to train a bot to write fake reviews and was proven difficult for human to distinguish which reviews are written by the bot or actual humans. This highlights how easily these systems are able to mimic human in writing reviews (Yao, Viswanath, Cryan, Zheng & Y. Zhao, 2017).


# 12. Gap Analysis
Due to the nature of the problem, it is costly and time-consuming to rely on human labour to detect unnatural reviews. Due to time-constraint and limited resources available, the dataset is currently labelled using one or two rules on whether it is natural or not. As such, the evaluation may not be the most accurate as there is minimal domain knowledge being applied when labelling the dataset. This might lead to labelling the dataset wrongly. 

Domain experts and a comprehensive set of rules could be used if time and resource permits. For example, Anna-Theres Pieper recruited two business students from the University of Twente with experience in online shopping to act as human judges. They are then instructed to identify natural or unnatural reviews based on signals or decision rules which were provided to them during the research. It is also important to note that the human judges should only treat these signals as a help for making the labeling decision. They should get a complete picture of the reviewer and base their decision on a combination of the different signals and their personal, intuitive judgment. For example, a person who always writes first reviews could be a lead user. However, if his/her reviews are additionally very short, display a one-sided opinion and are non-verified purchases, it might be an unnatural review. To add on, an inter-evaluator agreement between the judges could be included to make a final decision on the labels by using Cohen’s Kappa which also acted as a quality indicator for the proposed manual assessment approach (Pieper, 2016). 

# 13. Future Work
## 13.1. Positive-Unlabeled Learning instead of SMOTE
Instead of doing SMOTE to increase our training sample size as mentioned in [Section 8.5.](https://github.com/delinhquent/unnatural-reviews-detector/wiki/Write-Up-about-Unnatural-Reviews-Detector#85-final-model-performance), Positive-Unlabeled Learning can be used. Positive-Unlabeled Learning have been studied in the recent year to reduce the human effort of labeling the negative training examples. All positive and unlabeled learning methods work in two steps. The first step is to fine out reliable negative examples from set of unlabeled examples and the second step is to construct the classifier from positive examples and the extracted reliable negative example from step 1. However, all of the methods differ from each other in the way how they extract the reliable negative examples and the classifier used for training (Vishwakarma, 2015).

This method might be more accurate as compared to SMOTE as SMOTE creates 'synthetic' data points which might also skew the accuracy of the model.

## 13.2. Self-Attentive, Multi-Context Embeddings
Instead of using [Doc2Vec](https://github.com/delinhquent/unnatural-reviews-detector/wiki/Methodology-for-Unnatural-Reviews-Detector#51-document-representation), Self-Attentive, Multi-Context embeddings such as Context Vector Data Description (CVDD) can be used. As seen in [Section 11.](https://github.com/delinhquent/unnatural-reviews-detector/wiki/Write-Up-about-Unnatural-Reviews-Detector#11-error-analysis), although the model is able to achieve a decent F1 score of 0.716, it is still difficult to understand which words in the review helps the model to differentiate between natural and unnatural review. This might indicate that there could be some contextual pattern which helps the model to differentiate these reviews. Therefore, CVDD could be used.

CVDD builds upon word embedding models to learn multiple sentence representations that capture multiple semantic contexts via the self-attention mechanism. Modeling multiple contexts enables the model to perform contextual anomaly detection of sentences and phrases with respect to the multiple themes and concepts present in an unlabeled text corpus. These contexts in combination with the self-attention weights can make results highly interpretable (Ruff, Zemlyanskiy, Vandermeulen, Schnake & Kloft, 2019).

# 14. Conclusion
Using the Fake Features Framework, additonal features have been engineered to capture contextual and behavioral features of the dataset. As there are no ground truth to the dataset, manual labelling is required. The model is able to perform decently well after conducting SMOTE to increase the training sample size but a better approach would be to use positive-unlabeled learning. An impact scoring algorithm was also done with the aim to help users prioritize reviews which has the greatest impact to the business and take necessary actions for them. Through this use case, we hope that our analysis and model can help to fuel and combat against unnatural reviews to improve the relevant stakeholders' experiences to shop in Amazon.


# References
Abri, F., Gutierrez, L., Namin, A., S. Jones, K., & R. W. Sears, D. (2020). Fake Reviews Detection through Analysis of Linguistic Features [Ebook]. Texas Tech University. Retrieved from https://arxiv.org/pdf/2010.04260.pdf

A. Vasarhely, M., & Issa, H. (2011). Application of Anomaly Detection Techniques to Identify Fraudulent Refunds [Ebook]. Retrieved from https://poseidon01.ssrn.com/delivery.php?ID=115120071099086011079064110101098081006040072045048074065007107125072118119111002029030006032052005113101001109110074092028105021043008005016104107031126017098115102028065038094080109102003080001068084116019027100088095087002110067084091067113096009067&EXT=pdf&INDEX=TRUE

Barbado, R., Araque, O., & A. Iglesias, C. (2019). A Framework for Fake Review Detection in Online Consumer Electronics Retailers [Ebook] (p. 2). Universidad Politecnica de Madrid. Retrieved from https://arxiv.org/pdf/1903.12452.pdf

Dalpiaz, H. (2020). Combatting Fake Reviews on Amazon - Marketplace Strategy. Retrieved 2 April 2021, from https://marketplacestrategy.com/blog/combatting-fake-reviews-on-amazon/#:~:text=Steps%20Your%20Brand%20Can%20Take&text=Fake%20reviews%20can%20be%20reported,fake%20reviews%20before%20they%20happen

Golbeck, J. (2013). Analyzing the Social Web [Ebook]. Retrieved from https://www.sciencedirect.com/science/article/pii/B9780124055315000031

Golbeck, J. (2015). Introduction to Social Media Investigation [Ebook]. Retrieved from https://www.sciencedirect.com/science/article/pii/B9780128016565000214

Hossain, M., & Muhammad Shah, F. (2021). Review spam detection using active learning [Ebook]. Retrieved from https://www.researchgate.net/profile/Faisal-Shah-8/publication/311256239_Review_spam_detection_using_active_learning/links/5c546fa792851c22a3a12f5a/Review-spam-detection-using-active-learning.pdf

Kumar, J., & Khattak, A. (2018). Fake Review Detection Using Behavioral and Contextual Features [Ebook] (pp. 17, 18). Islamabad, Pakistan: Quaid-i-Azam University. Retrieved from https://arxiv.org/pdf/2003.00807.pdf

L. Akoglu, R. Chandy, & C. Faloutsos. (2013). Opinion fraud detection in online reviews by network effects [Ebook]. Retrieved from https://www.aaai.org/ocs/index.php/ICWSM/ICWSM13/paper/viewFile/5981/6338

Mukherjee, A., Venkataraman, V., Liu, B., & Glance, N. (2013). What Yelp Fake Review Filter Might Be Doing? [Ebook]. Retrieved from https://www.aaai.org/ocs/index.php/ICWSM/ICWSM13/paper/download/6006/6380

Ott, M., Cardie, C., & T. Hancock, J. (2013). Negative Deceptive Opinion Spam [Ebook] (p. 3). Cornell University. Retrieved from https://www.aclweb.org/anthology/N13-1053.pdf

Pieper, A. (2016). Detecting Review Spam on Amazon with ReviewAlarm [Ebook] (pp. 4, 6). Netherlands: University of Twente. Retrieved from https://essay.utwente.nl/70037/1/Pieper_BA_BMS.pdf

Ratner, A., H. Bach, S., Ehrenberg, H., Fries, J., Wu, S., & Re, C. (2017). Snorkel: Rapid Training Data Creation with Weak Supervision [Ebook]. Stanford, CA, USA: Stanford University. Retrieved from https://arxiv.org/pdf/1711.10160.pdf

ReviewMeta. (2016). ReviewMeta Analysis Test: Brand Repeats - ReviewMeta Blog. Retrieved 30 March 2021, from https://reviewmeta.com/blog/brand-repeats/

ReviewMeta. (2016). ReviewMeta Analysis Test: Incentivized Reviews - ReviewMeta Blog. Retrieved 30 March 2021, from https://reviewmeta.com/blog/incentivized-reviews/

ReviewMeta. (2016). ReviewMeta Analysis Test: Reviewer Ease - ReviewMeta Blog. Retrieved 30 March 2021, from https://reviewmeta.com/blog/reviewer-ease/

ReviewMeta. (2016). ReviewMeta Analysis Test: Sample Reviews - ReviewMeta Blog. Retrieved 30 March 2021, from https://reviewmeta.com/blog/sample-reviews/

ReviewMeta. (2016). ReviewMeta Analysis Test: Suspicious Reviewers - ReviewMeta Blog. Retrieved 30 March 2021, from https://reviewmeta.com/blog/suspicious-reviewers/

ReviewMeta. (2016). Unnatural Reviews and Why We Don’t Use the Word “Fake” - ReviewMeta Blog. Retrieved 29 March 2021, from https://reviewmeta.com/blog/unnatural-reviews-and-why-we-dont-use-the-word-fake/

Ruff, L., Zemlyanskiy, Y., Vandermeulen, R., Schnake, T., & Kloft, M. (2019). Self-Attentive, Multi-Context One-Class Classification for Unsupervised Anomaly Detection on Text [Ebook]. Retrieved from https://www.aclweb.org/anthology/P19-1398.pdf

Snorkel. (2020). Snorkel. Retrieved 24 April 2021, from https://www.snorkel.org/

Stroud, F. What is Amazon Prime Day? | Webopedia. Retrieved 14 April 2021, from https://www.webopedia.com/definitions/amazon-prime-day/

V. Chawla, N., W. Bowyer, K., O. Hall, L., & W. Philip, K. (2002). SMOTE: Synthetic Minority Over-sampling Technique [Ebook]. Retrieved from https://arxiv.org/pdf/1106.1813.pdf

Vishwakarma, A. (2015). Positive Unlabeled Learning Algorithm for One Class Classification of Social Text Stream with only very few Positive Training Samples [Ebook]. Bhopal, Madhya Pradesh, India: Technocrats Institute of Technology. Retrieved from https://core.ac.uk/download/pdf/234644969.pdf

Yao, Y., Viswanath, B., Cryan, J., Zheng, H., & Y. Zhao, B. (2017). Automated Crowdturfing Attacks and Defenses in Online Review Systems [Ebook]. University of Chicago. Retrieved from https://arxiv.org/pdf/1708.08151.pdf
Zhang, K. (2020). How to Detect Fake Online Reviews using Machine Learning | ScoreData. Retrieved 30 March 2021, from https://scoredata.com/how-to-detect-fake-online-reviews-using-machine-learning-2/

Z. Morris, D. (2019). Amazon Prime Day: Beware, Fake Reviews May Run Rampant. Retrieved 21 April 2021, from https://fortune.com/2019/07/15/amazon-prime-day-fake-reviews/