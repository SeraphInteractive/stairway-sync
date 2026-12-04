# Project Stairway Sync

Blender 4 and 5 workspace sync and relative-link validation add-on for [Project Stairway](https://projectstairway.net).

## Features

- One-click Discord sign-in via PKCE (`S256`) single-use loopback POST handoff into a workspace-scoped token stored with `0600` permissions (never stored inside `userpref.blend`), with persistent server preset/workspace settings and web-side device sign-out.
- Unified local workspace directory (`~/Stairway/` by default) with `Assets/` and selective `Shots/<department>/<shotCode>/` sync, symlink/executable blocking, and `.blend` header checks.
- File-level SHA-256 deduplication, streaming/concurrent cloud storage presigned transfers, background fingerprint checks on >256 MB uploads, optimistic version conflict detection, safe pull backups (`.stairway-trash/`), deletion replication, and `.stairwayignore` support.
- Safe scene opens (`use_scripts=False`) with embedded script/driver notices, plus automatic open/save external-link audit popups (`Material`, `Object`, `Node`, or linked library + disk path) and one-click copy into workspace.
- Separate `Save WIP` checkpoints (plus supervisor starter-scene uploads into open department task folders) vs one-click `Submit Claimed Shot` (syncs and pushes scene files by default with an option for playblast-only upload, renders H.264/MPEG4 playblast or uploads an existing `.mp4`/`.mov`/`.webm` video, locks submissions until supervisor review, and displays revision notes inline when sent back).
- Web-configurable studio, department, and user workspace quotas/permissions with automatic Discord DM and staff queue supervisor approval flow.

## Installation

1. Download the `stairway_sync-<version>.zip` archive from Grab-box on Project Stairway or the Releases tab of this repository.
2. In Blender 4.x or 5.x, open **Edit > Preferences > Add-ons > Install from Disk** and select the downloaded zip file.
3. Enable **Pipeline: Project Stairway Sync** (`Project Stairway Sync`).
4. Open the 3D Viewport N-panel (`N`) -> **Stairway** tab and click **Sign in with Discord**.

## Requirements

- Blender 4.0+ or 5.x (uses only Python standard library modules + Blender `bpy`).
