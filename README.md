# Monke Tool — build artifacts

Sideload builds of **Monke Tool** (`com.monke.tool`), a Roblox auto-rejoin app for
cloud phones and rooted Android devices.

- `monke-app.apk` — signed debug/release build, minSdk 29 (Android 10+)
- Requires root (`su` / `vu`) on the device for client control
- Config lives on-device at `/data/data/com.monke.tool/files/monke-config.json`

Nothing here is a Play Store upload; the signing key is a local sideload key.
