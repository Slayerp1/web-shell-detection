# Incident Response Playbook

## 5-Phase Response

### 1. DETECTION & ANALYSIS

**Identify web shell:**
```bash
# Search access logs
grep -i "shell\|cmd=" /var/log/apache2/access.log

# Find suspicious files
find /var/www -name "*.php" -mtime -7

# Check running processes
ps aux | grep www-data
```

**Validate compromise:**
- Confirm shell file exists
- Verify execution in logs
- Check network traffic evidence

### 2. CONTAINMENT

**Isolate affected system:**
```bash
# Take offline if critical
sudo shutdown -h now

# OR disable web service
sudo systemctl stop apache2
sudo systemctl stop nginx
```

**Preserve evidence:**
```bash
# Backup logs and files
tar -czf /evidence/compromise_backup.tar.gz /var/www/html/
```

### 3. ERADICATION

**Remove web shells:**
```bash
# Find and delete
find /var/www -type f -name "shell.php" -delete

# Verify removal
find /var/www -type f -mtime -1 -name "*.php"
```

**Patch vulnerability:**
```
- Update application
- Implement file upload restrictions
- Configure proper permissions
- Enable file type validation
```

### 4. RECOVERY

**Restore systems:**
```
- Restore from clean backup
- Reinstall web server
- Verify integrity
- Test functionality
```

### 5. POST-INCIDENT

**Documentation:**
- Incident report
- Timeline of events
- Root cause analysis
- Remediation steps
- Lessons learned

