# Dockerized Notes App

A beginner-friendly REST API built using Python Flask and packaged using Docker.

## Technologies Used

- Python 3.12
- Flask 3.1.2
- Docker
- Git and GitHub

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Welcome message |
| GET | `/notes` | Returns all notes |
| GET | `/health` | Application health check |

## Run Locally

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python app.py
```

## Build Docker Image

```bash
docker build -t devdeploy .
```

## Run Docker Container

```bash
docker run -d --name notes-container -p 8000:8000 devdeploy
```

## Check Container

```bash
docker ps
docker logs notes-container
```

## Access Application

- http://localhost:8000/
- http://localhost:8000/notes
- http://localhost:8000/health

## Stop Container

```bash
docker stop notes-container
docker rm notes-container
```

## Author

Kshitiz Rohilla

GitHub: https://github.com/kshitizrohilla11

