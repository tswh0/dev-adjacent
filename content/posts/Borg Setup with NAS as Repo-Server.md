---
title: Setting Up a Borg Backup with Borgmatic and a Docker Container as Repo-Server
date: 2024-12-22
tags:
  - backup
  - docker
  - borg
slug: borg-backup
---
In this guide, I'll walk you through setting up a Borg backup server using Docker, along with configuring a client with Borgmatic for automated backups. This setup provides a robust, encrypted backup solution that can be automated with minimal maintenance.

## Prerequisites

- A backup server
- A client machine to back up, with SSH access
- Basic understanding of Linux commands
- [Docker and Docker Compose](https://docs.docker.com/engine/install/) installed on the server

## Part 1: Server Setup

### 1. Creating the Borg Server Docker Container

First, create a directory and compose file for the Borg server configuration:

```bash
mkdir -p /docker/borg-server
cd /docker/borg-server
nano compose.yaml
```

Add the following configuration to your `compose.yaml`:

```yaml
services:
  borg:
    image: horaceworblehat/borg-server
    restart: unless-stopped
    environment:
      BORG_UID: "1000" # adjust to match your host user
      BORG_GID: "1000"
    volumes:
      - ./Backups:/home/borg/backups # change this to your backup location
      - ./server_keys:/var/lib/docker-borg
      - ./authorized_keys:/home/borg/.ssh/authorized_keys
    ports:
      - 8022:22
```

### 2. Setting Up SSH Authentication

Create the `authorized_keys` file before starting the container (otherwise Docker will create a directory in its place).

On your **client** machine, grab your public SSH key (or generate one with `ssh-keygen -t ed25519` if you don't have one yet):

```bash
cat ~/.ssh/id_ed25519.pub
```

On the **server**, create `authorized_keys` and paste your client's public key into it:

```bash
nano /docker/borg-server/authorized_keys
```

### 3. Testing the Connection

Start the container with `docker compose up -d` and test the SSH connection:

```bash
ssh borg@[SERVER_ADDRESS] -p 8022
```

## Part 2: Client Setup

### 1. Installing Required Software

Install [Borg](https://www.borgbackup.org/) and [Borgmatic](https://torsion.org/borgmatic/docs/how-to/set-up-backups/) on your client machine:

```bash
apt update && apt install -y borgbackup pipx
pipx install borgmatic
pipx ensurepath
```

Open a new shell (or run `export PATH="$HOME/.local/bin:$PATH"`) and verify the installation:

```bash
borg -V
borgmatic --version
```

### 2. Configuring Borgmatic

Generate and edit the Borgmatic configuration:

```bash
borgmatic config generate
nano /etc/borgmatic/config.yaml
```

Use this template for your configuration:

```yaml
source_directories:
    - /[YOUR-WANTED-BACKUPS]
    - /[YOUR-WANTED-BACKUPS]
repositories:
    - path: ssh://borg@[SERVER_ADDRESS]:8022/home/borg/backups/[HOSTNAME]
      label: backup-server
exclude_caches: true
keep_exclude_tags: false
exclude_if_present:
    - .nobackup
encryption_passphrase: "[YOUR_SECURE_PASSPHRASE]" # generate a long passphrase
checkpoint_interval: 300
archive_name_format: "[HOSTNAME]-{now:%Y%m%d_%H%M}"
keep_daily: 7
keep_weekly: 2
keep_monthly: 3
# I'm using Apprise for notifications; see https://torsion.org/borgmatic/docs/how-to/monitor-your-backups/
```

Lock down the config file since it holds your encryption passphrase:

```bash
chmod 600 /etc/borgmatic/config.yaml
```

### 3. Initializing the Repository

Validate your configuration and initialize the repository:

```bash
borgmatic config validate
borgmatic -v 2 repo-create -e repokey
```

### 4. Backing Up the Repository Key

Export and save your repository key directly from the client:

```bash
borgmatic key export --paper
```

> **Important:** Store this key securely! You will need both this key and the `encryption_passphrase` from `config.yaml` for disaster recovery. **SAVE BOTH.**

### 5. Testing Your Setup

Perform a dry run to verify your configuration:

```bash
borgmatic -v 2 --dry-run
```

## Part 3: Cron Automation

### 1. Creating the Backup Script

Create a script to run your backups:

```bash
nano /etc/borgmatic/borg.sh
```

Add the following content:

```bash
#!/bin/bash
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/root/.local/bin
borgmatic create --stats prune compact check
```

Make the script executable:

```bash
chmod +x /etc/borgmatic/borg.sh
```

### 2. Setting Up the Cron Job

Add the backup script to your crontab:

```bash
crontab -e
```

Add this line to run the backup daily at 4:30 AM:

```text
30 4 * * * /etc/borgmatic/borg.sh
```

## Security Considerations

- Use strong encryption passphrases
- Keep your repository keys in a secure location
- Regularly test your backup restoration process
- Monitor backup notifications for failures

## Conclusion

You now have a fully automated, secure backup system using Borg and Docker. Remember to regularly test your backups by attempting to restore files to ensure your backup strategy is working as intended.

Safe hosting!

