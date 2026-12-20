# Cloud Sandbox & Deployment Platform

A lightweight, multi-tenant cloud platform that provides developers with two seamless workflows: **Automated GitHub Container Deployments** and **Isolated Ubuntu SSH/Web Terminals**. 

Designed to host 30–40+ concurrent users on a single host without the heavy overhead of Docker-in-Docker (DinD) or full virtual machines.

---

## Key Features

- **Mode 1: One-Click App Deployment**
  - Connect a GitHub repository to automatically build and deploy multi-container stacks (Frontend, Backend, Database).
  - Powered by a centralized host Docker daemon to maximize resource efficiency.
- **Mode 2: On-Demand Ubuntu Terminal Environment**
  - Provision isolated Ubuntu container images for running Linux commands, debugging, and development.
  - Accessible directly in the browser via web terminals (`ttyd` / `code-server`) or locally via SSH.
- **Strict Multi-Tenant Isolation**
  - Uses Linux **Namespaces** (PID, Network, Mount, User) and **cgroups** to enforce CPU/memory limits and prevent cross-container visibility.
- **Secure Remote Access**
  - Public access routed securely through dedicated ports or tunnels (e.g., Cloudflare Tunnel) without exposing the host's private network.

---

## Architecture Overview

```text
                       [ User Browser / Local Terminal ]
                                      |
                       (HTTPS / WebSocket / SSH + Port)
                                      |
                       [ Public IP / Reverse Proxy / Tunnel ]
                         /                        \
            (Web Traffic / ttyd)              (Port Mapped SSH)
                       /                            \
         +-------------------------------------------------------+
         |                 Host Machine (Linux)                  |
         |                                                       |
         |            [ Centralized Docker Daemon ]              |
         |            (Namespaces + cgroups Limits)              |
         |                                                       |
         |   +-----------------------+   +-------------------+   |
         |   | Mode 1: App Stacks    |   | Mode 2: Terminals |   |
         |   | [User A: FE/BE/DB]    |   | [User A: Ubuntu]  |   |
         |   | [User B: FE/BE/DB]    |   | [User B: Ubuntu]  |   |
         |   +-----------------------+   +-------------------+   |
         +-------------------------------------------------------+
```

### Why No Docker-in-Docker (DinD)?
Running a separate Docker daemon inside each user's container consumes excessive RAM, CPU, and disk space, and introduces significant security vulnerabilities. By orchestrating lightweight containers via the **host's central Docker daemon**, all 30–40+ users share the host kernel safely while remaining strictly isolated.

---

## Getting Started (Host Setup)

### Prerequisites
- Linux Host Server (Ubuntu 22.04+ recommended)
- Docker Engine & Docker Compose
- Reverse Proxy (Nginx / Traefik / Caddy) or Cloudflare Tunnel (`cloudflared`)
- `ttyd` (optional, for browser-based terminal access)

### 1. Clone the Repository
```bash
git clone https://github.com/your-org/cloud-sandbox-platform.git
cd cloud-sandbox-platform
```

### 2. Configure Environment & Resource Limits
Create a `.env` file to define global resource caps (cgroups) and port ranges for SSH forwarding:
```env
MAX_CPU_PER_CONTAINER=1.0
MAX_RAM_PER_CONTAINER=512m
SSH_PORT_RANGE_START=22000
SSH_PORT_RANGE_END=22100
PUBLIC_HOST=your-domain.com
```

### 3. Provisioning Modes

#### Mode 1: App Deployment (GitHub Integration)
When a user links a repository, the backend triggers a build on the host daemon with an isolated Docker network and dedicated volumes:
```bash
docker network create user_${USER_ID}_net
docker compose -p user_${USER_ID} up -d --build
```

#### Mode 2: Ubuntu SSH Terminal
For users requesting a dedicated Linux environment, spin up an isolated Ubuntu container with SSH enabled and a unique mapped port:
```bash
docker run -d \
  --name ubuntu_user_${USER_ID} \
  --cpus="${MAX_CPU_PER_CONTAINER}" \
  --memory="${MAX_RAM_PER_CONTAINER}" \
  -p ${ASSIGNED_PORT}:22 \
  your-registry/ubuntu-ssh-sandbox:latest
```

---

## How Users Connect

### Via Browser (Web Terminal)
Embed or proxy `ttyd` or `code-server` to give users an instant terminal inside the web frontend over a secure WebSocket (`wss://`).

### Via Local Terminal (SSH)
Users connect using your server's **public IP/domain** and their **assigned port**:
```bash
ssh username@your-domain.com -p 22001
```

> **Note:** Private IPs (e.g., `192.168.x.x`) are not reachable over the public internet. All external SSH and web requests must pass through your public IP, firewall/NAT rules, or tunnel.

---

## Security Best Practices

1. **Never Expose the Host Docker Socket:** Do not mount `/var/run/docker.sock` inside user containers. Direct access allows users to gain root control over the host machine.
2. **Enforce cgroups Limits:** Always pass `--cpus` and `--memory` flags when creating containers to prevent a single user from exhausting host resources.
3. **Restrict SSH Access:** Disable root login in the Ubuntu sandbox image and enforce SSH key-based authentication whenever possible.
4. **Network Isolation:** Assign each user stack its own Docker bridge network so users cannot inspect or interfere with other users' containers.

---

## Roadmap
- [ ] Automated port allocation and cleanup service
- [ ] Webhook listener for automatic GitHub redeploys
- [ ] Web dashboard for monitoring container CPU/RAM usage
- [ ] Automated TLS certificates via Caddy/Let's Encrypt

---

## License
Distributed under the MIT License. See `LICENSE` for more information.