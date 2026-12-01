# Data Mining Lab

A collection of 12 data mining lab experiments implemented in Python using NumPy, pandas, scikit-learn, mlxtend, matplotlib and seaborn.

## Requirements

- Python 3.8+
- Libraries:

```bash
pip install numpy pandas scikit-learn matplotlib seaborn mlxtend
```

## How to Run

Save the code of an experiment into a `.py` file (or a Jupyter notebook cell) and run:

```bash
python experiment_name.py
```

## Experiments

1. [Information Gain and Feature Subset Selection](#experiment-1-information-gain-and-feature-subset-selection)
2. [Compare Performance of Various Data Mining Algorithms](#experiment-2-compare-performance-of-various-data-mining-algorithms)
3. [Classification Rules using J48 Decision Tree](#experiment-3-classification-rules-using-j48-decision-tree)
4. [Frequent Patterns using FP-Growth](#experiment-4-frequent-patterns-using-fp-growth)
5. [Classification Rules using ID3 Decision Tree](#experiment-5-classification-rules-using-id3-decision-tree)
6. [Frequent Patterns using Apriori](#experiment-6-frequent-patterns-using-apriori)
7. [Bayesian Classification](#experiment-7-bayesian-classification)
8. [k-Nearest Neighbor Classification](#experiment-8-k-nearest-neighbor-classification)
9. [Weight and Bias Update using Backpropagation Neural Network](#experiment-9-weight-and-bias-update-using-backpropagation-neural-network)
10. [Clustering using k-Means](#experiment-10-clustering-using-k-means)
11. [Summarization and Visualization of Datasets](#experiment-11-summarization-and-visualization-of-datasets)
12. [Data Pre-processing Techniques](#experiment-12-data-pre-processing-techniques)

## Roll Number Allocation

| Roll No  | Experiment Numbers |
|----------|--------------------|
| ALL ODD  | 1, 2, 3, 4, 5, 11, 12 |
| ALL EVEN | 6, 7, 8, 9, 10, 11, 12 |

---

## Experiment 1: Information Gain and Feature Subset Selection

**Aim:** To evaluate the information gain of an attribute and select prominent feature subsets from datasets.

**Theory:**
- Entropy: `H(S) = -Σ p_i log2(p_i)`
- Information Gain: `IG(S, A) = H(S) - Σ (|S_v| / |S|) · H(S_v)`
- The attribute with the highest gain is the most informative.

**Program:**
```python
import numpy as np
import pandas as pd
from sklearn.datasets import load_iris
from sklearn.feature_selection import SelectKBest, mutual_info_classif

# ---- Part A: Information gain by hand (Play Tennis data) ----
data = pd.DataFrame({
    'Outlook': ['Sunny','Sunny','Overcast','Rain','Rain','Rain','Overcast',
                'Sunny','Sunny','Rain','Sunny','Overcast','Overcast','Rain'],
    'Temp':    ['Hot','Hot','Hot','Mild','Cool','Cool','Cool',
                'Mild','Cool','Mild','Mild','Mild','Hot','Mild'],
    'Humidity':['High','High','High','High','Normal','Normal','Normal',
                'High','Normal','Normal','Normal','High','Normal','High'],
    'Wind':    ['Weak','Strong','Weak','Weak','Weak','Strong','Strong',
                'Weak','Weak','Weak','Strong','Strong','Weak','Strong'],
    'Play':    ['No','No','Yes','Yes','Yes','No','Yes',
                'No','Yes','Yes','Yes','Yes','Yes','No']})

def entropy(col):
    p = col.value_counts(normalize=True)
    return -(p * np.log2(p)).sum()

def info_gain(df, attr, target='Play'):
    total = entropy(df[target])
    weighted = sum(len(s)/len(df) * entropy(s[target])
                   for _, s in df.groupby(attr))
    return total - weighted

print("Entropy of target:", round(entropy(data['Play']), 4))
for a in ['Outlook', 'Temp', 'Humidity', 'Wind']:
    print(f"IG({a}) = {info_gain(data, a):.4f}")

# ---- Part B: Feature subset selection (Iris) ----
iris = load_iris(as_frame=True)
X, y = iris.data, iris.target
sel = SelectKBest(mutual_info_classif, k=2).fit(X, y)
print("\nScores:", dict(zip(X.columns, sel.scores_.round(3))))
print("Selected features:", list(X.columns[sel.get_support()]))
```

**Result:** Information gain was computed for each attribute and the top-ranked features were selected.

---

## Experiment 2: Compare Performance of Various Data Mining Algorithms

**Aim:** To compare the performance of various data mining algorithms on a given database.

**Program:**
```python
import pandas as pd
from sklearn.datasets import load_iris
from sklearn.model_selection import cross_val_score
from sklearn.tree import DecisionTreeClassifier
from sklearn.naive_bayes import GaussianNB
from sklearn.neighbors import KNeighborsClassifier
from sklearn.svm import SVC
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

X, y = load_iris(return_X_y=True)

models = {
    'Decision Tree': DecisionTreeClassifier(random_state=1),
    'Naive Bayes':   GaussianNB(),
    'KNN':           make_pipeline(StandardScaler(), KNeighborsClassifier(5)),
    'SVM':           make_pipeline(StandardScaler(), SVC()),
    'Logistic Reg.': make_pipeline(StandardScaler(), LogisticRegression(max_iter=500)),
    'Random Forest': RandomForestClassifier(random_state=1)
}

rows = []
for name, m in models.items():
    s = cross_val_score(m, X, y, cv=10)
    rows.append([name, s.mean(), s.std()])

result = pd.DataFrame(rows, columns=['Algorithm', 'Mean Accuracy', 'Std Dev'])
print(result.sort_values('Mean Accuracy', ascending=False).to_string(index=False))
```

**Result:** The algorithms were compared using 10-fold cross-validation accuracy.

---

## Experiment 3: Classification Rules using J48 Decision Tree

**Aim:** To demonstrate classification rule generation using the J48 (C4.5) decision tree algorithm.

**Note:** J48 is Weka's implementation of C4.5. In Python, `DecisionTreeClassifier(criterion='entropy')` is the closest equivalent (it uses information gain).

**Program:**
```python
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier, export_text, plot_tree
from sklearn.metrics import accuracy_score, confusion_matrix, classification_report
import matplotlib.pyplot as plt

iris = load_iris()
X_train, X_test, y_train, y_test = train_test_split(
    iris.data, iris.target, test_size=0.3, random_state=42)

clf = DecisionTreeClassifier(criterion='entropy', min_samples_leaf=2, random_state=42)
clf.fit(X_train, y_train)
pred = clf.predict(X_test)

print("Classification Rules:\n")
print(export_text(clf, feature_names=iris.feature_names))
print("Accuracy:", accuracy_score(y_test, pred))
print("Confusion Matrix:\n", confusion_matrix(y_test, pred))
print(classification_report(y_test, pred, target_names=iris.target_names))

plt.figure(figsize=(12, 7))
plot_tree(clf, feature_names=iris.feature_names,
          class_names=iris.target_names, filled=True)
plt.show()
```

**Result:** The decision tree was built, rules were extracted and accuracy was measured.

---

## Experiment 4: Frequent Patterns using FP-Growth

**Aim:** To demonstrate mining of frequent itemsets using the FP-Growth algorithm.

**Program:**
```python
import pandas as pd
from mlxtend.preprocessing import TransactionEncoder
from mlxtend.frequent_patterns import fpgrowth, association_rules

transactions = [
    ['milk', 'bread', 'butter'],
    ['bread', 'butter'],
    ['milk', 'bread', 'eggs'],
    ['milk', 'butter', 'eggs'],
    ['bread', 'butter', 'eggs'],
    ['milk', 'bread', 'butter', 'eggs'],
    ['bread', 'eggs']]

te = TransactionEncoder()
df = pd.DataFrame(te.fit(transactions).transform(transactions),
                  columns=te.columns_)

freq = fpgrowth(df, min_support=0.4, use_colnames=True)
print("Frequent Itemsets:\n", freq)

rules = association_rules(freq, metric="confidence", min_threshold=0.6)
print("\nAssociation Rules:\n",
      rules[['antecedents', 'consequents', 'support', 'confidence', 'lift']])
```

**Result:** Frequent itemsets and association rules were generated without candidate generation.

---

## Experiment 5: Classification Rules using ID3 Decision Tree

**Aim:** To demonstrate classification rule generation using the ID3 algorithm.

**Algorithm:**
1. If all examples have the same class, return a leaf.
2. If no attributes remain, return the majority class.
3. Choose the attribute with the highest information gain.
4. Split on it and recurse on each subset.

**Program:**
```python
import numpy as np
import pandas as pd

data = pd.DataFrame({
    'Outlook': ['Sunny','Sunny','Overcast','Rain','Rain','Rain','Overcast',
                'Sunny','Sunny','Rain','Sunny','Overcast','Overcast','Rain'],
    'Temp':    ['Hot','Hot','Hot','Mild','Cool','Cool','Cool',
                'Mild','Cool','Mild','Mild','Mild','Hot','Mild'],
    'Humidity':['High','High','High','High','Normal','Normal','Normal',
                'High','Normal','Normal','Normal','High','Normal','High'],
    'Wind':    ['Weak','Strong','Weak','Weak','Weak','Strong','Strong',
                'Weak','Weak','Weak','Strong','Strong','Weak','Strong'],
    'Play':    ['No','No','Yes','Yes','Yes','No','Yes',
                'No','Yes','Yes','Yes','Yes','Yes','No']})

def entropy(col):
    p = col.value_counts(normalize=True)
    return -(p * np.log2(p)).sum()

def gain(df, attr, target):
    return entropy(df[target]) - sum(
        len(s)/len(df) * entropy(s[target]) for _, s in df.groupby(attr))

def id3(df, attrs, target='Play'):
    if df[target].nunique() == 1:
        return df[target].iloc[0]
    if not attrs:
        return df[target].mode()[0]
    best = max(attrs, key=lambda a: gain(df, a, target))
    tree = {best: {}}
    for val, subset in df.groupby(best):
        tree[best][val] = id3(subset, [a for a in attrs if a != best], target)
    return tree

def predict(tree, sample):
    if not isinstance(tree, dict):
        return tree
    attr = next(iter(tree))
    return predict(tree[attr][sample[attr]], sample)

def print_rules(tree, cond=()):
    if not isinstance(tree, dict):
        print("IF", " AND ".join(cond), "THEN Play =", tree)
        return
    attr = next(iter(tree))
    for val, sub in tree[attr].items():
        print_rules(sub, cond + (f"{attr} = {val}",))

tree = id3(data, ['Outlook', 'Temp', 'Humidity', 'Wind'])
print("Decision Tree:", tree)
print("\nRules:")
print_rules(tree)
print("\nPrediction:", predict(tree, {'Outlook': 'Sunny', 'Temp': 'Cool',
                                      'Humidity': 'High', 'Wind': 'Strong'}))
```

**Result:** The ID3 tree was built (root attribute: Outlook) and IF-THEN rules were extracted.

---

## Experiment 6: Frequent Patterns using Apriori

**Aim:** To demonstrate mining of frequent itemsets using the Apriori algorithm.

**Principle:** Every subset of a frequent itemset must also be frequent (Apriori property).

**Program:**
```python
import pandas as pd
from mlxtend.preprocessing import TransactionEncoder
from mlxtend.frequent_patterns import apriori, association_rules

transactions = [
    ['milk', 'bread', 'butter'],
    ['bread', 'butter'],
    ['milk', 'bread', 'eggs'],
    ['milk', 'butter', 'eggs'],
    ['bread', 'butter', 'eggs'],
    ['milk', 'bread', 'butter', 'eggs'],
    ['bread', 'eggs']]

te = TransactionEncoder()
df = pd.DataFrame(te.fit(transactions).transform(transactions),
                  columns=te.columns_)

freq = apriori(df, min_support=0.4, use_colnames=True)
print("Frequent Itemsets:\n", freq)

rules = association_rules(freq, metric="confidence", min_threshold=0.6)
print("\nAssociation Rules:\n",
      rules[['antecedents', 'consequents', 'support', 'confidence', 'lift']])
```

**Result:** Frequent itemsets and strong association rules were generated using Apriori.

---

## Experiment 7: Bayesian Classification

**Aim:** To predict the class of a sample using the Naive Bayes classifier.

**Theory:** `P(C|X) = P(X|C) · P(C) / P(X)`. Naive Bayes assumes features are independent given the class.

**Program:**
```python
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.naive_bayes import GaussianNB
from sklearn.metrics import accuracy_score, confusion_matrix, classification_report

iris = load_iris()
X_train, X_test, y_train, y_test = train_test_split(
    iris.data, iris.target, test_size=0.3, random_state=42)

nb = GaussianNB().fit(X_train, y_train)
pred = nb.predict(X_test)

print("Accuracy:", accuracy_score(y_test, pred))
print("Confusion Matrix:\n", confusion_matrix(y_test, pred))
print(classification_report(y_test, pred, target_names=iris.target_names))

sample = [[5.1, 3.5, 1.4, 0.2]]
print("Predicted class:", iris.target_names[nb.predict(sample)[0]])
print("Class probabilities:", nb.predict_proba(sample).round(4))
```

**Result:** The Naive Bayes classifier predicted the class labels with the accuracy shown above.

---

## Experiment 8: k-Nearest Neighbor Classification

**Aim:** To predict the class of a sample using the k-NN algorithm.

**Algorithm:**
1. Choose k.
2. Compute the (Euclidean) distance from the new sample to all training samples.
3. Take the k nearest neighbours.
4. Assign the majority class among them.

**Program:**
```python
from sklearn.datasets import load_iris
from sklearn.model_selection import train_test_split
from sklearn.neighbors import KNeighborsClassifier
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import accuracy_score, confusion_matrix

iris = load_iris()
X_train, X_test, y_train, y_test = train_test_split(
    iris.data, iris.target, test_size=0.3, random_state=42)

sc = StandardScaler().fit(X_train)
X_train_s, X_test_s = sc.transform(X_train), sc.transform(X_test)

for k in [1, 3, 5, 7, 9]:
    knn = KNeighborsClassifier(n_neighbors=k).fit(X_train_s, y_train)
    print(f"k={k}  accuracy={accuracy_score(y_test, knn.predict(X_test_s)):.4f}")

knn = KNeighborsClassifier(n_neighbors=5).fit(X_train_s, y_train)
print("Confusion Matrix:\n", confusion_matrix(y_test, knn.predict(X_test_s)))

sample = sc.transform([[5.9, 3.0, 5.1, 1.8]])
print("Predicted class:", iris.target_names[knn.predict(sample)[0]])
```

**Result:** k-NN classified the test samples and predicted the class of the new sample.

---

## Experiment 9: Weight and Bias Update using Backpropagation Neural Network

**Aim:** To implement weight and bias updating using the backpropagation algorithm.

**Update rules:**
- Output error: `δ_o = (y - ŷ) · ŷ(1 - ŷ)`
- Hidden error: `δ_h = (δ_o · W_o^T) · h(1 - h)`
- Weights: `W ← W + η · (input^T · δ)`
- Bias: `b ← b + η · Σ δ`

**Program:**
```python
import numpy as np

np.random.seed(1)

def sigmoid(x):  return 1 / (1 + np.exp(-x))
def dsigmoid(a): return a * (1 - a)       # a = sigmoid(x)

# XOR dataset
X = np.array([[0,0],[0,1],[1,0],[1,1]])
y = np.array([[0],[1],[1],[0]])

n_in, n_hid, n_out = 2, 4, 1
lr, epochs = 0.5, 10000

W1 = np.random.randn(n_in, n_hid);  b1 = np.zeros((1, n_hid))
W2 = np.random.randn(n_hid, n_out); b2 = np.zeros((1, n_out))

for epoch in range(epochs):
    # Forward pass
    h   = sigmoid(X @ W1 + b1)
    out = sigmoid(h @ W2 + b2)

    # Error
    error = y - out

    # Backward pass
    d_out = error * dsigmoid(out)
    d_hid = (d_out @ W2.T) * dsigmoid(h)

    # Update weights and biases
    W2 += lr * h.T @ d_out
    b2 += lr * d_out.sum(axis=0, keepdims=True)
    W1 += lr * X.T @ d_hid
    b1 += lr * d_hid.sum(axis=0, keepdims=True)

    if epoch % 2000 == 0:
        print(f"Epoch {epoch:5d}  MSE = {np.mean(error**2):.6f}")

print("\nFinal weights W1:\n", W1.round(3))
print("Final bias b1:", b1.round(3))
print("Final weights W2:\n", W2.round(3))
print("Final bias b2:", b2.round(3))
print("\nPredictions:\n", out.round(3))
```

**Result:** The network learned XOR; weights and biases were updated using backpropagation.

---

## Experiment 10: Clustering using k-Means

**Aim:** To demonstrate the clustering process using the k-Means algorithm.

**Algorithm:**
1. Choose k initial centroids.
2. Assign each point to its nearest centroid.
3. Recompute each centroid as the mean of its cluster.
4. Repeat steps 2 and 3 until the centroids stop changing.

**Program:**
```python
import numpy as np
import matplotlib.pyplot as plt
from sklearn.datasets import load_iris
from sklearn.cluster import KMeans
from sklearn.metrics import silhouette_score

iris = load_iris()
X = iris.data

# Elbow method
inertia = [KMeans(n_clusters=k, n_init=10, random_state=42).fit(X).inertia_
           for k in range(1, 9)]
plt.plot(range(1, 9), inertia, 'o-')
plt.xlabel('k'); plt.ylabel('Inertia'); plt.title('Elbow Method')
plt.show()

# Final model
km = KMeans(n_clusters=3, n_init=10, random_state=42).fit(X)
print("Centroids:\n", km.cluster_centers_.round(3))
print("Cluster sizes:", np.bincount(km.labels_))
print("Silhouette score:", round(silhouette_score(X, km.labels_), 4))

plt.scatter(X[:, 2], X[:, 3], c=km.labels_, cmap='viridis')
plt.scatter(km.cluster_centers_[:, 2], km.cluster_centers_[:, 3],
            c='red', marker='X', s=200, label='Centroids')
plt.xlabel('Petal length'); plt.ylabel('Petal width')
plt.legend(); plt.title('k-Means Clustering (k=3)')
plt.show()
```

**Result:** The data was grouped into 3 clusters and the centroids were found.

---

## Experiment 11: Summarization and Visualization of Datasets

**Aim:** To summarize and visualize various datasets.

**Program:**
```python
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.datasets import load_iris, load_wine

for loader in (load_iris, load_wine):
    ds = loader(as_frame=True)
    df = ds.frame
    print("=" * 60)
    print("Dataset:", loader.__name__)
    print("Shape:", df.shape)
    print("\nData types:\n", df.dtypes)
    print("\nMissing values:\n", df.isnull().sum().sum())
    print("\nSummary statistics:\n", df.describe().round(3))
    print("\nClass distribution:\n", df['target'].value_counts())

# ---- Visualizations (Iris) ----
iris = load_iris(as_frame=True)
df = iris.frame
df['species'] = df['target'].map(dict(enumerate(iris.target_names)))

df.drop(columns=['target', 'species']).hist(figsize=(9, 6), bins=15)
plt.suptitle('Histograms'); plt.show()

plt.figure(figsize=(8, 5))
sns.boxplot(data=df.drop(columns=['target', 'species']))
plt.title('Box Plot'); plt.show()

sns.pairplot(df.drop(columns='target'), hue='species')
plt.show()

plt.figure(figsize=(7, 5))
sns.heatmap(df.drop(columns=['target', 'species']).corr(),
            annot=True, cmap='coolwarm')
plt.title('Correlation Heatmap'); plt.show()

df['species'].value_counts().plot(kind='bar', title='Class Counts')
plt.show()
```

**Result:** The datasets were summarized statistically and visualized using histograms, box plots, pair plots and a heatmap.

---

## Experiment 12: Data Pre-processing Techniques

**Aim:** To demonstrate various data pre-processing techniques.

**Program:**
```python
import numpy as np
import pandas as pd
from sklearn.impute import SimpleImputer
from sklearn.preprocessing import (MinMaxScaler, StandardScaler,
                                   LabelEncoder, OneHotEncoder, KBinsDiscretizer)

df = pd.DataFrame({
    'Age':    [25, 30, np.nan, 45, 50, 35, 120, 28],
    'Salary': [30000, 40000, 35000, np.nan, 80000, 52000, 60000, 33000],
    'City':   ['Delhi', 'Mumbai', 'Delhi', 'Chennai', 'Mumbai', 'Delhi', 'Chennai', 'Mumbai'],
    'Buys':   ['No', 'Yes', 'No', 'Yes', 'Yes', 'Yes', 'No', 'No']})
df = pd.concat([df, df.iloc[[0]]], ignore_index=True)   # add a duplicate row
print("Original data:\n", df)

# 1. Remove duplicates
df = df.drop_duplicates().reset_index(drop=True)

# 2. Handle missing values
print("\nMissing values:\n", df.isnull().sum())
df[['Age', 'Salary']] = SimpleImputer(strategy='mean').fit_transform(df[['Age', 'Salary']])

# 3. Outlier removal (IQR method)
q1, q3 = df['Age'].quantile([0.25, 0.75])
iqr = q3 - q1
df = df[df['Age'].between(q1 - 1.5*iqr, q3 + 1.5*iqr)].reset_index(drop=True)

# 4. Normalization (Min-Max) and Standardization (Z-score)
df[['Age_minmax', 'Salary_minmax']] = MinMaxScaler().fit_transform(df[['Age', 'Salary']])
df[['Age_z', 'Salary_z']] = StandardScaler().fit_transform(df[['Age', 'Salary']])

# 5. Encoding
df['Buys_enc'] = LabelEncoder().fit_transform(df['Buys'])
df = pd.get_dummies(df, columns=['City'])

# 6. Discretization (binning)
df['Age_bin'] = KBinsDiscretizer(n_bins=3, encode='ordinal',
                                 strategy='quantile').fit_transform(df[['Age']]).ravel()

print("\nPre-processed data:\n", df.round(3).to_string())
```

**Result:** The data was cleaned, scaled, encoded and discretized, making it ready for mining.
