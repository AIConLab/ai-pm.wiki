# Minecraft Server Setup Guide

## Part 1: Setup Cloud VM Instance

### 1.1 Create SSH Key
```bash
ssh-keygen -t rsa -b 4096 -C "your-email@example.com"
cat ~/.ssh/id_rsa.pub  # Copy this public key
```

### 1.2 Create Digital Ocean Droplet
1. Go to Digital Ocean → Create Droplet
2. Ubuntu 22.04, 2GB RAM minimum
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
    software-properties-common \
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

# Configure Docker
sudo usermod -aG docker $USER 
newgrp docker
docker run hello-world
```

### 1.7 Get Server IP
```bash
curl ifconfig.me
```

## Part 2: Setup Minecraft Server

### 2.1 Create Project Directory
```bash
mkdir -p ~/app/minecraft-dev
cd ~/app/minecraft-dev
```

### 2.2 Create docker-compose.yml
```bash
nano docker-compose.yml
```

```yaml
services:
  minecraft:
    image: itzg/minecraft-server:latest
    environment:
      EULA: "TRUE"
      TYPE: "PAPER"
      VERSION: "1.21.4"
      MEMORY: "2G"
      DIFFICULTY: "peaceful"
      MODE: "creative"
      MAX_PLAYERS: 10
      ONLINE_MODE: "true"
      WHITE_LIST: "false"
      ENABLE_COMMAND_BLOCK: "true"
      LEVEL_TYPE: "flat"
      OPS: "YourMinecraftUsername"  # Replace with your username
    ports:
      - "25565:25565"
    volumes:
      - ./minecraft-data:/data
    restart: unless-stopped
```

### 2.3 Start Server with tmux
```bash
cd ~/app/minecraft-dev
tmux new-session -d -s minecraft
tmux send-keys -t minecraft 'docker compose up minecraft --remove-orphans --abort-on-container-exit' Enter
```

### 2.4 Connect to Server
**Minecraft address:** `YOUR_DROPLET_IP:25565`

## Useful Commands

**View server console:**
```bash
tmux attach-session -t minecraft
```

**Detach from tmux:** `Ctrl+b` then `d`

**Stop server:**
```bash
docker compose down
```

**World files location:**
```bash
~/app/minecraft-dev/minecraft-data/world/
```

**Add SSH access for contributors:**
```bash
echo "their-public-key-here" >> ~/.ssh/authorized_keys
```