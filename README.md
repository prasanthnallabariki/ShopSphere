# ShopSphere

ShopSphere is a backend API for an e-commerce application built with Django and Django REST Framework. I built it to practise designing a backend that goes beyond basic CRUD operations: it includes JWT authentication, role-based access, product and cart workflows, order processing, caching, and background tasks.

The project is organized into separate Django apps so that account management, the product catalog, cart operations, and orders have their own responsibilities.

## What it includes

- **User accounts and authentication:** Registration, login, JWT access and refresh tokens, token refresh, logout with refresh-token blacklisting, and an authenticated profile endpoint.
- **Role-based access:** Customer, seller, and admin roles with permission checks for protected operations and role-specific dashboards.
- **Product catalog:** Category and product endpoints, input validation, product filtering, search, sorting, and pagination.
- **Cart:** Add products to a cart, view cart items, change quantities, and remove items.
- **Orders:** Checkout, list a user's orders, view order details, and cancel an order.
- **Caching:** Redis-backed caching for product-list responses.
- **Background processing:** Celery tasks for order summaries and order confirmation email notifications, with retry handling for notification failures.
- **API and application safeguards:** DRF throttling, centralized exception handling, environment-based settings, and application logging.

## Tech stack

| Area | Technology |
| --- | --- |
| Language | Python 3.12 |
| Web framework | Django 6.0.6 |
| API | Django REST Framework |
| Authentication | djangorestframework-simplejwt |
| Database | PostgreSQL 16 |
| Cache and task broker | Redis |
| Background jobs | Celery |
| Application server | Gunicorn |
| Static files | WhiteNoise |
| Testing | pytest, pytest-django |
| Containerization | Docker, Docker Compose |

## Project layout

```text
ShopSphere/
├── accounts/       # User model, authentication, roles and permissions
├── catalog/        # Categories, products, filtering and caching
├── cart/           # Cart and cart-item operations
├── orders/         # Checkout, order history and background tasks
├── config/         # Django settings, URLs, Celery and shared configuration
├── Dockerfile
├── docker-compose.yml
├── manage.py
├── pytest.ini
└── requirements.txt
```

The API code is separated into app-level `api`, `services`, and `repositories` modules where applicable. This keeps request handling separate from business logic and data access.

## Getting started

### Prerequisites

For a local setup, install:

- Python 3.12
- PostgreSQL
- Redis

Docker Desktop with Docker Compose can run the application services for you.

### 1. Clone the repository

```bash
git clone https://github.com/prasanthnallabariki/ShopSphere.git
cd ShopSphere
```

### 2. Create and activate a virtual environment

**Windows (PowerShell)**

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
```

**Linux / macOS**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root. Do not commit this file or put real credentials in source control.

Example for a local setup:

```dotenv
DJANGO_SECRET_KEY=replace-with-a-long-random-secret
DJANGO_DEBUG=true
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1

DB_NAME=shopsphere
DB_USER=postgres
DB_PASSWORD=your-local-postgres-password
DB_HOST=127.0.0.1
DB_PORT=5432

REDIS_URL=redis://127.0.0.1:6379/1
CELERY_BROKER_URL=redis://127.0.0.1:6379/2
```

Make sure the PostgreSQL database exists and that PostgreSQL and Redis are running before starting Django.

### 5. Apply migrations

```bash
python manage.py migrate
```

### 6. Create an admin account

```bash
python manage.py createsuperuser
```

### 7. Start the development server

```bash
python manage.py runserver
```

The API will be available at `http://127.0.0.1:8000/`.

## Run with Docker Compose

The Compose setup starts PostgreSQL, Redis, the Django application served by Gunicorn, a Celery worker, and Celery Beat.

Create a root `.env` file with the Django and database settings shown above. For Compose, use the following database and Redis values because the services communicate over the Compose network:

```dotenv
DJANGO_SECRET_KEY=replace-with-a-long-random-secret
DJANGO_DEBUG=false
DJANGO_ALLOWED_HOSTS=localhost,127.0.0.1

DB_NAME=shopsphere
DB_USER=postgres
DB_PASSWORD=your-local-postgres-password

REDIS_URL=redis://redis:6379/1
CELERY_BROKER_URL=redis://redis:6379/2
```

