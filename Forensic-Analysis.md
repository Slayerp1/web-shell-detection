# Forensic Analysis & Timeline Reconstruction

## Evidence Collection

```bash
# Collect file metadata
find /var/www -type f -newermt "2025-07-01" ! -newermt "2025-08-01" \
    -exec ls -lh {} \; > web_files.txt

# Copy suspicious files
cp -r /var/www/html/uploads/ /evidence/uploads_backup/

# Hash files for integrity
sha256sum /var/www/html/uploads/*.php > /evidence/hashes.txt

# Collect logs
cp /var/log/apache2/access.log* /evidence/
cp /var/log/audit/audit.log* /evidence/
```

## Timeline Creation

```bash
# Create unified timeline
(
  echo "Apache access log:"
  grep "POST.*upload" /var/log/apache2/access.log | head -5
  echo ""
  echo "Auditd events:"
  ausearch -k web_uploads | head -5
  echo ""
  echo "File modification:"
  find /var/www -name "*.php" -mtime -1 -ls
) > /evidence/timeline.txt
```

## Analysis Procedures

**Step 1: Identify Initial Compromise**
```
What: First suspicious web log entry
When: Timestamp of initial POST
Who: Source IP address
How: Upload path and method
```

**Step 2: Locate Shell Files**
```
Find: shell.php, newly created files
Verify: Code content matches shell patterns
Calculate: Hash for uniqueness
```

**Step 3: Trace Execution**
```
When: First GET request to shell
Commands: Extract from logs
Output: Response sizes/content
Frequency: Execution pattern
```

**Step 4: Assess Impact**
```
Scope: What systems accessed
Persistence: Backup shells created
Data: What was accessed/exfiltrated
Duration: How long shell existed
```

