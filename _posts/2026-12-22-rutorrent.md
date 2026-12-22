---
layout: post
title: "ruTorrent"
date: 2026-12-22 00:00:00 +0000
categories: ["Files & Downloads"]
tags: [rutorrent, lxc, files-downloads, updateable, dev]
description: "ruTorrent is a web front-end for the rTorrent BitTorrent client. It adds, starts and manages torrents from the browser, with plugins for RSS feeds, scheduling, ratio rules, torrent creation and file details."
icon: "https://cdn.jsdelivr.net/gh/Novik/ruTorrent@master/images/logo.png"
#image:
#  path: /assets/img/rutorrent.png
#  alt: ruTorrent
---

<div class="dev-callout">
  <i class="fas fa-code-branch"></i>
  <div><strong>In Development</strong><br>This script is currently in active development and may be unstable or incomplete. Use in production environments is not recommended.</div>
</div>

## Installation

**Default install:**
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/DevScripts/main/ct/rutorrent.sh)"
```
<div class="resource-bar">
  <span class="res-pill res-cpu">CPU: 1 cores</span>
  <span class="res-pill res-ram">RAM: 1024 MB</span>
  <span class="res-pill res-disk">Disk: 8 GB</span>
  <span class="res-pill res-os">OS: Debian 13</span>
</div>

## Default Credentials

<div class="styled-table">
  <table>
    <thead><tr><th>Username</th><th>Password</th></tr></thead>
    <tbody><tr><td><code>admin</code></td><td><code>None</code></td></tr></tbody>
  </table>
</div>

## Notes

<div class="info-callout">
  <i class="fas fa-info-circle"></i>
  <div>The web UI is protected by HTTP basic auth; the login is in /opt/rutorrent_data/.env inside the container.</div>
</div>

<div class="info-callout">
  <i class="fas fa-info-circle"></i>
  <div>Downloads go to /opt/rutorrent_data/downloads. For incoming peer connections forward TCP port 50000 to the container.</div>
</div>

## Web Interface

<div class="resource-bar"><span class="res-pill res-port">Port: 80</span></div>

## Links

- [Official Website](https://github.com/Novik/ruTorrent)
- [Documentation](https://github.com/Novik/ruTorrent/wiki)

---