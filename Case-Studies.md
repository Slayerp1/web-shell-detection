# Real-World Web Shell Case Studies

## Case 1: Hafnium - ProxyLogon (2021)

**Target:** Microsoft Exchange Servers  
**Vulnerability:** ProxyLogon (RCE)  
**Shell Type:** ASPX  

**Attack Timeline:**
```
1. Exploit ProxyLogon vulnerability
2. Upload ASPX web shell to \inetpub\wwwroot\aspnet_client\
3. Execute reconnaissance commands
4. Dump email data
5. Create backdoor users
6. Move laterally to other systems
```

**Evidence in Logs:**
```
POST /api/internal/discovery.svc  200
PUT /aspnet_client/shell.aspx      201
GET /aspnet_client/shell.aspx?cmd=whoami  200
POST /autodiscover/autodiscover.xml  200 (modified)
```

**Detection:**
- ASPX files in aspnet_client directory
- POST requests followed by web shell access
- Unusual HTTP methods (PUT)
- Response codes: 201 (created)

---

## Case 2: Conti Ransomware (2021)

**Target:** Exchange Servers  
**Vulnerability:** Similar ProxyLogon  
**Shell:** aspnetclient_log.aspx  

**Timeline:**
```
Minute 0: ProxyLogon exploit
Minute 1: Primary shell upload (aspnetclient_log.aspx)
Minute 2: Backup shell upload (different location)
Minute 3: Network reconnaissance
Minute 5: Lateral movement begins
```

**Key Indicators:**
```
Multiple ASPX files in aspnet_client/
Rapid succession of requests (automated)
Backup shells in multiple locations
Process execution under IIS service account
```

**Impact:**
```
- Reconnaissance of domain
- Compromise of domain controllers
- Ransomware deployment
- Data exfiltration
- Encrypted systems
```

---

## Case 3: WordPress Plugin Vulnerability

**Target:** WordPress Site  
**Vulnerability:** Insecure File Upload Plugin  
**Shell:** wp-content/uploads/2025/07/shell.php  

**Attack:**
```
1. Attacker finds WordPress site
2. Finds vulnerable file upload plugin
3. Uploads shell disguised as image (shell.php.jpg)
4. Accesses shell via direct URL
5. Modifies WordPress theme (functions.php)
6. Creates persistent backdoor
```

**Evidence:**
```
POST /wp-admin/upload.php?async-upload  200
GET /wp-content/uploads/2025/07/shell.php.jpg?cmd=id  200
POST /wp-content/themes/active/functions.php  200 (modification)
grep "<?php" wp-content/themes/active/functions.php (shell code added)
```

**Timeline:**
```
14:23:45 - Upload request in logs
14:23:46 - File appears on disk
14:24:00 - First shell access
14:25:00 - Theme modification
```

