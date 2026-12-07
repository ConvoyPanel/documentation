# Adding a Node

Convoy manages each Proxmox host through Anchor, a small agent you install on the host. Anchor creates the Proxmox API
token the panel uses, reports the host's hardware, and carries the browser consoles, so there's no token to paste and
no Coterm to set up.

## Before You Begin

- Proxmox VE 8 or 9, and a root shell on the host.
- The host can reach the panel's address over HTTPS.
- The panel can reach the host on port **2115**. If you run [relays](#consoles-and-relays) of your own, they need it
  too. Browsers never connect to it.

## Installing Anchor on the Host

Run these as root on the Proxmox host. They add Convoy's apt repository, so Anchor updates along with the rest of the
host:

```bash
install -d -m 0755 /etc/apt/keyrings
curl -fsSL https://apt.convoypanel.com/convoy.asc -o /etc/apt/keyrings/convoy.asc
cat >/etc/apt/sources.list.d/convoy.sources <<'EOF'
Types: deb
URIs: https://apt.convoypanel.com
Suites: testing
Components: main
Signed-By: /etc/apt/keyrings/convoy.asc
EOF
apt update
apt install anchor
```

The repository is signed with the key `9904 1AF0 5D59 8C0E FD8C  1734 7011 1B76 57E2 2048`, which
`gpg --show-keys /etc/apt/keyrings/convoy.asc` shows. Anchor is in alpha, so it's only in the `testing` suite.

## Enrolling the Host

In the panel, open **Admin → Nodes** and choose **Add node**. The **Enroll a node** page shows a command under
**Run as root on the Proxmox host**. Copy it, run it on the host, then start Anchor:

```bash
anchor enroll --panel-url https://panel.example.com --token 'anc_enroll_...'
systemctl start anchor
```

The command works once and expires after 15 minutes. Leaving the page and coming back gives you a new one.

Tags such as `fra` or `nvme` are optional. Tags typed on the page are added to the node, and you can change them later
in node settings. The API can place servers on a node by its tags.

When the host enrolls, the page shows the new node, built from the hardware the host reports. The panel checks the
host's certificate against the cluster's own certificate authority, so Proxmox's default certificate works.

## Getting the Node Ready for Servers

1. On the node's **Storages** tab, add a storage for server disks from the ones Proxmox reports.
2. In **Admin → IPAM**, attach the node to an address block group, so new servers get IP addresses.
3. [Install images](/docs/panel/v6/installing-templates), so there's something to build servers from.

Memory overallocation starts at none. Change it in the node's settings if you sell more memory than the host has.

## Consoles and Relays

Browsers don't connect to your nodes. They open consoles through a relay, which keeps node addresses private. The panel
comes with one at `/relay` on its own domain, and it's the default for every node.

To run a relay closer to your nodes, open **Admin → Relays**, add one with its public URL, and run the command the panel
shows on that machine.

## When a Node Shows a Problem

Each node's page has a **Connectivity** card. It checks whether the panel, the node's Anchor, and browsers can reach
each other, and says which connection fails and why. It's also where you change the node's addresses and relay. Anchor
picks up changes within a minute.

On the host, `journalctl -u anchor` shows Anchor's own log.
