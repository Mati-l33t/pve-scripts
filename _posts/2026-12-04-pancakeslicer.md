---
layout: post
title: "PancakeSlicer"
date: 2026-12-04 00:00:00 +0000
categories: [Miscellaneous]
tags: [pancakeslicer, lxc, miscellaneous, updateable, dev]
description: "PancakeSlicer is a self-hostable, web-based slicer for non-planar 3D printing, built on the OrcaSlicer engine. One central instance gives a whole household or makerspace a single shared set of printers, filaments and profiles reachable from any browser, with dynamic profiles that adapt to nozzle size and layer height instead of a profile per combination."
icon: "https://raw.githubusercontent.com/ZimengXiong/PancakeSlicer/main/web/public/logo.svg"
#image:
#  path: /assets/img/pancakeslicer.png
#  alt: PancakeSlicer
---

<div class="dev-callout">
  <i class="fas fa-code-branch"></i>
  <div><strong>In Development</strong><br>This script is currently in active development and may be unstable or incomplete. Use in production environments is not recommended.</div>
</div>

## Installation

**Default install:**
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/DevScripts/main/ct/pancakeslicer.sh)"
```
<div class="resource-bar">
  <span class="res-pill res-cpu">CPU: 4 cores</span>
  <span class="res-pill res-ram">RAM: 8192 MB</span>
  <span class="res-pill res-disk">Disk: 10 GB</span>
  <span class="res-pill res-os">OS: Debian 13</span>
</div>

## Notes

<div class="warn-callout">
  <i class="fas fa-exclamation-triangle"></i>
  <div>Non-planar slicing is experimental and can damage a printer. Review the G-code preview before every print and supervise non-planar jobs.</div>
</div>

<div class="warn-callout">
  <i class="fas fa-exclamation-triangle"></i>
  <div>The service has no authentication by default and printer connections default to LAN. Anyone who can reach http://[IP]:6868 can add printers and start prints. Before exposing this somewhere where that might be a problem, either: uncomment and give a value to ORCA_WEB_BEARER_TOKEN in /opt/pancakeslicer_data/pancakeslicer.env for the built-in auth then restart the service, or put it behind an authed reverse proxy.</div>
</div>

## Web Interface

<div class="resource-bar"><span class="res-pill res-port">Port: 6868</span></div>

## Links

- [Official Website](https://pancake.cooking/)
- [Documentation](https://github.com/ZimengXiong/PancakeSlicer/blob/main/README.md)

---