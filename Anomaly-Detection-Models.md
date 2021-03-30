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
![Local Outlier Factor ](https://dl.dropboxusercontent.com/s/8j6xk3x9q92ahh1/local_outlier_factor.png?dl=0)

Local Outlier Factor is a proximity-based model. It computes the local density deviation of a given data point with respect to its neighbors. It considers samples that have a substantially lower density than their neighbors as outliers (scikit, n.d.).

## Histogram-based Outlier Detection
![Histogram-based Outlier Detection ](https://dl.dropboxusercontent.com/s/ii3auevgj33h7aa/histogram_based.jpg?dl=0)

Histogram-based Outlier Detection is a proximity-based model. It assumes feature independence & calculates the degree of outlyingness by building histograms (pyod, n.d.). It constructs an univariate histogram for each single feature. It uses different mathematical formula for different data type.
For categorical data, it uses simple counting while numerical data uses static or dynamic bin width (Goldstein & Dengel, 2012).

## Copula Based Outlier Detector
![Copula Based Outlier Detector ](https://dl.dropboxusercontent.com/s/yiofvfvo7rq17eb/copod.jpg?dl=0)

Copula Based Outlier Detector is a probabilistic model which was inspired by statistical methods for modeling multivariate data distribution. It constructs a copula, and then uses the fitted model to predict tail probabilities of each given data point to determine its level of 'extremeness' (Zheng, Yue, Botta, Ionescu & Hu, 2020).


## One-Class Support Vector Machine
![One-Class Support Vector Machine ](https://dl.dropboxusercontent.com/s/lw0thrlfjrm104c/ocsvm.gif?dl=0)

One-Class Support Vector Machine is a boundary-based model. It is a modification of a standard Support Vector Machine. The main difference from a standard SVM is that it is fit in an unsupervised manner. It also captures the density of the majority class and classifies examples on the extremes of the density function as outliers (Brownlee, 2020).

# References
A. Vasarhely, M., & Issa, H. (2011). Application of Anomaly Detection Techniques to Identify Fraudulent Refunds [Ebook]. Retrieved from https://poseidon01.ssrn.com/delivery.php?ID=115120071099086011079064110101098081006040072045048074065007107125072118119111002029030006032052005113101001109110074092028105021043008005016104107031126017098115102028065038094080109102003080001068084116019027100088095087002110067084091067113096009067&EXT=pdf&INDEX=TRUE

Brownlee, J. (2020). One-Class Classification Algorithms for Imbalanced Datasets. Retrieved 30 March 2021, from https://machinelearningmastery.com/one-class-classification-algorithms/

Goldstein, M., & Dengel, A. (2012). Histogram-based Outlier Score (HBOS): A fast Unsupervised Anomaly Detection Algorithm [Ebook] (p. 3). German Research Center for Articial Intelligence (DFKI). Retrieved from https://www.goldiges.de/publications/HBOS-KI-2012.pdf

pyod. pyod.models.hbos — pyod 0.8.7 documentation. Retrieved 30 March 2021, from https://pyod.readthedocs.io/en/latest/_modules/pyod/models/hbos.html

scikit. Outlier detection with Local Outlier Factor (LOF) — scikit-learn 0.24.1 documentation. Retrieved 30 March 2021, from https://scikit-learn.org/stable/auto_examples/neighbors/plot_lof_outlier_detection.html

Zhang, K. (2020). How to Detect Fake Online Reviews using Machine Learning | ScoreData. Retrieved 30 March 2021, from https://scoredata.com/how-to-detect-fake-online-reviews-using-machine-learning-2/

Zheng, L., Yue, Z., Botta, N., Ionescu, C., & Hu, X. (2020). COPOD: Copula-Based Outlier Detection [Ebook]. Retrieved from https://www.andrew.cmu.edu/user/yuezhao2/papers/20-icdm-copod.pdf