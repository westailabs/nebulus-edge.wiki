# Audit Logging

Nebulus Edge implements comprehensive, HIPAA-compliant audit logging for all data access and AI operations.

## Overview

**Why Audit Logging?**
- Medical practices require audit trails to prove PHI was not accessed inappropriately (HIPAA requirement)
- Law firms need evidence of data access for attorney-client privilege compliance
- Enables Business Associate Agreements (BAA) with healthcare providers

**Architecture**: Hybrid middleware + dependency injection
- **Middleware**: Automatically enriches all requests with audit context (cannot be bypassed)
- **Route Logging**: Explicit business-level audit events for domain operations

## Configuration

### Environment Variables

Set in `infrastructure/pm2_config.json`:

```json
{
  "env": {
    "AUDIT_ENABLED": "true",
    "AUDIT_RETENTION_DAYS": "2555",
    "AUDIT_DEBUG": "false"
  }
}
```

| Variable | Default | Description |
|----------|---------|-------------|
| `AUDIT_ENABLED` | `true` | Enable/disable audit logging |
| `AUDIT_RETENTION_DAYS` | `2555` | Retention period (7 years for HIPAA) |
| `AUDIT_DEBUG` | `false` | Log full request/response bodies (DEVELOPMENT ONLY) |

### Storage Locations

```
brain/audit/audit.db                       # Brain service audit logs
intelligence/storage/audit/audit.db        # Intelligence service audit logs
```

## What Gets Logged

### Brain Service (LLM Inference)

| Route | Event Type | Details |
|-------|-----------|---------|
| `/v1/chat/completions` | `QUERY_NATURAL` | model, message_count, prompt_length, response_length, max_tokens, temperature, duration_ms, request_hash, response_hash |
| `/v1/models` | `DATA_VIEW` | action="list_models" |

### Intelligence Service (Data Analytics)

| Route | Event Type | Details |
|-------|-----------|---------|
| `/data/upload` | `DATA_UPLOAD` | rows_imported, columns, pii_detected, records_embedded, request_hash, response_hash |
| `/data/upload` (if PII) | `PII_DETECTED` | pii_types, records_affected, columns_with_pii |
| `/data/tables/{id}` DELETE | `DATA_DELETE` | table_name |
| `/query/ask` | `QUERY_NATURAL` | question_hash, classification, sql_used, rows_returned |
| `/query/sql` | `QUERY_SQL` | sql_hash, rows_returned, success/error |
| `/query/similar` | `QUERY_SEMANTIC` | query_hash, table_name, rows_returned |

### Audit Event Fields

Every audit event includes:

- `event_type` - Type of operation (DATA_UPLOAD, QUERY_SQL, etc.)
- `timestamp` - ISO 8601 timestamp
- `user_id` - User identifier (from X-User-ID header or "appliance-admin")
- `session_id` - Session/conversation ID (from X-Session-ID header)
- `ip_address` - Client IP address
- `resource` - Resource accessed (table name, endpoint, etc.)
- `action` - Specific action performed
- `details` - JSON object with operation-specific details
- `success` - Boolean success/failure flag
- `error_message` - Error details if failed
- `request_hash` - SHA-256 hash of request body
- `response_hash` - SHA-256 hash of response body

## SHA-256 Hashing Strategy

**Purpose**: Verify request/response integrity without storing sensitive data

**How it works**:
1. Middleware computes SHA-256 of full request body → stored as `request_hash`
2. Middleware computes SHA-256 of full response body → stored as `response_hash`
3. Hashes are included in audit log `details` JSON field
4. Full bodies are NOT stored (unless `AUDIT_DEBUG=true`)

**Benefits**:
- Detect tampering or data modifications
- Verify request/response integrity
- Comply with privacy requirements (no PII/PHI in logs)
- Enable forensic analysis without exposing sensitive data

## Compliance Export

### Exporting Audit Logs

Generate signed CSV exports for compliance audits:

```bash
# Export last 30 days
python scripts/audit_export.py export \
  --db-path intelligence/storage/audit/audit.db \
  --output /var/backups/audit_$(date +%Y%m%d).csv \
  --days 30

# Export specific date range (alternative)
python scripts/audit_export.py export \
  --db-path brain/audit/audit.db \
  --output /var/backups/brain_audit_202602.csv \
  --start-date "2026-02-01" \
  --end-date "2026-02-28"
```

### Export Artifacts

Three files are generated:

1. **CSV File** (`audit_YYYYMMDD.csv`) - Audit records in CSV format
2. **Signature File** (`audit_YYYYMMDD.csv.sig`) - HMAC-SHA256 signature (64 bytes hex)
3. **Metadata File** (`audit_YYYYMMDD.csv.meta.json`) - Export metadata

