# Self-Hosted GitLab CE with Docker Compose

## Abstract

This repository provides a **minimal, production-inspired GitLab Community Edition setup** using **Docker Compose**.  
It’s designed for **data engineers, backend devs, and DevOps beginners** who want:

- A **local / internal GitLab** for code hosting and CI/CD  
- Easy **GitHub / Bitbucket / Git / GitLab project import**  
- Support for **large repos, container registry, and future monitoring**

All configuration is stored in **`.env` files**, **mounted volumes**, and **secrets**, so you can rebuild containers without losing data.

---

## Directory Hierarchy

```text
|—— .env
|—— .env.prod
|—— backup
|—— docker-compose.yml
|—— gitlab
|    |—— config
|    |—— data
|    |—— logs
|—— monitoring
|—— runner
|    |—— config
|—— secrets
|    |—— gitlab_root_password.txt
|    |—— oauth_secret.txt
|    |—— smtp_password.txt
```

### What each folder is for

- **`.env`, `.env.prod`** – Environment variables for local/dev vs. production-like setups  
- **`docker-compose.yml`** – GitLab CE stack (GitLab, registry, runner, etc.)  
- **`gitlab/config`** – GitLab configuration (mapped to `/etc/gitlab`)  
- **`gitlab/data`** – Git repositories, database data, uploads (persistent)  
- **`gitlab/logs`** – Logs from GitLab services  
- **`backup`** – Place to store GitLab backups and dumps  
- **`monitoring`** – Placeholder for Prometheus/Grafana exporters (future use)  
- **`runner/config`** – Config for GitLab Runner (when you register one)  
- **`secrets`** – Sensitive values:
  - `gitlab_root_password.txt` – Root password for the GitLab `root` user  
  - `oauth_secret.txt` – For GitHub/Bitbucket/Git OAuth integrations  
  - `smtp_password.txt` – SMTP password (if you enable email)  

---

## Features

- **Self-hosted GitLab CE** using the official `gitlab/gitlab-ce` Docker image  
- **Local HTTP access only** (HTTPS disabled for now – recommended to put behind a reverse proxy later)  
- Uses **`GITLAB_HOSTNAME`** (e.g., local IP) so others on your LAN can access it  
- **Git push/pull over HTTP and SSH**  
- **Import from:**
  - `github`, `bitbucket`, `gitlab`, `git`, `gitlab_project`, `google_code`, `fogbugz`
- Ready for:
  - **Container Registry**
  - **Large repositories / LFS**
  - Adding **GitLab Runners** for CI/CD
- **Secrets separated** from config in the `secrets/` directory

---

## Install & Dependencies

### 1. Prerequisites

Make sure you have:

- **Docker** (Engine) installed  
- **Docker Compose** plugin or classic `docker-compose`  
- At least:
  - **4 CPU cores**
  - **8 GB RAM**
  - **40+ GB disk** (GitLab is heavy)

On Ubuntu, for example:

```bash
# Check Docker
docker --version

# Check Docker Compose
docker compose version  # or: docker-compose --version
```

---

## Configuration

### 2. Set `GITLAB_HOSTNAME`

You can use your **local IP address** as the GitLab hostname, so other devices in your network can reach it.

Find your local IP:

```bash
ip -4 address
```

Look for something like `192.168.x.x` (not `127.0.0.1`).

Then update your `.env` or `.env.prod` file, for example:

```env
GITLAB_HOSTNAME=192.168.x.x
GITLAB_HTTP_PORT=80
GITLAB_SSH_PORT=2224
GITLAB_EXTERNAL_URL=http://192.168.x.x
```

> 💡 For **local / internal use**, HTTPS is disabled:
> ```rb
> # Disable HTTPS (for now; front with a reverse proxy later)
> ```

You can later put GitLab behind **Nginx / Traefik / Caddy** with HTTPS.

---

### 3. Secrets

Passwords and tokens live in the `secrets/` folder.

- **Root password** for the GitLab `root` user:
  - `secrets/gitlab_root_password.txt`
- **OAuth secrets** for GitHub/Bitbucket/GitLab imports:
  - `secrets/oauth_secret.txt`
- **SMTP password** (optional, for email notifications):
  - `secrets/smtp_password.txt`

Example: view the root password from your host:

