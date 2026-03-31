# Tuned Model Summary

- Tuned model: **Tuned_XGBoost**
- Best params: `{"colsample_bytree": 0.8, "learning_rate": 0.1, "max_depth": 3, "n_estimators": 900, "reg_lambda": 10.0, "subsample": 0.9}`

## Baseline vs Tuned (Test Set)

                             model   val_f1  val_precision  val_recall  val_auc  test_f1  test_precision  test_recall  test_auc
       Baseline_LogisticRegression 0.110497       0.526316    0.061728 0.522139 0.074074        0.545455     0.039735  0.517835
                     Tuned_XGBoost 0.562287            NaN         NaN      NaN 0.558824        0.502646     0.629139  0.478511
Baseline_LogisticRegression@t=0.38      NaN            NaN         NaN      NaN 0.663594        0.508834     0.953642  0.517835
              Tuned_XGBoost@t=0.20      NaN            NaN         NaN      NaN 0.601093        0.511628     0.728477  0.494222