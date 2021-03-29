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