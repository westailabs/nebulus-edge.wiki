# Installation Guide

Complete installation guide for Nebulus Edge on Mac mini M4 Pro (or any Apple Silicon Mac).

## Prerequisites

### Hardware Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **Chip** | Apple M1 | Apple M4 Pro |
| **Unified Memory** | 24GB | 48GB+ |
| **Storage** | 50GB free | 100GB+ SSD |
| **Network** | Ethernet (optional) | Gigabit Ethernet |

### Software Requirements

- macOS 14+ (Sonoma or later)
- Xcode Command Line Tools
- Homebrew package manager

## Step 1: Install System Dependencies

```bash
# Install Xcode Command Line Tools
xcode-select --install

# Install Homebrew (if not already installed)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install required packages
brew install python@3.10 node docker git
```

## Step 2: Install Docker Desktop

1. Download Docker Desktop from [docker.com](https://www.docker.com/products/docker-desktop/)
2. Install and start Docker Desktop
3. Verify installation:

```bash
docker --version
docker ps
```

## Step 3: Install PM2 Process Manager

```bash
# Install PM2 globally
npm install -g pm2

# Verify installation
pm2 --version
```

## Step 4: Clone Repository

```bash
# Navigate to your projects directory
cd ~/projects

# Clone the repository
git clone https://github.com/jlwestsr/nebulus-edge.git
cd nebulus-edge
```

## Step 5: Create Python Virtual Environment

```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
source venv/bin/activate

# Upgrade pip
pip install --upgrade pip
```

## Step 6: Install Python Dependencies

```bash
# Install shared dependencies
pip install -r requirements.txt

# Install Brain (LLM) dependencies
pip install -r brain/requirements.txt

# Install Intelligence service dependencies
pip install -r intelligence/requirements.txt

# Install development dependencies (optional)
pip install -r requirements-dev.txt
```

## Step 7: Install nebulus-core

```bash
# Navigate to parent directory
cd ..

# Clone nebulus-core
git clone https://github.com/jlwestsr/nebulus-core.git

# Install in editable mode
cd nebulus-edge
pip install -e ../nebulus-core
```

## Step 8: Run Ansible Setup (Optional)

For automated system configuration:

```bash
# Ensure Ansible is installed
pip install ansible

# Run setup playbook
venv/bin/ansible-playbook ansible/setup.yml
```

This configures:
- System directories
- PM2 startup scripts
- Environment variables

## Step 9: Verify Installation

```bash
# Run tests to verify everything is working
pytest

# Check for any import errors
python -c "import mlx_lm; print('MLX OK')"
python -c "from nebulus_core import *; print('Core OK')"
```

Expected output:
```
====================== test session starts ======================
...
====================== 211 passed in 2.79s ======================
MLX OK
Core OK
```

## Step 10: Start Services

```bash
# Start the full stack
make up

# Or start services individually:
pm2 start infrastructure/pm2_config.json
./infrastructure/start_body.sh
```

## Verify Services Are Running

```bash
# Check PM2 services
pm2 status

# Expected output:
# ┌─────┬────────────────────────┬─────────┬─────────┐
# │ id  │ name                   │ status  │ restart │
# ├─────┼────────────────────────┼─────────┼─────────┤
# │ 0   │ nebulus-brain          │ online  │ 0       │
# │ 1   │ nebulus-intelligence   │ online  │ 0       │
# └─────┴────────────────────────┴─────────┴─────────┘

# Check Docker containers
docker ps

# Expected output:
# CONTAINER ID   IMAGE          STATUS         PORTS
# abc123         open-webui     Up 1 minute    0.0.0.0:3000->8080/tcp

# Test Brain endpoint
curl http://localhost:8080/

# Test Intelligence endpoint
curl http://localhost:8081/health

# Test Body (Open WebUI)
open http://localhost:3000
```

## Troubleshooting

### Issue: MLX installation fails

**Solution**: Ensure you're on Apple Silicon:

```bash
uname -m  # Should output "arm64"
```

If on Intel Mac, MLX is not supported. Use Nebulus Prime (Linux version) instead.

### Issue: Docker not starting

**Solution**:
1. Open Docker Desktop application
2. Go to Preferences → Resources
3. Allocate at least 4GB RAM to Docker
4. Restart Docker Desktop

### Issue: Permission denied errors

**Solution**: Fix ownership:

```bash
sudo chown -R $USER:staff ~/projects/nebulus-edge
```

### Issue: Port already in use

**Solution**: Find and kill the process:

```bash
# Check what's using port 8080
lsof -ti:8080 | xargs kill -9

# Check what's using port 8081
lsof -ti:8081 | xargs kill -9

# Check what's using port 3000
lsof -ti:3000 | xargs kill -9
```

## Next Steps

- [Quick Start Guide](Quick-Start) - Get up and running quickly
- [Configuration Guide](Configuration-Guide) - Customize your deployment
- [Audit Logging](Audit-Logging) - Enable HIPAA compliance

## Uninstallation

To completely remove Nebulus Edge:

```bash
# Stop all services
make down
pm2 delete all

# Remove Docker containers
docker-compose -f body/docker-compose.yml down -v

# Remove installation
cd ~/projects
rm -rf nebulus-edge

# Remove virtual environment and data
rm -rf nebulus-edge/venv
```

---

**Last Updated**: February 6, 2026
**Version**: 0.1.0
