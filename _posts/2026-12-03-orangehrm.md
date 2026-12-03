---
layout: post
title: "OrangeHRM"
date: 2026-12-03 00:00:00 +0000
categories: ["Business & ERP"]
tags: [orangehrm, lxc, business-erp, updateable, dev]
description: "OrangeHRM is an open source human resource management system covering employee records, leave, time and attendance, recruitment, performance and reporting. Each module can be used on its own or with the others."
icon: "https://cdn.jsdelivr.net/gh/selfhst/icons@main/webp/orangehrm.webp"
#image:
#  path: /assets/img/orangehrm.png
#  alt: OrangeHRM
---

<div class="dev-callout">
  <i class="fas fa-code-branch"></i>
  <div><strong>In Development</strong><br>This script is currently in active development and may be unstable or incomplete. Use in production environments is not recommended.</div>
</div>

## Installation

**Default install:**
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/DevScripts/main/ct/orangehrm.sh)"
```
<div class="resource-bar">
  <span class="res-pill res-cpu">CPU: 2 cores</span>
  <span class="res-pill res-ram">RAM: 2048 MB</span>
  <span class="res-pill res-disk">Disk: 10 GB</span>
  <span class="res-pill res-os">OS: Debian 13</span>
</div>

## Notes

<div class="info-callout">
  <i class="fas fa-info-circle"></i>
  <div>Open the container IP to finish setup in the web installer, using the database details in /opt/orangehrm.env.</div>
</div>

## Web Interface

<div class="resource-bar"><span class="res-pill res-port">Port: 80</span></div>

## Links

- [Official Website](https://www.orangehrm.com/)
- [Documentation](https://starterhelp.orangehrm.com/)

---