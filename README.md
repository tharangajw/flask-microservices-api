**English** | [Русский](README.ru.md)

# Flask Microservices API

**Flask Microservices API** is an educational backend project with two Flask services: users and orders.

The project demonstrates a basic service-to-service flow: before creating an order, `order-service` calls `user-service` over HTTP to verify that the user exists. Dependency unavailability is handled separately.

## Skills demonstrated

- decomposing a backend into two independent services;
- REST APIs with Flask;
- service-to-service HTTP communication with Requests;
- input validation;
- a consistent JSON error format;
- handling an unavailable `user-service`;
- OpenAPI and Postman;
- Docker Compose;
- pytest;
- GitHub Actions CI.

## Tech stack

- Python
- Flask
- Requests
- pytest
- Docker / Docker Compose
- OpenAPI
- Postman
- GitHub Actions

## Architecture

```text
Client
  │
  ├──────────────► user-service
  │                    ▲
  │                    │ HTTP user lookup
  └──────────────► order-service
```

`order-service` does not create orders for unknown users and returns a clear error when `user-service` is temporarily unavailable.

## Service interaction demonstration

### Creating an order

When creating an order, `order-service` calls `user-service` over HTTP, verifies that the user exists, and enriches the result with their data.

![Flask Microservices API — successful service-to-service request](docs/assets/flask-microservices-order-created.png)

### Handling an unavailable dependency

If `user-service` is unavailable, `order-service` does not create the order and returns a controlled `503 Service Unavailable` error.

![Flask Microservices API — dependency unavailable](docs/assets/flask-microservices-service-unavailable.png)

## Structure

```text
flask-microservices-api/
├── services/
│   ├── user_service/
│   └── order_service/
├── tests/
├── docs/
├── postman/
├── .github/workflows/ci.yml
├── .env.example
├── docker-compose.yml
├── requirements-dev.txt
└── README.md
```

## Local setup

Use Python 3.12. Run all commands from the repository root.

```bash
git clone https://github.com/nikamurkaa/flask-microservices-api.git
cd flask-microservices-api
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
pip install -r requirements-dev.txt
python -m services.user_service.run
```

In the second terminal:

```powershell
.\.venv\Scripts\Activate.ps1
$env:USER_SERVICE_URL="http://127.0.0.1:5001"
python -m services.order_service.run
```

Linux/macOS:

```bash
source .venv/bin/activate
pip install -r requirements-dev.txt
python -m services.user_service.run
```

In the second terminal:

```bash
source .venv/bin/activate
export USER_SERVICE_URL="http://127.0.0.1:5001"
python -m services.order_service.run
```

Default addresses:

```text
user-service:  http://127.0.0.1:5001
order-service: http://127.0.0.1:5002
```

Stop each local service with `Ctrl+C` in its terminal.

## Docker Compose

```bash
docker compose up --build
```

Stop the containers: `docker compose down`.

## Verification

```bash
pytest
```

Architecture notes: [`docs/architecture.md`](docs/architecture.md).  
OpenAPI: [`docs/openapi.yaml`](docs/openapi.yaml).  
Postman: [`postman/`](postman/).

## CI

`.github/workflows/ci.yml` runs automated checks. The project's GitHub Actions workflow has run successfully.

## Status

The project is complete. Its main technical focus is **Flask, REST API, service-to-service communication, testing, and containerization**.

## Author

[Nicole Zhurbenko](https://github.com/nikamurkaa)
