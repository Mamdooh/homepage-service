# Homepage Service

A Django microservice that serves the homepage.

## Features

- Homepage at /
- Health check endpoint at /health/
- Stateless service with no database requirements

## Installation

1. Create and activate virtual environment:
   ```bash
   python -m venv venv
   venv\Scripts\activate  # Windows
   source venv/bin/activate  # Mac/Linux
   ```

2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

3. Run development server:
   ```bash
   python manage.py runserver
   ```

4. Test endpoints:
   - Homepage: http://localhost:8000/
   - Health: http://localhost:8000/health/

## Environment Variables

- `SECRET_KEY`: Django secret key (default: 'dev-secret-key')
- `DEBUG`: Enable debug mode (default: 'False')
- `ALLOWED_HOSTS`: Comma-separated allowed hosts (default: 'localhost')

## Production Deployment

```bash
gunicorn homepage.wsgi:application --bind 0.0.0.0:8000
```
