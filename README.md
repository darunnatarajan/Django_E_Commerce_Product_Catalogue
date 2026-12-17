# Django E-Commerce Product Catalogue

> **Status: early scaffold.** The Django project and the `products` app are set up; models, views and pages are not built yet.

A product catalogue backend for a small online store, built with Django 5.2.

## Planned scope

- `Product` and `Category` models with price, stock and images
- Admin screens to manage the catalogue
- List and detail pages with category filter and search
- A JSON endpoint for the catalogue

## Run it locally

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

Settings read these environment variables (safe local defaults are built in):

| Variable | Purpose | Default |
|---|---|---|
| `DJANGO_SECRET_KEY` | Secret key — always set this outside local dev | `dev-only-change-me` |
| `DJANGO_DEBUG` | `True` or `False` | `True` |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated host names | `localhost,127.0.0.1` |

## Layout

```
backend/    project settings and URLs
products/   catalogue app (models, views, admin)
manage.py
```
