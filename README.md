# Disease Tracking Database & CRUD App

A Django web application on top of a PostgreSQL database that stores disease records across countries: diseases and their types, the countries where they were discovered, doctors and their specializations, patients, and case reports filed by public servants.

Course project for **Database Systems** at Nazarbayev University (Fall 2024). The database schema was provided by the course; I built the Django application on top of it.

## Features

- View all case records (country, disease, total patients, total deaths), sorted by number of patients
- Create a new record through a web form
- Update or delete any record
- Works directly with an existing PostgreSQL schema: Django models were generated from the live database with `inspectdb`

## Tech stack

- Python, Django 5.1
- PostgreSQL (`psycopg2`)
- Bootstrap 4 for the UI

## Database schema

The database has 11 related tables. Several of them use composite primary keys, which Django does not support natively, so the models describe them with `unique_together`.

```mermaid
erDiagram
    COUNTRY ||--o{ USERS : "lives in"
    COUNTRY ||--o{ DISCOVER : ""
    DISEASE ||--o{ DISCOVER : "first found in"
    DISEASETYPE ||--o{ DISEASE : "classifies"
    USERS ||--o| DOCTOR : "is a"
    USERS ||--o| PATIENTS : "is a"
    USERS ||--o| PUBLICSERVANT : "is a"
    USERS ||--o{ PATIENTDISEASE : "has"
    DISEASE ||--o{ PATIENTDISEASE : ""
    DOCTOR ||--o{ SPECIALIZE : ""
    DISEASETYPE ||--o{ SPECIALIZE : "specialization"
    PUBLICSERVANT ||--o{ RECORD : "files"
    COUNTRY ||--o{ RECORD : ""
    DISEASE ||--o{ RECORD : ""
```

| Table | Columns | Primary key |
|---|---|---|
| `country` | cname, population | cname |
| `diseasetype` | did, description | did |
| `disease` | disease_code, pathogen, description, did → diseasetype | disease_code |
| `discover` | cname → country, disease_code → disease, first_enc_date | (cname, disease_code) |
| `users` | email, name, surname, salary, phone, cname → country | email |
| `doctor` | email → users, degree | email |
| `patients` | email → users | email |
| `publicservant` | email → users, department | email |
| `patientdisease` | email → users, disease_code → disease | email |
| `specialize` | sid → diseasetype, email → doctor | (sid, email) |
| `record` | email → publicservant, cname → country, disease_code → disease, total_deaths, total_patients | (email, cname, disease_code) |

## Project structure

```
crud/
├── manage.py
├── crud/            # project settings and root URLs
└── reports/         # app: models, forms, views, templates for records
```

## Running locally

1. Create a PostgreSQL database with the tables above and set its name, user, password, host and port in `crud/crud/settings.py` (`DATABASES`).
2. Install the dependencies:
   ```bash
   pip install django psycopg2-binary
   ```
3. Start the server:
   ```bash
   cd crud
   python manage.py runserver
   ```
4. Open http://127.0.0.1:8000/report/
