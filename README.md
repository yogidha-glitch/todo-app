# Django To-Do List App

A simple, clean web-based To-Do List application built with Python and Django that allows users to create, edit, delete, and clear tasks.

## Features
- **Add Tasks:** Quickly add new tasks to your list.
- **Inline Editing:** Edit existing task titles directly on the page.
- **Delete & Clear All:** Remove individual tasks or clear the entire list with one click.
- **Task Counter:** Automatically displays the number of pending tasks.

## Tech Stack
- **Backend:** Python, Django
- **Frontend:** HTML, CSS, JavaScript
- **Database:** SQLite

## How to Run Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd todo-app
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On Mac/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Apply database migrations:**
   ```bash
   python manage.py migrate
   ```

5. **Start the development server:**
   ```bash
   python manage.py runserver
   ```
   Open `http://127.0.0` in your browser.