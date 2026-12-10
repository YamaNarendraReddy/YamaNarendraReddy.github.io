# Yama Narendra Reddy (Indra) — Portfolio

Static portfolio website hosted on GitHub Pages at [yamanarendrareddy.github.io](https://yamanarendrareddy.github.io), featuring:

- **Main Portfolio (`/`)**: Clean dark engineering editorial interface with the **Indra** crest, trilingual support (**English / 日本語 / తెలుగు**), technical architecture stack, and selected robotics, RTOS, OS, and compiler systems.
- **IndraOS-Light Dedicated Page (`/IndraOS-Light`)**: Architectural documentation, zero-initramfs boot flow, `/boot/indra.conf` Wi-Fi provisioning templates, and Raspberry Pi 3B verification for IndraOS-Light (`GPL-2.0-only`).

## Structure

```text
.
├── assets/style.css              # Shared obsidian/crimson/gold editorial design system
├── index.html                    # Main trilingual portfolio page
├── IndraOS-Light/
│   ├── index.html                # Dedicated yamanarendrareddy.github.io/IndraOS-Light page
│   ├── maya_desktop.jpg          # Raspberry Pi 3B Maya desktop capture
│   ├── maya_files.jpg            # Files manager capture
│   ├── maya_gpio.jpg             # 40-pin GPIO dashboard capture
│   └── maya_ssh.jpg              # SSH/MOTD verification capture
├── logo.png                      # Indra emblem
└── .nojekyll                     # Direct static serving on GitHub Pages
```
