# On-Chain-AML-Compliance-Monitoring-System
## An On-Chain AML Compliance Monitoring System is a blockchain intelligence framework that analyzes wallet transactions to detect suspicious behavior, assign AML risk scores, identify anomalies, classify wallet behavior, and trace wallet networks for compliance monitoring, fraud detection, and forensic investigations.


---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#  1. PROJECT OVERVIEW
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

This project is an end-to-end AML (Anti-Money Laundering) intelligence system that analyzes blockchain wallet behavior to detect suspicious activity, assign risk scores, classify wallets, and uncover hidden transaction networks.

It integrates:
- Machine Learning (Isolation Forest)
- Behavioral Analytics
- Network Graph Analysis
- Risk Scoring Engine
- Data Visualization

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# 2. PROBLEM STATEMENT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

## Objective

Build a system that detects suspicious blockchain behavior and supports AML compliance investigations.

## Key Questions

- Can suspicious wallet behavior be detected using transaction patterns?
- Which features indicate laundering activity?
- Can wallets be grouped into risk categories?
- Can AML risk be quantified?
- Can anomalies be detected without labels?
- Can hidden networks be uncovered?

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# 3. PROJECT WORKFLOW
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. Data Collection  
2. Data Cleaning  
3. Feature Engineering  
4. Exploratory Data Analysis (EDA)  
5. Risk Scoring Engine  
6. Anomaly Detection  
7. Wallet Classification  
8. Network Analysis  
9. Visualization  
10. Alert System  

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#  4. FEATURE ENGINEERING
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

- tx_count  
- total_volume  
- avg_tx_value  
- active_days  
- unique_receivers  
- unique_senders  
- tx_per_day  
- wallet_diversity  

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# 5. RISK SCORING ENGINE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

AML Risk Score is computed using weighted signals:
- High frequency activity  
- Structuring patterns  
- Wallet hopping  
- Mixer exposure  
- Sanction exposure  
- Circular flows  
- Burst activity  

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# 6. ANOMALY DETECTION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Model:
- Isolation Forest  

Purpose:
- Detect abnormal wallets  
- Identify outliers  
- Complement rule-based AML scoring  

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# 7. WALLET CLASSIFICATION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

| Type | Behavior | Meaning |
|------|----------|--------|
| Retail Wallets | Low activity | Normal users |
| Institutional Wallets | High volume | Exchanges / whales |
| Suspicious Wallets | High frequency | Bots / structuring |
| High-Risk Wallets | Mixer + anomalies | Laundering indicators |

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# 8. NETWORK ANALYSIS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

- Nodes → Wallets  
- Edges → Transactions  

Metrics:
- Degree Centrality  
- Betweenness Centrality  
- PageRank  

Finds:
- laundering clusters  
- hub wallets  
- fund routing paths  

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
#  9. VISUAL ANALYTICS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

- Histograms  
- Scatter plots  
- Boxplots  
- Correlation heatmaps  
- Log distributions  
- Network graphs  
- Risk distribution plots  

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# 10. KEY INSIGHTS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. Wallets naturally form clear risk clusters (low, medium, high).  
2. High-risk wallets show extreme transaction frequency and volume patterns.  
3. Network structure reveals hidden laundering pathways.  
4. Short-lived high-activity wallets often indicate suspicious behavior.  

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# 11. ALERT SYSTEM
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Triggers:
- High risk score  
- Anomaly detection  
- Mixer interaction  
- Circular transaction flow  

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
# 12. PROJECT STRUCTURE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

```text
project/
│
├── data/
│   └── raw_data.csv
│
├── notebooks/
│   ├── 1_data_collection.ipynb
│   ├── 2_data_cleaning.ipynb
│   ├── 3_feature_engineering.ipynb
│   ├── 4_eda.ipynb
│   ├── 5_risk_scoring.ipynb
│   ├── 6_anomaly_detection.ipynb
│   ├── 7_wallet_classification.ipynb
│   └── 8_network_analysis.ipynb
│
├── visuals/
│   ├── histograms/
│   ├── scatter_plots/
│   ├── boxplots/
│   └── network_graphs/
│
├── alerts/
│   └── alert_engine.py
│
├── dashboard/
│   └── app.py
│
├── reports/
│   └── final_report.md
│
└── README.md

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
**# 13. KEY INSIGHTS**
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

##  Insight 1: Clear Behavioral Clustering
Blockchain wallets naturally form distinct clusters based on behavior, separating into low-risk, medium-risk, and high-risk groups. This confirms that wallet activity is not random but structured.

---

##  Insight 2: High-Risk Wallets Show Extreme Activity Patterns
High-risk wallets consistently exhibit:
- High transaction frequency  
- Large transaction volumes  
- Irregular behavioral spikes  

These patterns strongly correlate with suspicious or laundering-related activity.

---

##  Insight 3: Network Structure Reveals Hidden Relationships
Wallet connectivity analysis shows that highly connected nodes often act as:
- Transaction routers  
- Mixing intermediaries  
- Coordination hubs  

This helps uncover hidden laundering or layering networks.

---

##  Insight 4: Short-Lived High-Activity Wallets Are Suspicious
Wallets with short lifespans but intense activity often indicate:
- Automated bots  
- Temporary laundering wallets  
- Rapid fund movement strategies  

These are strong AML red flags.

---

##  Insight 5: Behavioral Features Are Strong Predictors
Features like:
- tx_count  
- total_volume  
- wallet_diversity  
- tx_per_day  

are highly effective in separating normal and suspicious wallet behavior.

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
**# 14. FINAL CONCLUSION**
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

This project demonstrates that blockchain AML detection can be effectively achieved using a combination of behavioral analytics, machine learning, and network analysis.

The system successfully:
- Identifies suspicious wallet behavior  
- Assigns meaningful risk scores  
- Detects anomalies using unsupervised learning  
- Maps transaction networks for investigation  
- Classifies wallets into meaningful behavioral groups  

Overall, it provides a scalable framework for blockchain compliance and fraud detection.

---

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
**# 15. KEY TAKEAWAY**
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Blockchain transactions follow measurable behavioral and network patterns.

By combining:
- Transaction behavior analysis  
- Network structure modeling  
- Feature engineering  
- Machine learning (Isolation Forest)  

we can effectively detect suspicious activity and strengthen AML compliance systems in decentralized environments.
