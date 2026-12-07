# Getting Started

> [!WARNING] Alpha
> Convoy 6 is in alpha. Use it for test installs and to rehearse your upgrade, and keep production panels on
> [Convoy 5](/docs/panel/v5/getting-started) until 6.0 is released.

Convoy 6 is the rewritten panel. It runs from a container image, and one command installs it. Proxmox hosts join it
through [Anchor](/docs/panel/v6/adding-a-node), an agent that also carries the browser consoles, so there's no Coterm to
set up.

If you already run Convoy 5, follow [Upgrading from v5](/docs/panel/v6/upgrading-from-v5) instead of installing from
scratch.

Install the panel on a server or VM that runs nothing else. It needs ports 80 and 443 for itself.

## Compatibility

| Operating System                   | Supported | Notes                                                                                     |
|------------------------------------|:---------:|-------------------------------------------------------------------------------------------|
| Debian 12 and 13                   |    ✅     |                                                                                           |
| Ubuntu 22.04 and 24.04             |    ✅     |                                                                                           |
| AlmaLinux and Rocky Linux 9 and 10 |    ✅     |                                                                                           |
| Proxmox VE                         |    ❌     | Proxmox's networking interferes with Docker's. Install the panel in a virtual machine instead. |

Nodes run Proxmox VE 8 or 9.

The host needs 2 CPU cores (`x86_64` or `arm64`), 2 GiB of memory (4 GiB is recommended), and 20 GiB of disk.

## Installing the Panel

Run the installer as root:

```bash
curl -fsSL https://install.convoypanel.com/6 | sudo bash -s -- --version 6.0.0-alpha.1
```

It asks for the hostname your customers will reach the panel on, such as `panel.example.com`, and an email address for
the first administrator. Then it installs Docker if it's missing, writes the install to `/opt/convoy`, installs the
`convoy` command, starts the panel, and prints its address with a temporary password:

```
Convoy is installed.

  URL        https://panel.example.com
  Email      you@example.com
  Password   Kd8vQ2mXbR!t7LwPz3Na
```

Sign in and change that password. It isn't stored anywhere else.

To install without any questions, for example from a provisioning script, pass the answers up front:

```bash
curl -fsSL https://install.convoypanel.com/6 | sudo bash -s -- --version 6.0.0-alpha.1 \
  --domain panel.example.com --email you@example.com --yes
```

`--version` is saved, so updating never moves you past it. While Convoy 6 is in alpha, an exact release such as
`6.0.0-alpha.1` is the only way in. [Updating the Panel](/docs/panel/v6/updating-the-panel) explains how to change it.

## Securing the Panel with HTTPS

If the hostname you gave the installer is a domain that points at the host, the panel gets a certificate from Let's
Encrypt and renews it by itself. This needs ports 80 and 443 reachable from the internet, so turn off Cloudflare or any
other proxy in front of the domain until the first certificate is issued.

If you gave it an IP address, the panel uses a self-signed certificate, and browsers warn on the first visit. To fix it,
point a domain at the host and set it as described in [Changing Settings](#changing-settings).

If nginx, Cloudflare, or a load balancer already handles HTTPS for the domain, follow
[Running Behind a Reverse Proxy](/docs/panel/v6/running-behind-a-reverse-proxy).

## Changing Settings

Every setting lives in `/opt/convoy/.env`. After editing it, apply the change:

```bash
convoy up
```

`convoy restart` isn't enough, because a restarted container keeps the settings it started with.

To move the panel to another hostname, change `APP_DOMAIN` (the bare hostname) and `APP_URL` (the same hostname with
`https://`), then run `convoy up`.

## Managing the Panel

```
convoy ps                    status of every container
convoy logs web              follow the panel's logs
convoy upgrade               back up, update, restart, and check the panel
convoy backup                save a copy of the database to /opt/convoy/backups
convoy artisan <command>     run an Artisan command
convoy shell                 open a shell in the panel's container
convoy horizon               check the queue worker
convoy support               send logs to the Convoy team
```

`convoy` wraps Docker Compose, so `cd /opt/convoy` and `docker compose` work too.

## Backing Up the Database

`convoy upgrade` backs up the database before every update, but nothing backs it up on a schedule. To keep a nightly
copy, add this to root's crontab:

```
0 3 * * * /usr/local/bin/convoy backup >/dev/null
```

Copy the backups off the host, along with `/opt/convoy/.env`. Its `APP_KEY` decrypts the node credentials and
two-factor secrets in the database, and a backup without it can't restore them.

## What Is Running

Six containers, defined in `/opt/convoy/compose.yml`:

| Container   | What it does                                                                                    |
|-------------|-------------------------------------------------------------------------------------------------|
| `web`       | Serves the panel and handles HTTPS.                                                             |
| `worker`    | Runs queued jobs. Every action on Proxmox goes through it.                                      |
| `scheduler` | Runs timed jobs, such as checking every node each minute.                                       |
| `relay`     | Carries browser consoles to your nodes, at `/relay` on the panel's domain.                      |
| `postgres`  | The database.                                                                                   |
| `redis`     | The queue, cache, and sessions.                                                                 |

To use your own database or Redis, point the `DB_` and `REDIS_` settings in `.env` at your servers, then remove the
`postgres` and `redis` services from `compose.yml`, with the `depends_on` blocks and `volumes` entries that mention
them. Apply it with `cd /opt/convoy && docker compose up -d --remove-orphans`. `convoy backup` only covers the bundled
database.

If the panel won't start, `convoy logs web` says why. The usual causes are a missing `APP_KEY`, an `APP_URL` still set
to `localhost`, or a certificate that can't be issued because port 80 isn't reachable.
