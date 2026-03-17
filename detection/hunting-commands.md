# Detection & Hunting Commands

## WordPress Checksum Verification
The single most effective detection method used in this case:

```bash
wp core verify-checksums --include-root
```

This compares every file against the official WordPress checksums and flags:
- Files that shouldn't exist (planted webshells)
- Files that have been modified (injected code)

## Search for Base64 in Shell Config Files

```bash
# Find base64-encoded payloads in shell startup files
grep -rl 'base64.*bash' /var/www/*/.bashrc 2>/dev/null
grep -rl 'base64.*bash' /home/*/.bashrc 2>/dev/null
grep -rl 'base64' /etc/profile.d/ 2>/dev/null
```

## Search for Webshells

```bash
# Common webshell signatures
grep -rl 'eval(base64_decode' /var/www/ 2>/dev/null
grep -rl 'system(\$_' /var/www/ 2>/dev/null
grep -rl 'exec(\$_' /var/www/ 2>/dev/null
grep -rl 'proc_open' /var/www/ --include='*.php' 2>/dev/null
grep -rl 'passthru' /var/www/ --include='*.php' 2>/dev/null

# PHP files in non-PHP directories
find /var/www/ -path '*/css/*.php' 2>/dev/null
find /var/www/ -name '*.css.php' -o -name '*.js.php' 2>/dev/null

# PHP files in uploads
find /var/www/*/uploads -name '*.php' 2>/dev/null
```

## Detect Disguised Processes

```bash
# Find processes masquerading as system services
# Real systemd-udevd runs as root; fake ones run as site users
ps aux | grep systemd-udevd | grep -v root | grep -v grep

# Find apache2-inits processes
ps aux | grep apache2-inits | grep -v grep

# Compare process name vs binary path
ls -la /proc/*/exe 2>/dev/null | grep -v '/usr/'
```

## Detect gsocket Backdoors

```bash
# Search for gsocket binaries and key files
find / -name '*.dat' -path '*/.config/init/*' 2>/dev/null
find / -name 'apache2-inits*' 2>/dev/null
find / -path '*/.config/init/*' 2>/dev/null

# Check for GS_ARGS environment variable
grep -r 'GS_ARGS' /var/www/ 2>/dev/null
grep -r 'GS_ARGS' /home/ 2>/dev/null
```

## Timestamp Anomaly Detection

```bash
# Files where Birth time differs significantly from Modify time
# (indicates timestamp spoofing)
find /var/www/ -name '*.php' -exec stat --format='%n Birth:%w Modify:%y' {} \; 2>/dev/null |
  awk -F'[: ]' '{if ($3 != $7) print}'

# Files with suspiciously uniform modify times (e.g., all at 04:03:01)
stat /var/www/*/public_html/wp-includes/*/*.php 2>/dev/null | grep 'Modify:.*04:03:01'
```

## WordPress-Specific Checks

```bash
# List all admin users
wp user list --role=administrator --fields=ID,user_login,user_email,user_registered

# Users with no role (suspicious)
wp user list --fields=ID,user_login,roles | grep -E '\t$'

# Recently modified core files
find wp-includes/ wp-admin/ -name '*.php' -newer wp-config-sample.php

# Check for Telegram bot tokens in code
grep -rl 'api.telegram.org/bot' /var/www/ 2>/dev/null
```
