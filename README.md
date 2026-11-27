# Flask API Testing Framework

### Python | Pytest | Flask | PostgreSQL | SQLAlchemy | Docker | REST API Testing

## Overview

This project is a Python-based API testing framework integrated with a Flask REST API.

It demonstrates the development of a custom API testing harness designed to interact with and validate REST API functionalities.

The project combines API automation, database management, authentication, test fixtures, and containerization to demonstrate an end-to-end API testing environment.

It uses Pytest for test execution, Requests for HTTP communication, SQLAlchemy for database operations, and PostgreSQL as the database.

## Key Features

- **Custom Testing Framework:** Implements a reusable Python-based API testing framework.
- **REST API Testing:** Supports automated testing of Flask REST API endpoints.
- **Database Integration:** Uses PostgreSQL with SQLAlchemy for database operations.
- **Reusable Test Fixtures:** Implements Pytest fixtures for managing database sessions and test data.
- **Test Data Management:** Uses reusable data factories for creating test entities.
- **JWT Configuration:** Supports configurable JWT authentication settings.
- **Database Cleanup:** Implements fixture teardown to clean up test-created product records.
- **Docker Integration:** Uses Docker to containerize the Flask application.
- **Docker Compose:** Orchestrates the Flask application and PostgreSQL database.
- **CI/CD Workflows:** Includes GitHub Actions workflow configuration.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pytest | Test execution framework |
| Flask | REST API development |
| Requests | HTTP communication |
| PostgreSQL | Relational database |
| SQLAlchemy | ORM and database operations |
| PyJWT | JWT token handling |
| Marshmallow | Serialization and validation |
| Docker | Application containerization |
| Docker Compose | Multi-container orchestration |
| Allure | Test reporting |
| pytest-html | HTML test reporting |

## Project Structure

```text
flask-api-testing-framework/
│
├── .github/
│   └── workflows/
│
├── database/
│
├── flask_api/
│
├── testing_framework/
│
├── .env.example
├── .gitignore
├── Dockerfile
├── docker-compose.yml
├── __init__.py
├── config.py
├── conftest.py
├── pytest.ini
├── requirements.txt
├── tester.py
│
└── README.md
```

## Architecture Overview

The project is organized into three major components.

### 1. Flask API Layer

The `flask_api/` directory contains the Flask application and its API-related implementation.

It works as the application under test.

### 2. Database Layer

The `database/` directory contains database-related components.

The project uses PostgreSQL and SQLAlchemy to manage database operations.

### 3. Custom Testing Framework

The `testing_framework/` directory contains the reusable API testing framework.

It provides API client functionality and reusable test infrastructure.

## Pytest Fixtures and Test Data Management

The project uses `conftest.py` to configure reusable Pytest fixtures.

### Database Session Fixture

The `session` fixture creates a database session for each test function.

It provides:

- Database session initialization.
- Access to database operations.
- Transaction rollback.
- Session cleanup.

### Product Factory Fixture

The `prod_factory` fixture provides a reusable mechanism for creating product records during test execution.

It:

1. Creates product objects using a product factory.
2. Adds products to the database.
3. Commits the database transaction.
4. Tracks created products.
5. Deletes test-created products during teardown.

This helps maintain test isolation and database cleanliness.

## Configuration Management

The project uses `config.py` and environment variables for application configuration.

The configuration includes:

| Variable | Purpose |
|---|---|
| `SECRET_KEY` | Secret key for authentication-related operations |
| `JWT_ALGORITHM` | JWT signing algorithm |
| `JWT_EXPIRY_HOURS` | JWT token expiration duration |
| `DATABASE_URL` | Database connection URL |

Environment variables are loaded using `python-dotenv`.

## Docker Integration

The project uses Docker to containerize the Flask application.

The Dockerfile:

- Uses Python 3.12 Slim as its base image.
- Installs project dependencies.
- Copies application source code.
- Configures the Python module path.
- Starts the Flask application.

### Docker Compose

The `docker-compose.yml` file defines two services:

**PostgreSQL Database**
- Uses PostgreSQL 16.
- Exposes port 5432.
- Includes a database health check.

**Flask Application**
- Builds the application image.
- Exposes port 5000.
- Connects to PostgreSQL.
- Waits for the database health check before starting.

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Eswar508/flask-api-testing-framework.git
```

### 2. Navigate to the Project Directory

```bash
cd flask-api-testing-framework
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment.

**Windows:**

```bash
venv\Scripts\activate
```

**Linux/macOS:**

```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file using `.env.example` as a reference.

Configure the following variables:

```env
SECRET_KEY=your-secret-key
JWT_ALGORITHM=HS256
JWT_EXPIRY_HOURS=1
DATABASE_URL=postgresql+psycopg://postgres:postgres@localhost:5432/mydb
```

Use appropriate credentials for your local PostgreSQL configuration.

## Running the Application

Start the application and PostgreSQL database using Docker Compose:

```bash
docker compose up --build
```

The Flask application is configured to expose port:

```text
5000
```

The PostgreSQL database uses port:

```text
5432
```

## Running Tests

Execute the test suite using Pytest:

```bash
pytest
```

For verbose execution:

```bash
pytest -v
```

For detailed console output:

```bash
pytest -v -s
```

## Test Reporting

The project includes the following reporting dependencies:

- pytest-html
- allure-pytest

Generate an HTML report:

```bash
pytest --html=report.html
```

Generate Allure results:

```bash
pytest --alluredir=allure-results
```

Open the Allure report:

```bash
allure serve allure-results
```

Allure CLI must be installed separately.

## Framework Execution Flow

1. The Flask application is initialized.
2. PostgreSQL provides persistent database storage.
3. SQLAlchemy manages database interactions.
4. Pytest discovers and executes the test cases.
5. Reusable fixtures initialize database sessions and test data.
6. The custom testing framework sends API requests.
7. API responses are validated by the test cases.
8. Test fixtures perform cleanup operations.
9. Pytest generates test execution reports.

## Future Enhancements

- Expand API endpoint test coverage.
- Implement comprehensive positive and negative test scenarios.
- Introduce response schema validation.
- Improve database transaction isolation.
- Add parallel test execution.
- Integrate automated test execution into CI/CD pipelines.
- Introduce environment-specific configurations.
- Improve centralized logging and failure reporting.

## Author

**Eswar**

GitHub: [Eswar508](https://github.com/Eswar508)

---

*This project demonstrates the development of a custom Python API testing framework integrated with a Flask REST API, PostgreSQL, SQLAlchemy, and Docker.*
