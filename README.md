Customer Segmentation – RFM Clustering
======================================

Category: Analytics / Clustering

Data Files: campaign_responses.csv, customer_rfm.csv, customers.csv, loyalty_program_tiers.csv, marketing_campaigns.csv, marketing_segment_profiles.csv, orders.csv


PROBLEM STATEMENT
-----------------

Mass marketing treats all customers identically, wasting spend and annoying loyal buyers. RFM (Recency, Frequency, Monetary) segmentation groups customers by value and engagement so teams can tailor campaigns, loyalty tiers, and service levels.
Clustering extends raw RFM scores into personas—champions, at-risk big spenders, hibernating accounts—with actionable profiles linked to campaign response history and order behavior.
This project provides precomputed customer_rfm.csv plus customers, orders, campaigns, loyalty tiers, segment profiles, and campaign responses. Students validate clusters statistically and translate them into marketing playbooks.


OBJECTIVES
----------

1. Explore customer_rfm.csv distributions and join customers.csv for demographic enrichment.
2. Apply K-means or hierarchical clustering on RFM features; determine optimal K via silhouette score.
3. Profile clusters with orders.csv aggregates and campaign_responses.csv conversion rates.
4. Compare clusters to marketing_segment_profiles.csv and loyalty_program_tiers.csv existing definitions.
5. Name segments with business-friendly labels and recommended actions per segment.
6. Deliver segment assignment export for all customers with visualization (PCA or parallel coordinates).


NOTES
-----

Dataset Descriptions
~~~~~~~~~~~~~~~~~~~~
  - campaign_responses.csv: Marketing campaign exposure and response outcomes linked to customers and campaigns.
  - customer_rfm.csv: Recency, frequency, monetary values and R/F/M scores per customer for segmentation.
  - customers.csv: Customer master records with demographics, signup dates, contact attributes, and account metadata.
  - loyalty_program_tiers.csv: Customer loyalty tier assignments with points balances and tier benefits.
  - marketing_campaigns.csv: Campaign definitions: channel, start/end dates, offer type, and target segment rules.
  - marketing_segment_profiles.csv: Predefined marketing segment definitions with average RFM and response rates.
  - orders.csv: Order header transactions linking customers to purchase dates, amounts, and fulfillment status.

How Datasets Relate and Join
~~~~~~~~~~~~~~~~~~~~~~~~~~~~
- Join customers.csv to orders.csv on customer_id for purchase history features.

Suggested ML / Analytics Approach
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
Profile data distributions, apply scaling, cluster or aggregate KPIs, and validate segments with business metrics (response rate, AOV). Use SQL on retail_analytics.db where present for reproducible views.

Evaluation Metrics
~~~~~~~~~~~~~~~~~~
Silhouette score, Davies-Bouldin index, cluster stability, and segment-level lift on campaign_responses.csv.

Student Deliverables
~~~~~~~~~~~~~~~~~~~~
- Data exploration notebook or report documenting schema, missing values, and join diagrams for all project files.
- Implemented pipeline (Python preferred) reproducible from raw CSV/JSON/JSONL/DB files in this folder.
- Model, agent, or analytics outputs with held-out evaluation using the metrics above.
- Written summary (2-3 pages) interpreting results, limitations, and recommended production next steps.
- Artifact export appropriate to project type: scored CSV, recommendation lists, agent trace logs, dashboard screenshots, or generated report samples.

Technical Notes
~~~~~~~~~~~~~~~
- All data is synthetic and intended for education, portfolio demonstrations, and prototyping.
- Do not assume external APIs or live systems; simulate tool calls against local files.
- When using GenAI components, document prompts, retrieval configuration, and safety guardrails explicitly.
- Preserve reproducibility: set random seeds, document train/validation splits, and version any embedding models used.