**Metadata includes**:
```json
{
  "export_timestamp": "2026-02-06T01:25:51.266987",
  "start_date": "2026-02-05T01:25:51.266642",
  "end_date": "2026-02-06T01:25:51.266642",
  "record_count": 5,
  "csv_hash": "8d28e0a405223c8a74753aed31b3d2083b0141879ef0e65594adaf67f3935c63",
  "signature_algorithm": "HMAC-SHA256"
}
```

### Verifying Exports

Verify export integrity and detect tampering:

```bash
python scripts/audit_export.py verify \
  --csv /var/backups/audit_20260206.csv
```

**Verification checks**:
- ✅ CSV file hash matches metadata
- ✅ HMAC signature is valid
- ⚠️ Reports tampering if either check fails

**Exit codes**:
- `0` - Export is valid, no tampering detected
- `1` - Tampering detected or verification failed

## User & Session Tracking

### Open WebUI Integration

When using Open WebUI, audit logs automatically capture:

```
X-User-ID: user@example.com          # User email from Open WebUI
X-Session-ID: conversation-abc-123    # Conversation/session ID
```

### Single-Appliance Mode

Default behavior when headers are missing:

- `user_id`: `"appliance-admin"`
- `session_id`: Auto-generated UUID per conversation
- `ip_address`: Always captured (127.0.0.1 for local, real IP for remote)

## Performance Impact

**Measured overhead per request**:
- Middleware context setup: 2-5ms (UUID generation, header parsing)
- SHA-256 hashing: 1-2ms (typical <100KB bodies)
- SQLite insert: 1-2ms (indexed, non-blocking)
- **Total: <10ms** (meets design requirement)

**Optimizations**:
- FastAPI handles SQLite writes in threadpool (non-blocking)
- AuditLogger reuses connections via context managers
- Indices on timestamp, event_type, user_id for fast queries
- Health check routes excluded from audit to reduce noise

## Security Considerations

### Threats Mitigated

✅ **Unauthorized data access** - All queries logged with user/IP
✅ **Data tampering** - SHA-256 hashes detect modifications
✅ **Export forgery** - HMAC signatures prevent fake reports
✅ **PII exposure** - Full bodies not logged by default

### Threats NOT Mitigated (Future Work)

⚠️ **Insider attacks with audit DB access** - Need OS-level controls
⚠️ **Database-level tampering** - Need write-once storage
⚠️ **Key compromise** - HMAC key stored in application memory

### Production Hardening (Phase 2)

Recommended security enhancements:

- [ ] Secure key management (HashiCorp Vault, AWS KMS)
- [ ] Key rotation policy
- [ ] Access control on audit endpoints
- [ ] Encrypted audit database at rest
- [ ] Audit log forwarding to SIEM
- [ ] Immutable audit log storage (WORM)

## Automated Exports (Optional)

Set up a cron job for monthly exports:

```bash
# Add to crontab (crontab -e)
0 0 1 * * /path/to/venv/bin/python /path/to/scripts/audit_export.py export \
  --db-path /path/to/intelligence/storage/audit/audit.db \
  --output /var/backups/audit_$(date +\%Y\%m).csv \
  --days 30
```

## Querying Audit Logs Directly

For advanced analysis, query SQLite directly:

```python
import sqlite3
from pathlib import Path

db_path = Path("intelligence/storage/audit/audit.db")
conn = sqlite3.connect(db_path)
cursor = conn.cursor()

# Get all uploads by a specific user
cursor.execute("""
    SELECT timestamp, resource, details
    FROM audit_log
    WHERE event_type = 'data_upload'
      AND user_id = 'user@example.com'
    ORDER BY timestamp DESC
""")

for row in cursor.fetchall():
    print(row)

conn.close()
```

## Troubleshooting

### Issue: No audit logs being created

**Check**:
1. Verify `AUDIT_ENABLED=true` in PM2 config
2. Check service startup logs for audit initialization messages
3. Verify storage directories exist and are writable

```bash
ls -la intelligence/storage/audit/
ls -la brain/audit/
```

### Issue: Export verification fails

**Possible causes**:
1. CSV file was modified after export
2. Signature file is missing or corrupted
3. Wrong secret key (if AUDIT_SECRET_KEY env var changed)

**Solution**: Re-export from source database

### Issue: Large audit database files

**Solution**: Purge old logs (maintains retention policy):

```python
from nebulus_core.intelligence.core.audit import AuditLogger
from pathlib import Path

audit_logger = AuditLogger(db_path=Path("intelligence/storage/audit/audit.db"))
deleted_count = audit_logger.purge_old_logs(days=2555)  # 7 years
print(f"Deleted {deleted_count} old audit events")
```

## Related Documentation

- [HIPAA Compliance Guide](HIPAA-Compliance)
- [Security Best Practices](Security-Best-Practices)
- [Intelligence API Reference](Intelligence-API-Reference)
- [Backup & Recovery](Backup-Recovery)

---

**Last Updated**: February 6, 2026
**Version**: 0.1.0
