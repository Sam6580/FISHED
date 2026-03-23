# **📄 PRODUCT REQUIREMENTS DOCUMENT (PRD)**

---

# **🧠 1\. Product Title**

**AI-Based Fish Stress Detection System**

---

# **🎯 2\. Objective**

Build a **real-time ML system** that detects whether a fish in a tank is:

* **Normal**  
* **Stressed**

using:

* Acoustic signals (primary)  
* Environmental data (support)

---

# **🌍 3\. Problem Statement**

Fish stress in aquaculture is difficult to detect early using traditional manual observation. This leads to:

* delayed intervention  
* reduced fish health  
* economic loss

---

# **💡 4\. Solution Overview**

We propose a **non-invasive AI system** that:

1. Collects fish sound data using a hydrophone  
2. Extracts audio features  
3. Uses an ML model to classify stress levels  
4. Displays real-time results on a dashboard

---

# **🧩 5\. System Architecture**

Fish Tank  
   ↓  
Hydrophone \+ Temperature Sensor  
   ↓  
Feature Extraction (MFCC, Energy)  
   ↓  
ML Model (Random Forest)  
   ↓  
Decision Engine (PSI Score)  
   ↓  
Dashboard (Streamlit)

---

# **🔧 6\. Functional Requirements**

---

## **6.1 Data Input**

* Capture audio from hydrophone  
* Capture temperature data

---

## **6.2 Feature Extraction**

Use:

* Librosa

Extract:

* MFCC  
* Energy  
* Frequency

---

## **6.3 ML Model**

Use:

* Scikit-learn

Model:

* Random Forest Classifier

---

### **Input:**

\[MFCC, Energy, Frequency, Temperature\]

---

### **Output:**

Stress / Normal

---

## **6.4 Decision Engine**

Convert prediction into:

* Stress label  
* PSI (Physiological Stress Index)

Example:

PSI \= weighted score of features

---

## **6.5 Visualization**

Use:

* Streamlit

Display:

* Fish status  
* PSI score  
* Sensor data

---

# **📊 7\. Data Requirements**

---

## **7.1 Dataset Type**

* Audio samples (real or simulated)  
* Sensor values

---

## **7.2 Dataset Structure**

\[MFCC1, MFCC2, ..., Energy, Frequency, Temp\] → Label

---

## **7.3 Dataset Size**

* Minimum: 50 samples  
* Ideal: 100+ samples

---

## **7.4 Data Strategy**

* Use existing audio recordings  
* Simulate stress conditions  
* Add noise variations

---

# **🧠 8\. ML Model Design**

---

## **8.1 Model Type**

* Supervised learning  
* Classification problem

---

## **8.2 Algorithm**

* Random Forest

---

## **8.3 Training Pipeline**

Audio → Feature Extraction → Dataset → Train Model → Evaluate

---

## **8.4 Evaluation Metrics**

* Accuracy  
* Precision  
* Recall (priority)  
* F1 Score

---

# **⚡ 9\. Performance Requirements**

* Prediction time \< 1 second  
* Real-time dashboard update  
* Minimum recall target: 70%+

---

# **🔌 10\. Hardware Requirements**

---

## **Required**

* ESP32 (sensor controller)  
* Hydrophone / waterproof mic  
* Temperature sensor

---

## **Optional**

* Raspberry Pi  
* pH sensor

---

# **🧪 11\. Demo Scenario (Hackathon Use)**

1. System running → Normal state  
2. Introduce disturbance (noise/temp change)  
3. Model detects stress  
4. Dashboard shows alert

---

# **🎤 12\. Success Criteria**

* System predicts stress vs normal correctly  
* Real-time dashboard updates  
* Clear demo with cause-effect  
* ML pipeline is explained clearly

---

# **⚠️ 13\. Assumptions**

* Fish stress correlates with acoustic changes  
* Simulated data represents real-world patterns  
* Controlled environment (tank setup)

---

# **🚧 14\. Limitations**

* Small dataset  
* Simulated stress labels  
* Single fish scenario

---

# **🚀 15\. Future Scope**

* Multi-fish detection  
* Deep learning models (CNN/LSTM)  
* Cloud deployment  
* Real-time alerts via mobile

---

# **🧠 Final Insight (Important)**

Your PRD clearly shows:

👉 ML is not the product  
👉 ML is a **component of a system**

