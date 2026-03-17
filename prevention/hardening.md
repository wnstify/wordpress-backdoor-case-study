# Prevention & Hardening

## What Would Have Prevented This Attack

### 1. Disable PHP Dangerous Functions
In `php.ini`:
```ini
disable_functions = exec,passthru,shell_exec,system,proc_open,popen,curl_exec,curl_multi_exec
```
This would have neutralized ALL webshells — they rely on command execution functions.

### 2. Restrict File Uploads
- Block PHP execution in upload directories via web server config
- Monitor for new PHP files in non-standard locations

### 3. Remove Unnecessary Plugins
- `wp-cli-login-server` provides passwordless admin login — remove in production
- `easy-code-manager` allows arbitrary PHP execution — use with extreme caution
- Deactivated plugins can still have exploitable endpoints

### 4. WordPress File Integrity Monitoring
Run `wp core verify-checksums` on a cron schedule and alert on any warnings.

### 5. Disable Shell Access
If a site user doesn't need SSH:
```bash
usermod -s /usr/sbin/nologin username
```
This prevents the .bashrc backdoor from ever executing.

### 6. Web Application Firewall (WAF)
A WAF would catch:
- Webshell upload attempts
- Command injection patterns
- Suspicious PHP function calls in POST data

### 7. File Change Monitoring
Use inotifywait, AIDE, or similar to alert on new PHP files in core directories:
```bash
inotifywait -m -r -e create -e modify --include '\.php$' /var/www/site/wp-includes/ /var/www/site/wp-admin/
```

## What DID Work (Webnestify/Enhance Defenses That Held)

The server was managed by [Webnestify](https://webnestify.cloud) using the [Enhance](https://enhance.com) control panel. These platform-level defenses contained the attacker:

1. **User isolation** — each site runs as its own Linux user; the attacker couldn't read /etc/shadow or access other sites
2. **Standard SUID binaries** — no misconfigured setuid programs to exploit
3. **Patched system** — sudo, kernel, and all packages kept up to date
4. **Site-level containerization** — blast radius limited to a single site; dozens of other hosted sites were completely unaffected
5. **Rapid incident response** — Webnestify identified and neutralized the full compromise within one hour of the customer report, while simultaneously on a call with the customer

## Lessons Learned

1. **`wp core verify-checksums` is your friend** — it caught all 12 planted files
2. **Check Birth timestamps, not Modify** — attackers routinely fake modification dates
3. **Plugin audit matters** — active code execution plugins are high-risk
4. **gsocket is increasingly common** — process name masquerading is the new normal
5. **Automated deployment** — 9 files in 3 minutes = scripted attack, not manual
