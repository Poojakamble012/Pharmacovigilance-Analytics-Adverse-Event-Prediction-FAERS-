
# 💊 Pharmacovigilance Analytics & Adverse Event Prediction (FAERS)

## 📌 Overview
This project analyzes real-world drug safety data from the FDA Adverse Event Reporting System (FAERS), covering 528,000+ reports (2015–2025). The goal is to uncover hidden safety patterns, identify high-risk scenarios, and build predictive models for adverse drug outcomes.

## 🎯 Business Problem

Adverse drug reactions (ADRs) pose serious risks to patient safety. Early identification of high-risk drugs, patient groups, and treatment patterns is critical for:

* Reducing mortality and hospitalization
* Improving clinical decision-making
* Supporting pharmacovigilance systems

---

## 📊 Dataset Description

* Source: FAERS (cleaned & structured dataset)
* Records: 528,000+
* Features: 30 columns including:

  * Patient demographics (age, sex, weight)
  * Drug details (suspect drug, route, manufacturer)
  * Reactions & outcomes
  * Seriousness indicators (fatal, hospitalized, life-threatening)
  * Polypharmacy indicators (number of drugs)

---

## 📈 Key Insights (Visual Storytelling)

### 🔴 1. Serious Adverse Events Are Significant

A large proportion of reported cases are serious, highlighting the critical nature of pharmacovigilance data.

📷 *Add screenshot: Serious vs Non-Serious chart*

---

### 👵 2. Elderly Patients Are High Risk

Older age groups show a significantly higher likelihood of serious outcomes such as hospitalization and death.

📷 *Add screenshot: Age Group vs Serious Outcome*

---

### 💊 3. Polypharmacy Increases Risk

Patients taking multiple medications are more likely to experience severe adverse events.

📷 *Add screenshot: Num Drugs vs Serious*

---

### ⚠️ 4. Certain Drugs Show Higher Fatal Associations

Specific drugs appear more frequently in fatal cases, indicating potential safety signals.

📷 *Add screenshot: Top Drugs in Fatal Cases*

---

### 📈 5. Adverse Events Are Increasing Over Time

Time-series analysis shows a rising trend in reported adverse events, possibly due to increased awareness and reporting.

📷 *Add screenshot: Yearly Trend*

---

### 🏭 6. Manufacturer-Level Risk Variation

Some manufacturers show higher proportions of serious cases, which may require further investigation.

📷 *Add screenshot: Manufacturer Risk*

---

## 🤖 Machine Learning Model

### 🎯 Objective

Predict whether an adverse event is **serious or non-serious**

### 🧠 Models Used

* Logistic Regression
* Random Forest Classifier

### 📊 Performance

* Evaluated using Accuracy, Precision, Recall, F1-score
* Random Forest performed best due to non-linear relationships

---

## 🛠️ Tools & Technologies

* Python (Pandas, NumPy, Seaborn, Matplotlib, Scikit-learn)
* Power BI (Dashboard & visualization)
* Jupyter Notebook

---

## 📊 Power BI Dashboard

The interactive dashboard provides:

* KPI overview (Total Reports, Serious %, Fatal Cases)
* Demographic risk analysis
* Drug & reaction insights
* Time trends and manufacturer comparison

📷 *Add full dashboard screenshot*

---

## 🚀 Project Structure

FAERS_Project/
│── data/
│── notebooks/
│── powerbi/
│── images/
│── README.md

---

## 📌 Conclusion

This project demonstrates how real-world healthcare data can be used to identify critical drug safety patterns. Key findings highlight the impact of age, polypharmacy, and drug characteristics on adverse outcomes. The predictive model further supports early risk detection, contributing to improved patient safety and pharmacovigilance practices.

---

## 💡 Future Improvements

* NLP-based clustering of reactions
* Drug interaction network analysis
* Deployment as a Streamlit web app

---

## 👩‍💻 Author

Pooja Kamble
Aspiring Data Analyst | Healthcare Analytics Enthusiast
