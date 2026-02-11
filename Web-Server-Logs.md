# Web Server Log Analysis for Web Shells

## Apache Log Format

```
10.10.10.100 - - [23/Jul/2025:14:32:10] "POST /upload.php HTTP/1.1" 200 1234 "-" "curl/7.68.0"
│             │ │                        │                          │   │      │              │
├─ Client IP  │ │ Timestamp              │ Status Code              │   │      │              └─ User-Agent
├─ Remote ID  │ │                        │                          │   │      └─ Referrer
└─ Auth User  │ └─ Request Line          │                          │   └─ Response Size
              └─ (blank)                 │                          └─ HTTP Version
                                         └─ Successful Upload (200)

```

## Suspicious Patterns

### POST Requests to Uploads

```
POST /upload.php         200  1234  ← File uploaded
POST /admin/upload       200  2341  ← Admin upload
POST /api/upload         200  543   ← API upload
GET /uploads/shell.php   200  5432  ← Shell accessed (large response)
GET /uploads/shell.php?cmd=id  200 1200 ← Command execution
```

### Unusual Response Codes

```
200 → OK (Normal, but suspicious after upload)
201 → Created (File creation)
204 → No Content (Command execution, no output)
400 → Bad Request (Malformed input, testing)
403 → Forbidden (Auth bypass attempt)
404 → Not Found (Directory fuzzing)
500 → Server Error (Exploitation attempt failure)
```

### Suspicious User-Agents

```
curl/7.x.x          ← Command-line tool (not browser)
wget/1.x.x          ← Download utility
python-requests     ← Python library
Go-http-client      ← Custom tool
Mozilla/4.0         ← Outdated (2001)
```

## Log Analysis Commands

```bash
# Find all POST requests
grep "POST" /var/log/apache2/access.log | head -20

# Find suspicious User-Agents
grep -i "curl\|wget\|python" access.log

# Find .php file access
grep "\.php" access.log

# Count requests per IP
awk '{print $1}' access.log | sort | uniq -c | sort -rn

# Find 200 responses with large payloads
awk '$9 == 200 && $10 > 5000' access.log

# Search for command parameters
grep -E "cmd=|exec=|system=" access.log

# Find missing referrer (direct access)
grep ' "-" ' access.log

# Timeline of specific IP
grep "10.10.10.100" access.log
```

## Nginx Log Format

```
10.10.10.100 - - [23/Jul/2025:14:32:10 +0000] "POST /upload.php HTTP/1.1" 200 1234 "-" "curl/7.68.0"
```

Similar to Apache, same indicators apply.

## IIS Log Format

```
2025-07-23 14:32:10 10.10.10.100 POST /upload.php 200 0 192.168.1.1 curl/7.68.0
```

Same attack patterns, different order.

## Detection Rules

**Rule 1: Suspicious File Upload**
```
Condition:
  POST /upload OR POST /api/upload
  AND Response = 200
  AND Size > 100
  
Alert: Potential file upload
```

**Rule 2: Web Shell Access**
```
Condition:
  GET *.php (in /uploads, /temp, /admin)
  AND cmd= parameter
  AND curl User-Agent
  
Alert: Likely web shell execution
```

**Rule 3: Unusual HTTP Methods**
```
Condition:
  PUT OR DELETE
  AND not normal WebDAV
  
Alert: Unusual method
```

