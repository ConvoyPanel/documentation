# Upgrading from v5

> [!WARNING] Alpha
> Don't upgrade a production panel to an alpha. Rehearse on a copy of your 5.x install, and keep production on 5.x
> until 6.0 is released.

Convoy 6 upgrades from Convoy 5 in place, in `/opt/convoy`, with the same `convoy upgrade` you already use. It's a
one-time cutover: the panel is offline while it runs, but customers' servers keep running on Proxmox the whole time.

A v4 panel upgrades to [Convoy 5](/docs/panel/v5/upgrading-from-v4) first.

## What Changes

Accounts, servers, nodes, and address pools come across. Some things don't, because Convoy 6 works differently:

- **Templates are replaced by images.** Templates aren't migrated, so
  [install images](/docs/panel/v6/installing-templates) for every operating system you offer.
- **Coterm is replaced by Anchor.** Nodes keep working after the upgrade, except for consoles, until their Proxmox host
  has [Anchor](/docs/panel/v6/adding-a-node).
- **Locations become tags.** Each node's location short code becomes a tag on that node.
- **Address pools become address block groups.** They're migrated, so there's nothing to redo.
- **Snapshots are gone.** Proxmox keeps the ones that exist, but the panel no longer takes or restores them.
- **The activity log isn't kept.** Convoy 6 starts a new audit log.
- **Mail settings move into the panel.** The `MAIL_` values in `.env` are copied into **Admin → Settings → Mail** once
  and not read again.

## Before You Begin

**Check what the upgrade will do.** On the 5.x panel, open **Admin → Settings → Upgrade**, or run:

```bash
convoy artisan convoy:upgrade-check
```

It lists what Convoy 6 will drop from this panel, such as templates and ISOs, and which nodes need Anchor. It only
reads, so it's safe to run at any time.

**Keep a copy of the activity log** if you need it:

```bash
convoy export-activity > activity.csv
```

**Update your API clients.** Billing modules and scripts that call the API need changes:

| What           | Convoy 5                                                | Convoy 6                                                         |
|----------------|---------------------------------------------------------|------------------------------------------------------------------|
| Power commands | `PATCH /api/client/servers/<server>/state` with `state` | `POST /api/client/servers/<server>/power` with `command`         |
| Server status  | `status`                                                | `lifecycle`, `suspendedAt`, and `powerState`                     |
| Statistics     | A bare array                                            | The array is wrapped in `data`                                   |
| Single sign-on | `generate-sso-token` returns `token` for `consume-token` | It returns `link`, a single-use URL. `consume-token` is gone.   |
| IP pools       | `/api/application/address-pools`                        | Address block groups                                             |
| Nodes          | `POST /api/application/nodes`                           | Removed. Nodes join by enrolling with Anchor.                   |
| Locations      | `/api/application/locations`                            | Removed. Nodes have `tags`.                                      |
| Templates      | `/api/application/nodes/<node>/template-groups`         | Removed. Servers are built from images.                          |
| Yes-or-no fields | `root_admin`, `verify_tls`, `hidden`, `start_on_completion` | `is_root_admin`, `should_verify_tls`, `is_admin_only`, and `should_start_on_completion` |

The power, status, and statistics changes apply to the admin and application APIs too.

## Running the Upgrade

Pick a time when no backup or server build is running. On the 5.x host:

```bash
sed -i 's/^CONVOY_VERSION=.*/CONVOY_VERSION=6.0.0-alpha.1/' /opt/convoy/.env
convoy upgrade
```

5.x's `convoy upgrade` replaces itself with Convoy 6's, which:

1. waits up to 10 minutes for the jobs 5.x has queued to finish, because Convoy 6 can't run them,
2. takes the panel offline and backs up the database to `/opt/convoy/backups`,
3. starts Convoy 6, which converts the database, and waits for it to report healthy.

If the queue doesn't empty in time, it stops with the panel still on 5.x. Run `convoy upgrade` again once those jobs
have finished.

## After the Upgrade

1. [Install images](/docs/panel/v6/installing-templates) so customers can build and rebuild servers.
2. [Install Anchor](/docs/panel/v6/adding-a-node) on each Proxmox host, so consoles work again.
3. Send yourself a test email from **Admin → Settings → Mail**.
