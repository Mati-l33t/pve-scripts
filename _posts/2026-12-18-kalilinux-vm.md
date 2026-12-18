---
layout: post
title: "Kali Linux"
date: 2026-12-18 00:00:00 +0000
categories: [Operating Systems]
tags: [kalilinux-vm, vm, operating-systems, dev]
description: "Kali Linux is a Debian-based distribution for penetration testing, security research and digital forensics, maintained by OffSec. This creates a VM from the official prebuilt QEMU image with the Xfce desktop and the default tool set."
icon: "https://cdn.jsdelivr.net/gh/selfhst/icons@main/webp/kali-linux.webp"
#image:
#  path: /assets/img/kalilinux-vm.png
#  alt: Kali Linux
---

<div class="dev-callout">
  <i class="fas fa-code-branch"></i>
  <div><strong>In Development</strong><br>This script is currently in active development and may be unstable or incomplete. Use in production environments is not recommended.</div>
</div>

## Installation

**Default install:**
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/DevScripts/main/vm/kalilinux-vm.sh)"
```
<div class="resource-bar">
  <span class="res-pill res-cpu">CPU: 2 cores</span>
  <span class="res-pill res-ram">RAM: 4096 MB</span>
  <span class="res-pill res-disk">Disk: 86 GB</span>
</div>

## Default Credentials

<div class="styled-table">
  <table>
    <thead><tr><th>Username</th><th>Password</th></tr></thead>
    <tbody><tr><td><code>kali</code></td><td><code>kali</code></td></tr></tbody>
  </table>
</div>

## Notes

<div class="warn-callout">
  <i class="fas fa-exclamation-triangle"></i>
  <div>Log in to the desktop through the Proxmox console and change the default password right away.</div>
</div>

## Links

- [Official Website](https://www.kali.org/)
- [Documentation](https://www.kali.org/docs/virtualization/)

---