# Getting Help

When something goes wrong, the answer is almost always in the logs. This page shows where to look, and how to send the
logs to the Convoy team.

## Finding the Problem

Start with the containers:

```bash
convoy ps
```

All six should be running. Then look at the part that isn't working:

| Symptom                                          | Look at                                                     |
|--------------------------------------------------|-------------------------------------------------------------|
| The panel won't load, or shows an error page     | `convoy logs web`                                           |
| Actions on servers never finish                  | `convoy horizon`, then `convoy logs worker`                 |
| Node statuses are stale                          | `convoy logs scheduler`                                     |
| Certificate warnings, or HTTPS doesn't work      | `convoy logs web`, which includes the certificate requests  |
| A console won't open, or a node shows a problem  | The node's **Connectivity** card, then `journalctl -u anchor` on the host |

## Sending Logs to the Convoy Team

```bash
convoy support
```

It collects each container's status and its last 48 hours of logs, details about the host, the panel's own checks, and
your settings from `/opt/convoy/.env`. Every password, key, and token is removed on the host before anything leaves it.

It saves everything to `/opt/convoy/backups/support`, shows you what it collected, and asks who may open it:

```
Who can open these logs?
  staff     the Convoy team only (default)
  password  anyone with the link and a password you choose
  public    anyone with the link
```

Press Enter to keep it to the Convoy team. If you choose `password` or `public`, keep in mind what's left in: your
panel's address, your nodes' addresses, the IP addresses of people who used the panel, and occasionally a customer's
email address.

It asks once more before uploading, then prints two links:

- **A link to share**, such as `https://convoypanel.com/support/CVY-7K3M-Q2XP`. Paste it in
  [Discord](https://discord.convoypanel.com) or your GitHub issue.
- **A private manage link.** Keep it to yourself: it changes who can open the logs, or deletes them.

Uploads are deleted after 30 days.

### Other Options

```bash
convoy support --no-upload                        # collect and save, but don't upload
convoy support --since 7d                         # cover the last week instead of 48 hours
convoy support visibility CVY-7K3M-Q2XP staff     # change who can open an upload
convoy support delete CVY-7K3M-Q2XP               # delete an upload now
```
