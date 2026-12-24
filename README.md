# ML intrusion detection on NF-ToN-IoT-V2

A comparative study of supervised and unsupervised machine learning for network intrusion detection (NIDS), on NetFlow traffic from the NF-ToN-IoT-V2 dataset. The question it answers: given a flow record, can a model tell attack traffic from normal traffic, and which family of algorithms does it best?

ENSIAS project, Machine Learning and Deep Learning course (January 2025), by Ilyass Naji and Abderrahmane Chakir.

## Contents

| File | What it is |
| --- | --- |
| `ML.ipynb` | The full pipeline: exploration, preprocessing, model tuning and evaluation |
| `Paper.pdf` | Short paper in English summarising the method and results |
| `Analyse Comparative.pdf` | Full project report, in French |

## Dataset

[NF-ToN-IoT-V2](https://staff.itee.uq.edu.au/marius/NIDS_datasets/) is the NetFlow version of ToN-IoT, part of the University of Queensland NF-V2 collection that standardises network security datasets on 43 NetFlow features. The full set has about 13 million flows. The study uses a random sample of 50,000 flows (fixed seed) and treats the task as binary: attack or benign. The multi-class `Attack` column is dropped.

## Method

1. **Exploration.** Checked duplicates and missing values (none), and looked at feature correlations with the label. Ports stand out, which matches the security intuition that destination port is tied to the service being attacked.
2. **Encoding.** One-hot encoding only for categorical features that correlate with the label and have few distinct values, to keep the feature space small.
3. **Scaling and outliers.** Standard scaling of numerical features and IQR-based outlier removal.
4. **Supervised models.** KNN, SVM, decision tree, Naive Bayes, random forest and an MLP (Keras, tuned with Keras Tuner). Hyperparameters chosen with grid or randomized search and cross-validation; 70/30 train/test split.
5. **Unsupervised models.** K-means and hierarchical (agglomerative) clustering with two clusters, scored by silhouette and visualised with PCA.

## Results

Test-set scores from the notebook:

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
| --- | --- | --- | --- | --- | --- |
| Random forest | **0.9995** | 0.9991 | 0.9996 | **0.9993** | 0.9996 |
| Decision tree | 0.9993 | 0.9987 | 0.9992 | 0.9990 | 0.9993 |
| KNN | 0.9991 | 0.9979 | 0.9994 | 0.9987 | 0.9991 |
| SVM (RBF) | 0.9978 | 0.9966 | 0.9972 | 0.9969 | 0.9977 |
| Naive Bayes | 0.7711 | 0.9200 | 0.3860 | 0.5438 | 0.6838 |

Best parameters: random forest with 200 trees, max depth 10, Gini; decision tree max depth 15; KNN with k = 9, distance weighting; SVM with C = 10.

- **Tree-based models win.** Random forest is the most accurate and the most balanced between precision and recall, with the decision tree close behind.
- **Naive Bayes struggles.** Its independence assumption does not hold for correlated flow features: it is precise when it flags an attack but misses most of them (recall 0.39).
- **Clustering finds the structure without labels.** K-means separates the traffic into well-defined groups (silhouette around 0.8 in the paper), which supports using unsupervised methods to spot unknown attack patterns that labelled models were never trained on.

## Limits

- The models run on a 50,000-flow sample, not the full 13 million, so the scores say more about how separable this dataset is than about performance in production.
- Near-perfect scores on NetFlow benchmarks are common and partly reflect dataset artefacts; a cross-dataset test (train on one NF-V2 set, test on another) would be the honest next step.

## Running it

```bash
pip install pandas pyarrow numpy scipy scikit-learn matplotlib seaborn tensorflow keras-tuner
jupyter notebook ML.ipynb
```

The dataset is not in the repo (it is several GB). Download NF-ToN-IoT-V2 from the dataset page, save it as `ML.parquet` next to the notebook (or change the `read_parquet` cell), and run the cells in order.
