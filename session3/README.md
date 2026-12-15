# Session 3 - Data Preprocessing & Feature Engineering

Welcome to the third session of the AI Department at MSP'27!

In the previous session, we explored, analyzed, and visualized datasets. This session builds on that foundation by introducing the essential techniques used to clean, transform, and prepare data before feeding it into Machine Learning models.

## Session Overview

Data preprocessing is a crucial step in the Machine Learning workflow. Real-world datasets are rarely ready for modeling, as they may contain missing values, outliers, duplicates, categorical features, and imbalanced classes.

In this session, we explore different preprocessing techniques, learn how to create and select useful features, and understand how to transform data into a format suitable for Machine Learning algorithms.

## Session Objectives

By the end of this session, participants should be able to:

- Understand the importance of data preprocessing in Machine Learning.
- Identify and handle missing values, outliers, and duplicates.
- Understand feature engineering and create new features from existing data.
- Understand correlation and how it helps identify relationships between features.
- Apply different feature selection techniques.
- Understand the importance of splitting data into training and testing sets.
- Choose suitable encoding techniques for categorical data.
- Understand and apply different feature scaling techniques.
- Understand imbalanced datasets and apply resampling techniques to handle them.

## Topics Covered

### 1. Data Preprocessing
- Handling missing values.
- Detecting and handling outliers using the IQR method.
- Identifying and removing duplicate records.
- Understanding and converting data types.

### 2. Feature Engineering
- Understanding features and target variables.
- Creating new features from existing columns.
- Feature transformation using log transformation.
- Understanding the importance of feature engineering.

### 3. Correlation
- Understanding correlation and its values.
- Positive, negative, and zero correlation.
- Correlation heatmaps.
- Using correlation to identify relationships between features.
- Different correlation methods: Pearson, Spearman, and Chi-square.

### 4. Feature Selection
- Understanding the importance of selecting relevant features.
- Statistical methods: Correlation and Chi-square.
- Feature Importance using Random Forest.
- Recursive Feature Elimination (RFE).

### 5. Splitting Data
- Understanding training, testing, and validation sets.
- Common train-test split ratios.
- Using `train_test_split()` from Scikit-learn.
- Understanding `random_state` and `stratify`.

### 6. Encoding
- Understanding categorical data: Nominal and Ordinal.
- One-Hot Encoding.
- Ordinal Encoding.
- Label Encoding.
- Understanding the curse of dimensionality.

### 7. Feature Scaling
- Understanding why feature scaling is important.
- Min-Max Scaling.
- Standardization using StandardScaler.
- Understanding the difference between `fit_transform()` and `transform()`.
- Avoiding data leakage.

### 8. Imbalanced Data & Resampling
- Understanding imbalanced datasets and their impact on Machine Learning models.
- Random Oversampling.
- SMOTE (Synthetic Minority Over-sampling Technique).
- Random Undersampling.
- Hybrid Resampling techniques.
- Using the `imbalanced-learn` library.

## Tools & Libraries

The session introduces the following tools and libraries:

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- imbalanced-learn
- SciPy
- Jupyter Notebook / Google Colab

## Practical Session

The session includes a hands-on notebook using the **Palmer Penguins dataset** to apply the preprocessing techniques discussed during the session.

Participants are encouraged to follow along with the notebook, experiment with the different techniques, and understand how each preprocessing step affects the dataset.

## Session Resources

| Resource | Description |
|----------|-------------|
| [Session Slides](https://github.com/malakhishams/MSP-Tech-Club--ASU-27-AI-Track/tree/main/session3/slides) | The presentation covering the theoretical concepts and topics discussed during the session. |
| [Session Notebook](https://github.com/malakhishams/MSP-Tech-Club--ASU-27-AI-Track/tree/main/session3/notebook) | The notebook used during the session to demonstrate and apply the preprocessing techniques in practice. |
| [Imbalanced Data Hndling Recording](https://drive.google.com/file/d/1BPLkVUAtQfQ7X_hHPwZyV6_WEuIXPPvh/view?usp=drive_link) | A video walkthrough covering imbalanced datasets and different resampling techniques, including Random Oversampling, SMOTE, Random Undersampling, and Hybrid Resampling. |
| [Extra Notebook Explanation Video ](https://drive.google.com/file/d/1g_-xlMs-ry7i4nP3LLCy9yNT-KFeoD4g/view?usp=drive_link) | Extra notebook demonestrating the session concepts |

## Recommended Learning

To get the most out of this session:

- Review the different preprocessing techniques and understand when to use each one.
- Practice applying encoding and scaling techniques to different datasets.
- Pay attention to data leakage and the importance of fitting transformations on training data only.
- Experiment with different resampling techniques and understand their differences.

## What's Next?

This session completes an important part of the data preparation stage in the Machine Learning workflow.

Understanding how to clean, transform, and prepare data is essential before moving on to building and training Machine Learning models.

Make sure to review the session materials and practice the techniques covered before moving on to the next session.

---

*MSP AI Committee – 2027 Season*