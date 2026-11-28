---
title: How to Build a Bulletproof Torrent Setup - with a VPS, OpenVPN and qBittorrent
date: 2025-10-29
tags:
  - networking
  - docker
  - torrent
slug: torrent-vps
---
## Why You Need This

If you live in Germany, the UK, or other countries with aggressive copyright enforcement, torrenting without protection is a fast track to expensive legal notices. Commercial VPNs often lack port forwarding, share exit nodes with thousands of users, and can leak your IP when they disconnect.

The solution? Roll your own VPN on a VPS in a privacy-friendly jurisdiction. You get full control, dedicated IP, proper port forwarding, and a reliable kill switch.

## Prerequisites

- A VPS in a copyright-relaxed country (e.g. Romania, Bosnia, Bulgaria, Poland). **Do your own research!**
- When possible choose one with KVM virtualization, not OpenVZ
- Basic Linux command line knowledge
- A home server with Docker installed

## Part 1: VPS Setup with OpenVPN

### Why OpenVPN?

While WireGuard is faster, OpenVPN works on any VPS type, including budget providers with restricted kernels. For torrenting I think the performance difference is negligible.

### Installation

SSH into your VPS and run the [automated installer](https://github.com/Nyr/openvpn-install):

```bash
wget https://raw.githubusercontent.com/Nyr/openvpn-install/master/openvpn-install.sh -O openvpn-install.sh
chmod +x openvpn-install.sh
./openvpn-install.sh
```

The script will:

- Install and configure OpenVPN server
- Generate certificates and keys
- Set up firewall rules and routing
- Create a client configuration file

Download or copy the generated `.ovpn` file to your home server.

## Part 2: Docker Setup at Home

### The Docker Compose Configuration

Create `compose.yaml` using [Gluetun](https://github.com/qdm12/gluetun) as the VPN client (actively maintained, OpenVPN 2.6, built-in kill switch firewall):

```yaml
services:
  gluetun:
    image: qmcgaw/gluetun
    container_name: gluetun
    cap_add:
      - NET_ADMIN
    devices:
      - /dev/net/tun:/dev/net/tun
    volumes:
      - ./vpn.ovpn:/gluetun/custom.conf:ro  # Location of the copied ovpn file
    environment:
      - VPN_SERVICE_PROVIDER=custom
      - VPN_TYPE=openvpn
      - OPENVPN_CUSTOM_CONFIG=/gluetun/custom.conf
      - FIREWALL_VPN_INPUT_PORTS=51413      # BitTorrent port (through VPN tunnel)
    ports:
      - 8080:8080                           # qBittorrent WebUI (LAN only)
    restart: unless-stopped

  qbittorrent:
    image: lscr.io/linuxserver/qbittorrent:latest
    container_name: qbittorrent
    network_mode: "service:gluetun"
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Europe/Berlin
      - WEBUI_PORT=8080
      - TORRENTING_PORT=51413
    volumes:
      - ./qbittorrent/config:/config
      - ./downloads:/downloads
    depends_on:
      gluetun:
        condition: service_healthy
    restart: unless-stopped
```

> **Note on ports:** Don't publish the BitTorrent port under `ports:` on your home host — incoming peer traffic arrives through the VPN tunnel (`FIREWALL_VPN_INPUT_PORTS`), not your LAN. Using a high port like `51413` avoids `6881`, which many trackers block.

### Understanding the Kill Switch

`network_mode: "service:gluetun"` shares Gluetun's network namespace with qBittorrent, and Gluetun's built-in firewall drops any traffic that doesn't go through the VPN tunnel:

- qBittorrent can only access the internet through the VPN
- If the VPN drops, Gluetun's firewall blocks all outbound traffic
- No traffic can leak to your home IP

For a second layer of protection, bind qBittorrent to `tun0` under **Options → Advanced → Network interface** in the WebUI.

### Start the Stack

```bash
docker compose up -d
```

Access qBittorrent at `http://[Home-Server-IP]:8080`.

The initial temporary password is printed in the logs on first startup:

```bash
docker logs qbittorrent
```

## Part 3: Verification

### Check IP Leakage

```bash
# Your actual home IP
curl ifconfig.me

# qBittorrent's IP (should show VPS IP)
docker exec qbittorrent curl ifconfig.me
```

These should be different. If they match, troubleshoot before downloading anything.

### Test the Kill Switch

On your VPS, stop OpenVPN:

```bash
systemctl stop openvpn-server@server
```

From home, test connectivity:

```bash
docker exec qbittorrent curl --max-time 5 ifconfig.me
```

This should time out or fail. If it shows your home IP, the kill switch isn't working properly.

Restart OpenVPN:

```bash
systemctl start openvpn-server@server
```

## Part 4: Port Forwarding

Port forwarding is essential for good torrent speeds. Without it, you'll only connect to peers who have forwarded ports. How to open the port depends on your system and VPS provider. Here are some examples using port `51413`:

### Method 1: Standard iptables (on a KVM VPS)

On your VPS, find your client's VPN IP:

```bash
cat /var/log/openvpn/openvpn-status.log
```

> **Tip:** Pin that VPN IP so it doesn't change on reconnect (e.g. via `ifconfig-pool-persist` in `/etc/openvpn/server/ipp.txt` or a `client-config-dir` `ifconfig-push` entry).

Set up forwarding (replace `10.8.0.6` with your client IP and `eth0` with your public interface — `openvpn-install.sh` already enabled IP forwarding persistently):

```bash
# Forward port 51413
iptables -t nat -A PREROUTING -i eth0 -p tcp --dport 51413 -j DNAT --to-destination 10.8.0.6:51413
iptables -t nat -A PREROUTING -i eth0 -p udp --dport 51413 -j DNAT --to-destination 10.8.0.6:51413

# Allow forwarding
iptables -A FORWARD -i eth0 -o tun0 -p tcp --dport 51413 -j ACCEPT
iptables -A FORWARD -i eth0 -o tun0 -p udp --dport 51413 -j ACCEPT
```

To persist these rules across reboots, add them to `/etc/systemd/system/openvpn-iptables.service` (created by `openvpn-install.sh`) rather than installing `iptables-persistent`, which can conflict with it.

### Method 2: SOCAT (OpenVZ VPS)

If you get errors about DNAT not being supported, your kernel lacks NAT modules. Use `socat` instead:

```bash
apt install socat
```

Create systemd services for TCP and UDP:

**TCP:** `/etc/systemd/system/port-forward-51413-tcp.service`

```ini
[Unit]
Description=Port Forward 51413 TCP
After=network.target openvpn-server@server.service

[Service]
Type=simple
ExecStart=/usr/bin/socat TCP-LISTEN:51413,fork,reuseaddr TCP:10.8.0.6:51413
Restart=always

[Install]
WantedBy=multi-user.target
```

**UDP:** `/etc/systemd/system/port-forward-51413-udp.service`

```ini
[Unit]
Description=Port Forward 51413 UDP
After=network.target openvpn-server@server.service

[Service]
Type=simple
ExecStart=/usr/bin/socat UDP-LISTEN:51413,fork,reuseaddr UDP:10.8.0.6:51413
Restart=always

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
systemctl daemon-reload
systemctl enable --now port-forward-51413-tcp port-forward-51413-udp
```

### Test Port Forwarding

Check if the port is accessible from the internet:

```bash
# From another machine
nc -zv YOUR_VPS_IP 51413
```

Or use an online port checker: https://www.yougetsignal.com/tools/open-ports/

## Part 5: Blocking Peer Countries (Optional)

To avoid connecting to peers in copyright-aggressive countries, use IP blocklists.

### Download Country IP Ranges

```bash
mkdir -p ~/blocklists && cd ~/blocklists

# Download Germany for example
wget https://www.ipdeny.com/ipblocks/data/countries/de.zone
wget https://www.ipdeny.com/ipblocks/data/countries/[other-country-code].zone

cat de.zone [other-country-code].zone > blocked-countries.txt
```

### Convert to P2P Format

Create `convert-to-p2p.py`:

```python
#!/usr/bin/env python3
import ipaddress

with open('blocklist.p2p', 'w') as out:
    out.write("# Blocked Countries\n")

    with open('blocked-countries.txt', 'r') as inp:
        for line in inp:
            line = line.strip()
            if not line:
                continue

            network = ipaddress.ip_network(line)
            out.write(f"Blocked:{network.network_address}-{network.broadcast_address}\n")

print("Blocklist created!")
```

Run it:

```bash
python3 convert-to-p2p.py
```

### Add to qBittorrent

Copy the generated file into your bind-mounted qBittorrent config directory:

```bash
cp blocklist.p2p /path/to/qbittorrent/config/blocklist.p2p
```

In qBittorrent WebUI:

1. Options → Connection
2. Enable "IP Filtering"
3. Set path to `/config/blocklist.p2p`
4. Save and restart

### Automate Updates

Create `update-blocklist.sh`:

```bash
#!/bin/bash
cd /path/to/blocklists

wget -q https://www.ipdeny.com/ipblocks/data/countries/de.zone -O de.zone
cat de.zone > blocked-countries.txt
python3 convert-to-p2p.py
cp blocklist.p2p /path/to/qbittorrent/config/blocklist.p2p
docker restart qbittorrent

echo "Blocklist updated: $(date)"
```

Add to crontab for weekly updates:

```bash
crontab -e
# Add: 0 3 * * 0 /path/to/update-blocklist.sh
```

## Troubleshooting

### Torrents Won't Start

```bash
# Check Gluetun / OpenVPN connection
docker logs gluetun

# Test internet connectivity
docker exec qbittorrent ping -c 4 8.8.8.8
```

### Poor Download Speeds

- Verify port `51413` is forwarded and open
- Check VPS bandwidth limits
- Ensure you're using a geographically reasonable VPS location

### IP Leaking

```bash
# Comprehensive IP check
docker exec qbittorrent curl ipinfo.io
docker exec qbittorrent curl icanhazip.com
```

All should show your VPS IP, not your home IP.

## Summary

This setup provides:

- **Full IP masking** through your VPS
- **Reliable kill switch** via Docker network isolation
- **Port forwarding** for optimal speeds and seeds
- **Country-based peer blocking** for additional protection
- **Complete control** over your VPN infrastructure

**Monthly cost:** ~€5 for a VPS  
**Legal notices received:** 0

This approach is significantly more reliable than commercial VPNs for torrenting, with the added benefit of learning useful Docker and networking skills.

---

**Disclaimer:** This guide is for educational purposes. Ensure you only download content you have legal rights to access. The author is not responsible for misuse of this information.