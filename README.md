
# DATA WAREHOUSING AND DATA MINING LAB

## EXPERIMENT 1: INFORMATION GAIN AND FEATURE SELECTION

### Aim
To evaluate the information gain of attributes in a student database and select prominent feature subsets of various datasets using WEKA.

### Software Requirements
- WEKA Tool
- Notepad
- ARFF Dataset

### Theory
Information Gain measures the amount of information provided by an attribute in predicting the target class.

Information Gain = Entropy of Dataset - Weighted Entropy after Splitting

Feature selection is the process of selecting relevant attributes and removing unnecessary attributes from a dataset.

### Dataset

@relation Student

@attribute Attendance {High,Low}
@attribute StudyHours {High,Low}
@attribute InternalMarks {Good,Poor}
@attribute Result {Pass,Fail}

@data
High,High,Good,Pass
High,Low,Good,Pass
Low,Low,Poor,Fail
High,High,Good,Pass
Low,High,Poor,Fail
High,Low,Poor,Pass
Low,Low,Good,Fail
High,High,Poor,Pass

### Procedure

Part A: Information Gain

1. Open Notepad and create the student dataset.
2. Save the file as student.arff.
3. Open WEKA and select Explorer.
4. Select the Preprocess tab.
5. Click Open File and load student.arff.
6. Select the Select Attributes tab.
7. Choose InfoGainAttributeEval as Attribute Evaluator.
8. Choose Ranker as Search Method.
9. Select Result as the class attribute.
10. Click Start.
11. Observe the information gain and ranking of attributes.

Part B: Feature Selection

1. Open the Select Attributes tab.
2. Choose CfsSubsetEval as Attribute Evaluator.
3. Choose BestFirst as Search Method.
4. Select Result as the class attribute.
5. Click Start.
6. Observe the selected attributes.

### Expected Output
- Attributes are ranked according to information gain.
- Attendance has the highest information gain.
- Important features are selected.
- Irrelevant features can be eliminated.

### Result
Thus, information gain was evaluated and prominent feature subsets were identified using WEKA.


---

## EXPERIMENT 2: COMPARISON OF DATA MINING ALGORITHMS

### Aim
To compare the performance of various data mining algorithms on a given database using WEKA.

### Software Requirements
- WEKA Tool
- iris.arff dataset

### Theory
Classification algorithms classify data into predefined categories.

Different classification algorithms can be compared based on:

- Classification accuracy
- Incorrectly classified instances
- Execution time
- Precision
- Recall
- F-measure
- Confusion matrix

The algorithms used are:

1. J48
2. NaiveBayes
3. IBk
4. RandomForest

### Procedure

1. Open WEKA and select Explorer.
2. Select the Preprocess tab.
3. Click Open File.
4. Load iris.arff.
5. Select the Classify tab.
6. Click Choose under Classifier.
7. Select trees -> J48.
8. Select 10-fold Cross-validation.
9. Click Start.
10. Note the accuracy and other performance measures.
11. Select bayes -> NaiveBayes.
12. Click Start and note the results.
13. Select lazy -> IBk.
14. Click Start and note the results.
15. Select trees -> RandomForest.
16. Click Start and note the results.
17. Compare the performance of all algorithms using the same evaluation settings.

### Observation Table

| Algorithm   | Accuracy | Error Rate | Time |
|-------------|----------|------------|------|
| J48         |          |            |      |
| NaiveBayes  |          |            |      |
| IBk         |          |            |      |
| RandomForest|          |            |      |

### Expected Output
- Correctly classified instances
- Incorrectly classified instances
- Classification accuracy
- Confusion matrix
- Detailed accuracy by class

### Result
Thus, the performance of various classification algorithms was compared using WEKA.


---

## EXPERIMENT 3: J48 DECISION TREE ALGORITHM

### Aim
To demonstrate the classification rule process using the J48 decision tree algorithm.

### Software Requirements
- WEKA Tool
- weather.nominal.arff dataset

### Theory
J48 is a decision tree classification algorithm based on the C4.5 algorithm.

It uses gain ratio to select the best attribute for splitting the dataset.

A decision tree consists of:

