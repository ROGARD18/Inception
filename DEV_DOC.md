# Developer Documentation — Inception

This guide explains how to set up, build, manage, and debug the Inception infrastructure from scratch.

## 1. Environment Setup from Scratch

### Prerequisites

- A Linux virtual machine
- `docker` and `docker compose` (v2 plugin)
- `make`
- Permissions to edit `/etc/hosts` and create directories under `/home/anrogard/data`

### Host & Configuration Setup

1. **Configure local domain resolution:**
   Add the following entry to `/etc/hosts`:
   ```text
   127.0.0.1 anrogard.42.fr
   ```

2. **Create persistent data directories on the host:**
   ```sh
   mkdir -p /home/anrogard/data/mariadb /home/anrogard/data/wordpress
   ```

3. **Create `srcs/.env`:**
   Define the non-sensitive environment variables required by `srcs/docker-compose.yml`, `mariadb.sh`, and `wordpress.sh` (`SQL_DATABASE`, `SQL_USER`, domain name, WordPress site title, and WordPress user/admin names and emails — ensuring the admin username does not contain `admin`, `Admin`, or `administrator`).

4. **Create local secret files in `secrets/`:**
   Create the following files (ensure `secrets/` and `srcs/.env` are listed in `.gitignore`):
   - `secrets/db_root_password.txt`
   - `secrets/db_password.txt`
   - `secrets/credentials.txt` (WordPress administrator password)
   - `secrets/wp_user_password.txt` (non-admin WordPress user password)

## 2. Building and Launching the Project

The root `Makefile` wraps `docker compose -f srcs/docker-compose.yml` to manage the entire stack:

```sh
make          # Create host data directories, build images, and start containers
make down     # Stop and remove containers and the Docker network (keeps data)
make clean    # Stop containers and remove unused images/build cache
make fclean   # Full cleanup, including Docker volumes and persistent data
make re       # Rebuild images and restart the stack from scratch
```

Directly with Docker Compose:

```sh
docker compose -f srcs/docker-compose.yml up -d --build
docker compose -f srcs/docker-compose.yml down
docker compose -f srcs/docker-compose.yml down -v   # Also removes named volumes
```

## 3. Useful Commands for Managing Containers and Volumes

### Containers & Logs
```sh
docker ps -a                          # List all containers and their status
docker logs -f <service>              # Follow live logs (nginx, wordpress, mariadb)
docker exec -it <service> sh          # Open a shell inside a running container
docker exec <service> ps              # Verify the main daemon is running as PID 1
docker restart <service>              # Restart a single container
```

### Network & Inspection
```sh
docker network ls                     # List Docker networks
docker network inspect <network_name> # Inspect containers attached to the network
docker inspect <service>              # Inspect container env, mounts, and restart policy
```

### Volumes
```sh
docker volume ls                      # List named volumes
docker volume inspect <volume_name>   # Inspect volume driver options and mountpoint
```

### Database Checks
```sh
docker exec -it mariadb mariadb -u root -p -e "SHOW DATABASES; SELECT user, host FROM mysql.user;"
```

## 4. Data Storage and Persistence

All persistent data uses **Docker named volumes** (not bind mounts) configured with local driver options so that data resides on the host inside `/home/anrogard/data`:

- **MariaDB volume** → mounted at `/var/lib/mysql` inside the `mariadb` container, stored at `/home/anrogard/data/mariadb` on the host.
- **WordPress volume** → mounted at `/var/www/wordpress` inside the `wordpress` and `nginx` containers, stored at `/home/anrogard/data/wordpress` on the host.

### How Persistence Works

- Stopping or removing containers (`make down`, `docker compose down`, or `docker rm -f`) does **not** delete the named volumes or the files in `/home/anrogard/data`.
- Both `mariadb.sh` and `wordpress.sh` are **idempotent**: they only initialize the database or WordPress files if the volume is empty. On subsequent restarts, existing data is preserved and reused.
- To reset the data completely, remove the volumes and host directories (e.g., `make fclean` or `docker compose -f srcs/docker-compose.yml down -v`).