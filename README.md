# EMart Microservices on Docker Compose (Vagrant Lab)

Hands-on lab from **Decoding DevOps – From Basics to Advanced Projects with AI** (Lecture 83: *Microservice Project*), deploying the **EMart** e-commerce microservices application inside Docker containers on a Vagrant VM using [Docker Compose](https://docs.docker.com/reference/compose-file/).

## Architecture Overview

An **Nginx** reverse proxy / API gateway listens on port `80` and routes requests across three paths:

- `/` → **Client** (`client`, Angular frontend, port `4200` internally/mapped)
- `/api` → **Mart API** (`api`, Node.js service backed by **MongoDB** / `emongo`)
- `/webapi` → **Books API** (`webapi`, Java service backed by **MySQL** / `emartdb`)

| Service | Container | Role / Stack |
| :--- | :--- | :--- |
| `nginx` | `nginx` | API Gateway & reverse proxy (`80:80`) |
| `client` | `client` | Angular frontend (`./client`) |
| `api` | `api` | Node.js API (`./nodeapi`) |
| `webapi` | `webapi` | Java Books API (`./javaapi`) |
| `emongo` | `emongo` | MongoDB database (`mongo:4`) |
| `emartdb` | `emartdb` | MySQL database (`mysql:8.0.33`) |

## Prerequisites

- VirtualBox + Vagrant
- At least **2 GB RAM** allocated to the VM (stop other running VMs first)
- Git

## Setup & Run

1. Check and clean stale VM entries, then start the VM:
   ```bash
   vagrant global-status --prune
   vagrant up
   vagrant ssh
   sudo -i