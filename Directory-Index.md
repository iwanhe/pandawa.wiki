# Indeks Direktori

## 🏢 Modul Oracle EBS

| Folder | Modul | Isi |
|--------|-------|-----|
| [`ap/`](https://github.com/iwanhe/pandawa/tree/main/ap) | Accounts Payable | API Bank, API Single Payment (`XX_AP_PAY_SINGLE_INVOICE_PKG`), API Void Payment |
| [`ebtax/`](https://github.com/iwanhe/pandawa/tree/main/ebtax) | E-Business Tax | Setup tambahan EB-Tax |
| [`fa/`](https://github.com/iwanhe/pandawa/tree/main/fa) | Fixed Assets | Create Accounting, Retirement, Gain/Loss, Mass Copy, Delete Asset |
| [`gl/`](https://github.com/iwanhe/pandawa/tree/main/gl) | General Ledger | Reset saldo GL |
| [`inv/`](https://github.com/iwanhe/pandawa/tree/main/inv) | Inventory | Query on-hand per lot |
| [`opc/`](https://github.com/iwanhe/pandawa/tree/main/opc) | Project Costing | Cancel Work Confirmation |
| [`opm/`](https://github.com/iwanhe/pandawa/tree/main/opm) | Process Manufacturing | OPM Costing & period end, batch/recipe testing |
| [`po/`](https://github.com/iwanhe/pandawa/tree/main/po) | Purchasing | Troubleshooting autocreate PR → PO, reset approval |
| [`sla/`](https://github.com/iwanhe/pandawa/tree/main/sla) | Subledger Accounting | Query setup ADR, AAD, JLD, JED, custom source |
| [`om30/`](https://github.com/iwanhe/pandawa/tree/main/om30) | AIM Templates | Template Oracle AIM 3.0 & PJM 2.6.1 |
| [`sysadmin/`](https://github.com/iwanhe/pandawa/tree/main/sysadmin) | System Admin | 13 query audit EBS + parser `awk` web usage |

## 🌿 Per entitas

| Folder | Isi |
|--------|-----|
| [`oracle-ebs-nti/`](https://github.com/iwanhe/pandawa/tree/main/oracle-ebs-nti) | Ringkasan dokumentasi EBS NTI (BP080, training, project OPM) |
| [`nsti/`](https://github.com/iwanhe/pandawa/tree/main/nsti) | Kasus retur Sales Order & reinvoicing |
| [`glt/`](https://github.com/iwanhe/pandawa/tree/main/glt) | Panduan APEX Mail Package untuk GLT App |
| [`dnn/`](https://github.com/iwanhe/pandawa/tree/main/dnn) | Dokumen setup aplikasi AP, AR, CE, GL, PO, FA |
| [`meta/`](https://github.com/iwanhe/pandawa/tree/main/meta) | Query penerimaan & ship confirm, OutSystems Log (APEX f105) |

## 🧩 APEX & aplikasi

| Folder | Isi |
|--------|-----|
| [`frits/`](https://github.com/iwanhe/pandawa/tree/main/frits) | FRITS — Form Request IT System (App 216180) |
| [`p-track/`](https://github.com/iwanhe/pandawa/tree/main/p-track) | P-Track / PERMADI — project tracking (App 114) |
| [`incident-tracking/`](https://github.com/iwanhe/pandawa/tree/main/incident-tracking) | Incident Tracking (App 101) |
| [`apextoebs/`](https://github.com/iwanhe/pandawa/tree/main/apextoebs) | SSO APEX ↔ EBS (JSP gateway, Java) |
| [`apex-sert/`](https://github.com/iwanhe/pandawa/tree/main/apex-sert) | APEX SERT 5.1 user guide |
| [`KCSI_Access_Vault_Portal_Code/`](https://github.com/iwanhe/pandawa/tree/main/KCSI_Access_Vault_Portal_Code) | Access Vault Portal — React + Vite, ORDS + OAuth2 |

## 🔄 DevOps

| Folder | Isi |
|--------|-----|
| [`ci-cd-oracle-apex-ebs/`](https://github.com/iwanhe/pandawa/tree/main/ci-cd-oracle-apex-ebs) | Standar CI/CD (ADT) & panduan FNDLOAD R12.2 |
| [`skills/`](https://github.com/iwanhe/pandawa/tree/main/skills) | Claude AI Skills Library |
| [`docs/`](https://github.com/iwanhe/pandawa/tree/main/docs) | Sumber situs GitHub Pages |

## 📐 Governance & 📚 Knowledge

| Folder | Isi |
|--------|-----|
| [`standardization/`](https://github.com/iwanhe/pandawa/tree/main/standardization) | Technical paper, quality gate QG010, OWASP OW010, post go-live PG010, whitepaper |
| [`oracle-licensing/`](https://github.com/iwanhe/pandawa/tree/main/oracle-licensing) | Analisis lisensi APEX, komparasi 6 platform DB, cek kapasitas 23ai Free |
| [`archive/`](https://github.com/iwanhe/pandawa/tree/main/archive) | Dokumen lama (mis. Oracle Dev Standards v1.0) |
| [`training/`](https://github.com/iwanhe/pandawa/tree/main/training) | Integrasi PO Distributor ↔ SO Prinsipal, latihan SQL |
| [`frappe/`](https://github.com/iwanhe/pandawa/tree/main/frappe) | Instalasi Frappe framework |

## Panduan untuk folder baru

- Sertakan `README.md` berisi tujuan, dependensi, dan cara deploy.
- Ikuti [Naming Conventions](Naming-Conventions) untuk semua objek database.
- Tambahkan baris di halaman ini dan di README utama.
