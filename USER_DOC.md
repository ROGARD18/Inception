# User Documentation — Inception

This guide explains how an end user or administrator can operate and verify the Inception web stack.

## 1. Services Provided by the Stack

The stack consists of three isolated Docker containers working together:

- **NGINX** — acts as the single entry point to the infrastructure over HTTPS (port `443` only, using TLSv1.2 or TLSv1.3).
- **WordPress + PHP-FPM** — runs the website and processes PHP requests.
- **MariaDB** — stores all website data (posts, pages, comments, settings, and user accounts).

## 2. Starting and Stopping the Project

Run these commands from the root directory of the repository:

- **Start the stack:**
  ```sh
  make
  ```
  This builds the Docker images (if needed) and starts all services in the background.

- **Stop the stack (keeps all website data):**
  ```sh
  make down
  ```

- **Restart / rebuild the stack:**
  ```sh
  make re
  ```

> **Note:** Avoid running `make fclean` unless you explicitly want to delete all stored website content and database data.

## 3. Accessing the Website and Admin Panel

Make sure the domain `anrogard.42.fr` points to the virtual machine's local IP address (configured in `/etc/hosts`).

- **Website:** `https://anrogard.42.fr`
- **WordPress Admin Panel:** `https://anrogard.42.fr/wp-admin`

Because the SSL certificate is self-signed, your browser may display a security warning on the first visit. You can safely accept/proceed past the warning to view the site.

## 4. Locating and Managing Credentials

All sensitive information is kept out of the codebase and ignored by Git:

- **Passwords and secrets** are stored locally inside the `secrets/` directory at the root of the repository:
  - `secrets/db_root_password.txt` — MariaDB root password.
  - `secrets/db_password.txt` — MariaDB WordPress user password.
  - `secrets/credentials.txt` — WordPress administrator password.
  - `secrets/wp_user_password.txt` — Non-admin WordPress user password.
- **Non-sensitive configuration** (domain name, database name, usernames) is stored in `srcs/.env`.

To update a password or credential, edit the corresponding file in `secrets/` before initializing the stack (for an already-initialized database or WordPress user, update the password inside the WordPress admin panel or via WP-CLI / MariaDB directly).

## 5. Checking That Services Are Running Correctly

From the root of the repository:

1. **Check container status:**
   ```sh
   docker ps
   ```
   You should see `nginx`, `wordpress`, and `mariadb` listed with status `Up`.

2. **Check service logs for errors:**
   ```sh
   docker logs nginx
   docker logs wordpress
   docker logs mariadb
   ```

3. **Verify HTTPS access (port 443):**
   ```sh
   curl -kI [https://anrogard.42.fr](https://anrogard.42.fr)
   ```
   This should return an HTTP response header (e.g., `HTTP/2 200` or `HTTP/1.1 200 OK`).

4. **Verify WordPress and Database:**
   - Log into `https://anrogard.42.fr/wp-admin` with your administrator account.
   - Confirm that the database is reachable from inside the MariaDB container:
     ```sh
     docker exec -it mariadb mariadb -u root -p -e "SHOW DATABASES;"
     ```