# File System Analysis for Web Shells

## Common Upload Directories

```
Apache (Linux):
  /var/www/html/uploads/
  /var/www/html/admin/
  /var/www/html/images/
  
Nginx (Linux):
  /usr/share/nginx/html/uploads/
  /var/www/uploads/
  
IIS (Windows):
  C:\inetpub\wwwroot\uploads\
  C:\inetpub\wwwroot\admin\
  
WordPress:
  /wp-content/uploads/
  /wp-content/plugins/
  /wp-content/themes/
```

## Find Recently Modified Files

```bash
# Last 24 hours
find /var/www -name "*.php" -mtime -1

# Between dates
find /var/www -name "*.php" -newermt "2025-07-01" ! -newermt "2025-08-01"

# Specific directory
find /var/www/html/uploads -type f -mtime -7
```

## Suspicious File Characteristics

```
Double Extensions:
  shell.php.jpg
  shell.jpg.php
  image.php.png

Suspicious Names:
  shell.php
  c99.php
  wso.php
  r57.php
  cmd.php
  system.php

Random Names:
  a1b2c3.php
  xyz123.php
  tmp_file_12345.php
```

## Search for Malicious Code

```bash
# Find eval usage
grep -r "eval(" /var/www/html

# Find execution functions
grep -r "shell_exec\|exec\|system\|passthru" /var/www/html

# Find base64 decode
grep -r "base64_decode" /var/www/html

# Find assert function
grep -r "assert(" /var/www/html

# Find create_function
grep -r "create_function" /var/www/html
```

## File Metadata Analysis

```bash
# List files with creation/modification times
ls -lart /var/www/html/uploads/

# Check file permissions
stat shell.php

# Check file type
file shell.php

# Extract strings from binary
strings suspicious_file.jpg | grep "php\|eval\|system"
```

## String Searching Across Files

```bash
# Find <?php tags
find /var/www -type f -exec grep -l "<?php" {} \;

# Find obfuscated PHP
find /var/www -type f -exec grep -l "base64_decode\|gzinflate\|gzcompress" {} \;

# Find command execution
grep -r "Runtime.getRuntime\|ProcessBuilder" /var/www/
```

