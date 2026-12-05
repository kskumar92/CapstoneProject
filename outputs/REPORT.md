# Project Sentinel - results summary (auto-generated)

## Data

- Rows loaded: 50,500; after removing duplicates: 50,000 (500 duplicates)
- Fraud rate: 1.21% (heavily imbalanced -> accuracy is not used)
- Missing: {'annual_income': 5071, 'credit_score': 5062}
- Anomalous transaction amounts (> 1,000,000): 102 - flagged and capped
- `investigation_cost`, `chargeback_amount`, `customer_complaints` are post-event outcomes: excluded from features (target leakage), used only to price losses
- Legacy columns excluded (see `tables/02_column_triage.csv` for single-column AUC evidence)

## Model comparison (validation)

| model                              | cv_pr_auc   |   val_pr_auc |   val_roc_auc |   val_recall@precision>=0.30 |   val_recall@precision>=0.50 |   val_recall_in_top_2pct |
|:-----------------------------------|:------------|-------------:|--------------:|-----------------------------:|-----------------------------:|-------------------------:|
| LogReg (class_weight)              | -           |       0.1389 |        0.8072 |                       0.1064 |                       0.0532 |                   0.2553 |
| LogReg + SMOTE                     | -           |       0.1389 |        0.8083 |                       0.1064 |                       0.0532 |                   0.2553 |
| XGBoost (scale_pos_weight)         | 0.1572      |       0.1347 |        0.7895 |                       0.117  |                       0.0532 |                   0.234  |
| LightGBM (class_weight)            | 0.1627      |       0.1321 |        0.7958 |                       0.1064 |                       0.0638 |                   0.2447 |
| LightGBM (ALL features, reference) | -           |       0.1049 |        0.7952 |                       0.0745 |                       0.0213 |                   0.2447 |
| XGBoost + SMOTE                    | -           |       0.1047 |        0.7618 |                       0.0851 |                       0.0213 |                   0.2234 |
| RandomForest (class_weight)        | -           |       0.1029 |        0.7833 |                       0.0319 |                       0.0213 |                   0.234  |

Features kept after train-only screening: ['vpn_detected', 'high_risk_country_flag', 'aml_watchlist_score', 'many_beneficiaries_flag', 'high_aml_flag', 'risk_signal_count', 'vpn_x_highrisk']

## Final model: LogReg (class_weight) (held-out, latest-in-time test set)

- pr_auc: 0.185
- roc_auc: 0.87
- recall@precision>=0.30: 0.18
- recall@precision>=0.50: 0.03
- recall_in_top_2pct: 0.33
- bootstrap_95ci: {'pr_auc': [0.1223, 0.2741], 'roc_auc': [0.8278, 0.9059], 'precision': [0.0927, 0.1568], 'recall': [0.4022, 0.6001]}
- threshold: 0.818
- confusion_matrix[[TN,FP],[FN,TP]]: [[7043, 357], [50, 50]]
- precision_at_thr: 0.1229
- recall_at_thr: 0.5

## Business impact vs. rule baseline (test period)

|                   |   rule_baseline |    ml_model |
|:------------------|----------------:|------------:|
| alerts            |       3023      |    407      |
| true_fraud_caught |         90      |     50      |
| false_alerts      |       2933      |    357      |
| missed_fraud      |         10      |     50      |
| precision         |          0.0298 |      0.1229 |
| recall            |          0.9    |      0.5    |
| alert_review_cost |     828967      | 111608      |
| missed_fraud_loss |      29382.2    | 175255      |
| total_cost        |     858349      | 286862      |

- Change: {'alert_volume_reduction_pct': 86.5, 'false_alert_reduction_pct': 87.8, 'total_cost_saving': 571486.99, 'total_cost_saving_pct': 66.6}

## Risk tiers

|        |   transactions |   frauds |   fraud_rate |   share_of_all_fraud |
|:-------|---------------:|---------:|-------------:|---------------------:|
| High   |            407 |       50 |       0.1229 |                 0.5  |
| Medium |           2703 |       41 |       0.0152 |                 0.41 |
| Low    |           4390 |        9 |       0.0021 |                 0.09 |

## Top drivers (mean |SHAP|)

- risk_signal_count: 1.2881
- high_aml_flag: 0.3654
- vpn_detected: 0.1402
- aml_watchlist_score: 0.0995
- high_risk_country_flag: 0.0311
- many_beneficiaries_flag: 0.0264
- vpn_x_highrisk: 0.0009