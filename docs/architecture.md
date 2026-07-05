# Docker Compose Architecture

## Overview

This project consists of two services managed by Docker Compose.

- Nginx Web Server
- MySQL Database

Docker Compose automatically creates a private network that allows both containers to communicate securely.

---

## Architecture

```text
                   Browser
                       │
               localhost:8080
                       │
                       ▼
              +----------------+
              |     Nginx      |
              +----------------+
                       │
             Bind Mount (Live Sync)
                       │
                       ▼
                 website/
              index.html
               style.css

              +----------------+
              |     MySQL      |
              +----------------+
                       │
               Docker Volume
                       │
                       ▼
                 mysql-data
```

---

## Components

### Web Service

- Image: nginx
- Port: 8080 → 80
- Purpose:
  - Serve static website
  - Read website files from Bind Mount

---

### Database Service

- Image: mysql:8.0

Environment Variables

- MYSQL_ROOT_PASSWORD
- MYSQL_DATABASE

Purpose

- Store application data
- Persist data using Docker Volume

---

## Docker Network

Docker Compose automatically creates:

docker-compose-web-stack_default

Both containers communicate through this private network.

Example:

web

↓

db

No IP address is required because Docker provides automatic DNS resolution using the service name.

---

## Docker Volume

Volume:

mysql-data

Purpose:

Persist MySQL data even if the container is removed.

---

## Bind Mount

Host

website/

↓

Container

/usr/share/nginx/html

Changes made on the host are immediately reflected inside the container.

Ideal for development.

---

## Environment Variables

Configuration is stored inside:

.env

Docker Compose injects these variables into the MySQL container.

Benefits:

- Better security
- Easier configuration
- Portable project

---

## Workflow

Developer

↓

Edit HTML

↓

Bind Mount

↓

Nginx

↓

Browser

No container restart required.
