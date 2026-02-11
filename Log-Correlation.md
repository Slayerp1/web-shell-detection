# Log Correlation & Timeline Reconstruction

## Multiple Data Sources

```
Web Server Logs
     ↓
     + File System Events (find output)
     + Audit Logs (auditd)
     + Network Traffic (Wireshark)
     + Process Logs (ps, strace)
     ↓
Unified Timeline & Attack Sequence
```

## Correlation Example

### Timeline Reconstruction

```
14:32:10 - POST /upload.php (Apache log)
           ├─ IP: 10.10.10.100
           ├─ User-Agent: curl/7.68.0
           └─ Response: 200
           
14:32:11 - File created: /var/www/html/uploads/shell.php (Auditd)
           ├─ Size: 45 bytes
           ├─ Owner: www-data
           └─ Mode: 0644
           
14:32:15 - GET /uploads/shell.php?cmd=whoami (Apache log)
           ├─ Response: 200
           ├─ Response size: 234 bytes (unusual)
           └─ User-Agent: curl/7.68.0
           
14:32:16 - Apache process spawns /bin/sh (Auditd)
           ├─ Parent: apache2
           ├─ Command: whoami
           └─ User: www-data
           
14:32:17 - Response with 'root' (Wireshark)
           └─ Confirming command execution
```

### Investigation Steps

**1. Start with Web Log Anomaly**
```bash
grep "curl.*200" /var/log/apache2/access.log
```

**2. Check File System Timing**
```bash
find /var/www -name "*.php" -newermt "2025-07-23 14:32"
```

**3. Correlate with Auditd**
```bash
ausearch -ts 2025-07-23_14:32:10 | grep web
```

**4. Verify Network Traffic**
```
Wireshark filter: ip.src == 10.10.10.100
```

**5. Create Unified Timeline**
```
14:32:10 - Web log POST
14:32:11 - File created (auditd)
14:32:15 - Shell accessed (web log)
14:32:16 - Process spawned (auditd)
14:32:17 - Response sent (network)
```

