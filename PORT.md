# Identity map - Maza Academy — maza.online

> **This project's address is `http://maza.test`** - use it in reports, docs and links.
> The port `9109` is an **internal proxy detail** (Apache -> app) - never quote it as the app's address.
> Central source: `localhost-dashboard\projects.json` (edit there, not here).
> Rules: `D:\000_My Programs\AGENTS.md` (سياسة الدومين المحلي `.test`)

| Field | Value |
|---|---|
| **URL (use this)** | `http://maza.test` |
| **Domain** | `maza.test` |
| **Internal port** | `9109` (proxy only) |
| **Autostart** | `True` |
| **Folder** | `Maza Academy Local\maza.online` |
| **Type** | Next.js (webpack) |
| **Status** | READY |
| **Runner** | npm |
| **Windows service** | (not installed - unified supervisor) |

## Manual run

```
cd "D:\000_My Programs\Maza Academy Local\maza.online"
C:\Program Files\nodejs\node.exe node_modules\next\dist\bin\next dev --webpack -p 9109
```

Open: http://maza.test

## Environment variables

- (none)

## Process control (no Windows service)

Supervisor: **http://127.0.0.1:7790/status** - or dashboard **http://127.0.0.1:7777/**.

```
curl "http://127.0.0.1:7790/status"
curl -X POST "http://127.0.0.1:7790/start?id=proj-maza"
curl -X POST "http://127.0.0.1:7790/stop?id=proj-maza"
curl -X POST "http://127.0.0.1:7790/restart?id=proj-maza"
```

Generated: 2026-12-01 16:37 by tools\regen-portmd.ps1 (policy: domain .test + unified supervisor)