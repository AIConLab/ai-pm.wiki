# AI Minecraft Agent - Git Branching Workflow

## Overview

This document outlines the branching strategy for our AI Minecraft agent research project. We use a simplified Git flow with persistent `main` and `dev` branches, plus temporary feature branches.

## Branching Strategy Diagram

```mermaid
gitGraph
    commit id: "Initial commit"
    
    branch dev
    checkout dev
    commit id: "Setup dev environment"
    
    branch feature/temp-1
    checkout feature/temp-1
    commit id: "Add feature A"
    commit id: "Fix feature A bugs"
    
    checkout dev
    merge feature/temp-1
    commit id: "Merge feature A"
    
    branch feature/temp-2
    checkout feature/temp-2
    commit id: "Add feature B"
    commit id: "Update feature B"
    
    checkout dev
    merge feature/temp-2
    commit id: "Merge feature B"
    commit id: "Integration testing"
    
    checkout main
    merge dev
    commit id: "Release v1.0"
    
    checkout dev
    commit id: "Post-release cleanup"
    
    branch feature/temp-3
    checkout feature/temp-3
    commit id: "Add feature C"
    
    checkout dev
    merge feature/temp-3
    commit id: "Merge feature C"
    
    branch feature/temp-4
    checkout feature/temp-4
    commit id: "Add feature D"
    commit id: "Refine feature D"
    
    checkout dev
    merge feature/temp-4
    commit id: "Merge feature D"
    commit id: "Prepare next release"
    
    checkout main
    merge dev
    commit id: "Release v2.0"
```

## Branch Types

- **`main`** - Production-ready code, only updated during releases
- **`dev`** - Integration branch for ongoing development (persistent)
- **`feature/*`** - Temporary branches for individual features (deleted after merge)

## Workflow Steps

### Feature Development Workflow

1. **Start a new feature:**
```bash
git checkout dev
git pull origin dev
git checkout -b feature/your-feature-name
```

2. **Develop your feature:**
```bash
# Make your changes
git add .
git commit -m "Add meaningful commit message describing changes"
git push -u origin feature/your-feature-name
```

3. **Create Pull Request:**
   - On GitHub, create a pull request from `feature/your-feature-name` to `dev`
   - Add descriptive title and description
   - Request review from team members
   - Wait for approval

4. **After merge (cleanup):**
```bash
git checkout dev
git pull origin dev
git branch -d feature/your-feature-name
```


## Branch Naming Convention

All feature branches should follow: `feature/descriptive-name`

**Examples:**
- `feature/agent-movement`
- `feature/block-detection` 
- `feature/docker-setup`
- `feature/latex-documentation`
- `feature/reward-system`
- `feature/neural-network`

## Best Practices

- Keep feature branches small and focused on one component/capability
- Write descriptive commit messages
- Regularly sync with `dev` branch to avoid conflicts
- Delete feature branches after merging
- Use pull requests for all merges to `dev`
- Only merge `dev` to `main` for releases
- Test Docker builds and LaTeX compilation before pushing