- Root node: Represents the starting attribute.
- Internal node: Represents an attribute test.
- Branch: Represents the outcome of a test.
- Leaf node: Represents the final class label.

### Procedure

1. Open WEKA.
2. Select Explorer.
3. Select the Preprocess tab.
4. Click Open File.
5. Load weather.nominal.arff.
6. Select the Classify tab.
7. Click Choose.
8. Select trees -> J48.
9. Select the Play attribute as the class attribute.
10. Select Use Training Set or Cross-validation.
11. Click Start.
12. Observe the classification results.
13. Right-click the generated result in the Result List.
14. Select Visualize Tree.
15. Observe the generated decision tree.

### Expected Decision Tree

                 Outlook
              /     |      \
           Sunny Overcast  Rainy
             |       |       |
         Humidity   Yes     Windy
          /    \            /   \
       High  Normal      True  False
        No     Yes        No    Yes

### Classification Rules

1. If Outlook = Overcast, then Play = Yes.
2. If Outlook = Sunny and Humidity = High, then Play = No.
3. If Outlook = Sunny and Humidity = Normal, then Play = Yes.
4. If Outlook = Rainy and Windy = True, then Play = No.
5. If Outlook = Rainy and Windy = False, then Play = Yes.

### Expected Output
- Decision tree
- Classification rules
- Classification accuracy
- Confusion matrix

### Result
Thus, the classification rule process was demonstrated using the J48 decision tree algorithm.


---

## EXPERIMENT 4: FP-GROWTH ALGORITHM

### Aim
To demonstrate mining frequent patterns using the FP-Growth algorithm.

### Software Requirements
- WEKA Tool
- Transaction dataset

### Theory
FP-Growth stands for Frequent Pattern Growth.

It is an association rule mining algorithm used to identify frequently occurring itemsets in a transactional database.

It constructs an FP-Tree and finds frequent patterns without generating candidate itemsets.

### Important Measures

Support = Transactions containing an itemset / Total transactions

Confidence = Support(A and B) / Support(A)

### Dataset

@relation MarketBasket

@attribute Milk {No,Yes}
@attribute Bread {No,Yes}
@attribute Butter {No,Yes}

@data
Yes,Yes,No
Yes,Yes,Yes
No,Yes,Yes
Yes,Yes,Yes
Yes,No,No

### Procedure

1. Open Notepad.
2. Create the above transaction dataset.
3. Save the file as market.arff.
4. Open WEKA and select Explorer.
5. Select the Preprocess tab.
6. Load market.arff.
7. Select the Associate tab.
8. Click Choose.
9. Select FPGrowth.
10. Click the algorithm name to open its properties.
11. Set positiveIndex to 2 to represent Yes.
12. Set lowerBoundMinSupport to 0.4.
13. Set minMetric to 0.7 for confidence.
14. Click OK.
15. Click Start.
16. Observe the frequent itemsets and association rules.

### Expected Output

Frequent itemsets:

- Milk
- Bread
- Butter
- Milk and Bread
- Bread and Butter
- Milk and Butter
- Milk, Bread and Butter

Example association rules:

Butter -> Bread
Support = 60%
Confidence = 100%

Milk -> Bread
Support = 60%
Confidence = 75%

### Advantages

- Does not generate candidate itemsets.
- Uses a compressed FP-Tree.
- Reduces repeated database scanning.
- Efficient for large transactional datasets.

### Result
Thus, frequent patterns and association rules were generated using the FP-Growth algorithm.


---

## EXPERIMENT 5: ID3 DECISION TREE ALGORITHM

### Aim
To demonstrate the classification rule process using the ID3 decision tree algorithm.

### Software Requirements
- WEKA Tool
- weather.nominal.arff dataset

### Theory
ID3 stands for Iterative Dichotomiser 3.

It is a decision tree classification algorithm that uses entropy and information gain to select the best attribute.

The attribute with the highest information gain is selected as the root node.

### Formula

Entropy(S) = -Sum(pi * log2(pi))

Information Gain = Entropy before splitting - Weighted entropy after splitting

### Algorithm

1. Calculate the entropy of the dataset.
2. Calculate information gain for each attribute.
3. Select the attribute with the highest information gain.
4. Create a decision node.
5. Divide the dataset into subsets.
6. Repeat the process for each subset.
7. Stop when all records in a subset belong to the same class or no useful attributes remain.

