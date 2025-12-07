# 🏥 FHIR Healthcare Data Engineering Project  
### End-to-End Clinical Data Pipeline (Patients → Encounters → Conditions → Observations → DiagnosticReports → Procedures → MedicationRequests → Immunizations → CarePlans → AllergyIntolerance)

This project is a full real-world simulation of how healthcare organizations
(Epic, Cerner, Meditech) build clinical data warehouses using FHIR resources.

Over the past weeks, I built a complete pipeline that takes raw synthetic FHIR JSON bundles
and transforms them into a unified, analytics-ready clinical dataset.

---

## ✅ Project Highlights

### ✔ Extracted & normalized 10 FHIR resources:
- Patients  
- Encounters  
- Conditions  
- Observations (Vitals + Labs)  
- DiagnosticReports  
- Procedures  
- MedicationRequests  
- Immunizations  
- CarePlans  
- AllergyIntolerance  

### ✔ Built a fully integrated clinical model using:
`patient_id` + `encounter_id` as the core relational keys.

### ✔ Generated the **Final Unified Table**:
More than **75+ clinical features** merged into a single structured dataset ready for:

- Population health analytics  
- Clinical decision support  
- Risk scoring  
- Treatment & lab correlations  
- Predictive modeling  

---

## 📊 Technologies Used
- Python (pandas, numpy)
- FHIR JSON parsing
- Data modeling & normalization
- Jupyter Notebooks
- HTML/PDF reporting
- Future: Streamlit + Power BI + Tableau dashboards

---

## 📂 Project Structure

