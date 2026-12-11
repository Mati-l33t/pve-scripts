---
layout: post
title: "Traefik Manager"
date: 2026-12-11 00:00:00 +0000
categories: ["Webservers & Proxies"]
tags: [traefik-manager, addon, webservers-proxies, updateable, dev]
description: "Traefik Manager is a web UI for Traefik that manages routes, middlewares, services and TLS options without hand-written YAML. It also shows certificates, access logs, CrowdSec decisions and the live Traefik state, and includes an editor for the static config."
icon: "https://cdn.jsdelivr.net/gh/selfhst/icons@main/webp/traefik-manager.webp"
#image:
#  path: /assets/img/traefik-manager.png
#  alt: Traefik Manager
---

<div class="dev-callout">
  <i class="fas fa-code-branch"></i>
  <div><strong>In Development</strong><br>This script is currently in active development and may be unstable or incomplete. Use in production environments is not recommended.</div>
</div>

## Installation

**Default install:**
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/DevScripts/main/tools/addon/traefik-manager.sh)"
```

## Notes

<div class="info-callout">
  <i class="fas fa-info-circle"></i>
  <div>Run it inside an existing Debian Traefik LXC. It manages the files in Traefik's file provider directory.</div>
</div>

<div class="info-callout">
  <i class="fas fa-info-circle"></i>
  <div>The temporary first login password is shown at the end of the install, or with <code>journalctl -u traefik-manager | grep Password</code>.</div>
</div>

## Web Interface

<div class="resource-bar"><span class="res-pill res-port">Port: 5000</span></div>

## Links

- [Official Website](https://traefik-manager.xyzlab.dev/)
- [Documentation](https://traefik-manager.xyzlab.dev/)

---