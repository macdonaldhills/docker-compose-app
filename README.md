# Docker Compose Flask + Redis Application

## Overview

A simple multi-container web application built with Python, Flask, Redis, Docker, and Docker Compose.

The Flask application communicates with a Redis container to maintain a page-visit counter.

This project demonstrates how multiple containers can work together through a Docker Compose network.

## Architecture

Browser → Flask Web Container → Redis Container

## Technologies Used

- Python
- Flask
- Redis
- Docker
- Docker Compose
- Linux (WSL 2)

## Project Structure

```text
docker-compose-app/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── README.md
└── .gitignore
```

## How to Run

### 1. Start the Application

```bash
docker compose up --build
```

### 2. Access the Application
- http://localhost:5000

### 3. Test the Counter

Refresh the page several times.

The visit counter should increase with each refresh as the Flask container communicates with Redis.

### 4. Stop the Application

press CTRL + C

## What I Learned

- Creating multi-container applications
- Using Docker Compose
- Container-to-container communication
- Docker networking
- Using Redis with Flask
- Environment variables
- Building Docker images
- Managing application services with Docker Compose


