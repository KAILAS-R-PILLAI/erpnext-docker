# ERPNext v16 — Docker Deployment Guide
*(Docker equivalent of the bare-metal Ubuntu 24.04 install guide)*

This mirrors the same 9 steps from the original guide, but Docker replaces steps 2–5
(Python/uv, Node, MariaDB, Bench) with pre-built images — you don't install any of
that on the host at all.

## Table of Contents
- Step 1: Server Setup
- Step 2: Install Docker & Docker Compose
- Step 3: Configure Environment Variables
- Step 4: Start Database & Redis
- Step 5: Start Frappe/ERPNext Containers
- Step 6: Create New Site & Install Frappe Framework
- Step 7: Install ERPNext and HRMS
- Step 8: Firewall
- Step 9: Custom Domain & SSL

## Pre-Requisites
- Operating System: Ubuntu 24.04 LTS (or any Linux Docker supports)
- SSH access to the server
- No manual Python/Node/MariaDB/Redis install needed — all bundled in images:
  - ERPNext image: `frappe/erpnext:v16.17.0` (Frappe Framework v16, Python 3.14, Node 24 baked in)
  - MariaDB: `mariadb:11.8` (matches the PDF's version requirement)
  - Redis: `redis:6.2-alpine` (matches "Redis 6+")

---

## 1. SERVER SETUP

### 1.1 Login to the server using SSH
Same as the original guide.

### 1.2 Setup correct date and timezone
```bash
date
timedatectl set-timezone "America/Los_Angeles"   # optional
```

### 1.3 Update system packages
```bash
sudo apt-get update -y
sudo apt-get upgrade -y
```

---

## 2. INSTALL DOCKER & DOCKER COMPOSE

```bash
curl -fsSL https://get.docker.com | sudo bash
sudo usermod -aG docker $USER
newgrp docker

docker --version
docker compose version
```

---

## 3. CONFIGURE ENVIRONMENT VARIABLES

Download the three files from this project (`docker-compose.yml`,
`docker-compose.ssl.yaml`, `.env.example`) onto the server, e.g. into
`~/erpnext-docker/`.

```bash
cd ~/erpnext-docker
cp .env.example .env
nano .env
```

Set at minimum:
- `DB_ROOT_PASSWORD` — strong MariaDB root password
- `FRAPPE_SITE_NAME` — e.g. `site1.local` (or your domain if going straight to Step 9)

---

## 4. START DATABASE & REDIS

```bash
docker compose up -d db redis-cache redis-queue
docker compose ps
```

Wait until `db` shows `healthy`.

---

## 5. START FRAPPE/ERPNEXT CONTAINERS

```bash
docker compose up -d configurator backend frontend websocket queue-short queue-long scheduler
docker compose ps
```

This one command replaces the original guide's Steps 2–5 (installing Python/uv,
Node/npm/yarn, wkhtmltopdf, and initializing Frappe Bench) — it's all inside the
`frappe/erpnext` image already.

---

## 6. CREATE NEW SITE & INSTALL FRAPPE FRAMEWORK

Equivalent of `bench new-site site1.local` from the original guide:

```bash
docker compose exec backend bench new-site $FRAPPE_SITE_NAME \
  --mariadb-user-host-login-scope='%' \
  --db-root-password "$DB_ROOT_PASSWORD" \
  --admin-password "ChangeThisAdminPassword"
```

---

## 7. INSTALL ERPNEXT AND HRMS

The `frappe/erpnext` image already ships with the ERPNext app fetched — you just
install it (and HRMS, matching the original guide's Step 8) onto the site:

```bash
docker compose exec backend bench --site $FRAPPE_SITE_NAME install-app erpnext
docker compose exec backend bench --site $FRAPPE_SITE_NAME install-app hrms
```

Verify:
```bash
docker compose exec backend bench version --format table
```

**Ready to go:** browse to `http://[server-ip]:8080`.

---

## 8. FIREWALL

```bash
sudo ufw allow 22,80,443,8080/tcp
sudo ufw enable
```

---

## 9. CUSTOM DOMAIN & SSL

This replaces the original guide's `bench setup add-domain` + `certbot` steps with
a Traefik reverse proxy that handles Let's Encrypt automatically.

1. Point your domain's **A record** to the server IP.
2. In `.env`, set:
   ```
   SITE_DOMAIN=erp.yourdomain.com
   LETSENCRYPT_EMAIL=you@yourdomain.com
   ```
3. Start the proxy and re-launch the frontend with SSL routing:
   ```bash
   docker compose --profile ssl -f docker-compose.yml -f docker-compose.ssl.yaml up -d proxy frontend
   ```
4. Visit `https://erp.yourdomain.com` — Traefik issues and renews the certificate
   automatically, no `certbot` needed.

---

## Explore & Have Fun!

You now have the same production-ready ERPNext v16 setup as the original guide,
fully containerized. To update later:

```bash
docker compose pull
docker compose up -d
docker compose exec backend bench --site $FRAPPE_SITE_NAME migrate
```

### Notes / differences from the bare-metal guide
- No `supervisor`/`nginx` on the host — the `frontend` container is Nginx, and Docker
  restarts containers on failure instead of supervisor.
- No `uv`, `pip`, or `nvm` needed on the host at all.
- Backups: `docker compose exec backend bench --site $FRAPPE_SITE_NAME backup --with-files`
- For a heavier multi-bench/multi-site server, the official `frappe/frappe_docker`
  repo's "Single Server Example" (Traefik + shared MariaDB across multiple projects)
  is worth using instead of this single-site file — happy to build that out too if
  you need more than one site on this box.
