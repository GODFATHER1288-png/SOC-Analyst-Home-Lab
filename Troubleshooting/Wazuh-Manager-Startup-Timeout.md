# Wazuh Manager — Startup Timeout Troubleshooting

**Environment:** Ubuntu Server 24.04, Wazuh SIEM, Oracle VirtualBox

### Problem
Wazuh Dashboard displayed API connection errors, and the Wazuh Manager service failed to start.

### Root Cause
The Manager service exceeded its 45-second startup timeout (`Result=timeout`).

### Solution
Increased the systemd startup timeout from 45 to 180 seconds using:

```ini
[Service]
TimeoutStartSec=180
```

### Verification
- Wazuh Manager, Indexer, and Dashboard: Active.
- Wazuh API (55000): HTTP 401 — responding.
- Wazuh Indexer (9200): HTTP 401 — responding.
- Dashboard access successfully restored.

**Result:** Resolved.

**Note:** The separate intermittent SSH connectivity issue was not conclusively diagnosed.
