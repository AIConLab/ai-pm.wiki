# AI-PM Development Workflow Guide

## Overview

This document outlines the complete development workflow for our AI Minecraft agent research project on a shared cloud server. We use individual repository clones with a structured Git branching strategy.

## Branching Strategy

```mermaid
gitGraph
    commit id: "Initial commit"
    
    branch dev
    checkout dev
    commit id: "Setup dev environment"
    
    branch feature/agent-movement
    checkout feature/agent-movement
    commit id: "Add movement logic"
    commit id: "Fix movement bugs"
    
    checkout dev
    merge feature/agent-movement
    commit id: "Merge movement feature"
    
    branch feature/block-detection
    checkout feature/block-detection
    commit id: "Add block detection"
    commit id: "Optimize detection"
    
    checkout dev
    merge feature/block-detection
    commit id: "Merge detection feature"
    
    checkout main
    merge dev
    commit id: "Release v1.0"
```

**Branch Types:**
- **`main`** - Production-ready code, only updated during releases
- **`dev`** - Integration branch for ongoing development (persistent)
- **`feature/*`** - Temporary branches for individual features (deleted after merge)

## Initial Setup (One-time per developer)

The following steps are done from the cloud server once you have logged in:

### 1. Generate SSH Key
```bash
cd ~/.ssh
ssh-keygen -t rsa -b 4096 -f {name}_rsa -C "{name}@ai-pm-cloud-server"
# Press Enter twice (no passphrase)
```

### 2. Add Public Key to GitHub
```bash
cat ~/.ssh/{name}_rsa.pub
```
- Copy the output
- Go to https://github.com/settings/keys  
- Click "New SSH key"
- Title: `AI-PM Cloud Server - {Name}`
- Paste key and save

### 3. Test SSH Connection
```bash
ssh -T git@github-{name}
# Should see: "Hi [username]! You've successfully authenticated..."
```

### 4. Clone Personal Repository
```bash
cd ~
git clone -b dev git@github-{name}:AIConLab/ai-pm.git ai-pm-{name}-dev
cd ai-pm-{name}-dev
git config user.name "{name}"
git config user.email "{name}@company.com"
```

## Feature Development Workflow

### 1. Start a New Feature
```bash
cd ~/ai-pm-{name}-dev
git checkout dev
git pull origin dev
git checkout -b feature/your-feature-name
```

### 2. Develop Your Feature
```bash
# Make your changes in ai-pm/ or minecraft-dev/ directories
git add .
git commit -m "Add meaningful commit message"
git push -u origin feature/your-feature-name
```

### 3. Create Pull Request
- On GitHub, create a pull request from `feature/your-feature-name` to `dev`
- Add descriptive title and description
- Request review from team members
- Wait for approval and merge

### 4. Cleanup After Merge
```bash
git checkout dev
git pull origin dev
git branch -d feature/your-feature-name
```

## Quick Development (Alternative)

For small, non-breaking changes, you can push directly to `dev`:

```bash
cd ~/ai-pm-{name}-dev
git checkout dev
git pull origin dev
# Make small changes
git add .
git commit -m "Quick fix: description"
git push origin dev
```

## Team Coordination

### Shared Minecraft Server
- **One shared Minecraft instance** - Only one person runs the Minecraft server at a time
- **Coordinate in team chat** - "Starting MC server" / "Stopping MC server"
- **Individual AI development** - Everyone can run their own solver containers for AI work
- **Server management** - Use tmux session for server: `tmux new-session -d -s minecraft`

## Branch Naming Convention

Feature branches should follow: `feature/descriptive-name`

**Examples:**
- `feature/agent-movement`
- `feature/block-detection` 
- `feature/docker-setup`
- `feature/reward-system`
- `feature/neural-network`
- `feature/world-generator`

## Best Practices

- **Keep feature branches focused** - One component/capability per branch
- **Write descriptive commit messages** - Help teammates understand changes
- **Sync regularly** - Pull from `dev` before starting new work
- **Delete feature branches** - Clean up after merging
- **Coordinate shared resources** - Docker containers, config files
- **Test before pushing** - Ensure Docker builds and code runs
- **Use team chat** - Announce major changes or blockers

## SSH Config Reference

Located in `~/.ssh/config`:
```
Host github-jc
    HostName github.com
    User git
    IdentityFile ~/.ssh/jc_rsa

Host github-alejandro
    HostName github.com
    User git
    IdentityFile ~/.ssh/alejandro_rsa

Host github-ben
    HostName github.com
    User git
    IdentityFile ~/.ssh/ben_rsa
```

## Directory Structure

```
~/
├── ai-pm-jc-dev/          # JC's working copy
├── ai-pm-alejandro-dev/   # Alejandro's working copy
├── ai-pm-ben-dev/         # Ben's working copy
└── .ssh/
    ├── config
    ├── jc_rsa
    ├── alejandro_rsa
    └── ben_rsa
```

## Troubleshooting

**SSH Issues:**
```bash
# Test connection
ssh -T git@github-{name}

# Fix permissions
chmod 600 ~/.ssh/{name}_rsa
```

**Merge Conflicts:**
```bash
git pull origin dev
# Resolve conflicts in editor
git add .
git commit -m "Resolve merge conflicts"
git push origin feature/your-branch
```

**Docker Issues:**
- Ensure only one person runs docker-compose at a time
- Check if ports are already in use
- Coordinate container restarts in team chat