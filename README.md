# Chatify — Django real-time chat

Chatify is a small example project demonstrating real-time chat using Django and Django Channels.

## Purpose

This repository is intended as a hands-on example showing how to add WebSocket-based messaging to a Django app while keeping the setup lightweight and easy to run locally.

## Quick start (Windows)

1. Clone the repository and change into the project folder:

```bash
git clone <this-repository-url>
cd django-chat
```

2. Create a virtual environment and activate it:

```bash
python -m venv venv
source venv/Scripts/activate
```

3. Install dependencies:

```bash
pip install -r requirement.txt
```

4. Apply migrations and create a superuser:

```bash
python manage.py migrate
python manage.py createsuperuser
```

5. Run the development server:

```bash
python manage.py runserver
```

6. Visit http://127.0.0.1:8000/ in your browser.

### Running with Daphne (optional)

To test the ASGI setup locally with Daphne:

```bash
pip install daphne
daphne -p 8000 chat_app.asgi:application
```

## Project layout

- `chat/` — chat app (consumers, models, views, routing)
- `users/` — authentication-related code (forms, views)
- `chat_app/` — project settings and ASGI/WGI entry points
- `templates/` — HTML templates
- `static/` — static assets (CSS)
- `manage.py` — Django management script
- `requirement.txt` — Python dependencies

## Features

- User registration and authentication
- Create/join chat rooms
- Real-time messaging over WebSockets

## Contributing

Contributions are welcome — please open a pull request describing the change and motivation.

## License

This project is released under the MIT License. See the `LICENSE` file for details.

## Notes

- For production use, replace SQLite with a production database and configure static/media hosting.
