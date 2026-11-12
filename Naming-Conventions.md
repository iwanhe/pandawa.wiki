# Naming Conventions

Dokumen lengkap: [`naming-convention-oracle.md`](https://github.com/iwanhe/pandawa/blob/main/naming-convention-oracle.md)

## Prefix

| Platform | Prefix | Schema | Pola |
|----------|--------|--------|------|
| Oracle EBS | **`XTD`** (global) · `XTD_NTI` dst. (spesifik entitas) | `XTD` (custom EBS), `EXT` (integrasi dblink) | `XTD_AAA_CCCC` — AAA = short name aplikasi (AP, GL, INV…) |
| Oracle APEX | **`APX`** | `APX` | `APX_AAAA_CCCC` — AAAA = kode aplikasi APEX (mis. PRISM) |

Custom application EBS: `XTD` di `APPL_TOP` (`$XTD_TOP`).

## Suffix objek

| Objek | Suffix | Contoh EBS | Contoh APEX |
|-------|--------|------------|-------------|
| Table | — | `XTD_AP_SUPPLIER_SITES` | `APX_PRISM_VENDORS_LIST` |
| View | `_V` | `XTD_AP_SUPPLIER_SITES_V` | `APX_PRISM_VENDORS_LIST_V` |
| Materialized view | `_MV` | `XTD_AP_SUPPLIER_SITES_MV` | `APX_PRISM_VENDORS_LIST_MV` |
| Sequence | `_S` | `XTD_AP_SUPPLIER_SITES_S` | `APX_PRISM_VENDORS_LIST_S` |
| Package | `_PKG` | `XTD_AP_SUPPLIER_SITES_PKG` | `APX_PRISM_VENDORS_LIST_PKG` |
| Function | `_FNC` | `XTD_AP_SUPPLIER_SITES_FNC` | `APX_PRISM_VENDORS_LIST_FNC` |
| Procedure | `_PRC` | `XTD_AP_SUPPLIER_SITES_PRC` | `APX_PRISM_VENDORS_LIST_PRC` |
| Trigger | `_TRG` | `XTD_AP_SUPPLIER_SITES_TRG` | `APX_PRISM_VENDORS_LIST_TRG` |
| Unique / non-unique index | `_U`n / `_N`n | `XTD_AP_SUPPLIER_SITES_U1` | `APX_PRISM_VENDOR_LIST_N1` |
| Value set | `_VS` | `XTD_NTI_GL_ACCOUNT_VS` | `APX_PRISM_VENDOR_LIST_VS` |
| Lookup | `_LK` | `XTD_AP_SUPPLIER_SITES_LK` | `APX_PRISM_VENDOR_LIST_LK` |
| Backup | `_BKP`yymmdd | `XTD_AP_SUPPLIER_TRG_BKP221201` | `APX_PRISM_VENDOR_LIST_TRG_BKP221201` |

## Komponen EBS lain

| Komponen | Internal name | User name | Contoh |
|----------|---------------|-----------|--------|
| Form / Function | `XTD_AAA_CCCC` | sama | `XTD_AP_SUPPLIER_SITES` |
| Menu | `XTD_AAA_CCCC` | `AAA CCCC` | XTD Supplier Site Register |
| Responsibility | `XTD_NTI_AAA_CCCC` | `NTI - CCCC` | NTI - Payables Super User |
| Personalization | — | `XTD - CCCC` | XTD - Hide Button Submit |
| Executable | `XTD_AAA_CCCC` | `…_EX` | `XTD_AP_LIST_SUPPLIER_SITES` |
| Concurrent (report) | `XTD_AAA_CCCC` | `XXX - CCCC` | 044 - Surat Jalan Rokok |
| Concurrent (program) | `XTD_AAA_CCCC` | `XTD - CCCC` | XTD - Run Penjualan |

## Tablespace

`APPS_TS_TX_DATA` (data) · `APPS_TS_TX_IDX` (index) · `TEMP` (temporary)
