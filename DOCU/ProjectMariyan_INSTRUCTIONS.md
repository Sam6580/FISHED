Project Goal:  
Build a machine learning model to classify fish stress levels (Normal vs Stress) using acoustic and environmental features.

---

Step 1: Environment Setup

* Use Python  
* Install required libraries:  
  * numpy  
  * pandas  
  * librosa  
  * scikit-learn  
  * matplotlib

---

Step 2: Dataset Creation

* Create a synthetic dataset with the following features:  
  * MFCC features (simulate if needed)  
  * Energy  
  * Frequency  
  * Temperature  
* Create two classes:  
  * Normal (lower energy, lower frequency, normal temperature \~27–28°C)  
  * Stress (higher energy, higher frequency, higher temperature \~30–32°C)  
* Generate at least 100 samples (50 per class)

---

Step 3: Feature Extraction (Optional if using real audio)

* If audio files are provided:  
  * Use librosa to load audio  
  * Extract:  
    * MFCC (13 coefficients)  
    * Spectral centroid (frequency)  
    * RMS energy

---

Step 4: Data Preprocessing

* Combine all features into a feature matrix X  
* Create label vector y (0 \= Normal, 1 \= Stress)  
* Split dataset into:  
  * Training set (80%)  
  * Testing set (20%)

---

Step 5: Model Selection

* Use RandomForestClassifier from scikit-learn  
* Initialize with:  
  * n\_estimators \= 100  
  * random\_state \= 42

---

Step 6: Model Training

* Train the model using training data  
* Fit the model on X\_train and y\_train

---

Step 7: Model Evaluation

* Predict on test data  
* Calculate:  
  * Accuracy  
  * Precision  
  * Recall  
  * F1 score  
* Display confusion matrix

---

Step 8: Prediction Function

* Create a function:  
  * Input: new feature vector  
  * Output: predicted class (Normal or Stress)

---

Step 9: Save Model

* Save the trained model using joblib or pickle  
* File name: fish\_stress\_model.pkl

---

Step 10: Code Structure

* Organize code into:  
  * data\_generation.py  
  * model\_training.py  
  * predict.py

---

Expected Output:

* A trained ML model that can classify fish stress  
* Evaluation metrics printed  
* Saved model file for later use

---

Constraints:

* Keep implementation simple and readable  
* Avoid deep learning models  
* Focus on Random Forest

---

Optional Enhancements:

* Plot feature importance  
* Add simple visualization of predictions

