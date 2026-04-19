# bluedog-microsite-assets

Public asset host for Bluedog microsites (video, large media).

## Why this exists

The microsite repos themselves (e.g. `meds1389/bluedog-capabilities-microsite`) are **private**. That means GitHub release assets attached to those repos cannot be fetched anonymously by a browser — so any `<video src="...">` or `<img src="...">` tag pointing at a private repo's release asset will fail to load for site visitors.

This repo stays **public** and serves only as a media host. Site code stays private; media is accessible.

## How to use

1. Attach large binary assets (MP4, large JPG/PNG, etc.) to a GitHub Release on this repo.
2. Use the `browser_download_url` as the `src` on the corresponding microsite.
   - Format: `https://github.com/meds1389/bluedog-microsite-assets/releases/download/<tag>/<filename>`
3. Version assets via release tags (`v1.0`, `v1.1`, etc.) when they change.

## Current assets

| Tag | Asset | Used by |
|-----|-------|---------|
| `v1.0` | `Bluedog-Web-Sizzle-v2.mp4` | `bluedog-capabilities-microsite` hero / HookSection |

## Naming

Keep filenames stable once an asset is referenced in a deployed microsite — changing the filename breaks the link. Use a new tag (release) for new versions.
