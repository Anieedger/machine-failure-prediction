# machine-failure-prediction
# Machine Failure Prediction

Predicting machine failures from sensor readings using a Random Forest model.

**Data:** AI4I 2020 Predictive Maintenance Dataset (UCI), synthetic, 10,000 rows, about 3.4% failures.

**Method:** 80/20 train-test split, balanced class weights, warning threshold of 0.3 chosen using cross-validation on the training data.

**Test results:** recall 75%, precision 78% for failures.

**Key factors:** torque, rotational speed and tool wear.

**Tools:** Python, pandas, scikit-learn, matplotlib, Google Colab.
