# Container Hosting in 30 Minutes

## Docker Basics, Cloudflare Tunnel vs VPS, and GitHub Actions Deployment

### Audience

Beginners who know basic web development and want to understand how an app moves from a laptop to the internet.

### Session Promise

By the end of this session, learners should be able to explain:

- Why Docker is useful.
- What images and containers are.
- When to use Cloudflare Tunnel.
- When to use VPS hosting.
- How GitHub Actions, GHCR, EC2, and Lightsail fit together.

> Main idea: we are not learning every DevOps detail today. We are learning the map.

---

# 1. Session Agenda

```text
0 - 8 min      Docker basics
8 - 16 min     Cloudflare Tunnel vs VPS hosting
16 - 27 min    GitHub Actions + GHCR + EC2/Lightsail deployment
27 - 30 min    Recap and Q&A
```

---

# 2. Opening Story

Most developers start with this:

```text
I built the app.
It runs on my laptop.
Now how do I show it to others?
```

There are two common answers:

```text
For a quick demo:
  Use Cloudflare Tunnel.

For real hosting:
  Use a VPS with Docker and automated deployment.
```

Today we connect both worlds.

---

# 3. Docker Basics

## 3.1 Why Docker Exists

The classic problem:

```text
It works on my machine,
but not on the server.
```

This happens because different machines may have different:

- runtime versions, such as Node.js, Python, Java, or PHP
- system packages
- dependency versions
- environment variables
- database setup
- operating system behavior

Docker helps by packaging the app with the environment it needs.

Instead of giving a long setup instruction:

```text
Install Node.
Install dependencies.
Set env variables.
Install database.
Run this command.
```

Docker says:

```text
Here is the packaged app.
Run it with Docker.
```

## 3.2 Core Docker Terms

| Term | Simple Meaning |
|---|---|
| Dockerfile | Instructions to build an image |
| Image | Packaged application |
| Container | Running image |
| Volume | Persistent storage |
| Network | Communication between containers |
| Compose | Runs multiple containers together |
| Registry | Stores Docker images |

## 3.3 Image vs Container

Simple definition:

```text
Image     = packaged blueprint
Container = running instance of that image
```

Example:

```text
nginx image
  -> nginx container running on port 80

backend image
  -> backend API container running on port 3000 or 8000
```

> Speaker cue: We build images. We run containers.

## 3.4 Dockerfile

A Dockerfile tells Docker how to package an app.

Conceptually, it says:

```text
Start from a base image
Copy application files
Install dependencies
Expose a port
Start the app
```

You do not need to memorize every Dockerfile command today.

The important idea:

```text
Dockerfile -> Docker image
```

## 3.5 Docker Compose

Most real apps are not one process.

They usually have:

```text
frontend
backend
database
cache
worker
```

Docker Compose lets us define all services in one file.

```text
docker-compose.yml
  -> frontend container
  -> backend container
  -> database container
```

Important idea:

```text
Compose runs the full application stack.
```

## 3.6 Volumes

Containers are replaceable.

Data is not.

If a database stores data only inside a container, deleting the container can delete the data.

So we use volumes.

```text
Volume = persistent storage for containers
```

Examples:

```text
database data
uploaded files
user-generated media
```

## 3.7 Basic Docker Commands

Check Docker:

```bash
docker --version
```

List running containers:

```bash
docker ps
```

List images:

```bash
docker images
```

Run a sample web server:

```bash
docker run -d -p 8080:80 nginx
```

Meaning:

```text
localhost:8080 -> container port 80
```

Common Compose commands:

```bash
docker compose up -d
docker compose ps
docker compose logs --tail=100
docker compose down
```

## 3.8 Docker Section Summary

```text
Docker packages applications.
Images are packages.
Containers are running packages.
Compose runs multiple containers.
Volumes preserve important data.
```

---

# 4. Cloudflare Tunnel vs VPS Hosting

## 4.1 The Localhost Problem

During development, apps run on:

```text
http://localhost:3000
http://localhost:5173
http://localhost:8000
```

But `localhost` means:

```text
this computer
```

So if you send this link to someone:

```text
http://localhost:5173
```

it tries to open the app on their computer, not yours.

That is why localhost is not public hosting.

## 4.2 Cloudflare Tunnel

Cloudflare Tunnel exposes your local app to the internet.

