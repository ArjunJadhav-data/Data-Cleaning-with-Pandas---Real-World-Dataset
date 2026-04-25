# 🧼 CleanStream: Advanced Data Cleaning Pipeline
[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.0+-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/Numpy-1.21+-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

## 📌 Project Overview
This repository showcases a robust Python-based ETL pipeline designed to transform "dirty" business data into high-integrity datasets. By leveraging **Regex**, **Vectorized Pandas operations**, and **Standardization logic**, this tool ensures data consistency for professional MIS and BI reporting.

---

## ⚙️ The Cleaning Workflow

> [!TIP]
> **Live Action Pipeline**
> ![Data Cleaning Process](cleaning_demo.gif)
> *If the GIF above isn't loading, ensure you've uploaded 'cleaning_demo.gif' to your root folder.*

| Step | Feature | Description |
| :--- | :--- | :--- |
| 🧼 | **Missing Values** | Replaced nulls/blanks with `"Unknown"`. |
| ✂️ | **Regex Trim** | Stripped whitespace and normalized multi-space gaps. |
| 🔄 | **Symbol Standardization** | Replaced `&` with `"and"` for uniform naming. |
| 🧹 | **Metadata Stripping** | Removed location/info suffixes after `-`. |
| 🚫 | **Char Filtering** | Retained alphabets and spaces only via Regex. |
| 🔠 | **Auto-Casing** | Forced **Title Case** formatting across all records. |
| 🧩 | **De-Duplication** | Dropped redundant records based on unique identifiers. |

---

## 🛠 Tech Stack
* **Language:** ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
* **Data Wrangling:** ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/Numpy-013243?style=flat-square&logo=numpy&logoColor=white)
* **Visualization:** ![Matplotlib](https://img.shields.io/badge/Matplotlib-ffffff?style=flat-square&logo=matplotlib&logoColor=black) ![Seaborn](https://img.shields.io/badge/Seaborn-444876?style=flat-square)
* **Environment:** Jupyter Notebook / VS Code

---

## 📊 Before vs After Comparison

| Dirty Input | Processed Output |
| :--- | :--- |
| `SHIVANI & TRADERS` | **Shivani And Traders** |
| `shivani   traders` | **Shivani Traders** |
| `ABC Traders - Mumbai` | **Abc Traders** |

---

## 🚀 Key Learning Outcomes
- **Advanced Regex:** Using `\s+` and negative lookarounds for text precision.
- **Memory Efficiency:** Avoiding `SettingWithCopyWarning` using `.copy()`.
- **Reusable Code:** Writing modular functions for production-grade ETL.

---

## 🔥 Future Improvements
- [ ] **Automation:** Trigger cleaning via GitHub Actions.
- [ ] **Visualization:** Add `Seaborn` heatmaps to show data density.
- [ ] **Integration:** Push cleaned data directly to **Power BI** or **SQL Server**.

---

## 🙌 Connect with Me
**Arjun Jadhav** *Data Analyst | Python • SQL • Power BI Specialist*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/your-profile-here)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/your-username-here)
