# sdev220-mod4-django-admin-resubmit
# SDEV 220 - Module 4 Django Admin & Blog Resubmit

A Python and Django web application featuring a custom `blog` app and Django Admin interface for creating, managing, and publishing blog posts.

## Project Structure
* **`mysite/`** — Core Django project settings, URLs, and WSGI/ASGI configuration.
* **`blog/`** — Blog application containing the `Post` model, database migrations, and admin registration.
* **`manage.py`** — Django command-line utility for administrative tasks.
* **`requirements.txt`** — Python dependencies required to run the project.
* **`db.sqlite3`** — Local SQLite database containing sample blog post entries.

## Verification Screenshots
* **`Screenshot 2026-11-26 083643 django-spalshpage.png`** — Confirms the local Django development server runs properly.
* **`Screenshot 2026-11-26 090604 blog post admin ok.png`** — Confirms the `Post` model is registered and working in the Django Admin panel.

## How to Run Locally
1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd sdev220-mod4-django-admin-resubmit
   ```
2. **Create and activate a virtual environment:**
   ```bash
   python -m venv myvenv
   # Windows (PowerShell):
   myvenv\Scripts\Activate.ps1
   ```
3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
4. **Run the development server:**
   ```bash
   python manage.py runserver
   ```
5. Open `http://127.0.0` in a browser to view the Django Admin dashboard.
