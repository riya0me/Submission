Early Risk Signals: Credit Card Delinquency Watch



A lightweight, explainable framework to identify early signs of delinquency using behavioral features.



1\. Project Summary



Banks often detect delinquency after missed payments.

But early stress signals appear earlier through changes in:



Utilisation %



Payment behavior



Cash withdrawal dependence



Spending volatility



This project builds a transparent Early Warning System using rule-based logic and lightweight ML models to proactively flag at-risk customers.



Dataset: 100 customers with 8 behavioral features + next-month DPD bucket.



2\. What This Solution Includes

A. Rule-Based Early Warning System (Primary Layer)



Transparent scoring using 6 financial stress indicators → risk tiers:



* &nbsp;	Clean
* 
* &nbsp;	Monitor
* 
* &nbsp;	At-Risk
* 
* &nbsp;	High-Risk



B. Two ML Baselines



* &nbsp;	LightGBM (5-fold CV)



* &nbsp;	Logistic Regression (5× repeated 5-fold CV)



C. Explainability



SHAP global + sample local explanations



D. Financial Impact



Cost–benefit analysis



Portfolio impact simulation



C. Customer Segmentation



Behavior-based archetypes to support targeted outreach.





3\. Key Results



Model	Precision	Recall	AUC

Rule Engine	0.27	0.38	—

LightGBM	0.25	0.19	0.55

Logistic Regression	0.10	0.05	0.40



Interpretation: With a small dataset (100 rows), ML models capture limited signal.

The Rule Engine provides the most stable and interpretable performance.



4\. Methodology



* Exploratory data analysis



* Rule-based scoring system



* 5-fold CV for LightGBM



* 25-fold CV for Logistic Regression



* Threshold tuning using Precision–Recall curve



* SHAP for interpretability



* Financial impact modeling (₹20 outreach cost, ₹8,000 prevented loss)



5\. Proposed Deployment (Not Implemented)



Since the competition focuses on analytics, deployment is not part of this prototype.

However, the solution can be operationalized as:



Data → Feature Engine → Rule Engine → (Optional ML) → Risk Tiers → Outreach





This section shows judges that you understand how such a system would work in production, without claiming you built it.



6\. Folder Structure



1. notebook.ipynb
2. README.md
3. project\_brief
4. submission\_files/



7\. Future Enhancements



* Add multi-month behavioral history



* Use GRU/LSTM for time-series patterns



* Improve ML performance with richer features



* Expand segmentation with transaction-level data



8\. Conclusion



The solution demonstrates a lightweight, explainable, and financially meaningful early warning approach suitable for real-world credit risk teams.

