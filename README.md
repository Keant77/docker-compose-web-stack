# 🚀 Docker Compose Web Stack

A simple multi-container application demonstrating Docker Compose fundamentals including Nginx, MySQL, Bind Mount, Docker Volume, and Environment Variables.

---

## 📖 Overview

This project demonstrates how to build and manage a multi-container application using Docker Compose.

The application consists of:

- Nginx Web Server
- MySQL Database
- Docker Volume
- Bind Mount
- Environment Variables

This project was created as part of the Cloud Engineer Roadmap.

---

## ✨ Features

- Multi-container architecture
- Nginx Web Server
- MySQL Database
- Persistent storage using Docker Volume
- Live development using Bind Mount
- Environment Variable configuration
- Docker Compose orchestration

---

## 🛠 Technologies

- Docker
- Docker Compose
- Nginx
- MySQL 8.0
- HTML
- CSS

---

## 📂 Project Structure

```text
docker-compose-web-stack/
│
├── docker-compose.yml
├── CHANGELOG.md
├── .env.example
├── .gitignore
├── README.md
├── LICENSE
│
├── website/
│   ├── index.html
│   └── style.css
│
├── screenshots/
│
└── docs/
    └── architecture.md
```

---

## 🚀 Getting Started

Clone repository

```bash
git clone <repository-url>
```

Move to project directory

```bash
cd docker-compose-web-stack
```

Create your environment file

```bash
cp .env.example .env
```

Run Docker Compose

```bash
docker compose up -d
```

Open browser

```
http://localhost:8080
```

---

## 📷 Screenshot

### Homepage

![Homepage](screenshots/homepage.png)

---

### Docker Compose

![Compose](screenshots/compose-ps.png)

---

### Containers

![Docker PS](screenshots/docker-ps.png)

---


### Project Structure

![Structure](screenshots/project-structure.png)

---

### Bind Mount

![Bind Mount](screenshots/bind-mount.png)

---

## 📚 Learning Outcomes

Through this project I learned:

- Docker Compose fundamentals
- Multi-container applications
- Docker Network
- Docker Volume
- Bind Mount
- Environment Variables
- Container orchestration
- Docker Compose debugging

---

## 🚀 Future Development

Planned features for future releases:

- [ ] PHP Application Support
- [ ] phpMyAdmin Integration
- [ ] Redis Cache
- [ ] Custom Docker Network
- [ ] HTTPS with Nginx
- [ ] Multi-environment Configuration (Development & Production)

---

## 📄 Changelog

See the full project history in [CHANGELOG.md](CHANGELOG.md).

---

## 👨‍💻 Author

Daniel Hebert

Cloud Engineer Roadmap
