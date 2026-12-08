# FOODONA

A food donation web app built with Flask. Donors post surplus food, recipients claim it, and each donation is tracked from pending to delivered.

## What it does

- Register and log in as a Donor or a Recipient, with passwords stored as hashes.
- Donors create donations with a food name, quantity, and an assigned NGO.
- Recipients browse pending donations and accept one, which assigns it to them.
- The assigned recipient moves the donation through Collected and then Delivered.
- Each role gets its own dashboard: donors see their donations, recipients see pending and assigned donations.

Donation status flow: Pending -> Accepted -> Collected -> Delivered.

## Tech stack

- Python and Flask for the web app and routing
- SQLite for users, NGOs, and donations
- Werkzeug for password hashing
- Plain HTML and CSS templates (no frontend framework)

## How to run

```bash
pip install -r requirements.txt
python app.py
```

Then open http://127.0.0.1:5000 in your browser.

The SQLite database (`foodona.db`) is created automatically on first run and seeded with 3 sample NGOs. Set the `SECRET_KEY` environment variable if you want to change the session key from the development default.

## Project layout

- `app.py`: routes, database setup, and donation status logic
- `templates/`: landing, login, register, and dashboard pages
- `static/style.css`: styling
- `requirements.txt`: Flask and Werkzeug
