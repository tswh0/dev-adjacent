---
title: Protecting Your Caddy Reverse Proxy with CrowdSec
date: 2025-12-19
tags:
  - proxy
  - caddy
  - crowdsec
  - security
slug: caddy-crowdsec
---
[CrowdSec](https://www.crowdsec.net/) is an open-source and crowdsourced security engine that analyzes visitor behavior and blocks malicious actors. In this guide, we'll integrate it with [Caddy Reverse Proxy](https://caddyserver.com/docs/quick-starts/reverse-proxy) to automatically detect and block attacks like web scanners, brute force attempts, etc.

## For this you should have

- A Debian-based system
- Root or sudo access
- DNS entry pointed to your IP
- Docker (optional, for attack simulation)

---

## Step 1: Install Caddy

Install Caddy from the [official stable repository](https://caddyserver.com/docs/install#debian-ubuntu-raspbian):

```bash
sudo apt install -y debian-keyring debian-archive-keyring apt-transport-https curl

curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' | sudo gpg --dearmor -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg

curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' | sudo tee /etc/apt/sources.list.d/caddy-stable.list

sudo chmod o+r /usr/share/keyrings/caddy-stable-archive-keyring.gpg
sudo chmod o+r /etc/apt/sources.list.d/caddy-stable.list

sudo apt update
sudo apt install caddy
```

---

## Step 2: Install CrowdSec

Add CrowdSec's official repository and install it:

```bash
curl -s https://install.crowdsec.net | sudo sh
sudo apt install crowdsec
```

---

## Step 3: Configure CrowdSec for Caddy

Install the Caddy collection (log parser + HTTP detection scenarios) and generate an API key for the bouncer:

```bash
sudo cscli collections install crowdsecurity/caddy
sudo cscli bouncers add caddy
```

**Important:** Copy the API key that's displayed.

---

## Step 4: Add the CrowdSec Bouncer to Caddy

```bash
sudo caddy add-package github.com/hslatman/caddy-crowdsec-bouncer
```

This downloads and replaces the Caddy binary with one that includes the CrowdSec bouncer module.

> **Note:** A future `apt upgrade` will overwrite `/usr/bin/caddy` with the stock binary and drop the module. Either divert it with `dpkg-divert` (and update with `sudo caddy upgrade`) or build with `xcaddy`.

---

## Step 5: Configure Your Caddyfile

Edit your Caddyfile:

```bash
sudo nano /etc/caddy/Caddyfile
```

Replace the contents with:

```text
{
	crowdsec {
		api_key YOUR_CROWDSEC_API_KEY
		api_url http://127.0.0.1:8080/
		ticker_interval 15s
	}
}

(logging) {
	log {
		output file /var/log/caddy/access.log {
			roll_size 10MiB
			roll_keep 5
		}
	}
}

example.com {
	import logging
	route {
		crowdsec
		respond "Hello, World!" 200
	}
}
```

Replace `YOUR_CROWDSEC_API_KEY` with the key from Step 3, and `example.com` with your actual domain for testing. Since the Caddyfile now holds your API key, lock down its permissions:

```bash
sudo chgrp caddy /etc/caddy/Caddyfile && sudo chmod 640 /etc/caddy/Caddyfile
```

---

## Step 6: Configure CrowdSec to Read Caddy Logs

Create a drop-in acquisition file so package upgrades won't touch it:

```bash
sudo nano /etc/crowdsec/acquis.d/caddy.yaml
```

Add:

```yaml
filenames:
  - /var/log/caddy/access.log
labels:
  type: caddy
```

---

## Step 7: Reload both Services

```bash
sudo systemctl reload crowdsec && sudo systemctl restart caddy
```

---

## Verifying the Installation

### Check Caddy Modules

```bash
caddy list-modules | grep crowdsec
```

Expected output:

```text
admin.api.crowdsec
crowdsec
http.handlers.crowdsec
layer4.matchers.crowdsec
```

### Check Bouncer Connection

```bash
sudo cscli bouncers list
```

You should see your bouncer with a recent "Last API Pull" timestamp.

---

## Testing CrowdSec

### Manual Ban Test

Ban your own IP temporarily:

```bash
sudo cscli decisions add -i YOUR_IP --type ban --reason "manual test"
```

Now try visiting your domain—you should be blocked. Remove the ban with:

```bash
sudo cscli decisions delete -i YOUR_IP
```

### Simulate an Attack with [Nikto](https://houdini.secsi.io/tool/nikto)

Run a web vulnerability scanner against your server:

```bash
docker run --rm secsi/nikto -h https://example.com -Tuning 9
```

After a few seconds, check if CrowdSec detected and banned the scanner:

```bash
sudo cscli decisions list
```

You should see output similar to:

```text
│ ID    │ Source   │ Scope:Value     │ Reason                                │ Action │ Country │ AS │ Events │ expiration         │ Alert ID │
│ 15004 │ crowdsec │ Ip:YOUR_IP      │ crowdsecurity/http-crawl-non_statics  │ ban    │         │    │ 44     │ 3h33m34s           │ 5        │
```

---

## Conclusion

Your Caddy server is now protected by CrowdSec! The system will automatically detect and block common attack patterns like:

- Aggressive crawlers
- Vulnerability scanners
- Brute force attempts
- Path traversal attacks

CrowdSec also shares threat intelligence with its community, meaning your server benefits from attacks detected by other users worldwide.

### Useful Commands

| Command                             | Description               |
| ----------------------------------- | ------------------------- |
| `sudo cscli decisions list`         | View active bans          |
| `sudo cscli alerts list`            | View recent alerts        |
| `sudo cscli decisions delete -i IP` | Unban an IP               |
| `sudo cscli metrics`                | View detection statistics |