# Project Stairway Sync

Blender 4 and 5 workspace sync and relative-link validation add-on for [Project Stairway](https://projectstairway.net).

## Features

- One-click Discord sign-in via local loopback (`127.0.0.1`) gated to approved Contributors (`Contributor+`) with a signed CLA.
- Unified local workspace directory (`~/Stairway/` by default) with `Assets/` and selective `Shots/<department>/<shotCode>/` sync.
- File-level SHA-256 deduplication and Cloudflare R2 presigned single/multipart transfers.
- Pre-flight relative path (`//`) normalization and non-blocking warnings for external paths, missing links, or large packed images (`>= 5 MB`).
- Automatic Discord DM supervisor approval flow when pushing more than 25 MB of new objects as a Contributor.

## Installation

1. Download `stairway_sync.zip` from Grab-box on Project Stairway or the Releases tab of this repository.
2. In Blender 4.x or 5.x, open **Edit > Preferences > Add-ons > Install from Disk** and select `stairway_sync.zip`.
3. Enable **Project Stairway Workspace Sync**.
4. Open the 3D Viewport N-panel (`N`) -> **Stairway** tab and click **Sign in with Discord**.

## Requirements

- Blender 4.0+ or 5.x (uses only Python standard library modules + Blender `bpy`).
