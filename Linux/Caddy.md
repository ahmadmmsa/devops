# Caddy

Web server and reverse proxy with **automatic HTTPS**. Point a domain's DNS at the box, name it in the Caddyfile, and Caddy gets and renews the Let's Encrypt cert by itself.

- [Install](#install)
- [Reverse proxy](#reverse-proxy)
- [Odoo behind Caddy](#odoo-behind-caddy)

## Install
```bash
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' \
  | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' \
  | sudo tee /etc/apt/sources.list.d/caddy-stable.list
sudo apt update && sudo apt install -y caddy
```

## Reverse proxy
```bash
sudo nano /etc/caddy/Caddyfile
```
```caddyfile
<domain.com> {
    reverse_proxy localhost:<port> {
        header_up X-Forwarded-Proto https   # tell the backend the client used HTTPS
    }
}
```
```bash
sudo caddy fmt --overwrite /etc/caddy/Caddyfile   # tidy the Caddyfile in place
sudo systemctl reload caddy                       # apply with no downtime
```
> Ports 80 and 443 must be open and the domain's DNS must point at this host, or the automatic cert request fails.

## Odoo behind Caddy
Point `reverse_proxy` at Odoo (`localhost:8069`), then tell Odoo to trust the proxy headers:
```ini
# odoo.conf
proxy_mode = True
```
```bash
docker restart <odoo_container>     # e.g. odoo_event
```
> Without `proxy_mode = True`, Odoo ignores `X-Forwarded-*` and builds `http://` URLs, so you get redirect loops or mixed-content errors.
