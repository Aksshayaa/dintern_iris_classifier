\# Iris Flower Classification



This project is part of the DInterns Machine Learning Internship. It uses a Decision Tree Classifier to predict the species of an Iris flower based on its measurements.



\## Dataset



The built-in Iris dataset from scikit-learn was used.



\- Total samples: 150

\- Features: Sepal length, sepal width, petal length and petal width

\- Target classes: Setosa, Versicolor and Virginica

\- Missing values: None



\## Tools and Libraries



\- Python

\- Google Colab

\- NumPy

\- Pandas

\- Matplotlib

\- Seaborn

\- Scikit-learn



\## Methodology



1\. Loaded and inspected the Iris dataset.

2\. Separated the input features and target labels.

3\. Split the dataset into 80% training and 20% testing data.

4\. Used `random\_state=42` and stratified splitting.

5\. Trained a Decision Tree Classifier.

6\. Evaluated the model using accuracy, classification report and confusion matrix.

7\. Tested the model with a new flower sample.



\## Results



\*\*Model:\*\* Decision Tree Classifier



\*\*Accuracy:\*\* 93.33%



The model correctly classified 28 out of 30 test samples.



\### Confusion Matrix



| Actual / Predicted | Setosa | Versicolor | Virginica |

|---|---:|---:|---:|

| Setosa | 10 | 0 | 0 |

| Versicolor | 0 | 9 | 1 |

| Virginica | 0 | 1 | 9 |



\### New Sample Prediction



Input measurements:

\- Sepal length: 5.1 cm

\- Sepal width: 3.5 cm

\- Petal length: 1.4 cm

\- Petal width: 0.2 cm



Predicted species: Setosa



Project Structure



dintern\_iris\_classifier/

│

├── iris\_flower\_classification.ipynb

├── README.md

│

└── results/

&#x20;   ├── confusion\_matrix.png

&#x20;   ├── evaluation\_metrics.csv

&#x20;   └── new\_flower\_prediction.csv



How to Run



1\. Open `iris\_flower\_classification.ipynb` in Google Colab or Jupyter Notebook.

2\. Install the required libraries if they are not already available.

3\. Run the notebook cells in order.

4\. View the model evaluation and prediction results.



Conclusion



The Decision Tree model achieved 93.33% accuracy on the test dataset. It successfully classified the Iris flower species using four flower measurements.



This project helped me understand classification, train-test splitting, model evaluation and confusion matrices as part of my machine learning learning process.

