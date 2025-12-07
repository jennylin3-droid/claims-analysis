# Healthcare Claims Data Analysis

## Project Overview
This project analyzes healthcare claims data from Stony Brook University Hospital using Python and pandas. The goal is to explore billing patterns, payer behavior, diagnosis and procedure frequency, and financial trends.  
This assignment simulates real tasks performed by healthcare data analysts, billing specialists, and health informatics professionals, including multi-table relational analysis and visualization.


## 📁 Data Sources
The project uses three de-identified CSV files:

| File Name | Description |
|----------|-------------|
| **STONYBRK_20240531_HEADER.csv** | Claim-level information: provider NPIs, payer, service dates, place of service |
| **STONYBRK_20240531_LINE.csv** | Service line-level information: HCPCS/CPT codes, modifiers, units, charges |
| **STONYBRK_20240531_CODE.csv** | Diagnosis information: ICD-10 codes for each claim |

## ▶️ How to Run the Notebook

### **Option 1: Google Colab
1. Upload the notebook `.ipynb` file to Google Colab  
2. Upload the CSV files into the Colab file system  
3. Run each cell in sequence  

4. Open `claims_analysis.ipynb` in VS Code  
5. Select the `.venv` kernel and run the notebook  

---

## 🔍 Summary of Key Findings

### **1. Claims Overview**
- Total unique claims: 388
- Date range: **2023-09-25 to 2024-05-29

### **2. Provider & Claims  
- Who are the top 5 billing providers by number of claims?
- SB INTERNISTS         
- SB SURGICAL ASSOCIATES       
- NEW YORK SPINE AND BRAIN SURGERY        
- UNIV.ASSOC.IN OBSTETRICS&GYNECOLOGY       
- SB PSYCHIATRIC ASSOCIATES   

### **3. Diagnosis & Procedure Insights**
- What are the 10 most frequently appearing diagnosis codes?
J96.02, E78.5, I10, G93.5, D64.9, I25.10, I61.9, I48.91, I60.8, I50.9 

### **4. Financial Highlights**
- Claims with 5+ service lines show meaningfully higher total charges  
- Certain diagnosis codes are linked to significantly higher average charges, suggesting complex encounters: Such as onocology related diseases

---

## 📚 Required Libraries

Include these in your `requirements.txt`:

pandas>=1.3.0
matplotlib>=3.4.0
seaborn>=0.11.0


