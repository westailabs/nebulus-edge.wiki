# Quick Start Guide

Get Nebulus Edge up and running in 15 minutes on your Mac mini M4 Pro.

## Prerequisites

- Mac with Apple Silicon (M1 or later)
- macOS 14+ (Sonoma)
- 48GB+ unified memory (recommended)
- Docker Desktop installed
- Basic terminal familiarity

## Installation (5 minutes)

```bash
# 1. Install dependencies
brew install python@3.10 node docker

# 2. Clone repository
git clone https://github.com/jlwestsr/nebulus-edge.git
cd nebulus-edge

# 3. Set up Python environment
python3 -m venv venv
source venv/bin/activate

# 4. Install dependencies
pip install -r requirements.txt
pip install -r brain/requirements.txt

# 5. Install nebulus-core
cd .. && git clone https://github.com/jlwestsr/nebulus-core.git
cd nebulus-edge && pip install -e ../nebulus-core

# 6. Install PM2
npm install -g pm2
```

## Start Services (2 minutes)

```bash
# Start everything with one command
make up

# Or manually:
pm2 start infrastructure/pm2_config.json  # Start Brain + Intelligence
./infrastructure/start_body.sh             # Start Open WebUI
```

## Verify (1 minute)

```bash
# Check services
pm2 status          # Should show 2 services online
docker ps           # Should show open-webui container

# Test endpoints
curl http://localhost:8080/        # Brain health
curl http://localhost:8081/health  # Intelligence health
open http://localhost:3000         # Open WebUI
```

## First Use (7 minutes)

### 1. Access Open WebUI

Open http://localhost:3000 in your browser.

### 2. Create Account

Sign up with any email (no verification needed - local only).

### 3. Chat with AI

Try your first prompt:

```
Write a Python function to calculate fibonacci numbers
```

The local LLM (Qwen3-Coder-30B) will respond - all processing happens on your Mac!

### 4. Upload Data (Intelligence Service)

Test the data analytics capabilities:

```bash
# Create sample CSV
cat > ~/sales.csv << EOF
date,product,amount,customer
2024-01-01,Widget A,1500,Acme Corp
2024-01-02,Widget B,2300,TechCo
2024-01-03,Widget A,1800,Globex
EOF

# Upload via API
curl -X POST http://localhost:8081/data/upload \
  -F "file=@~/sales.csv"
```

### 5. Query Your Data

```bash
# Ask a natural language question
curl -X POST http://localhost:8081/query/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "What is the total sales amount?"}'

# Execute SQL directly
curl -X POST http://localhost:8081/query/sql \
  -H "Content-Type: application/json" \
  -d '{"sql": "SELECT product, SUM(amount) FROM sales GROUP BY product"}'
```

### 6. Check Audit Logs

View what was logged:

```bash
# Audit logs are automatically created at:
ls intelligence/storage/audit/
ls brain/audit/

# Export for compliance
python scripts/audit_export.py export \
  --db-path intelligence/storage/audit/audit.db \
  --output ~/audit_export.csv \
  --days 1
```

## What's Running?

| Service | Port | Purpose |
|---------|------|---------|
| **Brain** | 8080 | LLM inference (Qwen3-Coder-30B) |
| **Intelligence** | 8081 | Data analytics & semantic search |
| **Body (Open WebUI)** | 3000 | Chat interface |

## Next Steps

### For Medical/Legal Use

1. **Enable audit logging** (already on by default)
   ```bash
   # Verify in infrastructure/pm2_config.json:
   # AUDIT_ENABLED=true
   # AUDIT_RETENTION_DAYS=2555
   ```

2. **Review audit documentation**: [Audit Logging Guide](Audit-Logging)

3. **Set up automated exports**: [Audit Export Guide](Audit-Export-Guide)

4. **Review HIPAA compliance**: [HIPAA Compliance](HIPAA-Compliance)

### For Development

1. **Run tests**: `pytest`
2. **Set up IDE**: [Development Setup](Development-Setup)
3. **Read architecture**: [Architecture Overview](Architecture-Overview)

### For Production

1. **Configure monitoring**: [Monitoring](Monitoring)
2. **Set up backups**: [Backup & Recovery](Backup-Recovery)
3. **Harden security**: [Security Best Practices](Security-Best-Practices)

## Common Commands

```bash
# Start services
make up

# Stop services
make down

# View logs
pm2 logs nebulus-brain
pm2 logs nebulus-intelligence
docker logs open-webui

# Restart a service
pm2 restart nebulus-brain

# Run tests
pytest

# Update to latest
git pull origin develop
pip install -r requirements.txt --upgrade
make down && make up
```

## Troubleshooting

### Brain won't start

```bash
# Check if port is in use
lsof -ti:8080 | xargs kill -9

# Check logs
pm2 logs nebulus-brain

# Restart
pm2 restart nebulus-brain
```

### Open WebUI not accessible

```bash
# Check Docker
docker ps

# Restart container
docker-compose -f body/docker-compose.yml restart
```

### Memory issues

The default model (Qwen3-Coder-30B) needs ~18GB RAM. If you have less:

1. Edit `brain/server.py`
2. Change default model to `llama3.1-8b` (~6GB)
3. Restart: `pm2 restart nebulus-brain`

## Getting Help

- **Documentation**: This wiki
- **Issues**: [GitHub Issues](https://github.com/jlwestsr/nebulus-edge/issues)
- **Logs**: `pm2 logs` and `docker logs`

---

**Last Updated**: February 6, 2026
**Version**: 0.1.0
