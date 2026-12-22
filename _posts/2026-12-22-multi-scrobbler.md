---
layout: post
title: "Multi-Scrobbler"
date: 2026-12-22 00:00:00 +0000
categories: ["Media & Streaming"]
tags: [multi-scrobbler, lxc, media-streaming, updateable, dev]
description: "Multi-Scrobbler collects what you play on sources such as Plex, Jellyfin, Spotify, Subsonic or MPD and scrobbles it to one or more clients like Last.fm, ListenBrainz, Maloja or Koito. A web dashboard shows the status of every source and client, recent plays and failed scrobbles to retry."
icon: "https://cdn.jsdelivr.net/gh/selfhst/icons@main/webp/multi-scrobbler.webp"
#image:
#  path: /assets/img/multi-scrobbler.png
#  alt: Multi-Scrobbler
---

<div class="dev-callout">
  <i class="fas fa-code-branch"></i>
  <div><strong>In Development</strong><br>This script is currently in active development and may be unstable or incomplete. Use in production environments is not recommended.</div>
</div>

## Installation

**Default install:**
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/community-scripts/DevScripts/main/ct/multi-scrobbler.sh)"
```
<div class="resource-bar">
  <span class="res-pill res-cpu">CPU: 2 cores</span>
  <span class="res-pill res-ram">RAM: 3072 MB</span>
  <span class="res-pill res-disk">Disk: 6 GB</span>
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
  <div>Log in as admin with ADMIN_SETUP_PW from /opt/multi-scrobbler_data/.env, then change the password under Settings -&gt; Account.</div>
</div>

<div class="info-callout">
  <i class="fas fa-info-circle"></i>
  <div>No sources or clients are set up yet: add them to /opt/multi-scrobbler_data/config.json (or as ENV in the .env next to it) and run systemctl restart multi-scrobbler.</div>
</div>

## Web Interface

<div class="resource-bar"><span class="res-pill res-port">Port: 9078</span></div>

## Links

- [Official Website](https://docs.multi-scrobbler.app)
- [Documentation](https://docs.multi-scrobbler.app)

---