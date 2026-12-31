# ElNino Autoloader — Payload Manager Source

Auto-updating `repo.json` feed that tracks the latest `.elf` release from [`eymenhuda/elnino-autoloader`](https://github.com/eymenhuda/elnino-autoloader).

## Add to PS5 Payload Manager

Go to **Settings → Manage Sources → Add Source** and paste:

```text
https://raw.githubusercontent.com/BlackBeardd67/elnino-autoloader-source/main/repo.json
```

## How It Works

A GitHub Actions workflow checks `eymenhuda/elnino-autoloader/releases/latest` every 6 hours (or manually via **Actions → Update repo.json**) and updates `repo.json` with the latest tag, direct release download URL, publish date, and SHA-256 checksum.

All binaries are downloaded directly from upstream `eymenhuda/elnino-autoloader` releases; this repo hosts no binaries.
