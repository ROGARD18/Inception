*This project has been created as part of the 42 curriculum by anrogard.*

# Inception

## Description

**Inception** is a system administration project that builds a small, multi-container web infrastructure using **Docker** and **Docker Compose** inside a dedicated virtual machine.

The stack runs three isolated services, each built from its own custom `Dockerfile` (based on the penultimate stable release of Alpine Linux, with no ready-made application images from Docker Hub and no `:latest` tag):

- **NGINX** — acts as the sole entrypoint to the infrastructure over HTTPS (port `443` only) using TLSv1.2 or TLSv1.3.
- **WordPress + PHP-FPM** — serves the WordPress application without embedding NGINX.
- **MariaDB** — manages the relational database storing WordPress content and users without embedding NGINX.

Containers communicate over a dedicated Docker bridge network, restart automatically on crash, store persistent data in Docker named volumes mapped to `/home/anrogard/data`, and rely on environment variables (`.env`) and Docker secrets for configuration and credentials.

---

## Project Description

### Docker Usage and Sources

The repository separates orchestration, service configurations, secrets, and documentation:

- `Makefile` — root entrypoint used to build, start, stop, and clean the entire stack via `srcs/docker-compose.yml`.
- `srcs/docker-compose.yml` — defines the services, custom build contexts, bridge network, named volumes, restart policies, environment variables, and secrets.
- `srcs/.env` — stores non-sensitive environment variables (e.g., domain name, database name, usernames; ignored by Git).
- `secrets/` — stores local secret files (`credentials.txt`, `wp_user_password.txt`, `db_password.txt`, `db_root_password.txt`; ignored by Git).
- `srcs/requirements/mariadb/` — `Dockerfile`, `conf/mariadb-server.cnf`, and `tools/mariadb.sh`.
- `srcs/requirements/wordpress/` — `Dockerfile`, `conf/www.conf`, and `tools/wordpress.sh`.
- `srcs/requirements/nginx/` — `Dockerfile` and `conf/nginx.conf`.
- `USER_DOC.md` and `DEV_DOC.md` — operational guides for end users/administrators and developers.

### Main Design Choices

- **Alpine Linux base image** — chosen for its minimal footprint and fast build times, pinned to an explicit penultimate stable tag (never `:latest`).
- **Proper PID 1 handling** — `nginx` runs directly in the foreground (`nginx -g "daemon off;"`), and the `mariadb.sh` and `wordpress.sh` entrypoints hand PID 1 directly to `mariadbd` and `php-fpm84` via `exec` so signals like `SIGTERM` are handled cleanly, with no infinite loop hacks (`tail -f`, `sleep infinity`, `while true`, `bash`).
- **Idempotent initialization** — setup scripts only initialize the database or WordPress installation if persistent data does not already exist, preserving state across restarts.
- **Least privilege & security** — only port `443` is exposed to the host (via NGINX), MariaDB listens internally on port `3306` (`bind-address = 0.0.0.0`), no passwords are written to Dockerfiles or committed to Git, and sensitive values are passed via Docker secrets (`/run/secrets/...`).

### Key Comparisons

| Topic | Option A | Option B | Choice in Inception |
| :--- | :--- | :--- | :--- |
| **Virtual Machines vs Docker** | **VMs** virtualize a full OS with its own kernel, providing strong isolation at the cost of heavy RAM/disk usage and slower boot times. | **Docker** shares the host kernel and isolates processes into lightweight containers that start nearly instantly and run consistently across environments. | Docker runs inside a VM to combine VM isolation with lightweight service orchestration. |
| **Secrets vs Environment Variables** | **Docker Secrets** are mounted as read-only in-memory files under `/run/secrets/`, reducing accidental exposure via logs or `docker inspect`. | **Environment Variables** (`.env`) are easy to pass for config values, but they are visible in container metadata (`docker inspect`) and inherited by child processes. | `.env` for non-sensitive settings; Docker secrets for passwords and credentials. |
| **Docker Network vs Host Network** | **Docker Network** (bridge) creates an isolated private network where containers resolve each other by service name via Docker's internal DNS without exposing internal ports. | **Host Network** shares the host's network stack directly, removing network isolation and exposing ports straight on the host machine. | Dedicated Docker bridge network; `network: host` and `links:` are forbidden. |
| **Docker Volumes vs Bind Mounts** | **Docker Named Volumes** are managed by Docker (metadata, lifecycle, permissions) and are cleaner and safer to share/back up across container rebuilds. | **Bind Mounts** map an arbitrary host path directly into a container, tightly coupling the container to the host filesystem layout and permissions. | Named volumes configured with local driver options pointing to `/home/anrogard/data`. |

---

## Instructions

### Prerequisites

- A Linux virtual machine
- `docker`, `docker compose` (v2), and `make`
- Permissions to edit `/etc/hosts` and create directories in `/home/anrogard/data`

### Setup

1. **Map the local domain** by adding the following line to `/etc/hosts`:
   ```text
   127.0.0.1 anrogard.42.fr
   ```
2. **Prepare the local environment file** at `srcs/.env` with your non-sensitive variables (`SQL_DATABASE`, `SQL_USER`, domain name, and WordPress site/account variables such as `WP_ADMIN_USER`, matching the variables read by `mariadb.sh` and `wordpress.sh` — ensuring the administrator username does not contain `admin`, `Admin`, or `administrator`).
3. **Create the local secrets** inside `secrets/` (make sure `secrets/` and `srcs/.env` are listed in `.gitignore`):
   - `secrets/db_root_password.txt`
   - `secrets/db_password.txt`
   - `secrets/credentials.txt` (WordPress administrator password)
   - `secrets/wp_user_password.txt` (non-admin WordPress user password)
4. **Ensure data directories exist** on the host (if not already created by your `Makefile`):
   ```sh
   mkdir -p /home/anrogard/data/mariadb /home/anrogard/data/wordpress
   ```

### Build and Run

From the root of the repository:

```sh
make          # Build images and start all containers in detached mode
make down     # Stop and remove containers and the network (preserves data)
make clean    # Stop containers and remove unused images/cache
make fclean   # Full cleanup including volumes and persistent data
make re       # Rebuild and restart the entire stack
```

Once running, access the site at:

- **Website:** `https://anrogard.42.fr`
- **Admin panel:** `https://anrogard.42.fr/wp-admin`

For detailed usage, troubleshooting, and development workflows, see `USER_DOC.md` and `DEV_DOC.md`.

---

## Resources

### Documentation & References

- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [NGINX Documentation](https://nginx.org/en/docs/)
- [MariaDB Documentation](https://mariadb.com/docs)
- [PHP Documentation](https://www.php.net/docs.php)
- [WordPress Developer Resources](https://developer.wordpress.org/)
- [WP-CLI](https://wp-cli.org/)
- [Alpine Linux](https://alpinelinux.org/)

### Use of AI

AI tools (Gemini) were used during this project to:

- Clarify the Inception subject requirements and defense expectations.
- Explain core infrastructure concepts (MariaDB, Docker vs VMs, Docker Compose, PID 1, named volumes vs bind mounts, secrets vs environment variables).
- Review and debug Dockerfiles, `docker-compose.yml`, configuration files (`mariadb-server.cnf`), and entrypoint scripts (including missing PHP extensions for WP-CLI and `mariadb.sh` initialization).
- Suggest verification commands for testing TLS, container startup, permissions, networking, and persistence.
- Help structure and review this documentation (`README.md`, `USER_DOC.md`, `DEV_DOC.md`).

All generated suggestions, commands, and documentation were reviewed, tested, and adjusted manually before being kept in the repository.