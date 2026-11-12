# Aplikasi APEX

## Siap-install lewat Custom App Gallery

Aplikasi yang terdaftar di [`custom_apps.json`](https://github.com/iwanhe/pandawa/blob/main/custom_apps.json) bisa dipasang langsung dari APEX.

| App | Internal name | App ID | APEX | Source | Zip |
|-----|---------------|-------:|------|--------|-----|
| **P-Track (PERMADI)** — project tracking & monitoring | `P_TRACK` | 114 | 24.2.11 | [f114.sql](https://raw.githubusercontent.com/iwanhe/pandawa/main/p-track/f114.sql) | [f114.zip](https://raw.githubusercontent.com/iwanhe/pandawa/main/p-track/f114.zip) |
| **Incident Tracking** — manajemen insiden IT | `INCIDENT_TRACK` | 101 | 24.2.11 | [f101.sql](https://raw.githubusercontent.com/iwanhe/pandawa/main/incident-tracking/f101.sql) | [f101.zip](https://raw.githubusercontent.com/iwanhe/pandawa/main/incident-tracking/f101.zip) |

**Cara pasang**

1. Masuk ke APEX Workspace → **App Gallery**.
2. Tambahkan custom gallery dengan URL:
   ```
   https://raw.githubusercontent.com/iwanhe/pandawa/main/custom_apps.json
   ```
3. Pilih aplikasi → **Install**.

Alternatif manual dengan SQLcl dari workspace target: `@p-track/f114.sql`.

## Aplikasi lain

| Aplikasi | Folder | Keterangan |
|----------|--------|-----------|
| **FRITS** — Form Request IT System | [`frits/f216180/`](https://github.com/iwanhe/pandawa/tree/main/frits) | App 216180, APEX 24.1.5, export split + `install.sql` + zip |
| **OutSystems Log** | [`meta/outsystem_log.zip`](https://github.com/iwanhe/pandawa/tree/main/meta) | App 105, log viewer |
| **Access Vault Portal** | [`KCSI_Access_Vault_Portal_Code/`](https://github.com/iwanhe/pandawa/tree/main/KCSI_Access_Vault_Portal_Code) | React 18 + Vite (Netlify), backend ORDS + OAuth2, enkripsi AES-256, schema `APX` |
| **APEX ↔ EBS SSO** | [`apextoebs/`](https://github.com/iwanhe/pandawa/tree/main/apextoebs) | JSP gateway & Java untuk single sign-on |

## Menambah aplikasi ke gallery

1. Export aplikasi (`adt export_apex`) dan simpan `.sql` + `.zip` di folder aplikasi.
2. Tambahkan entri di `custom_apps.json` (`internalName`, `name`, `description`, `version`, `url`, `source`, `zip`).
3. Kartunya otomatis muncul di [situs PANDAWA](https://iwanhe.github.io/pandawa/). Untuk menampilkan versi APEX & App ID, tambahkan entri di `APP_EXTRA` pada `docs/js/app.js`.

## Keamanan

Setiap aplikasi wajib lolos scan **APEX SERT** sebelum UAT — lihat [`apex-sert/`](https://github.com/iwanhe/pandawa/tree/main/apex-sert) dan fase *Security Vulnerability Assessment* di [Apps Implementation Methodology](Apps-Implementation-Methodology).
