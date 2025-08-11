# IndiaSoc — Flask Website

This repository contains a ready-to-customise Flask website for IndiaSoc, a university society.

## Quick start (local)

1. Clone the repo

```bash
git clone <your-repo-url>
cd indiasoc
```

2. Create a virtualenv and install requirements

```bash
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
pip install -r requirements.txt
```

3. Copy environment variables

```bash
cp .env.example .env
# Edit .env and set SECRET_KEY etc.
```

4. Initialize the database

```bash
export FLASK_APP=run.py
flask db init
flask db migrate -m "Initial"
flask db upgrade
```

5. Run the app

```bash
python run.py
# or
flask run
```

Visit `http://127.0.0.1:5000`.

## Deploy to Heroku

1. Create a Heroku app

```bash
heroku create your-app-name
heroku config:set SECRET_KEY='your-secret'
```

2. Push to Heroku

```bash
git push heroku main
heroku ps:scale web=1
```

3. (Optional) Set up Heroku Postgres

```bash
heroku addons:create heroku-postgresql:hobby-dev
heroku config:get DATABASE_URL
```

4. Run migrations on Heroku

```bash
heroku run flask db upgrade
```

## GitHub Pages

Flask is backend and cannot be directly hosted on GitHub Pages (static-only). Use Heroku/Render/Railway or Frozen-Flask for static export.

## Customisation

- Replace images in `app/static/images/`.
- Replace Google Calendar and Google Maps embed `src` values in `app/routes.py` and `app/templates/contact.html`.
- Connect Flask-Mail by setting mail environment variables in `.env`.

## Notes & Security

- Change `SECRET_KEY` in production.
- Use HTTPS in production.
- Sanitize and validate user inputs (Flask-WTF is used here).