### Procedure

1. Open WEKA and select Explorer.
2. Select the Preprocess tab.
3. Load weather.nominal.arff.
4. Select the Classify tab.
5. Click Choose.
6. Select trees -> Id3.
7. Select Play as the class attribute.
8. Select Use Training Set.
9. Click Start.
10. Observe the generated decision tree.
11. Identify the classification rules.

Note: If Id3 is unavailable, check the WEKA Package Manager for the corresponding package. ID3 requires nominal attributes and does not directly handle missing values.

### Expected Decision Tree

                 Outlook
              /     |      \
           Sunny Overcast  Rainy
             |       |       |
         Humidity   Yes     Windy
          /    \            /   \
       High  Normal      True  False
        No     Yes        No    Yes

### Expected Output
- Decision tree
- Classification rules
- Correctly classified instances
- Incorrectly classified instances
- Confusion matrix

### Result
Thus, the classification rule process was demonstrated using the ID3 decision tree algorithm.


---

## EXPERIMENT 6: APRIORI ALGORITHM

### Aim
To demonstrate mining frequent patterns using the Apriori algorithm.

### Software Requirements
- WEKA Tool
- Transaction dataset

### Theory
Apriori is an association rule mining algorithm used to identify frequent itemsets and generate association rules.

It is based on the Apriori principle, which states that every subset of a frequent itemset must also be frequent.

### Important Measures

Support(A) = Count(A) / Total transactions

Confidence(A -> B) = Count(A and B) / Count(A)

Lift(A -> B) = Confidence(A -> B) / Support(B)

### Dataset

@relation MarketBasket

@attribute Milk {No,Yes}
@attribute Bread {No,Yes}
@attribute Butter {No,Yes}

@data
Yes,Yes,No
Yes,Yes,Yes
No,Yes,Yes
Yes,Yes,Yes
Yes,No,No

### Algorithm

1. Find frequent one-itemsets.
2. Generate candidate two-itemsets.
3. Remove itemsets below minimum support.
4. Generate larger candidate itemsets.
5. Repeat until no further frequent itemsets are found.
6. Generate association rules using minimum confidence.

### Procedure

1. Create the above dataset in Notepad.
2. Save it as market.arff.
3. Open WEKA and select Explorer.
4. Select the Preprocess tab.
5. Load market.arff.
6. Select the Associate tab.
7. Click Choose.
8. Select Apriori.
9. Open the algorithm properties.
10. Set lowerBoundMinSupport to 0.4.
11. Set minMetric to 0.7.
12. Set numRules to 10.
13. Click OK.
14. Click Start.
15. Observe the generated association rules.

### Expected Output

Example association rules:

Butter = Yes -> Bread = Yes
Confidence = 100%

Milk = Yes -> Bread = Yes
Confidence = 75%

Bread = Yes -> Milk = Yes
Confidence = 75%

Bread = Yes -> Butter = Yes
Confidence = 75%

WEKA may also generate rules involving No values.

### Result
Thus, frequent itemsets and association rules were generated using the Apriori algorithm.


---

## EXPERIMENT 7: BAYESIAN CLASSIFICATION

### Aim
To predict the class of a given instance using Bayesian classification.

### Software Requirements
- WEKA Tool
- weather.nominal.arff dataset

### Theory
Naive Bayes is a probabilistic classification algorithm based on Bayes' theorem.

It assumes that attributes are conditionally independent given the class.

It predicts the class having the highest posterior probability.

### Formula

P(C|X) = P(X|C) * P(C) / P(X)

Where:

P(C|X) = Posterior probability
P(X|C) = Likelihood
P(C) = Prior probability
P(X) = Evidence

### Procedure

1. Open WEKA and select Explorer.
2. Select the Preprocess tab.
3. Click Open File.
4. Load weather.nominal.arff.
5. Select the Classify tab.
6. Click Choose.
7. Select bayes -> NaiveBayes.
8. Select Play as the class attribute.
9. Select 10-fold Cross-validation.
10. Click Start.
11. Observe the classification results.
12. Examine the confusion matrix and accuracy.

