# Modul Oracle EBS

Script, package PL/SQL, dan dokumentasi kustomisasi Oracle E-Business Suite **R12.2**. Objek custom mengikuti prefix `XTD_` (lihat [Naming Conventions](Naming-Conventions)); beberapa API lama masih memakai prefix `XX_`.

| Modul | Folder | Isi utama |
|-------|--------|-----------|
| **Accounts Payable** | [`ap/`](https://github.com/iwanhe/pandawa/tree/main/ap) | Create Bank / Branch / Bank Account dan assign ke Supplier Site & Pay Group; Single Payment (`XX_AP_PAY_SINGLE_INVOICE_PKG`); Void Payment |
| **Fixed Assets** | [`fa/`](https://github.com/iwanhe/pandawa/tree/main/fa) | API Create Accounting, Retirement, Calculate Gain/Loss, Mass Copy, Delete Asset, Explore Fiscal |
| **General Ledger** | [`gl/reset-balance-gl/`](https://github.com/iwanhe/pandawa/tree/main/gl) | Script reset saldo GL + dokumentasi |
| **Inventory** | [`inv/inv-onhand-query/`](https://github.com/iwanhe/pandawa/tree/main/inv) | Query on-hand per lot |
| **Purchasing** | [`po/`](https://github.com/iwanhe/pandawa/tree/main/po) | Troubleshooting DFF autocreate PR → PO; reset requisition & PO approval |
| **Process Manufacturing** | [`opm/`](https://github.com/iwanhe/pandawa/tree/main/opm) | OPM Costing & period end; testing create batch / recipe |
| **Project Costing** | [`opc/work-confirmation/`](https://github.com/iwanhe/pandawa/tree/main/opc) | Cancel Work Confirmation dengan backup table |
| **Subledger Accounting** | [`sla/`](https://github.com/iwanhe/pandawa/tree/main/sla) | Query setup ADR, AAD, JLD, JED, SLAM, custom source |
| **E-Business Tax** | [`ebtax/`](https://github.com/iwanhe/pandawa/tree/main/ebtax) | Setup tambahan EB-Tax |
| **System Administration** | [`sysadmin/`](https://github.com/iwanhe/pandawa/tree/main/sysadmin) | Audit setting, privilege auditing, login & session per responsibility, PAT session, unsuccessful login |
| **AIM Templates** | [`om30/`](https://github.com/iwanhe/pandawa/tree/main/om30) | Template dokumen Oracle AIM 3.0 & PJM 2.6.1 |

## Integrasi APEX ↔ EBS

[`apextoebs/`](https://github.com/iwanhe/pandawa/tree/main/apextoebs) berisi SSO dari EBS ke APEX melalui JSP gateway `XXAPEXGWY.jsp` dan class Java `XXApexExternalAppManager`.

## Deploy objek EBS

- Objek database: `adt export_db` → `adt patch` (lihat [Deployment & CI/CD](Deployment-CICD)).
- Objek AOL (concurrent program, value set, lookup, menu, responsibility): FNDLOAD — panduan di [`ci-cd-oracle-apex-ebs/fndload_oracle_ebs.md`](https://github.com/iwanhe/pandawa/blob/main/ci-cd-oracle-apex-ebs/fndload_oracle_ebs.md).
