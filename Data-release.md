# Install the map data

[Download release data-2026-09-24](https://github.com/ErfangYuan/canadian-map-redistribution-platform/releases/tag/data-2026-09-24).

The generated map data is approximately 825 MiB unpacked. It is delivered as a pinned GitHub Release archive so source clones stay small. Install Python 3.11 or newer and run:

```sh
python scripts/download-map-assets.py
```

The downloader verifies the archive size/SHA-256 and each extracted file against map-assets.json. It refuses to overwrite a locally modified file. Downloads are cached in ignored local/downloads, and generated assets remain ignored under src/data/map. This is a file integrity check, not a large geometry test.

Run the download before Vite builds, Docker builds or starting the asset API. A runtime without the assets is incomplete. Keep the pinned manifest and release together; do not substitute another release's shards. See [data attribution](https://github.com/ErfangYuan/canadian-map-redistribution-platform/blob/main/DATA-LICENSE.md).
