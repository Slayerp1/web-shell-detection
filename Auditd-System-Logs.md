# Auditd & System Log Analysis

## Auditd for Web Shell Detection

### Installation

```bash
sudo apt install auditd
sudo systemctl start auditd
```

### Audit Rules for Web Directories

```bash
# Monitor file creation in uploads
auditctl -w /var/www/html/uploads/ -p wa -k web_uploads

# Monitor file execution
auditctl -w /var/www/html/ -p x -k web_exec

# Monitor system calls
auditctl -a always,exit -F arch=b64 -S execve -k shell_commands
```

### Search Audit Logs

```bash
# Search for web shell rule
ausearch -k web_uploads

# Look for file creation events
ausearch -m FILE_OPERATION -k web_uploads

# Find exec syscalls from web process
ausearch -c apache2 -m EXECVE

# Timeline of events
ausearch -ts recent | grep web_uploads
```

### Audit Log Indicators

```
type=CREATE name=/uploads/shell.php
type=CHANGE attr.permittedmask
type=EXECVE exe=/bin/sh cmd=whoami
type=CONNECT peer.addr=10.10.10.100
```

## System Process Logs

### Check Running Processes

```bash
# Web server spawning shell
ps aux | grep apache2
ps aux | grep nginx

# Look for unexpected child processes
ps -ppid <apache_pid> -o pid,cmd

# Check for suspicious processes
ps aux | grep -E "bash|sh|nc|curl|wget" | grep -v grep
```

### System Call Tracing

```bash
# Trace web server process
strace -p <apache_pid> -o output.txt

# Watch for file operations
strace -e open,openat -p <nginx_pid>

# Watch for execve (command execution)
strace -e execve -p <www-data_pid>
```

## Cron Job Analysis

```bash
# Check system cron
cat /etc/crontab

# Check user cron (www-data)
crontab -u www-data -l

# Check cron logs
grep CRON /var/log/syslog

# Look for web shell persistence
cat /var/spool/cron/crontabs/www-data
```

## User and Authentication Logs

```bash
# Check system users
cat /etc/passwd | grep bash

# Look for new users created by attacker
grep "useradd\|adduser" /var/log/auth.log

# Check sudo access
grep sudo /var/log/auth.log

# SSH keys in authorized_keys
cat ~/.ssh/authorized_keys
```

