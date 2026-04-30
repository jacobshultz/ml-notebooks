# ml-notebooks
These are the Jupyter notebooks I completed for my Intro to Machine Learning class.

### Train_and_Eval_DT
A very simple introductory exercise where we trained a decision tree (classifier) model on the iris dataset. The challenge of this assignment was to try to use as few utilities from outside libraries as possible. This means that the confusion matrix, accuracy, precision, and recall calculations were all done by hand!

### Quadratic_Ridge_Regression_in_2D
A very interesting exercise where we generated a random dataset from a 2D quadratic function then trained a polynomial regression model on that data set. *All without using **any** outside libraries* (besides pandas, matplotlib, and numpy of course). We litterally had to *build and combine the matricies* ourselves.

### Student_Exam_Scores
For our final project, we found a dataset of attributes that could be used to predict student exam scores. The project is in steps as follows:
 1. Load and Clean Data
 2. Dimensionality Reduction
 3. Training
 4. Evaluation
 5. Results

For this project we trained the following models: Linear Regressor, Polynomial Regressor, Decision Tree, and Neural Network.

In the end we were able to reliably predict student exam scores, and our models were able to pick up on some interesting patterns, eg: students with more motivation got higher exam scores than students with more resources.