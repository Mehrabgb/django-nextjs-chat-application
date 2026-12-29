# Chats App

A full-stack real-time chat application with private conversations and group chats.

Built with **Next.js**, **Django REST Framework**, **Django Channels**, **PostgreSQL** and **Redis**, and run with **Docker Compose**.

## Screenshots

| Conversations | Group chat |
| --- | --- |
| ![Conversation list](docs/screenshots/home.png) | ![Group chat](docs/screenshots/group-chat.png) |

| Private chat | Group info |
| --- | --- |
| ![Private chat](docs/screenshots/private-chat.png) | ![Group info](docs/screenshots/group-info.png) |

| Profile | Guest home |
| --- | --- |
| ![Profile](docs/screenshots/profile.png) | ![Home page for guests](docs/screenshots/home-guest.png) |

| Login | Mobile |
| --- | --- |
| ![Login](docs/screenshots/login.png) | <img src="docs/screenshots/mobile.png" alt="Group chat on mobile" width="300"> |

## Features

- Real-time messaging over WebSockets
- Private and group conversations
- Create, join and leave groups
- User profiles with a photo and bio
- Registration and login with JWT authentication

## Tech stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js 16, React 19, Tailwind CSS 4, date-fns |
| Backend | Django 6, Django REST Framework, Simple JWT |
| Real time | Django Channels, Daphne, Redis 7 |
| Database | PostgreSQL 17 |
| Containers | Docker Compose |

## Getting started

You need [Docker](https://docs.docker.com/get-docker/) with Docker Compose.

```bash
git clone https://github.com/Mehrabgb/django-nextjs-chat-application.git
cd django-nextjs-chat-application
docker compose up --build
```

Demo data from `database/demo.sql` is loaded when the database is created for the first time.

| Service | URL |
| --- | --- |
| Web app | http://localhost:3000 |
| API | http://localhost:8000 |
| Django admin | http://localhost:8000/admin/ |

**Demo accounts:** `alex`, `sarah`, `daniel`, `emma`, `mike`, `olivia`, `james`, `sophia`. The password for all of them is `Demo12345!`.

To try live messaging, log in as two members of the same chat in two different browsers.

To use the admin panel, create a superuser:

```bash
docker compose exec backend python manage.py createsuperuser
```

To stop the app, run `docker compose down`. Adding `-v` also **deletes the database**.

## API overview

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/register` | Create an account |
| POST | `/login/` | Get JWT tokens |
| POST | `/logout/` | Log out |
| POST | `/token/refresh/` | Refresh the access token |
| GET | `/` | List conversations |
| GET, POST | `/messages/<id>/` | Read or send messages |
| POST | `/joinleave/<id>/` | Join or leave a group |
| GET | `/conversations/private/<user_id>/` | Open a private chat |
| POST | `/conversations/create` | Create a group |
| GET | `/detail/<id>/` | Group or contact details |
| GET | `/profile` | Current user profile |
| POST, PATCH | `/createuser/<status>/` | Create or edit a profile |
| WebSocket | `/ws/conversations/<id>/?token=<access_token>` | Live messages |

## Project structure

```
.
├── backend/
│   ├── api/         # Models, views, serializers, WebSocket consumer
│   └── backend/     # Settings, URLs, ASGI
├── database/        # Demo data
├── frontend/
│   ├── app/         # Pages (App Router)
│   ├── components/  # UI components
│   ├── actions/     # Server actions
│   └── data/        # Data fetching
└── docker-compose.yaml
```

## Note

This setup is for local development only. Before deploying, move secrets and passwords into environment variables, turn off `DEBUG` and use a production server.
