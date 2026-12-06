# ClinicHub

A Django web application for managing a small clinic: departments, doctors,
patients, appointments, medical records, observations and care processes.

Built in January 2024 as a university project.

## Features

- CRUD screens for **departments**, **doctors** (`Medecin`) and **patients**
  (both inherit from a shared `Person` model)
- **Appointments** (`Rendez_Vous`) linking patients and doctors
- **Medical records** (`DossierMedical`) with attached **observations**
- **Care processes** (`ProcessusSpecific`) per department
- Django REST Framework serializers for the main models
- Server-rendered templates for each module

## Tech stack

Python · Django 5 · Django REST Framework · SQLite

## Run locally

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

cd clinic
python manage.py migrate
python manage.py createsuperuser   # optional, for /admin
python manage.py runserver
```

Then open http://127.0.0.1:8000.

For anything beyond local use, set `DJANGO_SECRET_KEY` and `DJANGO_DEBUG=0`.

## Project layout

```text
clinic/
├── manage.py
├── clinic/          # project settings, URLs, WSGI/ASGI
└── clinicHub/       # the app: models, forms, views, serializers, templates
```
