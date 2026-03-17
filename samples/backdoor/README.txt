gsocket Reverse Shell Backdoor
==============================

Binary: apache2-inits (2,833,840 bytes / ~2.7MB)
Location: /var/www/[UUID]/.config/init/apache2-inits
Key file: /var/www/[UUID]/.config/init/apache2-inits.dat
Key contents: [REDACTED]
Running as: UID 4031 (mudrakan1)
Disguised as: systemd-udevd (via exec -a)

The binary was already deleted before forensic collection.
It was a gsocket (Global Socket) binary that establishes an outbound
encrypted tunnel, allowing the attacker to connect at will without
opening any inbound ports.

File timestamps showed March 31, 2024 but this was likely spoofed -
all other malicious files have Birth timestamps of March 11, 2026.
