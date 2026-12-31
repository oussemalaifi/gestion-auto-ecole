# Driving school manager

A web app to keep track of students, and an Excel file that updates itself with every change. The interface is in French.

![Student management screen](docs/apercu.png)

> The students shown are fictional.

## The problem

Many small organisations run on Excel. The app keeps that format as its output, and replaces manual entry with an interface that has search, filters and statuses.

## How it works

```
Browser  →  FastAPI  →  clients.json  →  clients.xlsx
```

| Route | Action |
|---|---|
| `GET /clients` | List students |
| `POST /clients` | Add a student |
| `PUT /clients/{id}` | Edit a student |
| `DELETE /clients/{id}` | Delete a student |
| `GET /download-excel` | Download the formatted Excel file |

## Run it

```bash
git clone https://github.com/oussemalaifi/gestion-auto-ecole.git
cd gestion-auto-ecole
pip install fastapi uvicorn openpyxl
uvicorn api:app --port 8000
```

Then open http://localhost:8000. The API documentation is at `/docs`.

## Limits

This is a prototype for local use. It has no authentication, and its JSON storage is meant for a single user.

**Stack**: Python, FastAPI, openpyxl, HTML/CSS/JavaScript