```bash
cat secrets/gitlab_root_password.txt
```

Never commit `secrets/` to a public repo.

---

## Installation & Startup

From the project directory (where `docker-compose.yml` exists):

```bash
# For local/dev
docker compose up -d
# or, depending on your Docker version:
# docker-compose up -d
```

Docker will:

- Pull `gitlab/gitlab-ce:latest`
- Create the GitLab container
- Mount volumes from `gitlab/` and `secrets/`

You can check status:

```bash
docker ps
```

You should see something like:

```text
CONTAINER ID   IMAGE                     STATUS                NAMES
abcdef123456   gitlab/gitlab-ce:latest   Up X minutes (healthy)   gitlab
```

The first start may take a few minutes while GitLab compiles assets and migrates the database.

---

## Usage

### 1. Access the GitLab Web UI

Open a browser and go to:

```text
http://<GITLAB_HOSTNAME>
```

For example:

```text
http://192.168.x.x
```

### 2. Login as `root`

- **Username:** `root`  
- **Password:** content of `secrets/gitlab_root_password.txt`

From your host:

```bash
cat secrets/gitlab_root_password.txt
```

Paste that password into the login form.

---

### 3. Import Projects (GitHub, Bitbucket, Git, …)

This stack enables the following import sources in `gitlab.rb`:

```rb
gitlab_rails['import_sources'] = [
  'github', 'bitbucket', 'gitlab', 'google_code',
  'fogbugz', 'git', 'gitlab_project'
]
```

In the GitLab UI:

1. Go to **New Project** → **Import project**  
2. Choose **GitHub**, **Bitbucket**, **GitLab**, or **Git**  
3. Configure OAuth tokens using values from `secrets/oauth_secret.txt` (GitHub / Bitbucket app credentials)  
4. Import repositories directly into your self-hosted GitLab

This is perfect if you want:

- A **mirror** of your GitHub/Bitbucket projects  
- To keep **private backups** of critical repos  
- To migrate off cloud providers later

---

### 4. Use Git with GitLab

From your machine:

```bash
# Clone an existing project
git clone http://192.168.x.x/<group>/<project>.git

# Or add GitLab as a remote
git remote add origin http://192.168.x.x/<group>/<project>.git

# Push your code
git push -u origin main
```

If SSH is enabled and mapped (e.g., port `2224`):

```bash
ssh -p 2224 git@192.168.x.x
```

Then use SSH URLs from GitLab for `git clone` / `git push`.

---

## Backups

All persistent data lives under `gitlab/`:

- `gitlab/config` → `/etc/gitlab`
- `gitlab/data`   → `/var/opt/gitlab`
- `gitlab/logs`   → `/var/log/gitlab`

You can:

- **Snapshot the host folders**  
- Or copy data to the `backup/` directory regularly

Example manual backup of the folders (from host):

```bash
tar czf backup/gitlab-backup-$(date +%F).tar.gz gitlab/
```

---

## GitLab Runner (Optional)

The `runner/` folder is prepared for adding a GitLab Runner:

- `runner/config` will hold `config.toml` after registration.

Example commands (from host, once you add a runner service):

```bash
docker compose run --rm gitlab-runner register
# or docker-compose run --rm gitlab-runner register
```

You’ll be prompted for:

- GitLab URL (use `http://<GITLAB_HOSTNAME>`)
- Registration token (from GitLab UI → Admin → Runners)
- Executor (e.g., `docker`)

---

## Stopping & Restarting

Stop the stack:

```bash
docker compose down
# or: docker-compose down
```

Restart later (data is preserved):

```bash
docker compose up -d
```

---

## Notes & Best Practices

- This setup is intended for **local / internal network use**:
  - HTTPS is **disabled** for simplicity.
  - For internet exposure, put it behind a **reverse proxy** with **TLS**.
- Keep `secrets/` **out of version control**.
- Monitor resources: GitLab can be heavy on **RAM**, **CPU**, and **disk**.
- Use the `monitoring/` directory to add **Prometheus / Grafana** later if you want metrics.

---

## License

This repository is a convenience wrapper around the official **GitLab CE Docker image**  
(`gitlab/gitlab-ce`), which is governed by GitLab’s own licensing terms.  
Your app code and configuration in this repo can use whatever license you choose.
