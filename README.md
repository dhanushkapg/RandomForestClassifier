# Iris Classification with Random Forest

A practice notebook that prepares the Iris dataset and trains a Random Forest to tell three flower species apart: setosa, versicolor and virginica.

It covers loading data into a DataFrame, a random train/test split, turning species names into numbers and fitting the classifier.

## Known issues

- The train and test sets are swapped, so the model trains on the smaller part.
- `pd.factorize()` returns two values, and only the first should be passed to the model.
- There is no accuracy check yet.

Run it in Jupyter with `pandas`, `numpy` and `scikit-learn` installed.
