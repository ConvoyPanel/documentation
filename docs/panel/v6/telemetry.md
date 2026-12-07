# Telemetry

Once a day, the panel sends the Convoy team an anonymous report of counts and version numbers. It tells us how many
panels a change would affect, which Proxmox versions are still in use, and which pages people open. It's on by default,
and you can see exactly what it sends or turn it off.

## What the Report Contains

- **Versions:** the panel, PHP, the database, and each node's Proxmox VE and Anchor.
- **Size:** how many accounts and administrators there are; each node's CPUs, memory, and number of servers; and totals
  such as backups, images, storages, and relays.
- **Features:** which optional features are in use.
- **Page views:** how many times each page was opened, counted by page, never by address or by who opened it.
- **A random installation id**, so each day's report replaces the last instead of counting the panel twice.

## What Is Never Sent

- Names, email addresses, IP addresses, hostnames, or URLs, including the panel's own.
- Your license key, `APP_KEY`, or anything derived from them.
- Anything typed into the panel, such as server names or audit log entries.
- Who did anything. Every count is a total for the whole panel.

The Convoy team stores the country a report came from, not its address.

## Seeing Exactly What Is Sent

Open **Admin → Settings → Telemetry** and choose **View report**. It shows the JSON the next report will send, built by
the same code that sends it. The
[panel's repository](https://github.com/ConvoyPanel/panel/blob/main/docs/telemetry.md) describes every field.

## Turning It Off

Switch it off under **Admin → Settings → Telemetry**. The panel stops sending reports, asks the Convoy team to erase
every report it already sent, and replaces its installation id, so turning it back on later starts fresh.

For a panel that should never report, such as one without internet access, set this in `/opt/convoy/.env` and run
`convoy up`:

```ini
CONVOY_TELEMETRY_ENABLED=false
```

This doesn't contact the Convoy team, so it doesn't erase reports already sent. Use the switch in the admin area for
that.
