---
layout: post
title: "PVE Host Hardening"
date: 2026-12-03 00:00:00 +0000
categories: ["Proxmox & Virtualization"]
tags: [host-hardening, pve, proxmox-virtualization, dev]
description: "A guided security check for a Proxmox VE host and its guests. It reports what is open (pending updates, SSH root login with a password, missing second factor, API tokens with full rights, web interface reachable from everywhere, firewall off, empty passwords and loosened confinement in containers) and closes selected findings one by one with Proxmox's own settings: keys-only SSH for root, fail2ban for SSH and the web interface, an address limit for the web interface, the datacenter firewall, and empty root passwords in containers. Every change asks first and can be undone."
icon: "https://cdn.jsdelivr.net/gh/selfhst/icons@main/webp/proxmox.webp"
#image:
#  path: /assets/img/host-hardening.png
#  alt: PVE Host Hardening
---

<div class="dev-callout">
  <i class="fas fa-code-branch"></i>
  <div><strong>In Development</strong><br>This script is currently in active development and may be unstable or incomplete. Use in production environments is not recommended.</div>
</div>

## Installation

**Default install:**
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/DevScripts/main/tools/pve/host-hardening.sh)"
```

## Notes

<div class="info-callout">
  <i class="fas fa-info-circle"></i>
  <div>Run it in the Proxmox VE host shell as root. "Check only" changes nothing.</div>
</div>

<div class="warn-callout">
  <i class="fas fa-exclamation-triangle"></i>
  <div>Limiting the web interface and switching on the firewall take themselves back unless you confirm within 3 minutes that the host is still reachable.</div>
</div>

<div class="info-callout">
  <i class="fas fa-info-circle"></i>
  <div>In a cluster, run it on every node; the firewall setting applies to all nodes at once.</div>
</div>

## Links

- [Official Website](https://community-scripts.org)
- [Documentation](https://pve.proxmox.com/pve-docs/chapter-pve-firewall.html)

---