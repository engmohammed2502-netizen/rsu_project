# Zero Library – Engineering Faculty Digital Library

A digital library platform for the Faculty of Engineering, Red Sea University, built with **Django** and **PostgreSQL** by Mohamed Omer.

## What this repository covers
- Containerized Django + PostgreSQL stack using **Docker** and **Docker Compose**
- Self-hosting on an **Ubuntu Server** (VMware home lab) behind an **Nginx** reverse proxy
- **Kubernetes** manifests (`k8s/`) for running the stack on Minikube
- Deployment guide for a cloud VM with Nginx and Let's Encrypt SSL – see [DEPLOYMENT.md](DEPLOYMENT.md)

## Quick start
```bash
cp .env.example .env   # then edit the values
docker compose up -d --build
```

## Live version
The production version runs on Render: https://library-render-8ghy.onrender.com
