# Indicators of Compromise (IOCs)

## File Hashes
*(Collected from live samples — hash before you delete)*

## Network IOCs

| Type | Value | Context |
|---|---|---|
| Telegram Bot | `7672961096:AAFadp-XqIvcRWxDEKEgcQI2uRwOTAiJ2eg` | C2 notification |
| Telegram Chat ID | `8132392966` | Attacker's chat |
| URL | `https://dasarhitam.pages.dev/avs.txt` | Remote code payload |
| Email | `bomgranatbros@gmail.com` | vir.php phone-home |
| Email | `ressultku2612@gmail.com` | vir.php phone-home |

## File IOCs

| Filename Pattern | Type |
|---|---|
| `apache2-inits` | gsocket binary (fake name) |
| `apache2-inits.dat` | gsocket key file |
| `vir.php` | Webshell toolkit |
| Files with subtle typos in wp-includes/wp-admin | Planted webshells |

## Behavioral IOCs

- Process named `systemd-udevd` running as non-root user
- Base64-encoded commands in `.bashrc` files
- PHP files in CSS directories (`wp-admin/css/*.php`)
- Files with `.css.php` double extensions
- `Modify` timestamps at exactly `04:03:01` across different dates
- `Birth` timestamps clustered within a 3-minute window

## Attacker Identifiers

| Handle | Context |
|---|---|
| `berofc` | vir.php author ("coded by berofc") |
| `@J4W4.J4W4` | Instagram, referenced in vir.php |
| `@AWARENESSTEAM` | Referenced in .bashrc defacement |
| `dasarhitam.pages.dev` | Remote payload hosting |

## WordPress IOCs

- User ID 1 (`admin`) with empty roles (role stripped)
- `wp-cli-login-server` plugin active (passwordless login)
- `easy-code-manager` (FluentSnippets) active (arbitrary PHP execution)
