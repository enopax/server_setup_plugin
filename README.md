# Server Setup — Claude Code Plugin

A Claude Code plugin for creating and managing git-deployed Docker servers with Caddy reverse proxy. Uses [enopax/server_setup](https://github.com/enopax/server_setup) as the template.

## Install

```shell
/plugin marketplace add enopax/server_setup_plugin
/plugin install server-setup@server-setup
/reload-plugins
```

## Usage

```shell
/server-setup create mysite.com     # Clone template, configure domain
/server-setup init root@1.2.3.4     # Bootstrap server, push config
/server-setup add-app myapp         # Add a Docker app
/server-setup remove-app myapp      # Remove an app
/server-setup update                # Change domain, secrets, keys, etc.
```

## How It Works

The plugin provides the `/server-setup` skill which automates working with deploy repos — git repositories that define a server's entire state.

### Workflow

1. `/server-setup create mysite.com` — clones `enopax/server_setup` template, configures domain
2. Edit `server.env`, `apps.conf`, and app files as needed
3. `/server-setup init root@<ip>` — bootstraps the server and pushes config
4. On every `git push server main` — post-receive hook runs `setup.sh`, server converges

### What `setup.sh` Does

- Installs Docker, Caddy, fail2ban, UFW (if missing)
- Creates deploy user with forced-command SSH
- For each app in `apps.conf`: syncs files, configures Caddy, enables systemd service
- Cleans up removed apps automatically
- Reloads only changed services
- Configures firewall (SSH, HTTP, HTTPS only)

## Template Repository

The template at [enopax/server_setup](https://github.com/enopax/server_setup) contains:

- `server.env` — server-wide config
- `apps.conf` — active app list
- `hello` example app — proves the pipeline works on first push
- `setup.sh` — idempotent server setup
- `deploy.sh` — app-aware deployment script
- `init-server.sh` — server bootstrap

See the [template README](https://github.com/enopax/server_setup#readme) for full documentation.
