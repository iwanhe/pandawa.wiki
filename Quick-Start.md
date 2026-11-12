# Quick Start

Panduan singkat untuk developer baru Tim PANDAWA.

## 1. Siapkan tools

| Tool | Versi | Keterangan |
|------|-------|-----------|
| Git | 2.x | Version control |
| SQLcl | 24.x+ | CLI Oracle, dipakai ADT & SQLcl MCP |
| Python | 3.10+ | Runtime ADT |
| [ADT](https://github.com/jkvetina/ADT) | Latest | APEX Deployment Tool — export, patch, deploy |
| Oracle Instant Client | 21c+ | Driver koneksi Python |
| Node.js | 18+ | Hanya untuk Access Vault Portal |
| Oracle APEX / ORDS | 24.1–24.2 / 23.4+ | Runtime aplikasi |

Platform kerja utama tim adalah **Windows**.

## 2. Clone repository

```bash
git clone https://github.com/iwanhe/pandawa.git
cd pandawa
```

## 3. Koneksi ke database

```bash
# On-premise (password diminta)
sql user@//host:port/service_name

# Autonomous Database dengan wallet
sql /nolog
SQL> set cloudconfig /path/to/wallet.zip
SQL> connect user@service_name_high
```

> 🔐 Jangan pernah commit password, wallet, atau file koneksi ke repository.

## 4. Baca standar sebelum menulis kode

1. [Oracle Dev Standards v1.1](Oracle-Development-Standards)
2. [Naming Conventions](Naming-Conventions) — prefix `XTD_` (EBS) dan `APX_` (APEX)
3. [Kebijakan Manajemen Perubahan](Kebijakan-Manajemen-Perubahan-IT-Upstream-Development)

## 5. Kerjakan task dengan alur ADT

```bash
adt export_db -recent 7                                      # objek DB yang berubah 7 hari terakhir
adt export_apex -app 216180 -only -split -readable -recent 0 # export aplikasi APEX
adt patch -target UAT -patch TASK_ID                         # preview commit yang cocok
adt patch -target UAT -patch TASK_ID -create -deploy         # buat & deploy patch ke UAT
```

Alur lengkap: [Deployment & CI/CD](Deployment-CICD).

## 6. Pasang aplikasi contoh (opsional)

Tambahkan URL berikut di **APEX → App Gallery** sebagai custom gallery:

```
https://raw.githubusercontent.com/iwanhe/pandawa/main/custom_apps.json
```

Detail: [Aplikasi APEX](APEX-Applications).
