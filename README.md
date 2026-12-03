# Fitness Tracking App

A web application for tracking fitness goals, selecting exercises and managing user profiles. Developed as a collaborative university project in 2025 using Python and Django.

## Features

- User registration, authentication and personal profiles
- Fitness goals with current and target values and deadlines
- Exercise browsing, selection and detailed information
- Search and filtering of profiles, goals and exercises
- Administrator dashboard with user management
- Relational data models and automated model tests

## Technologies

Python, Django, SQLite, HTML, CSS and Bootstrap.

## Project Structure

```text
Fitness/mysite/
  manage.py
  main/          Models, views, forms, migrations and tests
  mysite/        Django settings and URL configuration
  templates/     User interface templates
```

## Local Setup

With Python installed, open a terminal in the project directory and run:

```bash
cd Fitness/mysite
python -m venv .venv
```

Activate the virtual environment (Windows PowerShell: `.\.venv\Scripts\Activate.ps1`; macOS/Linux: `source .venv/bin/activate`).

```bash
python -m pip install Django
python manage.py migrate
python manage.py runserver
```

Open http://127.0.0.1:8000/ in a browser. Use a compatible Django version; the original project does not include a pinned dependency file.

## Tests

The repository includes five model tests covering profile creation, fitness goals, exercises and their relationships.

```bash
python manage.py test
```

## Authors

- Antonio Ereiz
- Mihael Grdić

## Project Status

Academic team project (2025), retained for educational and portfolio purposes. The original implementation is not intended for production deployment. The optional test-data generation command is legacy code and may need updating to match the final data models.
