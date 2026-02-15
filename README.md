# Anno Amsterdam - CMS Dashboard

A Django-based Content Management System (CMS) for managing historical building data in Amsterdam. The application provides a web dashboard for CRUD operations on buildings, audioguides, user management, and statistics. It integrates with Azure Blob Storage for media assets, Azure Cosmos DB (MongoDB API) for building data, and the Dutch BAG (Basisregistratie Adressen en Gebouwen) API for address lookups.

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
  - [Local Development](#local-development)
  - [Docker Development](#docker-development)
- [Configuration](#configuration)
  - [Environment Variables](#environment-variables)
  - [Database Configuration](#database-configuration)
- [API Documentation](#api-documentation)
- [Testing](#testing)
- [CI/CD Pipeline](#cicd-pipeline)
- [Deployment](#deployment)
- [Known Issues and Notes](#known-issues-and-notes)

---

## Architecture Overview

The application follows a multi-database architecture:

- **Default Database** (SQLite locally / PostgreSQL in production): Handles Django's built-in models (users, sessions, auth, permissions).
- **Buildings Database** (Azure Cosmos DB via MongoDB API): Stores building and audioguide data using the Djongo ODM.
- **Azure Blob Storage**: Stores profile pictures, building images, and audioguide files.

A custom database router (`annodashboard/router.py`) directs all `buildings` app queries to the MongoDB-backed database and prevents migrations on it.

```
Client (Browser)
      |
  Django (Waitress / runserver)
      |
      +--- Core App (Dashboard, Login, Navbar, Error Pages)
      +--- Buildings App (CRUD, Import Wizard, REST API)
      +--- Users App (Profiles, Permissions)
      +--- Stats App (Statistics Dashboard)
      |
      +--- Azure Cosmos DB (MongoDB API) -- Building Data
      +--- PostgreSQL / SQLite ----------- Auth, Sessions, Profiles
      +--- Azure Blob Storage ------------ Media Files
      +--- BAG Kadaster API -------------- Address Lookups
```

## Tech Stack

| Component          | Technology                                      |
|--------------------|--------------------------------------------------|
| Backend Framework  | Django 4.1.13                                    |
| REST API           | Django REST Framework 3.14.0                     |
| API Documentation  | drf-yasg (Swagger / ReDoc)                       |
| MongoDB ODM        | Djongo 1.3.6                                     |
| CSS Framework      | Tailwind CSS 3.x (via django-tailwind)           |
| WSGI Server        | Waitress 2.1.2                                   |
| Static Files       | WhiteNoise 6.6.0                                 |
| Object Storage     | Azure Blob Storage (via django-storages)         |
| Monitoring         | Prometheus (prometheus-client 0.19.0)            |
| Maps               | Mapbox GL JS                                     |
| Coordinate Conversion | pyproj 3.6.1 (RD/EPSG:28992 to WGS84)       |
| Containerization   | Docker / Docker Compose                          |
| CI/CD              | Azure Pipelines                                  |
| Deployment Target  | OpenShift (Red Hat)                               |
| Python             | 3.11                                             |

## Project Structure

```
AnnoAmsterdam/
|-- annodashboard/          # Django project configuration
|   |-- settings.py         # Settings (DB, middleware, installed apps)
|   |-- urls.py             # Root URL configuration
|   |-- router.py           # Multi-database router (MongoDB / default)
|   |-- monitoring.py       # Prometheus monitoring middleware
|   |-- authenticate.py     # API key authentication class (currently disabled)
|   |-- wsgi.py / asgi.py   # WSGI / ASGI entry points
|
|-- buildings/              # Main app - Building management
|   |-- models/             # Building, Audioguide, TimeStamped base model
|   |-- views/
|   |   |-- html_views.py   # Template-based views (dashboard, import wizard)
|   |   |-- api_views.py    # Session-based API endpoints, proxy, search
|   |-- api/
|   |   |-- api.py          # DRF ViewSets & Serializers (Building, Audioguide)
|   |   |-- urls.py         # API routing (public + internal session endpoints)
|   |-- templates/          # HTML templates for building management
|   |-- fixtures/           # buildings_data.json fixture
|   |-- fields.py           # Custom GeoPointField & CustomJSONField
|   |-- building_form.py    # Django ModelForm for Building
|   |-- storage_backend.py  # Azure storage backends (commented out)
|   |-- utils.py            # RD to WGS84 coordinate conversion
|   |-- tests.py            # Unit tests (model tests, coordinate conversion)
|
|-- Core/                   # Shared app - navigation, auth, error pages
|   |-- templates/          # Navbar, login, 404/500 error pages, toast messages
|   |-- static/media/       # Static images (logos, placeholders)
|   |-- static_src/         # Tailwind CSS source (PostCSS pipeline)
|   |-- validators.py       # Azure Blob URL & timeline validators
|   |-- views.py            # Dashboard redirect, login, metrics, error handlers
|   |-- urls.py             # Root dashboard & Prometheus metrics endpoint
|
|-- users/                  # User management app
|   |-- models/             # UserProfile model (extends Django User)
|   |-- forms/              # Custom user creation form
|   |-- templates/          # Profile and user list templates
|   |-- templatetags/       # Custom template tags
|   |-- signals.py          # Auto-create UserProfile on User creation
|   |-- validators.py       # International phone number validation
|   |-- storage_backend.py  # Azure storage for profile pictures
|   |-- tests.py            # Unit tests (profile CRUD, phone validation)
|
|-- stats/                  # Statistics app
|   |-- templates/          # Statistics dashboard template
|   |-- views.py            # Statistics view (login required)
|
|-- media/                  # Local media files
|-- GitBack/                # Backup environment configuration
|-- Dockerfile              # Production Docker image
|-- docker-compose.yml      # Local development with Docker
|-- azure-pipelines.yml     # CI/CD pipeline (build, test, deploy to OpenShift)
|-- azure-pipelines-1.yml   # Alternative pipeline configuration
|-- openshift.yml           # OpenShift deployment manifest
|-- requirements.txt        # Python dependencies
|-- manage.py               # Django management CLI
|-- .env                    # Environment variables (local development)
```

## Prerequisites

- **Python** 3.11+
- **Node.js** 18.x (for Tailwind CSS compilation)
- **Docker** & **Docker Compose** (for containerized development)
- Access to **Azure Cosmos DB** (MongoDB API) instance
- Access to **Azure Blob Storage** account
- (Optional) **BAG API Key** from Kadaster for address lookups

## Getting Started

### Local Development

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd AnnoAmsterdam
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate       # Linux/macOS
   venv\Scripts\activate          # Windows
   ```

3. **Install Python dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**

   Copy and edit the `.env` file at the project root. See [Environment Variables](#environment-variables) for required values.

5. **Install Tailwind CSS dependencies:**
   ```bash
   python manage.py tailwind install
   ```

6. **Build Tailwind CSS:**
   ```bash
   python manage.py tailwind build
   ```

7. **Run database migrations (default database only):**
   ```bash
   python manage.py migrate
   ```

8. **Create a superuser:**
   ```bash
   python manage.py createsuperuser
   ```

9. **Start the development server:**
   ```bash
   python manage.py runserver
   ```

10. **(Optional) Start Tailwind watcher for live CSS reloading:**
    ```bash
    python manage.py tailwind start
    ```

The application will be available at `http://localhost:8000`.

### Docker Development

1. **Build and start services:**
   ```bash
   docker compose up --build
   ```

   This starts three services:
   - `web` - Django application on port **8001**
   - `tailwind` - Tailwind CSS watcher
   - `postgres` - PostgreSQL 16 on port **5432**

2. **Run migrations inside the container:**
   ```bash
   docker compose exec web python manage.py migrate
   ```

3. **Create a superuser:**
   ```bash
   docker compose exec web python manage.py createsuperuser
   ```

The application will be available at `http://localhost:8001`.

## Configuration

### Environment Variables

| Variable                    | Description                                    |
|-----------------------------|------------------------------------------------|
| `DJANGO_ENV`                | Environment mode (`local` or `production`)     |
| `DJANGO_SECRET_KEY`         | Django secret key (required in production)      |
| `MONGO_DB_NAME`             | MongoDB/Cosmos DB database name                 |
| `MONGO_DB_CONNECTION_STRING`| MongoDB/Cosmos DB connection string             |
| `SQL_DB_NAME`               | PostgreSQL database name                        |
| `SQL_USER`                  | PostgreSQL username                             |
| `SQL_PASSWORD`              | PostgreSQL password                             |
| `SQL_HOST`                  | PostgreSQL host                                 |
| `SQL_PORT`                  | PostgreSQL port                                 |
| `AZURE_ACCOUNT_NAME`        | Azure Storage account name                      |
| `AZURE_ACCOUNT_KEY`         | Azure Storage account key                       |
| `AZURE_CONTAINER`           | Azure Storage container for profile pictures    |
| `MY_DJANGO_API_KEY`         | API key for internal API authentication         |
| `BAG_API_BASE_URL`          | BAG Kadaster API base URL                       |
| `BAG_API_KEY`               | BAG Kadaster API key                            |

### Database Configuration

- **Local environment** (`DJANGO_ENV=local`): Uses SQLite as the default database and Cosmos DB (MongoDB) for buildings.
- **Production environment** (`DJANGO_ENV=production`): Uses PostgreSQL as the default database and Cosmos DB (MongoDB) for buildings.

The database router in `annodashboard/router.py` automatically routes all `buildings` app queries to the MongoDB database and prevents running migrations against it.

## API Documentation

When the server is running, interactive API documentation is available at:

- **Swagger UI:** `/swagger/`
- **ReDoc:** `/redoc/`

### Key API Endpoints

| Method | Endpoint                              | Description                              |
|--------|---------------------------------------|------------------------------------------|
| GET    | `/api/buildings/`                     | List all buildings                        |
| POST   | `/api/buildings/`                     | Create a new building                     |
| GET    | `/api/buildings/{id}/`                | Retrieve a building by ID                 |
| PUT    | `/api/buildings/{id}/`                | Update a building                         |
| DELETE | `/api/buildings/{id}/`                | Delete a building                         |
| GET    | `/api/buildings/slim/`                | Get sorted/filtered buildings (slim view) |
| GET    | `/api/buildings/search/?address=...`  | Search buildings by address               |
| GET    | `/api/buildings/year/{year}/`         | Filter buildings by construction year     |
| GET    | `/api/buildings/proxy/bag`            | Proxy for BAG Kadaster API                |
| GET    | `/api/audioguides/`                   | List all audioguides                      |
| POST   | `/api/audioguides/`                   | Create a new audioguide                   |
| GET    | `/api/audioguides/{id}/`              | Retrieve an audioguide by ID              |
| PUT    | `/api/audioguides/{id}/`              | Update an audioguide                      |
| DELETE | `/api/audioguides/{id}/`              | Delete an audioguide                      |

### Internal Session Endpoints (Authenticated)

| Method | Endpoint                                    | Description                             |
|--------|---------------------------------------------|-----------------------------------------|
| POST   | `/api/buildings/session/search`             | Update search parameters in session     |
| POST   | `/api/buildings/session/details`            | Update building details in session      |
| POST   | `/api/buildings/session/images`             | Upload temporary images                 |
| POST   | `/api/buildings/session/images/remove`      | Remove image from session               |
| POST   | `/api/buildings/session/timeline`           | Update timeline in session              |
| POST   | `/api/buildings/session/publish`            | Publish building (upload to Azure + save)|

## Testing

Run the test suite:

```bash
python manage.py test
```

Run tests for a specific app:

```bash
python manage.py test buildings
python manage.py test users
```

The test suite includes:
- **Building model tests**: Creation, validation, image management, audioguide relationships, tag management, coordinate conversion.
- **User profile tests**: Profile creation (via signals), phone number validation (E.164 format), profile updates.

## CI/CD Pipeline

The project includes Azure Pipelines configurations:

**`azure-pipelines.yml`** (primary):
1. **Build Stage**: Builds the Docker image and pushes to DockerHub.
2. **Test Stage**: Runs Django migrations and unit tests inside the Docker container.
3. **Deploy Stage**: Deploys to OpenShift UAT environment (on `master` branch only).

**`azure-pipelines-1.yml`** (alternative):
- Uses Docker Compose for build and test.
- Includes deployment to OpenShift with post-deployment verification.

## Deployment

### Docker Production Build

```bash
docker build -t anno-dashboard .
docker run -p 8000:8000 --env-file .env anno-dashboard
```

The production image uses **Waitress** as the WSGI server (see `Dockerfile`).

### OpenShift

An OpenShift deployment manifest is provided in `openshift.yml`. It defines:
- Deployment configuration for the web application
- PostgreSQL and MongoDB services
- ConfigMaps and Secrets for environment variables
- Routes for external access

---
