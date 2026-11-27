# Docker Hands-on

Practice projects for containerizing apps with Docker: a Flask server, volumes, MySQL, Docker Compose, and an Nginx reverse proxy.

## 1. The project and the problem it solves

Apps behave differently across machines. These exercises show how to package an app and its dependencies into containers so it runs the same everywhere, and how to connect several containers together.

## 2. Technologies and versions

- Docker Engine and Docker Compose plugin (not pinned)
- Python 3.11 and Flask 3.0.3 (`flask_server`)
- MySQL, Nginx, Apache (`httpd`), PHP 8.2
- Versions of the base images are set in each Dockerfile or compose file.

## 3. Requirements and dependencies

- Docker with the Compose plugin installed and running
- Nothing else is needed on the host. Python packages are installed inside the images.

## 4. Install and run

Flask server:

```bash
cd flask_server
docker build -t flask_server .
docker run -d -p 8000:8000 flask_server
```

Nginx reverse proxy with two sites:

```bash
cd app
docker compose -f compose.yml up -d
# http://localhost:5000/  and  http://localhost:5000/command/
```

Python app with MySQL: `cd project1 && docker compose up -d`. Apache test: `cd docker_compose_test && docker compose -f docker_compose.yml up -d`.

## 5. Environment variables and secrets

The examples use throwaway demo values, for example `MYSQL_ROOT_PASSWORD=password`. Do not reuse them anywhere real. For your own projects, put secrets in an `.env` file that is not committed, or use Docker secrets.

## 6. How to use it

| Folder | What it shows |
|---|---|
| `flask_server/` | Build and run a Flask app, port mapping |
| `docker_vulume/` | Named volumes to keep data after a container is removed |
| `mysql/` | Start MySQL, open its CLI, persist data with a volume (screenshots) |
| `project1/` | Python app and MySQL container together with Compose |
| `docker_compose_test/` | Apache and a PHP login app with Compose |
| `app/` | Two static sites behind an Nginx reverse proxy (see `app/README.md`) |
| `full_docker_websrever/` | Dockerfile for a Flask web server |

Useful commands:

```bash
docker volume create <volume>
docker run -d --name mysql-container -p 3306:3306 -v mysql-volume:/var/lib/mysql -e MYSQL_ROOT_PASSWORD=<password> mysql
```

## 7. Screenshots / demo

The `mysql/` folder has screenshots of the MySQL steps, and `app/README.md` includes an architecture diagram of the reverse proxy.

## 8. Tests

No automated tests. Check each example by opening it in a browser or with `curl`, and look at `docker compose logs -f`.
