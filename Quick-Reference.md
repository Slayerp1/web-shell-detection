# Web Shell Detection - Quick Reference

## Indicators of Web Shell Compromise

### Web Server Logs - Red Flags

```
POST requests to /upload.php, /admin/, /uploads/
┌─ 200 OK response (successful)
├─ Unusual User-Agent (curl/wget/python)
├─ No referrer or suspicious referrer
└─ Quick succession of requests

GET requests to suspicious .php files
├─ Repeated access pattern
├─ Command parameters (?cmd=, ?exec=)
├─ Base64/URL encoded payloads
└─ Off-hours activity

Unusual HTTP Methods:
├─ PUT requests (file upload)
├─ DELETE requests (cleanup)
├─ OPTIONS requests (reconnaissance)
└─ TRACE/CONNECT (unusual)
```

### Log Analysis Commands

```bash
# Find POST requests
grep "POST" /var/log/apache2/access.log

# Find suspicious User-Agents
grep -i "curl\|wget\|python" /var/log/apache2/access.log

# Find .php file access
grep "\.php" /var/log/apache2/access.log

# Find 200 responses to uploads
grep "/uploads.*200" /var/log/apache2/access.log

# Find missing referrer
grep ' "-" ' /var/log/apache2/access.log

# Find unusual HTTP methods
grep -E "PUT|DELETE|OPTIONS" /var/log/apache2/access.log

# Count requests by IP
awk '{print $1}' /var/log/apache2/access.log | sort | uniq -c | sort -rn

# Find suspicious query strings
grep "cmd=\|exec=\|system=" /var/log/apache2/access.log
```

---

## File System Indicators

### Find Recently Modified PHP Files

```bash
# Modified in last 24 hours
find /var/www -name "*.php" -mtime -1

# Modified between specific dates
find /var/www -name "*.php" -newermt "2025-07-01" ! -newermt "2025-08-01"

# Double extensions (suspicious)
find /var/www -name "*.php.jpg" -o -name "*.jpg.php"

# Suspicious filenames
find /var/www -name "shell*" -o -name "wso*" -o -name "c99*"
```

### Search for Web Shell Code

```bash
# Find eval() usage
grep -r "eval(" /var/www/html

# Find system execution functions
grep -r "shell_exec\|exec\|system\|passthru" /var/www/html

# Find base64 encoded payloads
grep -r "base64_decode" /var/www/html

# Find suspicious patterns
grep -r "phpinfo\|phpversion" /var/www/html
```

---

## Network Traffic Indicators

### Wireshark Filters

```
# PHP file requests
http.request.uri contains ".php"

# POST requests to uploads
http.request.method == "POST" && http.request.uri contains "upload"

# Suspicious User-Agents
http.user_agent contains "curl"
http.user_agent contains "wget"
http.user_agent contains "python"

# Unusual HTTP methods
http.request.method == "PUT"
http.request.method == "DELETE"

# Command parameters
http.request.uri contains "cmd="
http.request.uri contains "exec="
```

---

## System Log Indicators

### Auditd - File System Events

```bash
# Search audit logs
ausearch -k web_shell

# Watch for file creation/modification in web directories
ausearch -m FILE_OPERATION -k web_activity

# Look for exec syscalls from web processes
ausearch -c apache2 -m EXECVE
ausearch -c nginx -m EXECVE
```

### Process Execution Red Flags

```bash
# Web process spawning shell
apache2 -> /bin/bash
www-data -> /bin/sh
nginx -> /bin/bash

# Web process running commands
apache2 -> whoami
www-data -> id
nginx -> cat /etc/passwd
```

---

## Investigation Checklist

- [ ] Review web server access logs for anomalies
- [ ] Check for suspicious POST requests
- [ ] Analyze unusual User-Agents and IPs
- [ ] Search filesystem for recently modified files
- [ ] Look for suspicious PHP extensions/names
- [ ] Grep for eval() and execution functions
- [ ] Examine network traffic in Wireshark
- [ ] Check auditd logs for file/process events
- [ ] Correlate events across log sources
- [ ] Extract shell code for analysis
- [ ] Check for backdoor user accounts
- [ ] Review system cron jobs
- [ ] Check SSH authorized_keys
- [ ] Look for persistence mechanisms
- [ ] Document timeline of events

---

## Common Web Shell Patterns

### PHP Web Shells

**Indicators:**
```
<?php system($_GET['cmd']); ?>
<?php eval($_REQUEST['cmd']); ?>
<?php shell_exec($_POST['cmd']); ?>
<?php passthru($_GET['cmd']); ?>
```

**Search for:**
```bash
grep -r "system\|eval\|shell_exec\|passthru" *.php
grep -r "\$_GET\[" *.php
grep -r "\$_POST\[" *.php
grep -r "base64_decode" *.php
```

### ASPX Web Shells

**Common locations:**
```
\inetpub\wwwroot\aspnet_client\
\inetpub\wwwroot\owa\auth\
\install_path\FrontEnd\HttpProxy\
```

**Indicators:**
```
aspnetclient_log.aspx
shell.aspx
cmd.aspx
```

### JSP Web Shells

**Common locations:**
```
/var/lib/tomcat/webapps/ROOT/
/opt/tomcat/webapps/
```

**Indicators:**
```
<%Runtime.getRuntime().exec(request.getParameter("cmd"));%>
<%java.lang.Runtime.getRuntime().exec(...);%>
```

---

## Quick Investigation Steps

### Step 1: Get Timeline
```bash
ls -lart /var/www/html/ | tail -20  # Recently modified
```

### Step 2: Find Suspicious Files
```bash
find /var/www -type f -name "*.php" -mtime -7
```

### Step 3: Check Logs
```bash
tail -f /var/log/apache2/access.log | grep "cmd="
```

### Step 4: Extract Shell Code
```bash
grep -A5 "<?php" /var/www/html/uploads/shell.php
```

### Step 5: Check Permissions
```bash
ls -la /var/www/html/uploads/  # Look for world-writable
```

---

## One-Liner Hunts

```bash
# Find all PHP files modified today
find /var/www -name "*.php" -mtime 0

# Find PHP files with suspicious functions
grep -r "exec\|system\|shell_exec" /var/www/html --include="*.php"

# Find base64 in PHP files
grep -r "base64" /var/www/html --include="*.php"

# Find suspicious .php.jpg files
find /var/www -name "*.php.*" -type f

# Count POST requests by IP
grep "POST" /var/log/apache2/access.log | awk '{print $1}' | sort | uniq -c | sort -rn
```

---

## Reference Tables

### Response Codes Meaning

| Code | Meaning | Suspicious? |
|------|---------|-------------|
| 200 | OK | Yes (if POST to upload) |
| 201 | Created | Yes (file created) |
| 204 | No Content | Yes (possible execution) |
| 301/302 | Redirect | Maybe |
| 400 | Bad Request | Possible recon |
| 403 | Forbidden | Auth bypass attempt |
| 404 | Not Found | Directory fuzzing |
| 500 | Server Error | Possible exploit failure |

### Suspicious HTTP Methods

| Method | Normal | Suspicious |
|--------|--------|-----------|
| GET | Retrieve files | Accessing shell |
| POST | Form submission | Uploading shell |
| PUT | WebDAV upload | Uploading shell |
| DELETE | Remove file | Cleanup |
| OPTIONS | Methods check | Recon |
| HEAD | Get headers | Recon |

