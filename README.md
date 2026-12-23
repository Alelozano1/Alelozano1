# Hi, I'm Alexandre Lozano 👋

**Data Analyst** focused on building the tools that make teams independent from manual data work: Power BI dashboards, Python data pipelines and process automation.

📍 Relocating to Ireland · Open to Data Analyst, BI and Analytics Engineering roles

---

## 🛠️ Tech stack

`Python` · `SQL` · `Power BI (DAX, Power Query)` · `Databricks (Delta, Unity Catalog)` · `Power Automate` · `REST & GraphQL APIs` · `Excel`

---

## 📂 Featured projects

> The first two were built for an employer, so their code and data are confidential.

### 🔄 Monday.com → Databricks ingestion pipeline
A Python pipeline that extracts 9 Monday.com boards through the GraphQL API and loads them into Delta tables in Databricks Unity Catalog. It runs as a scheduled job twice a day. Power BI used to connect straight to the API; now every report reads from a single governed source.

- Parallel extraction with cursor pagination, exponential backoff and rate-limit handling
- Automatic schema handling: column-name normalisation, de-duplication and load timestamps
- Excel sources ingested into the same schema
- Credentials stored in Databricks Secrets

**Stack:** Python, PySpark, Databricks, Monday.com GraphQL API

### 🎯 Teacher Selection decision tool
A Power BI tool that supports choosing content authors for new course units. For any subject, it shows eligible teachers from a pool of ~8,500, including those who taught similar subjects. Each teacher comes with quality scores, on-time delivery history, contract status and a do-not-hire flag. A quality × punctuality quadrant highlights the strongest candidates.

- **Power Automate write-back:** the user selects teachers in the report, and one click creates their records on a Monday.com board. This removes manual entry of 7 fields per teacher.
- Data model fed by Databricks SQL, with latest-snapshot logic
- DAX for delay rates, similarity filtering and conditional formatting

**Stack:** Power BI, DAX, Power Query, Databricks SQL, Power Automate

### 📤 SQL to Excel: self-service extraction app · [view code](https://github.com/Alelozano1/sql-to-excel)
Colleagues used to ask me for every SQL extract. I built a desktop app so they could do it themselves: paste a list of IDs, click Export, and the spreadsheet opens on their Desktop. This took me out of the loop for routine requests. The repository is a clean re-implementation with a demo database.

- Parameterised queries, so pasted input can never change the SQL
- Credentials read from environment variables, never written in the code
- Works with any SQLAlchemy-supported database; can be packaged as a Windows `.exe`

**Stack:** Python, SQL, SQLAlchemy, pandas, Tkinter

---

## 📫 Contact
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/alexandre-lozano-marzinkowski-bb9561161/)
