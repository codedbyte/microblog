# Microblog

A simple microblogging application built with Flask as a learning project.

## Project Status

Basic application structure with web forms and template rendering

## Features Implemented

- Basic Flask application structure
- Template rendering with Jinja2
- Base template with inheritance
- Navigation bar
- Web forms using Flask-WTF
- CSRF protection
- Form validation
- Flash messages for user feedback
- URL generation with `url_for()`

## Project Structure

```
microblog/
├── app/
│   ├── __init__.py          # Application factory and configuration
│   ├── routes.py            # View functions and routes
│   ├── forms.py             # WTForms form classes
│   └── templates/
│       ├── base.html        # Base template with navigation
│       ├── index.html       # Home page template
│       └── login.html       # Login form template
├── venv/                    # Virtual environment (not tracked)
├── config.py                # Application configuration
├── microblog.py             # Application entry point
└── README.md                # This file
```

## Installation

1. Clone the repository
2. Create a virtual environment:
   ```bash
   python -m venv venv
   ```

3. Activate the virtual environment:
   - Windows: `venv\Scripts\activate`
   - macOS/Linux: `source venv/bin/activate`

4. Install dependencies:
   ```bash
   pip install flask flask-wtf
   ```

## Running the Application

```bash
flask run
```

The application will be available at `http://localhost:5000/`

## Configuration

The application uses environment variables for sensitive configuration:
- `SECRET_KEY`: Used for CSRF protection and session security

If not set, the application will use a default development key.

## Next Steps

Add database functionality for data persistence and user management.

## License

Personal learning project.