# Updating the Panel

This page covers updates within Convoy 6, such as from 6.0.0 to 6.0.1. To move a 5.x panel onto Convoy 6, follow
[Upgrading from v5](/docs/panel/v6/upgrading-from-v5).

## Finding Out About Updates

The panel checks GitHub for new releases once an hour. A newer one shows on the admin dashboard, under
**Admin → Settings**, and as a banner.

## Updating

```bash
convoy upgrade
```

You don't need to check for running jobs first. It:

1. downloads the new release and updates the `convoy` command,
2. stops starting new jobs and lets the queue worker finish the ones it's running,
3. backs up the database to `/opt/convoy/backups`,
4. starts the new release, which applies database changes, and waits for it to report healthy before starting the
   worker and scheduler again.

If the new release doesn't come up healthy, the worker and scheduler stay stopped, so no jobs run against a
half-updated panel. Fix what `convoy logs web` reports, then run `convoy up`.

If you've edited `/opt/convoy/compose.yml`, the update leaves it alone and saves the new release's next to it as
`compose.yml.new`, so you can compare the two.

## Choosing What You Update To

`convoy upgrade` updates to whatever `CONVOY_VERSION` in `/opt/convoy/.env` names:

| `CONVOY_VERSION` | Updates to                                                 |
|------------------|------------------------------------------------------------|
| `6`              | The newest 6.x release.                                    |
| `6.1`            | The newest 6.1.x release.                                  |
| `6.0.1`          | Exactly that release, so `convoy upgrade` changes nothing. |

None of them move a panel to Convoy 7 on its own.

An alpha install names its exact release, so it stays there. To move to the next alpha, name it and update:

```bash
sed -i 's/^CONVOY_VERSION=.*/CONVOY_VERSION=6.0.0-alpha.2/' /opt/convoy/.env
convoy upgrade
```

Once 6.0 is released, set `CONVOY_VERSION=6` to follow 6.x releases from then on.
