# BackIssue

**A self-hosted library manager for your comic collection.** Track the series
you want, download new issues automatically as they release, tag them with
metadata, read them anywhere, and keep everything organized on disk.

| | |
|---|---|
| **Documentation & install** | [backissue.app](https://backissue.app) |
| **Support & community** | [Discord](https://discord.gg/T6GTgzz8t2) |
| **The app** | [BackIssue](https://github.com/BackIssueApp/BackIssue) |
| **Docker image** | `ghcr.io/backissueapp/backissue` |

## Quick start

```bash
docker run -d -p 8787:8787 \
  -v ./data:/data -v /path/to/comics:/comics \
  ghcr.io/backissueapp/backissue:latest
```

Then open `http://localhost:8787` — the first run walks you through the rest.
Full guides (Docker Compose, Unraid, from source) are in the
[getting started docs](https://backissue.app/getting-started).

## The repositories

The core app stays lean; features ship as plugins, each in its own repository
here — the in-browser reader, OPDS, requests, discovery, SSO, and extra
download sources. They install with one click from the app's built-in catalog.
Want to build one? See the [Plugin API reference](https://backissue.app/plugin-api).

BackIssue is free software (GPL-3.0-or-later). It's a tool for organizing a
comic library you're entitled to — you alone are responsible for the sources
you configure.
