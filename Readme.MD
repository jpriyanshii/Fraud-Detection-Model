This is a fraud detection model which is finely-tuned XGBoost (Extreme Gradient Boosting) Classifier. 
I chose this model since its renowned for its high accuracy, and its ability to handle imbalanced data problem with rare fraudulent transactions than real ones, by using a scale_pos_weight parameter, which gives more importance to the fraud class during training. The model's performance was further enhanced through hyperparameter tuning using RandomizedSearchCV. TimeSeriesSplit cross-validation strategy is also used.
The experiment is done for predicting fraudulent transactions for a financial company and use insights from the model to develop an actionable plan.
Data for the case is available in CSV format having 6362620 rows and 10 columns.

The primary tool for evaluation is the confusion matrix, which is generated on test data.
I tested the model on various thresholds. The basic model working before the hyperparameters tuning giving recall of 99.4%, which means it was able to identify legit transactions as legit, but lower precision of 86.9%.
Then tuning the model on threshold 0.5 gave massive improvements, increasing precision to 97.9%, but lowering recall to 96.2%. This means that fraud review team will waste far less time investigating false alarms, so  likely much more useful model for a business.
I also tuned it on threshold 0.3, which was also close to the previous output.

Looking at the data dictinory, it can be interpreted that the fraud is almost executed through TRANSFER(for transfering money to accounts with control) and CASH-OUT(immidiately emptying it) transactions.
Discrepencies in the errorBalance feature is also a strong indicator of fraud.
Any tansfer made to recipient accounts with a zero previous balance is also suspicious.

