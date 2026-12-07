# Running Behind a Reverse Proxy

If nginx, Nginx Proxy Manager, Caddy, Traefik, Cloudflare, or a load balancer already handles HTTPS for your domain,
put the panel behind it instead of letting the panel get its own certificate. You change a few settings in
`/opt/convoy/.env`, so updates keep working.

Your proxy has to talk to the panel over HTTPS, and it has to pass WebSockets through. The panel's port 80 only
redirects to HTTPS, so a proxy that forwards plain HTTP loops until the browser gives up with "too many redirects".
Consoles connect over a WebSocket at `/relay` on the panel's domain, so a proxy that drops WebSockets breaks every
console while the rest of the panel works.

## Configuring the Panel

Add these to `/opt/convoy/.env`, with your panel's hostname in place of `panel.example.com`:

```ini
CONVOY_AUTO_HTTPS=off
CADDY_GLOBAL_OPTIONS="default_sni panel.example.com"
TRUSTED_PROXIES=203.0.113.20
```

- `CONVOY_AUTO_HTTPS=off` stops the panel requesting certificates. It serves a self-signed one that only your proxy
  sees.
- `CADDY_GLOBAL_OPTIONS` lets the panel answer connections that don't name a hostname. nginx, Nginx Proxy Manager, and
  Traefik connect that way, and without this line they answer "502 Bad Gateway". Use the same hostname as
  `APP_DOMAIN`.
- `TRUSTED_PROXIES` is the address your proxy connects from. See [Finding the Proxy's Address](#finding-the-proxys-address).

Leave `APP_DOMAIN` and `APP_URL` set to the hostname your customers use, then apply the changes:

```bash
convoy up
```

### When the Proxy Runs on the Same Machine

Your proxy needs ports 80 and 443, so move the panel to ports only this machine can reach:

```ini
CONVOY_HTTP_PORT=172.17.0.1:8080
CONVOY_HTTPS_PORT=172.17.0.1:8443
```

`172.17.0.1` is Docker's address on the machine (`ip -4 addr show docker0` shows it). A proxy on the machine and one in
a container can both reach it, and nothing outside the machine can. Your proxy then forwards to
`https://172.17.0.1:8443`.

The installer won't run while something else uses port 80 or 443, so stop your proxy while you install.

## Finding the Proxy's Address

The panel only believes the `X-Forwarded-For` header from addresses in `TRUSTED_PROXIES`. If it's wrong, the panel
still works, but the audit log shows your proxy's address for everyone, and rate limits treat all your customers as
one visitor.

- **A proxy on the same machine** reaches the panel through its Docker network's gateway:

  ```bash
  docker network inspect convoy_default --format '{{(index .IPAM.Config 0).Gateway}}'
  ```

- **A proxy on another machine** is that machine's address.
- **Cloudflare** is Cloudflare's address ranges, printed as one line:

  ```bash
  { curl -fsS https://www.cloudflare.com/ips-v4; echo; curl -fsS https://www.cloudflare.com/ips-v6; } | grep . | paste -sd, -
  ```

Separate addresses with commas. Ranges such as `10.0.0.0/8` work. Never use `*`: it lets anyone who reaches the panel
directly choose the address it records.

To check it, run `convoy logs web`, load a page through your proxy, and find `remote_ip` in the newest line. It should
be in `TRUSTED_PROXIES`.

## Configuring Your Proxy

Your proxy has to:

1. forward to the panel's HTTPS port, `https://172.17.0.1:8443` on the same machine or port 443 from anywhere else,
2. pass the visitor's hostname in the `Host` header, because the panel only answers to `APP_DOMAIN`,
3. skip checking the panel's self-signed certificate,
4. pass WebSockets through,
5. send the visitor's address in `X-Forwarded-For`.

### nginx

```nginx
server {
    listen 443 ssl;
    server_name panel.example.com;

    ssl_certificate     /etc/letsencrypt/live/panel.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/panel.example.com/privkey.pem;

    location / {
        proxy_pass https://172.17.0.1:8443;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    server_name panel.example.com;
    return 301 https://$host$request_uri;
}
```

The `Upgrade` and `Connection` lines carry the console WebSockets.

### Nginx Proxy Manager

Add a proxy host:

| Field                 | Value                                                            |
|-----------------------|------------------------------------------------------------------|
| Domain Names          | `panel.example.com`                                              |
| Scheme                | `https`                                                          |
| Forward Hostname / IP | `172.17.0.1`, or the panel's address if it's on another machine  |
| Forward Port          | `8443`, or `443` if the panel is on another machine              |
| Websockets Support    | On                                                               |

On the SSL tab, choose or request a certificate for the domain and turn on Force SSL.

### Caddy

```caddy
panel.example.com {
	reverse_proxy https://172.17.0.1:8443 {
		header_up Host {host}
		transport http {
			tls_insecure_skip_verify
		}
	}
}
```

Keep `header_up Host {host}`. Without it, Caddy sends the panel's address as the hostname and gets an empty page back.
Caddy passes WebSockets through on its own.

### Traefik

With the file provider, using your own entry point and certificate resolver:

```yaml
http:
  routers:
    convoy:
      rule: Host(`panel.example.com`)
      entryPoints: [websecure]
      service: convoy
      tls:
        certResolver: letsencrypt
  services:
    convoy:
      loadBalancer:
        serversTransport: convoy
        servers:
          - url: https://172.17.0.1:8443
  serversTransports:
    convoy:
      insecureSkipVerify: true
```

### Cloudflare

1. Proxy the panel's DNS record, so it shows the orange cloud.
2. Under SSL/TLS, set the encryption mode to **Full**. Flexible connects over plain HTTP, which loops, and Full
   (strict) rejects the panel's self-signed certificate.
3. Leave WebSockets on under Network.
4. Put Cloudflare's ranges in `TRUSTED_PROXIES`, as in [Finding the Proxy's Address](#finding-the-proxys-address).

Cloudflare connects on port 443 of the panel's public address, so leave the panel's ports as they are.

## When Something Goes Wrong

| What you see                                       | What to check                                                                                                 |
|----------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| The page redirects too many times                  | The proxy forwards to port 80 or an `http://` address. On Cloudflare, the mode is Flexible.                   |
| "502 Bad Gateway"                                  | `CADDY_GLOBAL_OPTIONS` is missing or doesn't match `APP_DOMAIN`, or the proxy forwards to the wrong port.     |
| A blank page with no error                         | The proxy doesn't pass the visitor's hostname in `Host`.                                                      |
| The panel works but consoles don't connect         | The proxy doesn't pass WebSockets through.                                                                    |
| The audit log shows the same address for everyone  | `TRUSTED_PROXIES` doesn't contain the `remote_ip` from `convoy logs web`.                                     |
| Links in emails point somewhere customers can't reach | `APP_URL` isn't the address your customers use.                                                            |