Flow:

```text
User
  -> public URL
  -> Cloudflare
  -> secure tunnel
  -> your laptop/PC
  -> localhost app
```

Example:

```text
https://demo.yourdomain.com
  -> Cloudflare Tunnel
  -> http://localhost:5173
```

The key idea:

```text
Your PC connects outward to Cloudflare.
Users connect to Cloudflare.
No router port forwarding is needed.
```

## 4.3 Cloudflare Tunnel Demo Commands

Quick temporary tunnel:

```bash
cloudflared tunnel --url http://localhost:5173
```

Named tunnel with domain:

```bash
cloudflared tunnel create demo-app
cloudflared tunnel route dns demo-app demo.yourdomain.com
cloudflared tunnel run demo-app
```

## 4.4 When Tunnel Is Useful

Use Cloudflare Tunnel for:

- client demos
- temporary preview links
- webhook testing
- showing local progress
- classroom demos
- testing on mobile devices

## 4.5 Limits of Tunnel Hosting

Cloudflare Tunnel from a laptop is not ideal for full production.

Reasons:

- your PC must stay on
- app stops if the laptop sleeps
- home internet may be unstable
- not ideal for heavy traffic
- data may not be backed up properly
- deployment depends on your personal machine

Simple rule:

```text
Tunnel = show local work online
VPS    = host production app properly
```

## 4.6 VPS Hosting

A VPS is a virtual private server.

Examples:

```text
AWS EC2
AWS Lightsail
DigitalOcean Droplet
Hostinger VPS
Hetzner VPS
Linode
```

A VPS runs in the cloud and stays online.

Flow:

```text
User
  -> domain
  -> DNS
  -> VPS public IP
  -> Docker containers
  -> app response
```

## 4.7 Tunnel vs VPS Comparison

| Topic | Cloudflare Tunnel | VPS Hosting |
|---|---|---|
| Main use | Local demo | Production hosting |
| Runs on | Your PC/laptop | Cloud server |
| Uptime | Depends on your machine | Runs 24/7 |
| Setup speed | Very fast | More setup |
| Traffic | Small/demo traffic | Real users |
| Best for | Preview and testing | Production-style hosting |

---

# 5. GitHub Actions + GHCR + EC2/Lightsail Deployment

## 5.1 What We Want

We want deployment to feel like this:

```bash
git add .
git commit -m "update"
git push origin main
```

Then automation handles the rest:

```text
GitHub Actions builds images
GHCR stores images
EC2/Lightsail pulls images
Docker Compose restarts containers
Website updates
```

## 5.2 Main Components

| Component | Role |
|---|---|
| GitHub Repository | Stores source code |
| GitHub Actions | Runs automation |
| GHCR | Stores Docker images |
| EC2/Lightsail | Server that runs the app |
| Docker Compose | Starts containers on the server |
| Domain/DNS | Points users to the server |

GHCR means:

```text
GitHub Container Registry
```

## 5.3 Production Deployment Flow

```text
Developer
  -> GitHub
  -> GitHub Actions
  -> Docker images
  -> GHCR
  -> EC2/Lightsail
  -> Docker Compose
  -> Live website
```

## 5.4 Why Use GHCR

The server should not always build the app itself.

Cleaner approach:

```text
GitHub Actions builds images.
GHCR stores images.
Server pulls ready-made images.
```

This makes deployments:

- faster
- repeatable
- cleaner
- easier to automate

## 5.5 Example App Structure

A typical app may contain:

```text
frontend
backend
database
```

Frontend examples:

```text
React
Vite
Next.js static/exported frontend
Nginx serving frontend files
```

Backend examples:

```text
Node.js
FastAPI
Django
Spring Boot
```

Database examples:

```text
PostgreSQL
MySQL
```

Image examples:

```text
ghcr.io/username/app-frontend:latest
ghcr.io/username/app-backend:latest
postgres:16
mysql:8.4
```

Note:

```text
Usually we do not build our own database image.
We use official database images.
```

## 5.6 GitHub Actions Flow

When code is pushed:

```text
1. Checkout code
2. Login to GHCR
3. Build frontend Docker image
4. Build backend Docker image
5. Push images to GHCR
6. SSH into EC2/Lightsail
7. Pull latest images
8. Restart Docker Compose
```

