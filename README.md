# Restaurant Project

A Django-based restaurant website with menu browsing, table booking, customer feedback, login/signup, and cart support.

## Features

- Home page with featured menu items and recent reviews
- Menu listing by category
- Table booking form with email confirmation
- Feedback form with optional image upload
- User authentication: login, signup, logout
- Add-to-cart endpoint for saving menu items in session
- Admin access via Django admin panel
- Static assets and media support for images

## Project Structure

- `manage.py` - Django management entry point
- `Resturant_Project/` - Django project settings and URLs
- `Base_App/` - main application code
  - `models.py` - database models for items, cart, bookings, feedback, and about section
  - `views.py` - view logic for pages and cart actions
  - `templates/` - HTML templates used by the app
- `Template/` - project page templates
- `Static/` - CSS, JS, fonts, and images
- `Media/` - uploaded media files for feedback and items
- `db.sqlite3` - default SQLite database file

## Installation

1. Install Python 3.11+ and ensure `python` is available in your PATH.
2. Create and activate a virtual environment:

```powershell
python -m venv venv
venv\Scripts\Activate.ps1
```

3. Install required packages:

```powershell
pip install django python-dotenv
```

4. If needed, create a `.env` file at the project root with:

```text
GOOGLE_MAPS_API_KEY=your_google_maps_api_key
```

5. Apply migrations:

```powershell
python manage.py migrate
```

6. Create a superuser to access Django admin:

```powershell
python manage.py createsuperuser
```

7. Start the development server:

```powershell
python manage.py runserver
```

## Usage

- Visit `http://127.0.0.1:8000/` for the home page
- `http://127.0.0.1:8000/menu/` to view the menu
- `http://127.0.0.1:8000/book_table/` to book a table
- `http://127.0.0.1:8000/feedback/` to submit feedback
- `http://127.0.0.1:8000/login/` and `http://127.0.0.1:8000/signup/` for authentication
- `http://127.0.0.1:8000/admin/` to access the admin dashboard

## Configuration

- `Resturant_Project/settings.py` uses `sqlite3` by default
- `MEDIA_URL` is set to `media/` and `MEDIA_ROOT` is `BASE_DIR / 'media'`
- `STATICFILES_DIRS` includes the `static` directory
- Email is configured for Gmail SMTP; update `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD`, and `DEFAULT_FROM_EMAIL` before sending real emails
- `GOOGLE_MAPS_API_KEY` is loaded from environment variables for the booking page

## Notes

- `DEBUG` is currently enabled; disable it before deploying to production
- Ensure uploaded images are handled securely when deploying
- The cart uses session storage for `add_to_cart` and a separate `Cart` model for authenticated users

## License

This project does not include a license file. Add one if you plan to open source it.
