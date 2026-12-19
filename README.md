# TrackAttend — Smart Employee Attendance Tracker

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Google Sheets API](https://img.shields.io/badge/Google%20Sheets%20API-34A853?style=flat-square&logo=googlesheets&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)

An attendance system used in-house at KlickIT. Employees check in and out with a photo taken by the
browser camera. The system applies late and half-day rules automatically, fills in absences and Sundays,
and mirrors every record to a per-employee Google Sheet so managers can review attendance without
logging in.

---

## Features

- **Photo check-in / check-out** — the camera image is sent as base64 and stored with the record
- **One check-in and one check-out per day**, with a minimum gap enforced
- **Automatic remarks** — *Late* and *Half Day* based on check-in time
- **Gap filling** — missing working days are marked *Absent*
- **Smart Sundays** — a Sunday is counted as a holiday based on attendance on the adjacent working days
- **Holiday calendar** managed from the admin
- **Google Sheets sync** — one sheet per employee, updated in a background thread so the UI stays fast;
  edits made in Django admin are synced too (via signals)
- **Dashboard** filtered by employee name, date and month
- **Excel export** from the database or from Google Sheets (pandas + openpyxl)

---

## Attendance Rules

| Rule | Logic |
|---|---|
| Late | Check-in after **10:15 AM** |
| Half day | Check-in after **10:30 AM** |
| Check-out | Allowed only after a minimum **5-minute** gap |
| Sunday | Holiday or absent, decided from adjacent working days |
| Missing day | Marked **Absent** automatically |

All times use `Asia/Kolkata`.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Django |
| Database | PostgreSQL |
| Frontend | Django templates, HTML, CSS, JavaScript (camera via `getUserMedia`) |
| Integrations | Google Sheets API (`gspread`, `google-auth`) |
| Data | pandas, openpyxl, numpy |

---

## How It Works

```
Browser camera ──► POST /mark/  (employee, IN/OUT, base64 photo)
                     │ validate: one IN + one OUT per day, minimum gap
                     │ compute remark: On time / Late / Half Day
                     │ save Attendance row
                     ▼
              post_save signal ──► background thread ──► employee's Google Sheet
```

### Models

- `Employee` — employee ID, name, branch and photo
- `Attendance` — date, in/out time, in/out photo, hours worked, status and remark
- `Holiday` — company holiday calendar

### Routes

| Route | Purpose |
|---|---|
| `/` | Check-in / check-out screen |
| `/mark/` | Attendance submission endpoint |
| `/dashboard/` | Filterable attendance dashboard |
| `/employee/add/` | Add an employee |
| `/export_excel/` | Export from the database |
| `/export_excel_from_google_sheets/` | Export from Google Sheets |

---

## Local Setup

**Prerequisites:** Python 3.10+, pip, PostgreSQL

```bash
git clone https://github.com/Shivam-123-yadav/TrackAttend-Smart-Attendance-Tracker.git
cd TrackAttend-Smart-Attendance-Tracker

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

### Configuration

Secrets are read from environment variables, never committed. Copy the template and fill it in:

```bash
cp .env.example .env
```

| Variable | Purpose |
|---|---|
| `DJANGO_SECRET_KEY` | Django cryptographic signing key |
| `DJANGO_DEBUG` | `True` locally, `False` in production |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated hostnames, e.g. `localhost,127.0.0.1` |
| `DB_PASSWORD` | PostgreSQL password (database `attendance_db`) |

**Google Sheets:** create a Google Cloud service account with the Sheets and Drive APIs enabled, download
its JSON key, and point the credentials path in `attendance/utils/` at it. Share each employee sheet with
the service-account email. Keep the key file out of Git.

### Run

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open http://127.0.0.1:8000/ (admin panel at `/admin/`).

---

## Roadmap

- Face-match verification against a reference photo
- Geo-fenced check-in
- Leave requests and approvals

---

## Author

**Shivam Yadav** — Python / Django Developer · [GitHub](https://github.com/Shivam-123-yadav)
