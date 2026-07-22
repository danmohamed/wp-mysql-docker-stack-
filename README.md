# WordPress + MySQL Docker Stack

A simple two-container stack: WordPress (app) + MySQL 8.0 (database), connected
over a dedicated bridge network with persistent volumes.

## Structure
- `docker-compose.yml` — service definitions
- `.env.example` — copy to `.env` and fill in real values (never commit `.env`)
- `.gitignore` — keeps `.env` and logs out of git

## 1. Setup

```bash
git clone <your-repo-url>
cd wp-mysql-stack
cp .env.example .env
nano .env
```

## 2. Run it

```bash
docker compose up -d
```

Validate the compose file without starting anything:
```bash
docker compose config
```

Check both containers are healthy:
```bash
docker compose ps
```
You should see `wpms_mysql` as `healthy` and `wpms_app` as `running`.

## 3. Test it

Check logs for errors:
```bash
docker compose logs db
docker compose logs wordpress
```

Confirm MySQL is reachable from WordPress:
```bash
docker compose exec wordpress bash -c "apt-get update -qq && apt-get install -y default-mysql-client -qq"
docker compose exec wordpress mysql -h db -u wp_user -p -e "SHOW DATABASES;"
```

Confirm the site responds:
```bash
curl -I http://localhost:8081
```
Expect `HTTP/1.1 200 OK` (or a redirect to the install page).

Browser test: open `http://localhost:8081` and complete the WordPress install wizard.

## 4. Tear down / reset

```bash
docker compose down          # stop containers, keep data
docker compose down -v       # stop containers AND wipe volumes (fresh start)
```

## Hardening applied
- `DISALLOW_FILE_EDIT` — disables the theme/plugin file editor in the WP dashboard
- `WP_DEBUG` disabled — no debug output exposed
- `.env` is git-ignored — real credentials never committed
- Container names are namespaced (`wpms_*`) to avoid clashing with other local stacks

## 5. Push to GitHub

```bash
git init
git add .
git commit -m "Add WordPress + MySQL docker-compose stack"
git branch -M main
git remote add origin https://github.com/<your-username>/<repo-name>.git
git push -u origin main
```
