# Proactive Web Shell Hunting

## Content-Based Hunting

### Search for Dangerous Functions

```bash
# Shell_exec function
grep -r "shell_exec" /var/www --include="*.php"

# Eval usage
grep -r 'eval\(' /var/www --include="*.php"

# System function
grep -r "system(" /var/www --include="*.php"

# Backticks (command execution)
grep -r '`.*`' /var/www --include="*.php"

# Entire pattern
grep -rE "shell_exec|eval\(|system\(|passthru|exec\(" /var/www
```

### Search for Obfuscation

```bash
# Base64 encoding
grep -r "base64_decode" /var/www --include="*.php"

# Gzip compression
grep -r "gzinflate\|gzuncompress\|gzdeflate" /var/www --include="*.php"

# String operations
grep -r "strrev\|str_rot13\|chr(" /var/www --include="*.php"

# Variable variables
grep -r '\$\$' /var/www --include="*.php"
```

## Behavior-Based Hunting

### Unusual File Characteristics

```bash
# Recently modified files
find /var/www -type f -name "*.php" -mtime -7 -ls

# Files matching shell names
find /var/www -type f \( -name "*shell*" -o -name "*admin*" -o -name "*cmd*" \)

# Double extensions
find /var/www -type f -name "*.php.*"

# Executable uploads
find /var/www/uploads -type f -executable
```

### Unusual Permissions

```bash
# World-writable files
find /var/www -type f -perm -002

# World-readable executables  
find /var/www -type f -perm /111 -readable

# Recent permission changes
find /var/www -type f -cmin -60
```

## Log-Based Hunting

### Access Log Hunting

```bash
# Shells accessed from external IPs
grep -v "192.168\|10.0\|127.0" /var/log/apache2/access.log | grep ".php"

# Uploads with unusual user-agents
grep "curl\|wget\|python" /var/log/apache2/access.log

# Command parameter access
grep -E "cmd=|exec=|system=" /var/log/apache2/access.log

# Unusual response sizes
awk '$10 > 5000' /var/log/apache2/access.log
```

### Error Log Hunting

```bash
# PHP errors in error logs
grep "Fatal error\|Warning\|Parse error" /var/log/apache2/error.log

# Undefined variable errors
grep "Undefined\|Notice" /var/log/apache2/error.log

# Execution errors
grep "Command.*not found" /var/log/apache2/error.log
```

