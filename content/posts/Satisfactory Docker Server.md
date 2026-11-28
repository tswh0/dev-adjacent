---
title: Hosting Your Own Satisfactory Game Server with Docker
date: 2025-09-23
tags:
  - docker
  - gaming
slug: satisfactory-server
---
Tired of your factory grinding to a halt every time your friend decides to log off? It's time to take control and host your own Satisfactory dedicated server! You can transform any spare machine into a factory-powering beast that keeps your conveyor belts humming around the clock. No more "host has disconnected" messages ruining your perfectly timed production chains. Your AWESOME Shop will thank you, and so will your fellow pioneers who can now obsess over efficiency ratios at 3 AM without bothering anyone.

## 1. Server Docker Setup

The easiest way to get started is using the `robtme/satisfactory-server` Docker image (formerly `wolveix/satisfactory-server`). Create a `compose.yaml` file with the following configuration:

```yaml
services:
  satisfactory-server:
    container_name: 'satisfactory-server'
    hostname: 'satisfactory-server'
    image: 'robtme/satisfactory-server:latest'
    ports:
      - '7777:7777/tcp'
      - '7777:7777/udp'
      - '8888:8888/tcp'
    volumes:
      - './satisfactory-server:/config'
    environment:
      - MAXPLAYERS=4
      - PGID=1000
      - PUID=1000
      - STEAMBETA=false
    restart: unless-stopped
    deploy:
      resources:
        limits:
          memory: 12G
        reservations:
          memory: 4G
```

This setup allocates 4-12GB of RAM and supports up to 4 players. Adjust `MAXPLAYERS` and memory limits based on your needs and server capabilities.

If you don't want external access you can skip step 2 and start the server with:

```bash
docker compose up -d
```

## 2. Making Your Server Externally Accessible

### Option A: Tailscale (Recommended)

Tailscale creates a secure mesh network between your devices. Share Tailscale's network namespace with `satisfactory-server` (and move `ports:` onto `tailscale` if you still want LAN access; remove `hostname:` from `satisfactory-server`):

```yaml
services:
  tailscale:
    image: tailscale/tailscale:latest
    container_name: tailscale-satisfactory
    hostname: satisfactory
    environment:
      - TS_AUTHKEY=[INSERT-AUTH-KEY-HERE]
      - TS_STATE_DIR=/var/lib/tailscale
    volumes:
      - ./ts-state:/var/lib/tailscale
    devices:
      - /dev/net/tun:/dev/net/tun
    cap_add:
      - NET_ADMIN
    ports:
      - '7777:7777/tcp'
      - '7777:7777/udp'
      - '8888:8888/tcp'
    restart: unless-stopped

  satisfactory-server:
    image: 'robtme/satisfactory-server:latest'
    container_name: 'satisfactory-server'
    network_mode: 'service:tailscale'
    depends_on:
      - tailscale
    # ... (volumes, environment, restart, deploy same as above)
```

After deployment, your server will appear in the Tailscale dashboard and be accessible via its Tailscale IP address on port `7777` to all devices in your Tailnet.

### Option B: playit.gg

For a simpler setup without requiring client software installation, at the cost of slightly higher latency:

```yaml
services:
  satisfactory-server:
    # ... (same as above)

  playit:
    image: ghcr.io/playit-cloud/playit-agent:latest
    network_mode: host
    environment:
      - SECRET_KEY=[INSERT-AUTH-KEY-HERE]
    restart: unless-stopped
```

Configure port forwarding (`7777/tcp`, `7777/udp`, and `8888/tcp`) through the playit.gg dashboard after the container starts.

## 3. Importing Existing Save Files

To continue an existing game on your dedicated server, the [official wiki](https://satisfactory.wiki.gg/wiki/Dedicated_servers#Loading_a_save_file) outlines the steps:

1. **Find your save file and Session Name** in the Load tab of Satisfactory's main menu
2. **Locate the save file** on your local machine (`~/.config/Epic/FactoryGame/Saved/SaveGames` on Linux, `%LOCALAPPDATA%\FactoryGame\Saved\SaveGames` on Windows)
3. **Copy the `.sav` file** to `./satisfactory-server/saved/server`
4. **Enter the Session Name** in the Server Manager settings and press Enter

The server will automatically search for and load the matching save file.

---

## Alternative Solutions

### FRP (Fast Reverse Proxy)

For more control over your tunneling solution, consider [FRP](https://github.com/fatedier/frp).

**VPS Configuration** (`frps.toml`):

```toml
bindPort = 7000
auth.token = "CHANGE_ME"
```

**Home Server Configuration** (`frpc.toml`):

```toml
serverAddr = "your.vps.ip"
serverPort = 7000
auth.token = "CHANGE_ME"

[[proxies]]
name = "sat_udp"
type = "udp"
localIP = "127.0.0.1"
localPort = 7777
remotePort = 7777

[[proxies]]
name = "sat_tcp"
type = "tcp"
localIP = "127.0.0.1"
localPort = 7777
remotePort = 7777

[[proxies]]
name = "sat_reliable"
type = "tcp"
localIP = "127.0.0.1"
localPort = 8888
remotePort = 8888
```

After starting FRP and opening ports `7000/tcp`, `7777/tcp`, `7777/udp`, and `8888/tcp` on the VPS firewall, the server will be accessible at `your.vps.ip:7777`.

### WireGuard + iptables

For advanced users familiar with WireGuard, set up a persistent WireGuard tunnel to your VPS and forward the three ports on the VPS (assuming `10.0.0.2` is your home server's WireGuard IP):

```bash
iptables -t nat -A PREROUTING -p udp --dport 7777 -j DNAT --to-destination 10.0.0.2:7777
iptables -t nat -A PREROUTING -p tcp --dport 7777 -j DNAT --to-destination 10.0.0.2:7777
iptables -t nat -A PREROUTING -p tcp --dport 8888 -j DNAT --to-destination 10.0.0.2:8888
```

This approach offers minimal latency overhead while providing secure remote access.

---

Congratulations, Pioneer! You've just unlocked the ultimate factory expansion: a dedicated server that never sleeps, never crashes, and never complains about your spaghetti belt layouts. Your friends can now join your industrial empire any time they want, and that beautiful nuclear power plant you spent 12 hours perfecting will keep humming along even when you're dreaming about optimal ratios.

Happy rebuilding!