# Attack Timeline

## Environment
- **Server**: Ubuntu 24.04.4 LTS (Kernel 6.8.0-101)
- **Web Server**: OpenLiteSpeed
- **CMS**: WordPress 6.9.4
- **Hosting Panel**: [Enhance](https://enhance.com)
- **Managed by**: [Webnestify](https://webnestify.cloud)
- **Site**: WooCommerce store (tiles/flooring)

## Timeline

### March 11, 2026 — Initial Compromise

| Time (UTC) | Event | Evidence |
|---|---|---|
| 10:33:38 | First webshell planted: `wp-admin/css/ppg.php` | Birth timestamp |
| 10:35:52 | `wp-includes/IXR/class-IXR-clien.php` planted | Birth timestamp |
| 10:35:52 | `wp-admin/updates.php` planted | Birth timestamp |
| 10:35:53 | `wp-includes/pomo/po-mo.php` planted | Birth timestamp |
| 10:35:54 | 5 more webshells planted in rapid succession | Birth timestamps |
| 10:36:13 | `wp-liinks-opml.php` (admin bypass) planted | Birth timestamp |

> **All 9 files planted within a 3-minute window (10:33-10:36 UTC)**
> This rapid deployment suggests an automated script, not manual placement.

### March 12, 2026 — Second Wave

| Time (UTC) | Event | Evidence |
|---|---|---|
| 12:33:29 | `vir.php` (full webshell toolkit) uploaded | Birth timestamp |
| 12:33:35 | `wp-widgets.php` (admin bypass copy) uploaded | Birth timestamp |

### March 17, 2026 — Discovery & Response

The site owner contacted Webnestify after encountering a locked shell session
(the "Awareness Team" screen). Webnestify resolved the entire incident within one hour,
while simultaneously on a call with the customer.

| Time (UTC) | Event | Evidence |
|---|---|---|
| ~12:00 | Site owner encounters locked .bashrc, contacts Webnestify | Customer report |
| 12:38 | gsocket backdoor activated via .bashrc (on SSH login) | ps aux output |
| ~13:00 | Webnestify kills backdoor processes (PID 188836, 188837) | kill -9 |
| ~13:03 | Full forensic investigation begins | Server audit |
| ~13:11 | All 12 webshells identified via `wp core verify-checksums` | Checksum scan |
| ~13:20 | Customer reassured — no lateral movement, other sites unaffected | Isolation confirmed |

## Timestamp Spoofing

The attacker backdated the `Modify` timestamps on all files to make them blend in:

| File | Fake Modify Time | Real Birth Time |
|---|---|---|
| po-mo.php | 2026-01-14 04:03:01 | 2026-03-11 10:35:53 |
| class-IXR-clien.php | 2026-02-07 04:03:01 | 2026-03-11 10:35:52 |
| class-wp-widget-link.php | 2026-01-15 04:03:01 | 2026-03-11 10:35:54 |
| class-wp-customize-site-bar-control.php | 2026-02-25 04:03:01 | 2026-03-11 10:35:54 |

Note the `04:03:01` pattern — the spoofing script used a consistent time-of-day across different fake dates.

## What the gsocket Backdoor Timestamps Tell Us

The gsocket binary showed `March 31, 2024` as its modify time, but this was also likely spoofed.
The binary was deleted before we could check its Birth timestamp.
