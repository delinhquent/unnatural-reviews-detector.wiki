# Motivation for Using Anomaly Detection Models
In the business world, the application of these techniques to fraud detection is of a special interest, driven by the great losses companies endure because of such fraudulent activities (A. Vasarhely & Issa, 2011).
Furthermore, the hypothesis is that anomalies only occur very rarely in the data, and their features differ from the normal instances significantly. Similar to the outliers in Gaussian distribution where anomalies are the data points which are far away from the mean of the population. A subfield of machine learning focused on this problem is referred to as one-class classification (Zhang, 2020).

# One-Class Classification
![One-Class Classification ](https://dl.dropboxusercontent.com/s/arm15c2fu0eqv73/one_class_classification.jpg?dl=0)

One-Class Classification refers to fitting a model on the 'normal' data and predicting whether new data is normal or an outlier/anomaly. Typically, there are two classes. The negative class are usually normal or the inlier while the positive class is the anomaly or the outlier. The definitions of the classes are inter-changeable. One-Class Classification is most suited for those tasks where the positive cases don’t have a consistent pattern or structure in the feature space (Brownlee, 2020). 

# Anomaly Detection Models
## Isolation Forest
![Isolation Forest ](https://dl.dropboxusercontent.com/s/qlt9nwz2ckk7xqq/isolation_forest.png?dl=0)

Isolation forest is similar to random forest where the tree structures are created to isolate anomalies that are both few in number and different in the feature space. It is an outlier ensembles model. Isolated examples have a relatively short depth in the trees, whereas normal data is less isolated and has a greater depth in the trees. It does not employ any distance or density measure (Brownlee, 2020).

## Local Outlier Factor
![One-Class Classification ](https://dl.dropboxusercontent.com/s/8j6xk3x9q92ahh1/local_outlier_factor.png?dl=0)

Local Outlier Factor is a proximity-based model. It computes the local density deviation of a given data point with respect to its neighbors. It considers samples that have a substantially lower density than their neighbors as outliers (scikit, n.d.).

## Histogram-based Outlier Detection
![One-Class Classification ](https://dl.dropboxusercontent.com/s/ii3auevgj33h7aa/histogram_based.jpg?dl=0)

Histogram-based Outlier Detection is a proximity-based model. It assumes feature independence & calculates the degree of outlyingness by building histograms (sklearn). It uses an univariate histogram for each single feature. It uses different mathematical formula for different data type.
Categorical Data - Simple counting
Numerical Data - (1) Static bin width or (2) Dynamic bin width


## Copula Based Outlier Detector
![One-Class Classification ](https://dl.dropboxusercontent.com/s/arm15c2fu0eqv73/one_class_classification.jpg?dl=0)

## One-Class Support Vector Machine
![One-Class Classification ](https://dl.dropboxusercontent.com/s/arm15c2fu0eqv73/one_class_classification.jpg?dl=0)


# References