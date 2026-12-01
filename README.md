# 📊 Data Analyst Job Market: SQL Analysis

> Which data analyst jobs pay the most, and which skills should you learn to get them?

I analyzed thousands of 2023 job postings with **SQL** to find out. 
Queries are in  [`project_SQL`](project_SQL/).



## 🎯 Questions I Answered

| # | Question | Query |
|---|---|---|
| 1 | 💰 What are the top-paying data analyst jobs? | [`1_top_paying_jobs.sql`](project_SQL/1_top_paying_jobs.sql) |
| 2 | 🧰 What skills do those jobs require? | [`2_top_paying_job_skills.sql`](project_SQL/2_top_paying_job_skills.sql) |
| 3 | 🔥 What skills are most in demand? | [`3_top_demanded_skills.sql`](project_SQL/3_top_demanded_skills.sql) |
| 4 | 💎 Which skills pay the most? | [`4_top_paying_skills.sql`](project_SQL/4_top_paying_skills.sql) |
| 5 | ⭐ Which skills are high demand **and** high pay? | [`5_optimal_skills.sql`](project_SQL/5_optimal_skills.sql) |

**Scope:** queries 1, 2, 4 and 5 look at **remote** postings (location "Anywhere"). Query 3 covers **all locations**, which is why its counts are much bigger.

## 🛠️ Tools

**SQL** · **PostgreSQL** · **pgAdmin** · **VS Code** · **Git & GitHub**

📚 The dataset and the loading scripts in [`sql_load`](sql_load/) come from Luke Barousse's *SQL for Data Analytics* course. The five analysis queries are my own work.



## 📈 The Analysis

### 1️⃣ 💰 Top-paying remote data analyst jobs

![Top paying jobs](project_SQL/images/1_top_paying_jobs.png)

- 💵 Salaries run from **$184K to $650K**. The $650K Mantys posting is an outlier, so I treat it with caution.
- 👔 Most top roles are senior (Director, Principal), so **seniority drives much of the pay**.

### 2️⃣ 🧰 Skills behind those jobs

![Skills in top jobs](project_SQL/images/2_skills_in_top_jobs.png)

- 🥇 **SQL is in every job**, and Python is in 7 of 8.
- 📊 Tableau (6 jobs) shows up far more than Power BI (2 jobs), though 8 postings is a small sample.
- ☁️ Senior roles add cloud and engineering tools (Azure, AWS, Databricks, PySpark) and team tools (Git, Jira, Bitbucket).
- ℹ️ *Only jobs that list skills are included (an `INNER JOIN` by design). That removes Mantys and Meta, so this view covers 8 of the top 10.*

### 3️⃣ 🔥 Most in-demand skills

![Top demanded skills](project_SQL/images/3_top_demanded_skills.png)

- 🚀 **SQL leads by a wide margin**, followed by Excel and Python.
- 🎨 Tableau and Power BI are the two main visualization tools.
- 🧱 Core skills are the most requested, so they are the safest place to start.

### 4️⃣ 💎 Highest-paying skills

![Top paying skills](project_SQL/images/4_top_paying_skills.png)

- ⚙️ **Big data and engineering tools lead** (PySpark, Databricks, Airflow, Kubernetes).
- 🧑‍💻 Developer tools (Bitbucket, GitLab) also pay well: analysts who work like software teams earn more.
- 🐍 The Python ecosystem (Pandas, NumPy, Jupyter) is well represented.
- ⚠️ Rare skills can have high averages from only one or two postings, so read this chart as "worth knowing", not "learn first".

### 5️⃣ ⭐ Demand vs. pay

![Optimal skills](project_SQL/images/5_optimal_skills.png)

*Only skills with more than 10 postings are included, so rare skills do not distort the averages.*

- 🏆 **Python and Tableau have by far the most demand** (about 230 postings each) with solid pay of about $100K.
- ☁️ **Snowflake, Azure and AWS** pay more ($108K to $113K) with moderate demand.
- 🔎 Go pays the most in the list, but far fewer jobs ask for it.



## 🧠 What I Learned

- 🔗 **Joins:** `INNER` vs `LEFT`, and how an `INNER JOIN` can silently drop rows.
- 🧮 **Aggregation:** `GROUP BY`, `COUNT`, `AVG` and `HAVING`.
- 🧩 **Structure:** CTEs and subqueries to build queries in steps.
- 🏷️ **Logic:** `CASE WHEN` to bucket values.
- ✅ **Checking:** testing results against known totals, and watching for NULLs, duplicates and outliers before trusting a number.
- 🚀 **Workflow:** PostgreSQL setup, loading data, and publishing with Git/GitHub.

## ✅ Conclusions

1. 🥇 **Learn SQL first.** It is the most requested skill and appears in every top-paying job that lists skills.
2. 🐍 **Add Python and a BI tool** (Tableau or Power BI). They combine high demand with solid pay.
3. ☁️ **Cloud and engineering skills raise your ceiling.** Snowflake, Azure, AWS and PySpark are linked with the highest pay, mostly in senior roles.
4. 📈 **Seniority matters.** Many top salaries are Director or Principal roles, so skills alone do not explain pay.

## ⚠️ Limitations

- The top-jobs analysis uses only 10 postings, so patterns are suggestive, not conclusive.
- Salary averages for skills with few postings are unreliable.
- `sas` appears twice in query 5 because it has two skill IDs in the data (7 and 186).

## ▶️ How to Run

1. Install PostgreSQL and run the scripts in `sql_load` in order (1, 2, 3).
2. The CSV files are not in this repo because of their size. Download them from the course and update the paths in `3_modify_tables.sql`.
3. Run the queries in `project_SQL`.