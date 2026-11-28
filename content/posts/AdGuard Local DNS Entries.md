---
title: "AdGuard Home: Setting Up Local DNS Entries with DNS Rewrite"
date: 2025-02-05
tags:
  - networking
  - docker
  - dns
slug: adguard-dns
---
[AdGuard Home](https://github.com/AdguardTeam/AdGuardHome) is a network-wide ad blocker that doubles as a powerful DNS server. I've been running a local instance for years, and it's proven to be incredibly reliable and stable. Beyond the ad blocking, the most important feature for me is using AGH as a DNS server, allowing me to use friendly domain names for local services instead of memorizing IPs.

This guide covers installation via Docker and Docker Compose, plus how to configure local DNS entries using AdGuard Home's DNS Rewrite feature.

## Installation Options

> **Notes for Linux / Docker hosts:**
> - **Port 53 conflict:** On Ubuntu/Debian systems running `systemd-resolved`, port 53 is already in use by the local stub listener. Disable the stub listener or bind port 53 to a specific LAN IP before starting the container.
> - **Client IPs:** With default bridge networking, AdGuard Home sees Docker's bridge IP (`172.17.0.1`) instead of actual LAN client IPs. Use `--network host` (`network_mode: host` in Compose) if you want per-client logs and rules.

### Option 1: Docker Run Command

**Step 1:** Create the directory structure for persistent data (I'm using a docker folder in my root with subfolders for all my stacks):
```bash
mkdir -p /docker/adguard/work /docker/adguard/conf
```

**Step 2:** Run the container:
```bash
docker run -d \
  --name adguardhome \
  --restart unless-stopped \
  -p 53:53/tcp -p 53:53/udp \
  -p 80:80/tcp -p 443:443/tcp -p 443:443/udp -p 3000:3000/tcp \
  -v /docker/adguard/work:/opt/adguardhome/work \
  -v /docker/adguard/conf:/opt/adguardhome/conf \
  adguard/adguardhome
```

### Option 2: Docker Compose

**Step 1:** Create the directory structure:
```bash
mkdir -p /docker/adguard
cd /docker/adguard
```

**Step 2:** Create a `compose.yaml` file:
```yaml
services:
  adguardhome:
    image: adguard/adguardhome
    container_name: adguardhome
    restart: unless-stopped
    ports:
      - "53:53/tcp"     # DNS over TCP
      - "53:53/udp"     # DNS over UDP
      - "80:80/tcp"     # HTTP web interface
      - "443:443/tcp"   # HTTPS / DNS-over-HTTPS
      - "443:443/udp"   # HTTP/3 / DNS-over-HTTPS
      - "3000:3000/tcp" # Initial setup
    volumes:
      - ./work:/opt/adguardhome/work
      - ./conf:/opt/adguardhome/conf
    environment:
      - TZ=Europe/Berlin  # Set your timezone
```

**Step 3:** Deploy the container:
```bash
docker compose up -d
```

## Initial Configuration

Regardless of your installation method:

1. **Complete initial setup:** Visit `http://your-server-ip:3000` in your browser
2. **Follow the setup wizard:** Configure admin credentials and basic settings
3. **Access the dashboard:** Once setup is complete, access AdGuard Home at `http://your-server-ip`

   > **Note:** Port 3000 is only needed during initial setup and can be removed afterward. If you don't use HTTPS or DNS-over-HTTPS, you can drop port 443 as well.

4. **Set up AdGuard Home as DNS Server:** Now you need to set up AdGuard as the local DNS server on your network. You can do this per device or network-wide on your router. AdGuard Home provides documentation for that during the setup.

## Configuring Local DNS with DNS Rewrite

> **Why `.home.arpa` instead of `.local`?** `.local` is reserved for mDNS/Bonjour (RFC 6762) and causes lookup delays or failures on macOS, iOS, and Linux. Use `.home.arpa` (RFC 8375), `.internal`, or a subdomain of a domain you own instead.

### Adding DNS Rewrites

1. **Navigate to the DNS Rewrites section:**
   - Go to **Filters → DNS Rewrites** in the AdGuard Home dashboard

2. **Add your entries:**
   - Click "Add DNS rewrite"
   - Enter domain name (e.g., `nas.home.arpa`)
   - Enter IP address (e.g., `192.168.1.100`)
   - Click "Save"

3. **Example entries:**
   ```
   nas.home.arpa                → 192.168.1.100
   plex.home.arpa               → 192.168.1.101
   *.dev.home.arpa              → 192.168.1.50
   home-assistant.home.arpa     → 192.168.1.102
   ```

> **Note:** AdGuard Home treats the DNS Rewrites table as a legacy mechanism (10s default TTL tied to `blocked_response_ttl`, and occasional quirks with CNAMEs). It works great for simple `domain → IP` and wildcard records; if you need finer control, use `$dnsrewrite` rules under **Filters → Custom filtering rules**.

### Wildcard Examples

DNS Rewrite supports wildcard patterns. Examples:

- `*.home.arpa` → Routes all subdomains to the same IP (for example a local reverse proxy like [Caddy](https://caddyserver.com/docs/quick-starts/reverse-proxy))
- `*.dev.home.arpa` → For development environments
- `*.k8s.home.arpa` → For Kubernetes ingress routing

## Troubleshooting: Router DNS Protection

**Important:** Many modern routers include DNS security features like the ones listed below that can interfere with local DNS rewrites:

- **DNS Rebind Protection**
- **DNS Hijacking Protection**
- **DNS Spoofing Prevention**
- **Private IP Response Filtering**

To circumvent this:

1. **Check router settings:** Look for the security features mentioned above
2. **Whitelist your AdGuard server:** Add your AdGuard server's IP to allowed lists
3. **Disable for local domains:** Configure exceptions for your local domain names (e.g., `*.home.arpa`)
4. **Test connectivity:** On a network client use `nslookup` or `dig` to verify DNS resolution is working

```bash
# Test DNS resolution
nslookup nas.home.arpa your-adguard-ip

# Alternative test with dig
dig @your-adguard-ip nas.home.arpa
```