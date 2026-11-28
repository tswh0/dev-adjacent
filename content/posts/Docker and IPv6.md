---
title: "Embracing the Inevitable: Using IPv6 with Docker"
date: 2025-03-04
tags:
  - docker
  - networking
  - ipv6
slug: docker-ipv6
---
In today's increasingly connected world, the transition from IPv4 to IPv6 is no longer optional but essential. With IPv4 addresses essentially exhausted and [CGNAT](https://en.wikipedia.org/wiki/Carrier-grade_NAT) being the default for most home internet providers, containers and microservices need to embrace IPv6 to ensure seamless connectivity in modern networks. Here's how to get Docker working properly with IPv6 on Linux systems.

The Docker ecosystem was originally built around IPv4, but as global IPv6 adoption increases, running containers with only IPv4 connectivity creates unnecessary technical debt. Modern applications need to be IPv6-ready, especially in cloud environments where dual-stack networking is becoming standard.

## Enabling IPv6 in Docker

Since Docker Engine 27+, IPv6 on user-defined networks works out of the box: Docker automatically allocates a unique ULA `/64` prefix and enables `ip6tables` NAT by default, so you no longer need to hand-pick subnets or edit `daemon.json` just to get started.

### 1. Create an IPv6-Enabled Network

Create a custom bridge network with IPv6 enabled:

```bash
docker network create --ipv6 ipv6_network
```

If you need a specific subnet instead of Docker's automatic ULA pool, pass `--subnet` explicitly:

```bash
docker network create --ipv6 --subnet fd00:1::/64 --gateway fd00:1::1 ipv6_network
```

### 2. Using Docker Compose

In `compose.yaml`, enable IPv6 on the stack's network:

```yaml
services:
  whoami:
    image: traefik/whoami
    ports:
      - "8023:80"

networks:
  default:
    enable_ipv6: true
```

### 3. Enable IPv6 Globally (Optional)

If you want IPv6 enabled automatically on every new custom bridge network (and on the legacy default `bridge` network), edit `/etc/docker/daemon.json`:

```json
{
  "ipv6": true,
  "fixed-cidr-v6": "fd00::/64",
  "default-network-opts": {
    "bridge": {
      "com.docker.network.enable_ipv6": "true"
    }
  }
}
```

Restart the Docker daemon to apply:

```bash
sudo systemctl restart docker
```

### 4. Launch and Test a Container

Run a test container on your IPv6 network:

```bash
docker run --name whoami --network ipv6_network -d -p 8023:80 traefik/whoami
```

Verify that the container received an IPv6 address:

```bash
docker inspect whoami | grep IPv6Address
```

Test reaching it over IPv6:

```bash
curl -6 http://[::1]:8023
```

The output should list the container's IPv6 address (e.g. `fd00:1::2`):

```text
Hostname: 3f2fc2a87b75
IP: 127.0.0.1
IP: ::1
IP: 172.20.0.2
IP: fd00:1::2
IP: fe80::500b:4fff:feda:594a
RemoteAddr: [fd00:1::1]:42410
GET / HTTP/1.1
Host: [::1]:8023
User-Agent: curl/8.5.0
Accept: */*
```

## Common Problems

**Container-to-internet connectivity**
Ensure IPv6 forwarding is enabled persistently on your host (e.g. in `/etc/sysctl.d/99-docker-ipv6.conf`):

```ini
net.ipv6.conf.all.forwarding = 1
# Required on hosts using SLAAC so the kernel keeps accepting Router Advertisements:
# net.ipv6.conf.eth0.accept_ra = 2
```

Apply with `sudo sysctl --system`.

**Network conflicts**
When setting custom subnets manually, use distinct ULA (Unique Local Address) prefixes for different networks to avoid overlaps.

**Migration**
You cannot modify existing networks to add IPv6. Instead, create new IPv6-enabled networks and migrate containers as needed.