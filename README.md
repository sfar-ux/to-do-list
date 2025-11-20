# to-do-list
# Modern To-Do — Flask + SQLite + HTML/CSS

A clean, modern to-do web app with reminders, due date/time per task, client-side notifications (while the page is open), and a polished UI inspired by glassmorphism. Built with **Flask (Python)** for the backend, **SQLite** for persistence, and plain **HTML/CSS** for the frontend.

---

## Key features

* Add / view / delete tasks
* Mark tasks as **Completed**
* Set **Due date** and **Due time** per task
* Set **Reminder** (datetime) per task — browser notification fires when the page is open
* Live server-synced clock and countdown to reminders
* Modern responsive UI with theme toggle, search, and filters (All / Pending / Completed)
* Migration script included to add new DB columns safely (preserves existing data)

---

## Tech stack

* Python 3.8+
* Flask
* SQLite (single-file `database.db`)
* HTML / CSS (no frontend framework)
* Browser Notifications API (client-side)

---

## Repository contents (important files)

```
/ (project root)
├── app.py                      # main Flask app
├── database.db                 # SQLite DB (created automatically)
├── migrate_add_columns.py      # migration script to add due_date/due_time/reminder_dt
├── requirements.txt
├── templates/
│   └── index.html              # main frontend template (copy/paste ready)
└── static/
    └── style.css               # styles (modern UI)
```

---

## Quick start (development)

### 1. Clone the repo

```bash
git clone <your-repo-url>
cd your-repo
```

### 2. Create & activate a Python virtual environment

**Windows (PowerShell):**

```powershell
python -m venv venv
venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

> If `requirements.txt` is not present, at minimum install Flask:

```bash
pip install flask
```

### 4. Run DB migration (safe — preserves data)

If you already have `database.db` and want to add the new columns (`due_date`, `due_time`, `reminder_dt`) without losing data, run:

```bash
python migrate_add_columns.py
```

This script:

* creates `tasks` table if it doesn't exist, and
* adds the `due_date`, `due_time`, and `reminder_dt` columns if missing.

If you don't care about preserving existing tasks, you can simply delete `database.db` and the app will recreate it on startup.

### 5. Start the Flask app

```bash
python app.py
```

Open your browser at: `http://127.0.0.1:5000`

---

## Usage notes

* **Add task form** supports task text, due date, due time, and an optional reminder (`datetime-local`).
* **Reminder notifications** use the browser Notifications API — they will only trigger while the page is open in that browser tab. If you need reminders when the browser is closed, see the *Server-side reminders* ideas below.
* **Editing reminders**: each task has an inline reminder form to set/update/remove reminders.
* **Reset DB**: to start fresh remove `database.db` and restart the app.

---

## Files you may want to customize

* `templates/index.html` — markup and client-side JS (search, filters, theme toggle, reminder scheduling).
* `static/style.css` — look & feel of the site.
* `app.py` — backend routes and DB integration.

---

## Troubleshooting

* **`sqlite3.OperationalError: table tasks has no column named ...`**
  Run `python migrate_add_columns.py` to add missing columns OR delete `database.db` and restart the server to create a new DB with the required schema.
* **Notifications not appearing**

  * Ensure you allow notifications in the browser (the page will ask permission).
  * Notifications only work while the page is open. For background delivery, see Server-side reminders below.
* **Port in use**
  Use `app.run(debug=True, port=5001)` in `app.py` or specify another port.

---

## Optional improvements / roadmap

* **Edit task modal** — allow editing description, due date/time, reminder after creation.
* **Priority & sorting** — add priority levels (High / Medium / Low) and server-side sorting.
* **Persistent reminders** — background worker (Celery/Redis) or external scheduler (cron, cloud function) to send emails/SMS/push when reminders are due even if the web page is closed.
* **Authentication** — add user accounts so each user has their own task list.
* **REST API** — expose endpoints to use with a separate frontend (React / mobile app).

---

## Security & production notes

* This app runs a Flask **development** server. For production, use a WSGI server (e.g., Gunicorn, uWSGI) behind a reverse proxy (NGINX).
* Secure secrets (if you add authentication) using environment variables — do not hardcode credentials.
* Consider rate-limiting and input validation for production use.

---

## Example `.gitignore` (recommended)

```
venv/
__pycache__/
database.db
*.pyc
.env
```

> Keep `database.db` out of git unless you intentionally want to check in a seed DB.

---

## License

Add a license of your choice (e.g., MIT). Example short header:

```
MIT License
```

---

## Contributing

1. Fork the repo
2. Create a feature branch `git checkout -b feature/your-feature`
3. Commit & push `git push origin feature/your-feature`
4. Open a Pull Request — describe the change, include screenshots if UI related

---

#
