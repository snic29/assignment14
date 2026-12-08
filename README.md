# Module 14

This FastAPI application has user accounts (JWT authentication) and per-user calculations (addition, subtraction, multiplication, division) stored in PostgreSQL.

**Docker Hub:** [stelni/assignment14](https://hub.docker.com/r/stelni/assignment14)

## Endpoints

Interactive API docs are served at `http://localhost:8000/docs` once the app is running.

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/health` | – | Health check |
| `POST` | `/users/register` | – | Create an account |
| `POST` | `/users/login` | – | Log in with username or email; returns access and refresh tokens |
| `POST` | `/users/token` | – | Form login used by the Swagger **Authorize** button |
| `GET` | `/users/me` | ✓ | Current user's profile |
| `GET` | `/calculations` | ✓ | Browse your calculations (newest first) |
| `POST` | `/calculations` | ✓ | Add a calculation |
| `GET` | `/calculations/{id}` | ✓ | Read one calculation |
| `PUT` | `/calculations/{id}` | ✓ | Replace a calculation (`type` and `inputs` required) |
| `PATCH` | `/calculations/{id}` | ✓ | Partially update a calculation (any of `type`, `inputs`) |
| `DELETE` | `/calculations/{id}` | ✓ | Delete a calculation |

Authenticated endpoints expect an `Authorization: Bearer <access_token>` header.

## Running the app

### With Docker Compose (from source)

```bash
docker compose up -d --build
```

This starts:

| Service | URL | Notes |
|---|---|---|
| API | http://localhost:8000 | Docs at `/docs` |
| PostgreSQL | `localhost:5432` | User `postgres`, password `postgres`. Databases `fastapi_db` (app) and `fastapi_test_db` (tests) |
| pgAdmin | http://localhost:5050 | Log in with `admin@example.com` / `admin`, then add a server with host `db`, user `postgres`, password `postgres` |

The tables are created automatically when the API starts.

### With the image from Docker Hub

The published image needs a PostgreSQL database. The simplest way is to reuse the Compose database:

```bash
docker pull stelni/assignment14:latest

# Start only the database (and pgAdmin) from docker-compose.yml
docker compose up -d db pgadmin

# Run the published image on the same Docker network
docker run --rm -p 8000:8000 \
  --network assignment14_app-network \
  -e DATABASE_URL=postgresql://postgres:postgres@db:5432/fastapi_db \
  -e JWT_SECRET_KEY=change-me-to-a-long-random-string \
  -e JWT_REFRESH_SECRET_KEY=change-me-to-another-long-random-string \
  stelni/assignment14:latest
```

The network name is `<folder-name>_app-network`. Check it with `docker network ls` if your folder isn't named `assignment14`. Stop the Compose `web` service first (`docker compose stop web`) or the two will both try to use port 8000.

Image tags are listed on the [Docker Hub repository page](https://hub.docker.com/r/stelni/assignment14/tags): `latest` tracks `main`, and every push to `main` is also tagged with its commit SHA.

### Without Docker (local uvicorn)

Start only the database with Compose, then run the app from your virtual environment (see [Set up a virtual environment](#2-set-up-a-virtual-environment)):

```bash
docker compose up -d db
source venv/bin/activate
uvicorn app.main:app --reload --port 8000
```

The app connects to `postgresql://postgres:postgres@localhost:5432/fastapi_db` by default. Set `DATABASE_URL` to use another database.

## Using the front-end

The front-end is served by the same FastAPI app, so there is nothing separate to build or start. Once the app is running by any of the methods above:

1. Open **http://localhost:8000/register** and fill in username, email, first and last name, password and confirm password.
   - Nothing is sent until the form is valid. The browser itself flags a missing field, an invalid email or a password under 8 characters with a message on the field. The page's own checks (other password rules, matching passwords) show a red error message above the form.
   - On success a green "Registration successful!" message appears and you are taken to the login page.
2. On **http://localhost:8000/login**, enter your username (or email) and password, then click **Sign in**.
   - A wrong password makes the server return `401`, and the page shows "Invalid email or password".
   - On success a green "Login successful!" message appears, the JWT is saved, and you are taken to `/dashboard`.
3. To see the stored token, open the browser DevTools and go to **Application → Local Storage → http://localhost:8000**. Look for the `access_token` and `refresh_token` keys. **Logout** on the dashboard clears them.

## Running tests locally

### 1. Prerequisites

- Python 3.11
- A running PostgreSQL with a `fastapi_test_db` database. The Compose database creates it on first start:

  ```bash
  docker compose up -d db
  ```

  If your database volume was created before `init-db.sh` existed, create the test database by hand:

  ```bash
  docker compose exec db psql -U postgres -c "CREATE DATABASE fastapi_test_db;"
  ```

### 2. Set up a virtual environment

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
playwright install chromium     # browser for the Playwright UI tests
```

### 3. Run the tests

```bash
pytest                              # everything, with a coverage report
pytest tests/unit                   # unit tests only
pytest tests/integration            # model, schema and in-process API tests
pytest tests/e2e                    # starts a real uvicorn server; API over HTTP + Playwright UI tests
pytest tests/e2e/test_auth_ui.py    # just the Playwright register/login UI tests
```

Every run needs the database, including `tests/unit`, because `tests/conftest.py` sets up the test tables before any test runs. Run with the virtual environment activated. The e2e tests start `uvicorn` as a subprocess and need it on your `PATH`.

Project-specific options: `--preserve-db` keeps the test tables after the run so you can inspect them in pgAdmin, and `--run-slow` also runs tests marked `@pytest.mark.slow`.

Coverage is printed in the terminal, and an HTML report is written to `htmlcov/index.html`.

### Which database the tests use

The tests always run against `fastapi_test_db`, never the app's `fastapi_db`. The suite creates the tables at the start and drops them at the end, so pointing it at the app database would delete your data. To use a different test database, set `TEST_DATABASE_URL`:

```bash
TEST_DATABASE_URL=postgresql://user:password@localhost:5432/mytestdb pytest
```

### Test layout

| Folder | What it covers |
|---|---|
| `tests/unit` | Pure calculation operations |
| `tests/integration` | Models, schemas, auth helpers, and the API in-process via FastAPI's `TestClient`, checking results directly in the database |
| `tests/e2e` | The app running in a real uvicorn server. `test_fastapi_calculator.py` calls the API over HTTP; `test_auth_ui.py` drives the register and login pages in a browser with Playwright (see below). |

### Running the Playwright tests

The Playwright tests in `tests/e2e/test_auth_ui.py` open the register and login pages in headless Chromium. They fill in the form fields, submit, and check what the page shows and which HTTP status the server returned. They cover valid registration and login (JWT stored), plus a short password, invalid email, mismatched passwords, duplicate email (`400`) and wrong password (`401`).

With the setup above done (database running, `playwright install chromium`), you don't need to start the app yourself: the `fastapi_server` fixture starts uvicorn on a free port against the test database.

```bash
pytest tests/e2e/test_auth_ui.py --no-cov -v                    # all UI tests
pytest tests/e2e/test_auth_ui.py --no-cov -v -k wrong_password  # a single test
```

On a fresh Linux machine, use `playwright install --with-deps chromium` to also install the system libraries Chromium needs. To use a specific Chromium binary instead of Playwright's bundled one, set `PLAYWRIGHT_CHROMIUM_EXECUTABLE=/path/to/chrome`. This helps if the bundled browser hangs, which can happen under WSL.

## CI/CD

The GitHub Actions workflow (`.github/workflows/test.yml`) starts a PostgreSQL service, installs Chromium for Playwright, and runs the unit, integration and e2e (including Playwright UI) tests against it, then runs a Trivy image scan. On pushes to `main` it then builds and pushes `stelni/assignment14:latest` and `stelni/assignment14:<commit-sha>` to [Docker Hub](https://hub.docker.com/r/stelni/assignment14).
