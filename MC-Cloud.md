# Minecraft Server Setup Guide

## Part 1: Setup Cloud VM Instance

### 1.1 Create SSH Key
```bash
ssh-keygen -t rsa -b 4096 -C "your-email@example.com"
cat ~/.ssh/id_rsa.pub  # Copy this public key
```

### 1.2 Create Digital Ocean Droplet
1. Go to Digital Ocean → Create Droplet
2. 
debian-s-2vcpu-8gb-160gb-intel-atl1-01
8 GB Memory / 2 Intel vCPUs / 160 GB Disk / ATL1 - Debian 12 x64

3. Add your SSH key from step 1.1
4. Create droplet, note the IP address

### 1.3 Connect to Server
```bash
ssh root@YOUR_DROPLET_IP
```

### 1.4 Install Essential Software
```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y \
    curl \
    wget \
    git \
    neovim \
    htop \
    unzip \
    apt-transport-https \
    ca-certificates \
    gnupg \
    lsb-release \
    python3 \
    python3-pip \
    python3-venv \
    tmux \
    ufw
```

### 1.5 Configure Firewall
```bash
ufw allow 22      # SSH access
ufw allow 25565   # Minecraft server port
ufw enable
```

### 1.6 Install Docker
```bash
# Add Docker's official GPG key
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Verify Docker is running
sudo systemctl status docker

# If Docker is not running, start it manually
sudo systemctl start docker

# Configure Docker
sudo usermod -aG docker $USER 
newgrp docker

# Test installation
docker run hello-world
```

### 1.7 Get Server IP
```bash
curl ifconfig.me
```

## Part 2: Setup Minecraft Server

### 2.1 Clone Project Repository
```bash
cd /root
git clone https://github.com/AIConLab/ai-pm.git ai-pm-mc-world-dev
cd ai-pm-mc-world-dev
```

### 2.2 Docker Compose Configuration
```yaml
# .docker/docker-compose.yaml
services:
  minecraft:
    image: itzg/minecraft-server:latest
    user: "${UID:-1000}:${GID:-1000}"
    environment:
      EULA: "TRUE"
      TYPE: "PAPER"
      VERSION: "1.21.4"
      MEMORY: "2G"
      DIFFICULTY: "peaceful"
      MODE: "creative"
      MAX_PLAYERS: 20
      ONLINE_MODE: "true"
      WHITE_LIST: "false"
      ENABLE_COMMAND_BLOCK: "true"
      LEVEL_TYPE: "flat"
      OPS: "Loopking,BT1013,jc_cr"
    ports:
      - "25565:25565"
    volumes:
      - ../minecraft-dev:/data
    restart: unless-stopped
```

### 2.3 Start Server with tmux
```bash
cd /root/ai-pm-mc-world-dev
tmux new-session -d -s minecraft
tmux send-keys -t minecraft 'cd .docker && docker compose up minecraft' Enter
```

### 2.4 Connect to Server
**Minecraft address:** `YOUR_DROPLET_IP:25565`

## Part 3: Setup Auto-Backup

### 3.1 Create Backup Script
```bash
# scripts/auto-backup-mc-world.sh
#!/bin/bash
while true; do
    cd /root/ai-pm-mc-world-dev
    git add .
    if ! git diff --staged --quiet; then
        git commit -m "Auto-backup: $(date '+%Y-%m-%d %H:%M:%S')"
        git push origin feature/minecraft-world-dev
        echo "✅ Backup completed: $(date)"
    fi
    sleep 1800  # 30 minutes
done
```

### 3.2 Start Backup Session
```bash
tmux new-session -d -s backup -c /root/ai-pm-mc-world-dev
tmux send-keys -t backup './scripts/auto-backup-mc-world.sh' Enter
```

## Part 4: Add Contributors

### 4.1 Create User Accounts
```bash
sudo adduser alejandro
sudo adduser ben
sudo usermod -aG docker alejandro
sudo usermod -aG docker ben
sudo usermod -aG sudo alejandro
sudo usermod -aG sudo ben
```

### 4.2 Setup SSH Keys
```bash
# For each user
sudo su - alejandro
mkdir -p ~/.ssh
chmod 700 ~/.ssh
echo "their-ssh-public-key-here" > ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
exit
```

## Useful Commands

### View server console:
```bash
tmux attach-session -t minecraft
```

### View backup process:
```bash
tmux attach-session -t backup
```

### Detach from tmux:
`Ctrl+b` then `d`

### Stop server:
```bash
tmux send-keys -t minecraft C-c
```

### World files location:
```bash
/root/ai-pm-mc-world-dev/minecraft-dev/world/
```

### Repository:
https://github.com/AIConLab/ai-pm (branch: feature/minecraft-world-dev)