## 5.7 Server Setup Overview

On EC2 or Lightsail:

```text
1. Create Ubuntu server
2. Open ports 22, 80, 443
3. Install Docker
4. Install Docker Compose
5. Clone repository
6. Add production .env files
7. Login to GHCR
8. Start Docker Compose
```

Important firewall rule:

```text
Open HTTP/HTTPS.
Do not expose database ports publicly.
```

## 5.8 GitHub Secrets

GitHub Actions needs secure values to deploy.

Common secrets:

```text
SERVER_HOST
SERVER_USER
SERVER_SSH_KEY
```

Example:

```text
SERVER_HOST    = public IP of EC2/Lightsail
SERVER_USER    = ubuntu
SERVER_SSH_KEY = private SSH key
```

These secrets let GitHub Actions connect to the server.

## 5.9 Environment Variables

Production config should not be committed to GitHub.

Commit this:

```text
.env.example
```

Do not commit this:

```text
.env
backend/.env
```

Common env values:

```text
DATABASE_URL
JWT_SECRET
DB_PASSWORD
API_URL
SITE_URL
```

Main rule:

```text
Never commit real secrets.
```

## 5.10 Docker Compose in Production

In development, Compose may build locally:

```text
build: ./backend
build: ./frontend
```

In production, Compose usually pulls images:

```text
image: ghcr.io/username/app-backend:latest
image: ghcr.io/username/app-frontend:latest
```

Production command:

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

## 5.11 Domain and HTTPS

First test by server IP:

```text
http://SERVER_IP
```

Then connect domain:

```text
A record -> SERVER_IP
```

Then enable HTTPS using one of:

```text
Cloudflare
Nginx + Certbot
Caddy
Traefik
```

Recommended order:

```text
IP works
  -> domain works
  -> HTTPS works
```

## 5.12 Backups

Containers are replaceable.

Data is not.

Back up:

```text
database volume
uploaded files
user-generated content
```

Basic backup flow:

```text
database dump
  -> compress backup
  -> copy outside server
  -> test restore
```

Important warning:

```text
Docker volumes are not backups.
They only persist data on the same server.
```

---

# 6. Surface-Level Demo Plan

## 6.1 Cloudflare Tunnel Demo

Explain:

```text
We have an app running locally.
Now we expose it publicly without deploying.
```

Commands:

```bash
npm run dev
cloudflared tunnel --url http://localhost:5173
```

Show:

```text
localhost app
public tunnel URL
same app opening from public URL
```

## 6.2 VPS Container Hosting Demo

Explain:

```text
Now we move from temporary local sharing to real server hosting.
```

Server overview commands:

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-v2 git
docker compose up -d
docker compose ps
```

Show:

```text
server IP opening the app
Docker containers running
```

## 6.3 GitHub Actions Demo

Explain:

```text
Now deployment happens from git push.
```

Developer command:

```bash
git add .
git commit -m "demo change"
git push origin main
```

Show:

```text
GitHub Actions running
images pushed to GHCR
server deployment step
website updated
```

---

# 7. Common Mistakes

Mention these clearly:

```text
Committing .env files
Exposing database ports publicly
Using localhost between containers
Not using Docker volumes for database
Pasting public key instead of private key in GitHub secrets
Forgetting GHCR login for private images
Expecting laptop tunnel to behave like production hosting
Assuming Docker volumes are backups
```

---

# 8. Final Recap

Docker gives consistent application packaging.

Cloudflare Tunnel exposes a local app for demos.

VPS hosting runs applications properly in the cloud.

GitHub Actions automates build and deployment.

GHCR stores Docker images.

EC2 or Lightsail runs the final containers.

Full production-style flow:

```text
Code
  -> GitHub
  -> GitHub Actions
  -> Docker images
  -> GHCR
  -> EC2/Lightsail
  -> Docker Compose
  -> Domain + HTTPS
  -> Users
```

Final one-line summary:

```text
Tunnel is for showing local work.
VPS with GitHub Actions and Docker is for real deployment.
```

---

# 9. Closing Question for Audience

Ask:

```text
If I push a code change, which part builds the image,
which part stores the image,
and which part runs the image?
```

Expected answer:

```text
GitHub Actions builds it.
GHCR stores it.
EC2/Lightsail runs it with Docker Compose.
```