Then run:

```bash
docker compose up --build
```

The web service runs migrations and collects static files before starting Gunicorn. The API is exposed on `http://127.0.0.1:8000/`.

To stop the services:

```bash
docker compose down
```

To remove the persisted database and Redis data as well, use `docker compose down -v`. This permanently deletes the volumes, so only do it when you are sure you no longer need that data.

## API routes

All application endpoints are prefixed with `/api/`.

| Area | Method | Endpoint | Purpose |
| --- | --- | --- | --- |
| Accounts | POST | `/api/accounts/register/` | Register a user |
| Accounts | POST | `/api/accounts/login/` | Obtain JWT tokens |
| Accounts | POST | `/api/accounts/refresh/` | Refresh an access token |
| Accounts | GET | `/api/accounts/profile/` | View the authenticated user's profile |
| Accounts | POST | `/api/accounts/logout/` | Blacklist a refresh token |
| Accounts | GET | `/api/accounts/customer/dashboard/` | Customer-only dashboard |
| Accounts | GET | `/api/accounts/seller/dashboard/` | Seller-only dashboard |
| Accounts | GET | `/api/accounts/admin/dashboard/` | Admin-only dashboard |
| Catalog | GET, POST | `/api/catalog/categories/` | List categories / create a category |
| Catalog | GET, POST | `/api/catalog/products/` | List products / create a product |
| Catalog | GET, PATCH, DELETE | `/api/catalog/products/{product_id}/` | Retrieve, update, or delete a product |
| Cart | GET | `/api/cart/` | View the current user's cart |
| Cart | POST | `/api/cart/items/` | Add an item to the cart |
| Cart | PATCH, DELETE | `/api/cart/{item_id}/` | Update or remove a cart item |
| Orders | POST | `/api/orders/checkout/` | Create an order from the cart |
| Orders | GET | `/api/orders/` | List the current user's orders |
| Orders | GET | `/api/orders/{order_id}/` | View an order |
| Orders | POST | `/api/orders/{order_id}/cancel/` | Cancel an order |

Product listing accepts query parameters for filtering, searching, sorting, and pagination. For example:

```text
/api/catalog/products/?search=keyboard&sort_by=price&order=asc
/api/catalog/products/?category=2
```

The exact accepted values for sorting and pagination are defined in the API implementation.

### Authentication

The API uses JWT authentication. After logging in, send the access token with protected requests:

```http
Authorization: Bearer <access_token>
```

The login endpoint returns an access token and a refresh token. Use the refresh endpoint to obtain a new access token. The logout endpoint accepts the refresh token and blacklists it.

### Role permissions

The API uses separate permission classes for customers, sellers, and admins. For example, product creation is restricted to sellers and admins, while category creation and product deletion are restricted to admins. Authenticated users can access product and category listing endpoints.

## Background tasks

Celery is configured with Redis as its broker. The project includes:

- A periodic task that writes an order-count and order-value summary to the application logs.
- An order notification task that sends a confirmation email and retries certain connection, timeout, and SMTP failures.

The configured email backend writes messages to the console by default. To send real emails, configure an appropriate email backend and credentials before using it outside local development.

## Running tests

Run the test suite with:

```bash
pytest
```

The repository includes pytest configuration and uses `pytest-django`. Make sure the test database settings and required services are available for the tests you run.

## Configuration and security notes

- Keep `.env` out of Git and use a unique secret key outside local development.
- Set `DJANGO_DEBUG=false` and configure explicit allowed hosts for deployment.
- Use strong database credentials and restrict database access to trusted services.
- Review HTTPS, secure-cookie, CSRF trusted-origin, and proxy settings for the environment where the application is deployed.
- The sample environment values above are for local setup; they are not production credentials.

## Current scope

ShopSphere is a backend project. This repository focuses on the REST API and supporting services rather than a customer-facing web or mobile interface. Payment gateway integration and production email delivery are not described as implemented features here.

## License

No license file is currently included in the repository. Contact the repository owner before reusing or distributing this code.
