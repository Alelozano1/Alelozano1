# Hi, I'm Alexandre Lozano 👋

**Data Analyst** focused on building the tools that make teams independent from manual data work: SQL queries, Power BI dashboards and process automation.

📍 Relocating to Ireland · Open to Data Analyst, BI and Analytics Engineering roles

---

## 🛠️ Tech stack

`SQL` · `Power BI (DAX, Power Query)` · `Power Automate` · `Python` · `Databricks` · `APIs` · `Excel`

---

## 📂 Featured projects

> The first two were built for an employer, so their code and data are confidential.

### 🔄 Monday.com → Power BI → Databricks: connecting operational data to reporting
**Stage 1: dashboards connected straight to the API.** I built Power BI dashboards that pull data directly from Monday.com through its API, using Power Query. They are published online with automatic refresh up to 3 times a day. One example is a contract tracker that follows each contract through approval and signature.

**Stage 2: one central source.** As the number of reports grew, each one calling the API on its own became slow and fragile. So I built a Python script, with AI-assisted coding, that copies 9 Monday.com boards into tables in Databricks twice a day. Now every report reads from the same place, with the same data.

- **Problem:** many reports, each pulling data separately from Monday.com
- **Solution:** a scheduled script that centralises the data in Databricks
- **Challenge:** Monday.com limits how many API calls you can make, so the script waits and retries when it hits the limit
- **Result:** faster, consistent reports built on a single source

**Stack:** Power BI, Power Query, Python (AI-assisted), Databricks, Monday.com API

### 🎯 Teacher Selection decision tool
A Power BI tool that supports choosing content authors for new course units. For any subject, it shows eligible teachers from a pool of ~8,500, including those who taught similar subjects. Each teacher comes with quality scores, on-time delivery history, contract status and a do-not-hire flag. A quality × punctuality quadrant highlights the strongest candidates.

- **Power Automate write-back:** the user selects teachers in the report, and one click creates their records on a Monday.com board. This removes manual entry of 7 fields per teacher.
- Data comes from the Databricks tables, always using the most recent load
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