### Example Test Dataset

@relation weather

@attribute outlook {sunny,overcast,rainy}
@attribute temperature {hot,mild,cool}
@attribute humidity {high,normal}
@attribute windy {TRUE,FALSE}
@attribute play {yes,no}

@data
sunny,cool,high,TRUE,?

Note: The test dataset header must match the training dataset exactly.

### Prediction Procedure

1. Save the test dataset as test.arff.
2. Select Supplied Test Set in the Classify tab.
3. Click Set and load test.arff.
4. Enable prediction output under More Options.
5. Click Start.
6. Observe the predicted class.

### Expected Output

For the example test instance:

Outlook = Sunny
Temperature = Cool
Humidity = High
Windy = True

Expected predicted class: No

### Result
Thus, the class of a given instance was predicted using the Bayesian classification algorithm.


---

## EXPERIMENT 8: K-NEAREST NEIGHBOR CLASSIFICATION

### Aim
To predict the class of a given instance using the K-Nearest Neighbor classification algorithm.

### Software Requirements
- WEKA Tool
- iris.arff dataset

### Theory
K-Nearest Neighbor (KNN) is a supervised machine learning algorithm that classifies a new instance based on the majority class of its nearest neighbors.

K represents the number of nearest neighbors considered.

### Euclidean Distance

d = sqrt(sum((xi - yi)^2))

### Algorithm

1. Select the value of K.
2. Calculate the distance between the test instance and training instances.
3. Arrange distances in ascending order.
4. Select the K nearest neighbors.
5. Identify the majority class.
6. Assign the majority class to the test instance.

### Procedure

1. Open WEKA.
2. Select Explorer.
3. Select the Preprocess tab.
4. Load iris.arff.
5. Select the Classify tab.
6. Click Choose.
7. Select lazy -> IBk.
8. Click IBk to open its properties.
9. Set KNN = 3.
10. Click OK.
11. Select the class attribute.
12. Select 10-fold Cross-validation.
13. Click Start.
14. Observe the classification accuracy.
15. Repeat the experiment for different K values.

### Example Test Dataset

@relation iris

@attribute sepallength numeric
@attribute sepalwidth numeric
@attribute petallength numeric
@attribute petalwidth numeric
@attribute class {Iris-setosa,Iris-versicolor,Iris-virginica}

@data
5.1,3.5,1.4,0.2,?

### Prediction Procedure

1. Save the above dataset as iris_test.arff.
2. Select Supplied Test Set.
3. Load iris_test.arff.
4. Enable prediction output under More Options.
5. Click Start.
6. Observe the predicted class.

### Expected Output

Predicted class: Iris-setosa

### Result
Thus, the class of a given instance was predicted using the K-Nearest Neighbor classification algorithm.


---

## EXPERIMENT 9: BACKPROPAGATION NEURAL NETWORK

### Aim
To implement weight and bias updating using the Backpropagation Neural Network.

### Software Requirements
- WEKA Tool
- iris.arff dataset

### Theory
Backpropagation is a supervised learning algorithm used to train artificial neural networks.

It calculates the error between actual and predicted outputs and propagates the error backward to update weights and biases.

### Neural Network Structure

Input Layer -> Hidden Layer -> Output Layer

### Important Formulas

Net Input = Sum(wi * xi) + b

Sigmoid Activation:

y = 1 / (1 + e^(-net))

Error:

E = 1/2 * (Target - Output)^2

Output Delta:

delta = (Target - Output) * Output * (1 - Output)

Weight Updating:

w(new) = w(old) + Learning Rate * delta * Input

Bias Updating:

b(new) = b(old) + Learning Rate * delta

### Algorithm

1. Initialize weights and biases.
2. Provide input values.
3. Perform forward propagation.
4. Calculate predicted output.
5. Calculate the error.
6. Propagate the error backward.
7. Update weights and biases.
8. Repeat until the stopping condition is reached.

### Numerical Example

Input x = 1
Initial weight w = 0.5
Initial bias b = 0.1
Target output = 1
Learning rate = 0.1

Step 1: Calculate net input.

Net = (1 * 0.5) + 0.1
Net = 0.6

Step 2: Calculate output.

