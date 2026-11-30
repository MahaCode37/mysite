# My Blog (Django)

A simple blog built with Django to learn models, views, templates and the admin panel.

## Features
- Create posts in the Django admin
- Home page lists all posts, newest first

## Run locally
```bash
git clone https://github.com/MahaCode37/mysite.git
cd mysite
python3 -m venv venv
source venv/bin/activate
pip install django
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## Tech
Python, Django, SQLite, WSL2, Git