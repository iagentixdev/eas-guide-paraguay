# EAS Paraguay Guide — Project

A comprehensive guide website about opening an EAS (Empresa por Acciones Simplificadas) in Paraguay.

## Stack
- **Frontend:** HTML/CSS static site (vanilla)
- **Server:** Nginx (Alpine)
- **Deploy:** Docker Compose

## Quick Start
```bash
docker compose up -d
```

Then open http://localhost:8080

## Structure
```
├── Dockerfile         # Nginx container
├── docker-compose.yml # Service definition
├── nginx.conf         # Nginx configuration
├── html/
│   └── index.html     # The guide website
├── .gitignore
└── README.md
```