Output = 1 / (1 + e^(-0.6))
Output = 0.6457

Step 3: Calculate delta.

delta = (1 - 0.6457) * 0.6457 * (1 - 0.6457)

delta = 0.0811 approximately

Step 4: Update weight.

New weight = 0.5 + (0.1 * 0.0811 * 1)

New weight = 0.5081

Step 5: Update bias.

New bias = 0.1 + (0.1 * 0.0811)

New bias = 0.1081

### WEKA Procedure

1. Open WEKA and select Explorer.
2. Select the Preprocess tab.
3. Load iris.arff.
4. Select the Classify tab.
5. Click Choose.
6. Select functions -> MultilayerPerceptron.
7. Open the classifier properties.
8. Set learningRate = 0.3.
9. Set momentum = 0.2.
10. Set trainingTime = 500.
11. Set hiddenLayers = a.
12. Click OK.
13. Select 10-fold Cross-validation.
14. Click Start.
15. Observe the neural network classification results.

### Expected Output

- Trained neural network
- Updated weights and biases
- Classification accuracy
- Confusion matrix

### Result
Thus, weight and bias updating was demonstrated using backpropagation, and a neural network classifier was trained using WEKA.


---

## EXPERIMENT 10: K-MEANS CLUSTERING

### Aim
To demonstrate the clustering process using the K-Means algorithm.

### Software Requirements
- WEKA Tool
- Numeric dataset

### Theory
K-Means is an unsupervised learning algorithm that divides a dataset into K clusters based on the similarity of data points.

Each cluster is represented by its centroid.

### Algorithm

1. Select the number of clusters K.
2. Initialize K centroids.
3. Calculate the distance between each data point and centroids.
4. Assign each point to the nearest centroid.
5. Recalculate the centroids.
6. Repeat until cluster assignments become stable.

### Dataset

@relation StudentMarks

@attribute Marks numeric
@attribute Attendance numeric

@data
20,30
25,35
30,40
75,80
80,85
85,90

### Procedure

1. Create the dataset in Notepad.
2. Save it as cluster.arff.
3. Open WEKA and select Explorer.
4. Select the Preprocess tab.
5. Load cluster.arff.
6. Select the Cluster tab.
7. Click Choose.
8. Select SimpleKMeans.
9. Click the algorithm name.
10. Set numClusters = 2.
11. Select EuclideanDistance.
12. Click OK.
13. Select Use Training Set.
14. Click Start.
15. Observe the generated clusters.
16. Right-click the result.
17. Select Visualize Cluster Assignments.

### Expected Output

Cluster 1:

(20,30)
(25,35)
(30,40)

Centroid = (25,35)

Cluster 2:

(75,80)
(80,85)
(85,90)

Centroid = (80,85)

Total instances = 6
Number of clusters = 2

Cluster 1 = 3 instances (50%)
Cluster 2 = 3 instances (50%)

Cluster numbering may differ in WEKA.

### Result
Thus, the given dataset was divided into clusters using the K-Means clustering algorithm.


---

## EXPERIMENT 11: DATA SUMMARIZATION AND VISUALIZATION

### Aim
To summarize and visualize various datasets using WEKA.

### Software Requirements
- WEKA Tool
- iris.arff dataset
- weather.nominal.arff dataset

### Theory
Data summarization is the process of representing a dataset using statistical measures.

Data visualization is the graphical representation of data to understand patterns, relationships and distributions.

### Statistical Measures

1. Minimum: Smallest value.
2. Maximum: Largest value.
3. Mean: Average of all values.
4. Standard deviation: Measure of variation.
5. Missing values: Number of unavailable values.
6. Distinct values: Number of different values.

### Types of Visualization

- Histogram
- Scatter plot
- Bar chart
- Attribute distribution
- Class distribution

### Procedure

Part A: Data Summarization

1. Open WEKA and select Explorer.
2. Select the Preprocess tab.
3. Click Open File.
4. Load iris.arff.
5. Observe the relation name.
6. Observe the number of attributes and instances.
7. Select an individual attribute.
8. Observe minimum, maximum, mean and standard deviation.
9. Observe missing and distinct values.
10. Repeat for other attributes.

Part B: Data Visualization

