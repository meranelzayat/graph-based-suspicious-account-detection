# Graph-Based Detection of Suspicious Accounts

### Social Network Computing Project

A graph-based machine learning project that explores how social network structure and account behavioral patterns can be combined to identify suspicious and potentially abusive accounts.

---

## 📌 Project Overview

Detecting suspicious accounts using behavioral information alone may not be sufficient, as individual account activities do not always reveal the relationships between accounts.

This project uses **Social Network Analysis (SNA)** and **Machine Learning** to investigate whether incorporating graph-based information improves suspicious account detection.

Accounts are represented as nodes, while interactions between accounts are represented as directed and weighted edges.

The project compares three machine learning approaches to evaluate the contribution of network information to account classification.

---

## 🎯 Project Objectives

- Construct a directed and weighted social interaction graph.
- Analyze network structure and connectivity patterns.
- Identify important accounts using centrality measures.
- Detect communities within the interaction network.
- Build a behavioral-based machine learning baseline.
- Enhance detection using graph-derived features.
- Learn node representations using Node2Vec.
- Compare model performance using classification metrics.
- Investigate false-positive and false-negative predictions.

---

## 📂 Dataset Description

The project uses two CSV datasets:

### 1. S7_Account_Nodes.csv

Contains account information and behavioral attributes.

Important features include:

| Feature | Description |
|---|---|
| `Id` | Unique account identifier |
| `account_age_days` | Account age in days |
| `posts_per_day` | Average number of daily posts |
| `repeated_url_ratio` | Ratio of repeated URLs |
| `night_activity_ratio` | Proportion of nighttime activity |
| `follow_burst_7d` | Follow activity bursts during the last 7 days |
| `auth_failures_7d` | Authentication failures during the last 7 days |
| `confirmed_abuse_label` | Target variable indicating confirmed abuse |

### 2. S7_Interaction_Edges.csv

Contains interactions between accounts.

| Column | Description |
|---|---|
| `Source` | Starting account |
| `Target` | Connected account |
| `Type` | Interaction type |
| `Weight` | Interaction weight |

---

## 🕸️ Network Analysis

The interaction network is constructed using **NetworkX** as a directed weighted graph.

The following network analysis techniques are used:

- **In-Degree and Out-Degree:** Measure incoming and outgoing connections.
- **Network Density:** Measures how connected the network is.
- **Clustering Coefficient:** Measures the connectivity among neighboring accounts.
- **PageRank:** Identifies structurally important accounts.
- **Reciprocity:** Measures mutual interactions.
- **Connected Components:** Examines network connectivity.
- **Community Detection:** Identifies groups of densely connected accounts using Greedy Modularity.

A weighted adjacency matrix is also generated to inspect connections between a selected group of accounts.

---

## 🤖 Machine Learning Approaches

Three Logistic Regression models are implemented and compared.

### 1. Behavioral Baseline

Uses behavioral features only, including account age, posting activity, repeated URLs, nighttime activity, follow bursts, and authentication failures.

### 2. Behavioral + Graph Features

Combines behavioral information with graph-derived features such as:

- In-Degree
- Out-Degree
- Local Clustering Coefficient
- PageRank
- Reciprocity

This approach investigates whether structural network information improves classification performance.

### 3. Behavioral + Node2Vec

Uses Node2Vec to generate low-dimensional vector representations of accounts based on their network relationships.

The learned embeddings are combined with behavioral features and used as input to Logistic Regression.

---

## 📊 Model Evaluation

All three models are evaluated using the same stratified train-test split to ensure a fair comparison.

The evaluation metrics include:

- **Precision:** Measures how many accounts predicted as abusive are actually labeled abusive.
- **Recall:** Measures how many abusive accounts are successfully detected.
- **F1-Score:** Balances precision and recall.
- **Confusion Matrix:** Shows correct and incorrect predictions.

A separate error investigation examines false positives and false negatives to understand possible classification limitations.

---

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Notebook execution environment |
| Pandas | Dataset loading and manipulation |
| NumPy | Numerical operations |
| NetworkX | Graph construction and network analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning and model evaluation |
| Node2Vec | Node embedding generation |
| Gephi | Network visualization |

---

## ⚙️ How to Run the Project

The project is implemented in Google Colab.

### Step 1: Open the Notebook

Open the project notebook using Google Colab.

### Step 2: Upload the Datasets

Upload the following files to the Colab environment:

```text
S7_Account_Nodes.csv
S7_Interaction_Edges.csv
```

### Step 3: Install Dependencies

Run the required installation commands:

```python
!pip install networkx pandas numpy matplotlib seaborn scikit-learn node2vec
```

### Step 4: Execute the Notebook

Run the notebook cells in order to:

1. Load and inspect the datasets.
2. Construct the interaction graph.
3. Generate the adjacency matrix.
4. Perform network analysis.
5. Detect communities.
6. Train and evaluate the machine learning models.
7. Generate Node2Vec embeddings.
8. Compare model performance.
9. Investigate misclassified accounts.
10. Export graph files for Gephi.

### Step 5: Visualize the Network in Gephi

Import the exported graph file into Gephi to explore network structure, connections, and communities.

---

## 📁 Project Structure

```text
Graph-Based-Detection-of-Suspicious-Accounts/
│
├── README.md
│
├── notebooks/
│   └── suspicious_accounts_analysis.ipynb
│
├── datasets/
│   ├── S7_Account_Nodes.csv
│   └── S7_Interaction_Edges.csv
│
├── results/
│   ├── model_comparison.csv
│   └── graph_features.csv
│
├── visualizations/
│   ├── degree_distribution.png
│   └── community_detection.png
│
└── gephi/
    └── social_network_graph.gexf
```

*Note: The structure above describes the recommended organization of the repository. Include only files that are actually available in your repository.*

---

## 🔍 Expected Outputs

The analysis produces:

- Network statistics and graph metrics.
- Weighted adjacency matrix.
- Degree distribution visualization.
- Community detection visualization.
- Node2Vec embeddings.
- Model evaluation reports.
- Confusion matrices.
- Model comparison results.
- Misclassified account analysis.
- Graph exports for Gephi visualization.

---


**Social Network Computing Project**


## 📚 References

- [NetworkX Documentation](https://networkx.org/documentation/stable/)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [Node2Vec Python Package](https://pypi.org/project/node2vec/)
- [Gephi Documentation](https://gephi.org/users/)

---

*This project was developed for academic purposes as part of the Social Network Computing course.*
