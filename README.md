# Django Notes App - DevOps Deployment Project

A production-ready Django Notes Application deployed using Docker, Docker Compose, Nginx, MySQL, and AWS EC2. This project demonstrates containerization, reverse proxy configuration, database integration, and cloud deployment following DevOps best practices.

---

## Project Architecture

```text
User
  |
  v
AWS EC2 Instance
  |
  v
Nginx Reverse Proxy (Docker)
  |
  v
Django Application (Gunicorn)
  |
  v
MySQL Database
```

---

## Technologies Used

* Python 3.9
* Django
* MySQL
* Docker
* Docker Compose
* Nginx
* Gunicorn
* Git & GitHub
* AWS EC2
* Linux (Ubuntu)

---

## Features

* Dockerized Django application
* MySQL database integration
* Nginx reverse proxy setup
* Multi-container orchestration using Docker Compose
* Production-ready deployment structure
* Persistent database storage
* Cloud deployment on AWS EC2

---

## Prerequisites

Before starting, ensure the following are installed:

* Docker
* Docker Compose
* Git
* AWS EC2 Ubuntu Instance (Optional for Cloud Deployment)

---

## Clone Repository

```bash
git clone https://github.com/smk233/django-notes-app-devops.git
cd django-notes-app-devops
```

---

## Build and Run Using Docker Compose

```bash
docker compose up --build -d
```

Verify containers:

```bash
docker ps
```

---

## Stop Application

```bash
docker compose down
```

---

## Project Structure

```text
django-notes-app-devops/
│
├── api/
├── mynotes/
├── notesapp/
├── nginx/
│   ├── Dockerfile
│   └── default.conf
│
├── Dockerfile
├── docker-compose.yml
├── Jenkinsfile
├── Procfile
├── requirements.txt
├── manage.py
└── README.md
```

---

## Deployment on AWS EC2

1. Launch Ubuntu EC2 Instance
2. Install Docker and Docker Compose
3. Clone Repository
4. Configure Environment Variables
5. Run Docker Compose
6. Access Application via EC2 Public IP

Example:

```bash
http://<EC2-PUBLIC-IP>
```

---

## DevOps Concepts Implemented

* Containerization with Docker
* Multi-container deployment using Docker Compose
* Reverse Proxy using Nginx
* Database Management with MySQL
* Infrastructure on AWS EC2
* Source Code Management using Git & GitHub
* Deployment Troubleshooting and Monitoring

---

## What I Learned

* Built and deployed a full-stack Django application using Docker and AWS.
* Configured Nginx as a reverse proxy for Django applications.
* Managed MySQL database connectivity inside Docker networks.
* Troubleshot real-world deployment issues including container communication and database connection failures.
* Applied DevOps practices for application deployment and infrastructure management.

---

## Acknowledgements

This project is based on the original Django Notes App by Shubham Londhe:

https://github.com/LondheShubham153/django-notes-app

I extended the project by adding Docker, Docker Compose, MySQL, Nginx, and AWS EC2 deployment as part of my DevOps learning journey.

---

## License

This repository is based on an open-source project by Shubham Londhe and includes my DevOps-related modifications and deployment enhancements. Credit for the original application goes to the original author.

---

## Author

Sumit Kumar

GitHub: https://github.com/smk233
LinkedIn: https://www.linkedin.com/in/sumitsmk
