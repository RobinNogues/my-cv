# Personal CV Website - robin-nogues.com

This repository contains the source code for my personal CV and portfolio website, live at [robin-nogues.com](https://robin-nogues.com/).

It is designed to showcase my skills, experience, and projects in a clean, modern, and responsive interface. The project is built with a microservice architecture, separating the frontend and backend concerns.

## ✨ Features

-   **Fully Responsive:** Optimized for desktops, tablets, and mobile devices.
-   **Comprehensive Sections:** Includes Professional Experience, Personal Projects, Skills, Education, and Certifications.
-   **Interactive UI:** Dark mode, smooth animations, active navigation link highlighting, animated burger menu and a "Back to Top" button.
-   **Combats Spam & Exploits:** A secure contact form featuring honeypot protection, API rate limiting, CRLF injection prevention, and strict 64 KB ingress payload capping.
-   **Privacy-Focused Analytics:** Self-hosted analytics with GoatCounter, providing traffic statistics without tracking cookies or sharing data with third parties (GDPR compliant).
-   **Automated Deployment:** CI/CD pipeline for automated builds and deployments to a live server.

## 🏗️ Architecture & Tech Stack

The project follows a microservice architecture, containerized and orchestrated with Docker and Docker Compose.

```mermaid
flowchart TB
    Internet["🌐 Internet (HTTPS:443)"]
    
    subgraph Docker["Docker Compose"]
        Caddy["🔀 Caddy<br/>Auto-SSL • Routing • Security"]
        Frontend["📄 Frontend<br/>(Nginx)"]
        Backend["⚙️ Backend<br/>(FastAPI)"]
        Analytics["📊 Analytics<br/>(GoatCounter)"]
    end
    
    Internet --> Caddy
    Caddy --> Frontend
    Caddy --> Backend
    Caddy --> Analytics
```

### Services

| Service | Technology | Purpose |
|---------|------------|---------|
| **Frontend** | [Hugo](https://gohugo.io/), [Nginx](https://nginx.org/) | Static site generation and content delivery |
| **Backend** | Python, [FastAPI](https://fastapi.tiangolo.com/) | Contact form handling, validation, email sending |
| **Reverse Proxy** | [Caddy](https://caddyserver.com/) | Automatic SSL, routing, security headers, request body limits |
| **Analytics** | [GoatCounter](https://www.goatcounter.com/) | Privacy-focused, cookie-free traffic analytics |

### Infrastructure & DevOps

- **Containerization:** Docker & Docker Compose
- **CI/CD:** GitHub Actions (auto-deploy on push to `main`)
- **Hosting:** Virtual Private Server (VPS)
- **Content Decoupling:** Resume data maintained in `content.yaml` (no HTML editing required)

## 🚀 Getting Started

To run this project locally, you need Docker and Docker Compose installed.

### 1. Clone the Repository

```bash
git clone https://github.com/RobinNogues/my-cv.git
cd my-cv
```

### 2. Configure Environment

The project uses a centralized `.env` file at the root for all services.

Copy the environment template and fill in your credentials:

```bash
cp .env.template .env
```

Now, edit the `.env` file with your details:

```env
DOMAIN=localhost
EMAIL=your@email.com
EMAIL_PASS=your_app_password
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=465
```

> [!CAUTION]
> **Never use your real email password!** Create a dedicated App Password for this application. This is a unique password generated specifically for third-party apps, which you can revoke at any time without affecting your main account.

For local development, you can set `DOMAIN=localhost`. In production, set it to your actual domain (e.g., `robin-nogues.com`).

### 3. Customize CV Content

All resume data (experience, skills, projects, education) is decoupled from the codebase and defined in `content.yaml`. This allows you to easily update or extend your CV content without writing or modifying any HTML. In local development, the frontend container mounts this file for live-reload; in production, Hugo compiles it into static HTML baked directly into the Nginx image at build time.

### 4. Build and Run

From the **root directory** of the project (`my-cv/`), run the following command to build the images and start the services:

```bash
docker compose up --build -d
```

The `docker-compose.override.yml` is automatically used for local development.

### 5. Configure Analytics (First Time Only)

After building and running the services, create the GoatCounter site:

```bash
docker exec -it cv_goatcounter goatcounter db create site \
  -vhost=stats.localhost \
  -user.email=your@email.com \
  -password=yourpassword
```

This creates the analytics site with your login credentials.

### 6. Access the Website

The website should now be running and accessible at https://localhost. Caddy will serve the frontend and proxy API requests to the backend.

-   **Website:** https://localhost
-   **Analytics:** https://stats.localhost (login with email/password from step 5)

The front will also be accessible at http://localhost:8081 if you don't want to use HTTPS, but the form won't work.

## 📚 API Documentation (Local Development Only)

The FastAPI backend provides automatic interactive API documentation when running locally via port 8000 (kept isolated and unreachable in production):

-   **Swagger UI:** http://localhost:8000/docs
-   **ReDoc:** http://localhost:8000/redoc

## 📦 Production Deployment

These steps are for setting up the application on a production server with a live domain.

**Prerequisites:**
- Your domain's DNS A/AAAA records (`my-website.com`, `www.my-website.com`, `stats.my-website.com`) must point to your VPS IP address.

### 1. Configure Environment

Create the `.env` file at the project root with your production values:

```bash
cat <<EOF > .env
DOMAIN=my-website.com
EMAIL=your-email@example.com
EMAIL_PASS=your_app_password
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=465
EOF
```

### 2. Start Services

Start all services:

```bash
docker compose up -d
```

Caddy will automatically obtain and renew SSL certificates from Let's Encrypt. Your site should be accessible via `https://my-website.com` within a few seconds.

### 3. Configure Analytics

Create the GoatCounter site with your credentials:

```bash
docker exec -it cv_goatcounter goatcounter db create site \
  -vhost=stats.my-website.com \
  -user.email=your@email.com
```

You will be prompted to set a password. The analytics dashboard will be available at `https://stats.my-website.com`.

## 🛡️ VPS Hardening & Maintenance Runbook

Operational best practices applied to ensure high availability and stability on resource-constrained environments (e.g., 1 vCPU, 1 GB RAM, 10 GB SSD).

### 1. Memory Resilience (Swap Space)
Low-memory VPS instances can experience kernel thrashing or Out-Of-Memory (OOM) lockups during bot scans or traffic spikes. A 1 GB swapfile ensures system daemons (`sshd`, `dockerd`) remain responsive:
```bash
sudo fallocate -l 1G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

### 2. Disk Space & Log Retention Policies
To prevent the root partition from filling up on small disks:

* **Systemd Journal Cap:** Enforce a strict 100 MB ceiling on journal logs:
  ```bash
  sudo sed -i 's/^#SystemMaxUse=.*/SystemMaxUse=100M/' /etc/systemd/journald.conf
  sudo journalctl --vacuum-size=100M
  sudo systemctl restart systemd-journald
  ```

* **SSH Auth Failure Logs (`btmp`):** Enforce rotation when reaching 10 MB to prevent brute-force attempts from bloating disk space:
  ```bash
  sudo sed -i '/\/var\/log\/btmp {/a \    maxsize 10M' /etc/logrotate.d/btmp
  ```

* **Docker Image Hygiene:** Orphaned dangling images are automatically purged after each deployment via `docker image prune -f` in the CI/CD workflow.
* **Docker Container Log Rotation:** Containers are configured in `docker-compose.yml` with a `json-file` log driver capped at 10 MB (max 3 files) to avoid unbounded container log growth.

### 3. SSH Security & Anti-Brute-Force (Fail2ban)
* **Perimeter Firewall:** Ingress traffic is strictly dropped at the cloud infrastructure level for all ports except `22` (SSH), `80` (HTTP), and `443` (HTTPS).
* **Key-Only Authentication:** Password authentication is strictly disabled (`PasswordAuthentication no`, SSH keys only).
* **Dynamic Brute-Force Banning:** Fail2ban monitors SSH connection attempts and bans offending IPs via kernel iptables:
```bash
# Install and enable Fail2ban
sudo apt update && sudo apt install -y fail2ban
sudo systemctl enable --now fail2ban

# Inspect jailed IPs
sudo fail2ban-client status sshd
```

### 4. Application & Container Defense-in-Depth
* **Reverse Proxy Ingress Limiting (Caddy):** Rejects any payload over 64 KB targeting `/api/*` at the web server level, preventing memory exhaustion attacks against Python. Enforces strict `Permissions-Policy`.
* **Container Isolation:** Every service enforces `security_opt: [no-new-privileges:true]` to prevent container processes from gaining elevated host privileges.
* **Backend Sanitization (FastAPI):** Strict Pydantic single-line input validation preventing CRLF email header injection, coupled with a 10-second SMTP socket timeout preventing async event loop starvation.

## 🤝 Contributions and Security

I am always open to hearing suggestions for improvements or if you identify any potential security vulnerabilities. Please feel free to open an issue, submit a pull request on the GitHub repository or contact me directly. Your feedback is highly valued!

## 📜 License

This project is licensed under the MIT License.
