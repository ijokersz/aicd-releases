# AICD — Releases

Build artifacts for **AICD** (TabSentry desktop app + AICD Inbox server).

This repository contains **no source code** — only compiled binaries. It exists
so the in-app updater can download releases without needing a GitHub token.

## Downloads

Grab the newest build from [**Releases**](../../releases/latest).

| Asset | What it is |
|-------|------------|
| `AICD.exe` | Windows desktop app. Portable — no installer, just run it. |
| `aicd-inbox-macos-arm64` | Inbox server for Apple Silicon Macs. |
| `SHA256SUMS.txt` | Checksums for the above. |

## Verifying a download

The in-app updater verifies every download against `SHA256SUMS.txt` automatically
and refuses to install anything that doesn't match. To check by hand:

```bash
# macOS / Linux
sha256sum -c SHA256SUMS.txt

# Windows (PowerShell)
Get-FileHash AICD.exe -Algorithm SHA256
```

## Updating

You normally don't need this page — both apps update themselves:

- **Desktop:** Settings → Updates → *Check for Updates* → *Install & Restart*
- **Inbox:** answer `y` at the console prompt, or use the banner in the web UI

Releases here are published automatically by CI from the private source repo.
