# 🏥 FHIR Healthcare Data Engineering Project  
### **End-to-End Clinical Data Pipeline**  
**Patients → Encounters → Conditions → Observations → DiagnosticReports → Procedures → MedicationRequests → Immunizations → CarePlans → AllergyIntolerance**

---

## 📌 Overview  
This project is a full end-to-end simulation of how modern healthcare organizations  
(Epic, Cerner, Meditech, Oracle Health) build **clinical data warehouses** from FHIR resources.

Over several weeks, I developed a complete workflow that transforms **raw FHIR JSON bundles**  
into a **clean, normalized, analytics-ready clinical dataset**.

The goal is to mirror real-world pipelines used in interoperability, clinical analytics,  
population health, and AI-driven decision support.

---

## ✅ **Project Highlights**

### ✔ **Extraction & Normalization of 10 FHIR Resources**
1. **Patients**  
2. **Encounters**  
3. **Conditions**  
4. **Observations** (Vitals + Labs)  
5. **DiagnosticReports**  
6. **Procedures**  
7. **MedicationRequests**  
8. **Immunizations**  
9. **CarePlans**  
10. **AllergyIntolerance**

Each resource was:
- Loaded from JSON  
- Flattened  
- Cleaned  
- Normalized into tabular form  

---

### ✔ **Integrated Clinical Model**
All tables were merged using:
patient_id + encounter_id


These two keys form the backbone of most hospital EHR relational models  
and allow reconstructing the **entire patient clinical journey**.

---

### ✔ **Final Unified Table**
The final dataset contains:

- **75+ structured clinical features**
- All major events around a patient visit:
  - Diagnoses  
  - Symptoms  
  - Vitals  
  - Labs  
  - Medications  
  - Procedures  
  - Immunizations  
  - Care plans  
  - Allergies  

It is now ready for:

- Population health analytics  
- Predictive modeling  
- Trend analysis  
- Treatment–lab correlation studies  
- Clinical risk scoring  
- BI dashboards  

---

## 📊 **Technologies Used**
- **Python** (pandas, numpy)  
- **FHIR JSON Parsing**  
- **Data Modeling & Normalization**  
- **Jupyter Notebooks**  
- **HTML / PDF Reporting**  
- *(Coming Soon)* Streamlit App  
- *(Coming Soon)* Power BI & Tableau Dashboards  

---

## 📂 **Project Structure**

/data_raw → Raw FHIR JSON bundles from Kaggle
/data_processed → Normalized tabular outputs
/final_outputs → Final merged dataset (HTML/PDF/CSV)
/README.md → Project documentation



---

## 🗂 **Dataset Source (Kaggle)**
This project uses **synthetic FHIR data** from Synthea, available on Kaggle:  

🔗 **Dataset Link:**  
https://www.kaggle.com/datasets/krsna540/synthea-dataset-jsons-ehr

⚠️ *Important:*  
I used **only part of the dataset** (specific FHIR bundles)  
to demonstrate the entire extraction → modeling → integration workflow.

The dataset is **100% synthetic**, contains **no PHI**,  
and is safe for public demonstration and analytics projects.

---

## 🚀 Upcoming Enhancements
- Streamlit interactive clinical explorer  
- Power BI dashboards for encounters, meds, labs  
- Tableau visuals for patient journeys  
- Machine learning models for:
  - risk prediction  
  - condition progression  
  - utilization forecasting  

---

## 🤝 **Let’s Connect**
If you work in:
- Healthcare data  
- Interoperability  
- FHIR  
- Clinical analytics  
- Population health  
- EHR systems  

I’d love to connect, collaborate, or exchange experience.

---

### ⭐ If you find the project valuable, please ⭐star the repository!


All tables were merged using:

