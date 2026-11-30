# DSCI 552 Homework 8

Shanglin Jiang

## Contents

- `notebook/Jiang_Shanglin_HW8.ipynb`: executed solutions to Questions 1 and 2.
- `data/`: original WDBC and banknote data, including the WDBC description.
- `results/`: CV scores, predictions, sampling records, and learning-curve results.
- `requirements.txt`: dependencies, tested with Python 3.10.

## Run

Install dependencies with `pip install -r requirements.txt`. Open the notebook with
`notebook/` as its working directory, restart the kernel, and run all cells.
The full simulation includes 30 repetitions per method for Question 1 and 50
repetitions of 90 training sizes per learning method for Question 2.
The completed run took about 4 minutes on the machine used for this assignment;
runtime may vary.

SVM preprocessing and tuning use training data only. Spectral clustering uses
the combined training/test features through fit_predict, with only training
labels used to name clusters; this transductive evaluation is explained in the notebook.