1. Select the Preprocess tab.
2. Select an attribute.
3. Observe its histogram.
4. Click Visualize All.
5. Observe the distributions of all attributes.
6. Select the Visualize tab.
7. Choose a scatter plot.
8. Select attributes for the X-axis and Y-axis.
9. Select Class as the color attribute.
10. Observe the relationship between attributes.
11. Repeat the experiment using other datasets.

### Expected Output

Iris Dataset Summary:

Relation: iris
Number of instances: 150
Number of attributes: 5
Number of classes: 3

Classes:

- Iris-setosa: 50 instances
- Iris-versicolor: 50 instances
- Iris-virginica: 50 instances

Example attribute: Sepal Length

Minimum = 4.3
Maximum = 7.9
Mean = 5.843 approximately
Standard deviation = 0.828 approximately

### Result
Thus, various datasets were summarized using statistical measures and visualized using the WEKA tool.


---

## EXPERIMENT 12: DATA PREPROCESSING TECHNIQUES

### Aim
To demonstrate various data preprocessing techniques using WEKA.

### Software Requirements
- WEKA Tool
- Sample ARFF dataset

### Theory
Data preprocessing is the process of converting raw data into a clean and suitable format before applying data mining algorithms.

It improves the quality of data and helps produce reliable results.

### Data Preprocessing Techniques

1. Data Cleaning:
   Removes or handles missing, duplicate and incorrect data.

2. Data Integration:
   Combines data from multiple sources.

3. Data Transformation:
   Converts data into a suitable format.

4. Data Reduction:
   Reduces the size or number of attributes.

5. Normalization:
   Scales numeric values into a specified range.

6. Discretization:
   Converts continuous values into intervals.

### Dataset

@relation Student

@attribute Age numeric
@attribute Marks numeric
@attribute Attendance numeric
@attribute Result {Pass,Fail}

@data
20,85,90,Pass
21,?,80,Pass
20,35,40,Fail
22,90,95,Pass
?,45,50,Fail
20,85,90,Pass

### Procedure

1. Open Notepad and create the above dataset.
2. Save it as student.arff.
3. Open WEKA and select Explorer.
4. Select the Preprocess tab.
5. Load student.arff.

### Technique 1: Handling Missing Values

1. Click Choose under Filter.
2. Select unsupervised -> attribute.
3. Select ReplaceMissingValues.
4. Click Apply.
5. Observe the replaced missing values.

Missing numeric values are replaced using the mean.
Missing nominal values are replaced using the mode.

### Technique 2: Removing Duplicate Records

1. Click Choose under Filter.
2. Select unsupervised -> instance.
3. Select RemoveDuplicates.
4. Click Apply.
5. Observe the reduced number of instances.

### Technique 3: Normalization

1. Click Choose under Filter.
2. Select unsupervised -> attribute.
3. Select Normalize.
4. Click Apply.
5. Observe the normalized numeric values.

Formula:

X(new) = (X - Minimum) / (Maximum - Minimum)

The default normalization range is 0 to 1.

### Technique 4: Standardization

1. Click Choose under Filter.
2. Select unsupervised -> attribute.
3. Select Standardize.
4. Click Apply.
5. Observe the transformed values.

Formula:

Z = (X - Mean) / Standard Deviation

### Technique 5: Discretization

1. Click Choose under Filter.
2. Select unsupervised -> attribute.
3. Select Discretize.
4. Open the filter properties.
5. Set the required number of bins.
6. Click Apply.
7. Observe the converted intervals.

### Technique 6: Attribute Removal

1. Select the unwanted attribute.
2. Click Remove.
3. Observe the reduced number of attributes.

Alternatively, use the Remove filter.

Note: Reload the original dataset before demonstrating each independent preprocessing technique.

### Expected Output

| Technique | Output |
|-----------|--------|
| ReplaceMissingValues | Missing values replaced |
| RemoveDuplicates | Duplicate records removed |
| Normalize | Numeric values scaled to 0-1 |
| Standardize | Values transformed using mean and standard deviation |
| Discretize | Numeric values converted into intervals |
| Remove | Unnecessary attributes removed |

### Result
Thus, various data preprocessing techniques were successfully demonstrated using the WEKA data mining tool.
