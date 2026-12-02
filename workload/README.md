# Introduction
TPCx-AI models a datacenter of a fictional **retail enterprise**. It owns physical stores, an online marketplace, its own financial services, as well as its own datacenter. This choice of retail comes from the fact that data there is very varied. For example, we find sales, customer reviews, financial transactions, customer photos, and many others. With this much different data, one can use a single dataset to perform many different machine learning problems.
# Chosen Workload

In order to test our system we decided to focus on the first Usecase, named "Customer Segmentation". This dataset contains **structured data**, the objective is to **group users** based on their **spending behaviour** by creating subgroups or clusters of customers based on similar traits. This is a typical data science pipeline for many companies. To achieve this, an unsupervised algorithm (where the training set doesn't contain any labels) is used called "**K-means clustering**". The first phase preprocess the data by eliminating duplicates and removing nulls from it. Then the model is trained and can serve.
![usecase01](../images/tpcx_ai_usecase01.png)

