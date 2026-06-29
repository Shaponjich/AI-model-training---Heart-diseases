This was done as a uni project for the subject Artificial Inteligence.
It was written in serbian for university's needs. Here is the translation of the top paragraph explaining what this model does.

As one of the leading causes of death in humans, cardiovascular diseases require early detection and, if possible, preventive action.
The goal is to create a classification model that, based on the Centers for Disease Control data set, predicts whether a patient is at risk for heart disease.
We expect to achieve a stable model that would minimize the number of false negative results (in this case the omission of sick people).

The data is taken from the Indicators of heart disease dataset (2022) from the link: https://www.kaggle.com/datasets/kamilpytlak/personal-key-indicators-of-heart-disease
The dataset deals with risk factors for heart disease based on data from research by the Centers for Disease Control and Prevention.
The original set was reduced from about 300 to the 40 most relevant variables for the purpose of preparation and analysis and application of machine learning models for predicting heart diseases.


Interpretation of results and discussion
After training and testing the model, we conclude the following:

Advantages and disadvantages of the chosen methods

Logistic regression:
-Advantages: Fast, easy to interpret, provides a clear insight into how each factor affects the probability of disease
-Disadvantages: Assumes linear dependence, which is often not the case

Random forest:
-Advantages: Captures non-linear relationships and interactions of different risk factors, resistant to extreme values
-Disadvantages: Difficult to interpret, requires more computing resources

Model limitations:
In this work, the main limitation was the imbalance of the data set (disproportion of healthy and sick), the initial models tended to ignore the minority class, which I corrected by using the parameter class_weight='balanced'

Potential further applications:
In preventive medicine as decision support systems and early detection of diseases in patients. In the form of mobile applications or an integrated part in the hospital system.
