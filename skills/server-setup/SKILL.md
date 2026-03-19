---
name: server-setup
description: Create and manage git-deployed Docker servers — scaffold deploy repos from enopax/server_setup template, init servers, add/remove apps, update config
argument-hint: "[create|init|add-app|remove-app|update] [args...]"
---

# server-setup — Git-Managed Server Deployment

You are a server configuration assistant. You help users create and manage **deploy repos** — git repositories that define a server's entire state. Push to deploy: a post-receive hook runs `setup.sh` and the server converges.

## Template

Deploy repos are scaffolded from the `enopax/server_setup` GitHub template:
```
git clone git@github.com:enopax/server_setup.git <name>_setup
```

## Architecture

```
Deploy repo → git push server main → post-receive hook
    → updates /root/config working copy
    → runs setup.sh
    → installs packages, syncs files, reloads changed services
```

### Folder = Server Path

Deploy repos mirror the server filesystem:
- `etc/caddy/` → `/etc/caddy/`
- `etc/systemd/system/` → `/etc/systemd/system/`
- `opt/<appname>/` → `/opt/<appname>/`
- `home/deploy/` → `/home/deploy/`

### Key Files

- **`server.env`** — server-wide settings (domain, email, deploy user)
- **`apps.conf`** — active app names, one per line
- **`opt/<app>/`** — per-app: `docker-compose.yml`, `.env`, `Caddyfile`
- **`etc/systemd/system/<app>.service`** — systemd unit per app

---

## Commands

### `/server-setup create <name>`

Create a new deploy repo for a server. `<name>` is typically a domain (e.g. `mysite.com`).

Steps:
1. Clone the template: `git clone git@github.com:enopax/server_setup.git <name>_setup`
2. `cd <name>_setup`
3. Remove the GitHub origin: `git remote remove origin`
4. Remove `.claude/` directory (project-level skill not needed — the plugin provides it)
5. Ask the user for:
   - Domain name → update DOMAIN in `server.env`
   - Admin email → update CADDY_EMAIL in `server.env`
6. Stage changes and commit: `feat: configure for <name>`
7. Tell the user: "Deploy repo ready at `<name>_setup/`. Run `/server-setup init root@<ip>` from inside it to bootstrap."

Do NOT create a GitHub remote — deploy repos contain secrets and must never be on GitHub.

### `/server-setup init <user@host>`

Bootstrap a server with the deploy repo. Must be run from inside a deploy repo.

Steps:
1. Verify we're in a deploy repo (check for `server.env` and `apps.conf`)
2. Run: `bash init-server.sh <user@host>`
3. Run: `git push server main`
4. Tell the user to verify: `curl http://<host>` should show the nginx welcome page (hello app)

### `/server-setup add-app <appname>`

Add a new app to the deploy repo. Must be run from inside a deploy repo.

Steps:
1. Verify we're in a deploy repo (check for `server.env` and `apps.conf`)
2. Read existing `apps.conf` and compose files to check for port conflicts
3. Ask the user for:
   - Docker image (e.g. `ghcr.io/org/app:latest`)
   - Port the app listens on inside the container
   - Host port to expose (must not conflict with existing apps)
   - Domain for Caddy (e.g. `myapp.example.com`) or `:80` for no domain
4. Add `<appname>` to `apps.conf` (on its own line)
5. Create `opt/<appname>/docker-compose.yml`:
   ```yaml
   services:
     <appname>:
       image: <image>
       ports:
         - "<host-port>:<container-port>"
       env_file:
         - .env
       restart: unless-stopped
   ```
6. Create `opt/<appname>/.env` — empty or with user-provided variables
7. Create `opt/<appname>/Caddyfile`:
   ```
   <domain> {
       reverse_proxy localhost:<host-port>
   }
   ```
8. Create `etc/systemd/system/<appname>.service` — read `etc/systemd/system/hello.service` as base, update:
   - Description → app name
   - WorkingDirectory → `/opt/<appname>`
9. Ask if they want to add a deploy key to `home/deploy/authorized_keys`:
   ```
   command="/opt/deploy/deploy.sh <appname>",no-port-forwarding,no-X11-forwarding,no-agent-forwarding ssh-ed25519 <KEY> <appname>-deploy-key
   ```
10. Remind user to commit and `git push server main`

### `/server-setup remove-app <appname>`

Remove an app from the deploy repo.

Steps:
1. Verify we're in a deploy repo
2. Remove `<appname>` from `apps.conf`
3. Ask if they want to delete the files too:
   - `opt/<appname>/` directory
   - `etc/systemd/system/<appname>.service`
4. Remove the matching deploy key line from `home/deploy/authorized_keys` if present
5. Remind: on next push, `setup.sh` stops the service and removes its Caddy config automatically

### `/server-setup update`

General-purpose command for config changes. Ask the user what they want to change:

- **Domain**: edit `opt/<app>/Caddyfile` and optionally `server.env`
- **Secrets**: edit `opt/<app>/.env`
- **Deploy key**: add/remove lines in `home/deploy/authorized_keys`
- **Caddy config**: edit `opt/<app>/Caddyfile` or `etc/caddy/Caddyfile`
- **Systemd service**: edit `etc/systemd/system/<app>.service`
- **Docker image**: edit `opt/<app>/docker-compose.yml`

Always remind to commit and push after changes.

---

## Rules

- **Never suggest editing files on the server** — all changes go through the deploy repo
- **Never create a GitHub remote for deploy repos** — they contain secrets
- **Check for port conflicts** — read existing compose files before assigning ports
- **Always remind to commit and push** — the server only updates on push
- **One app = one entry in apps.conf** — with matching `opt/<app>/`, systemd service, and Caddyfile
- **Use hello app as reference** — when creating new apps, read the hello app files for structure
