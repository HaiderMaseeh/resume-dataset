# IT Resume Dataset for NLP

About 9,000 IT resumes, scraped and cleaned for job-role classification and other NLP work.

**[Download on Kaggle](https://www.kaggle.com/datasets/haidermaseeh/resume-dataset)** (about 106 MB)

## Columns

| Column | Description |
|---|---|
| `category` | Job domain the resume was listed under |
| `job_title` | Title extracted from the text with regex |
| `Text` | Cleaned resume text |

## Categories

Java Developers/Architects, Web Developer, SQL Developers, Business Analyst, Network and Systems Administrators, Data Warehousing/ETL, Business Intelligence, Project Manager, Recruiter.

## Pipeline

1. `web scraping.py` collects resumes by category from a public resume listing site, with a delay between requests.
2. `data_cleaning.py` removes emails, phone numbers and website header and footer text, then extracts job titles.

Both scripts were exported from Google Colab.

## Limitations

- Emails and phone numbers are removed with regular expressions, which can miss some. Names, employers and locations may remain.
- Job titles come from a simple rule, so some are noisy.
- Intended for academic and research use.
