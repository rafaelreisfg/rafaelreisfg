# ⚡ Rafael Reis

**Software Engineer | Back-end, Data Engineering & AI Integrations**  
🇧🇷 Brazil

I work with data modeling, SQL, and Python applied to back-end systems and data analysis. I build normalized relational databases, write analytical queries that answer business questions, handle data quality issues, and turn raw sources into reliable software and actionable decisions.

Coming from four years designing B2B digital products, I approach engineering with a strong product mindset: architecture and data are only valuable when systems are reliable, observable, and solve real operational problems. My focus is on **back-end architectures, data pipelines (ETL), relational databases, and AI workflow automation**.

---

## 🌐 Connect with me

<p align="left">
  <a href="https://www.linkedin.com/in/rafaelreisribeiro" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="mailto:rafaelreisfg@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
  </a>
</p>

---

## 🧠 Core Engineering Focus

- **Back-end Development:** Building RESTful APIs and web applications using Python (Django, Flask) and C# (.NET).
- **Relational Data Modeling:** Designing ER diagrams, database normalization, primary/foreign keys, referential integrity, and DDL/DML scripts in PostgreSQL and MySQL.
- **Data Engineering & Quality:** Building ETL workflows with Python (Pandas), handling null values and outliers, enforcing identifier typing, and validating data loads.
- **Analytical SQL & Modeling:** Writing complex joins, aggregations, time-series analysis with calendar tables, forecasting baselines, and recommendation logic.
- **AI & Workflow Automation:** Structuring system integrations, error handling, and agentic workflows using n8n and APIs.
- **Software Engineering Practices:** Clean Code, Git/GitHub version control, requirements engineering, and Agile delivery.

---

## 🛠️ Tech Stack

### 🐍 Primary Stack — Python, Data & AI
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![PowerBI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

### 🛢️ Databases & Analytical SQL
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=databricks&logoColor=white)

### ⚙️ Secondary Stack & Tools
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

---

## 📂 Featured Projects

### [lh-nautical-data-pipeline](https://github.com/rafaelreisfg/lh-nautical-data-pipeline)

End-to-end data engineering, SQL analytics, and machine learning pipeline for a nautical retail chain (LH Nautical).

- Built an automated PostgreSQL schema generator and idempotent bulk-ingestion pipeline (`COPY`) for a 24-table relational dataset.
- Conducted SQL customer segmentation and fixed time-series bias using a `generate_series` calendar spine, recovering 78 zero-sale days dropped by a misplaced `LEFT JOIN` filter.
- Developed a leakage-free demand forecasting baseline (3-month moving average evaluated via MAE/WMAPE) and a sparse-matrix item-item cosine similarity recommender system.

<kbd>Python</kbd> · <kbd>PostgreSQL</kbd> · <kbd>SQL</kbd> · <kbd>Pandas</kbd> · <kbd>Scikit-Learn</kbd> · <kbd>ETL</kbd>

---

### [django-event-manager](https://github.com/rafaelreisfg/django-event-manager) — [Live Demo](https://rafael-reis-sistema-django.onrender.com)

Full-stack event management web application (**Event Horizon**) built with Django and deployed to production on Render.

- Implemented user authentication (registration, login, logout) with case-insensitive uniqueness checks, `@login_required` route protection, and Django `messages` feedback.
- Built a complete event CRUD with chronological ordering, live search and status filtering, proper date/time handling, and CSRF-protected `POST` deletion with a confirmation modal.
- Configured production deployment with Gunicorn, WhiteNoise static asset serving, environment-based `SECRET_KEY`/`DEBUG`, and a responsive custom dark-mode UI in pure CSS.

<kbd>Python</kbd> · <kbd>Django</kbd> · <kbd>SQLite</kbd> · <kbd>HTML5</kbd> · <kbd>CSS3</kbd> · <kbd>Gunicorn</kbd> · <kbd>Render</kbd>

---

### [gym-management-relational-db](https://github.com/rafaelreisfg/gym-management-relational-db)

Normalized MySQL relational database architecture and implementation for a gym management system.

- Designed the relational model with supertype/subtype payment modeling, normalization rules, and referential integrity constraints.
- Implemented DDL/DML scripts alongside triggers, stored procedures, and business rule test suites.

<kbd>MySQL</kbd> · <kbd>SQL</kbd> · <kbd>Data Modeling</kbd> · <kbd>DDL/DML</kbd>

---

### [gitergeist-git-automation](https://github.com/rafaelreisfg/gitergeist-git-automation)

Desktop Git automation tool designed to streamline daily version-control workflows.

- Built a desktop application using Python, Flask, PyWebView, and PyAutoGUI to automate repetitive Git operations.
- Packaged the tool as a standalone executable with PyInstaller for frictionless local usage.

<kbd>Python</kbd> · <kbd>Flask</kbd> · <kbd>PyWebView</kbd> · <kbd>PyAutoGUI</kbd> · <kbd>PyInstaller</kbd> · <kbd>Git</kbd>

---

### [flask-ocr-translator](https://github.com/rafaelreisfg/flask-ocr-translator)

Web application combining Optical Character Recognition (OCR) and automated translation.

- Built a Python/Flask backend with EasyOCR to extract text from uploaded images and translate content into Portuguese.
- Added plain-text export functionality so users can reuse extracted and translated results directly.

<kbd>Python</kbd> · <kbd>Flask</kbd> · <kbd>EasyOCR</kbd> · <kbd>OCR</kbd> · <kbd>NLP</kbd> · <kbd>Computer Vision</kbd>

---

## 🧰 More Projects & Engineering Foundations

- **[flask-bmi-calculator](https://github.com/rafaelreisfg/flask-bmi-calculator)** — Lightweight web application built with Python and Flask for Body Mass Index (BMI) calculation and WHO health classification.  
  <kbd>Python</kbd> · <kbd>Flask</kbd> · <kbd>HTML5</kbd> · <kbd>CSS3</kbd>

- **[flask-fuel-calculator](https://github.com/rafaelreisfg/flask-fuel-calculator)** — Web application built with Python, Flask, Jinja2, and Bootstrap to compare ethanol and gasoline prices and calculate the most cost-effective fuel option.  
  <kbd>Python</kbd> · <kbd>Flask</kbd> · <kbd>Jinja2</kbd> · <kbd>Bootstrap</kbd>

- **[python-backend-data-fundamentals](https://github.com/rafaelreisfg/python-backend-data-fundamentals)** — Hands-on Python engineering repository covering OOP, data structures, data analysis (Pandas/Jupyter), and web development with Flask.  
  <kbd>Python</kbd> · <kbd>OOP</kbd> · <kbd>Pandas</kbd> · <kbd>Jupyter</kbd> · <kbd>Flask</kbd>

---

## 🎓 Education & Technical Certifications

- **BSc in Software Engineering** — UniCEUB, Brasília
- **Python Developer Certification** — SENAI
- **Full Stack Developer Certification** — SENAI
- **UX/UI Design & Research** — EBAC

---

> _"Data is raw potential. Software engineering is the discipline that turns it into reliable infrastructure, intelligent decisions, and real-world impact."_
