# Standar Pengembangan

Ringkasan semua standar yang wajib diikuti Tim PANDAWA.

| Standar | Dokumen | Halaman wiki |
|---------|---------|--------------|
| Coding PL/SQL, SQL, APEX, EBS | [`oracle-dev-standards-v1.1.md`](https://github.com/iwanhe/pandawa/blob/main/oracle-dev-standards-v1.1.md) | [Oracle Dev Standards v1.1](Oracle-Development-Standards) |
| Penamaan objek | [`naming-convention-oracle.md`](https://github.com/iwanhe/pandawa/blob/main/naming-convention-oracle.md) | [Naming Conventions](Naming-Conventions) |
| Deployment | [`ci-cd-oracle-apex-ebs/`](https://github.com/iwanhe/pandawa/tree/main/ci-cd-oracle-apex-ebs) | [Deployment & CI/CD](Deployment-CICD) |
| Change management | [`Kebijakan_Manajemen_Perubahan…md`](https://github.com/iwanhe/pandawa/blob/main/Kebijakan_Manajemen_Perubahan_IT_Upstream_Development.md) | [Kebijakan Manajemen Perubahan](Kebijakan-Manajemen-Perubahan-IT-Upstream-Development) |
| Metodologi project | [`apps-implementation-methodology.md`](https://github.com/iwanhe/pandawa/blob/main/apps-implementation-methodology.md) | [Apps Implementation Methodology](Apps-Implementation-Methodology) |
| Quality gate & OWASP | [`standardization/2026/`](https://github.com/iwanhe/pandawa/tree/main/standardization/2026) | — |
| Keamanan APEX | [`apex-sert/`](https://github.com/iwanhe/pandawa/tree/main/apex-sert) | [Aplikasi APEX](APEX-Applications#keamanan) |

## Ringkasan cepat

- Prefix objek: **`XTD_`** (EBS) · **`APX_`** (APEX)
- Suffix: `_PKG` `_PRC` `_FNC` `_TRG` `_V` `_MV` `_S` `_VS` `_LK` · backup `_BKPyymmdd`
- Variabel: `l_` local · `g_` global · `k_` constant · `p_` IN · `x_` OUT · `r_` record · `t_` collection · `e_` exception
- Style: lowercase · indentasi 3 spasi · koma di depan · anchored declaration (`%type`, `%rowtype`)
- Setiap package punya function `package_version` (format `XX.YY.ZZ`)
- Logging dengan framework Logger; bulk operation untuk > 4 baris; validasi dynamic SQL dengan `DBMS_ASSERT`

> Dokumen v1.0 (`oracle-dev-standards.md`) sudah dipindah ke `archive/` — selalu gunakan v1.1.
