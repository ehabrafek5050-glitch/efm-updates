# EFM updates feed

Signed update feed for **ETABS Floor Model Transfer** (licensed edition).

- `manifest.json` — latest version, notes, SHA-256 and the revoked-licence list (signed with Ed25519).
- `manifest.json.sig` — detached signature over `manifest.json`.
- `pkg/<version>.payload.enc` — encrypted program payload (AES-256-GCM; only the licensed launcher can unlock it).

The client reads this folder as its `update_url`:
`https://raw.githubusercontent.com/ehabrafek5050-glitch/efm-updates/main`

Published by the admin panel (`EFM_Admin.exe` → التحديثات → نشر).
