# Rangkuman File-File Oracle Licensing

> **Disusun oleh:** IT Upstream Development | February 2026  
> **Versi:** 1.0

| # | File | Judul | Penerbit | Tahun |
|---|---|---|---|---|
| 1 | `Oracle_License_Metric.pdf` | Licensing Metric Model & Concept | PT. Mitra Integrasi Informatika | 2014 |
| 2 | `OracleSoftwareLicensingBasics121721.pdf` | Oracle Software Licensing Basics | Oracle Corporation | Dec 2021 |
| 3 | `Oracle_Licensing_Model.pdf` | Licensing & Distribution Agreement Model | PT. Mitra Integrasi Informatika | — |
| 4 | `EBSFMWLicensingSlides.pdf` | EBS Release 12.2 Overview & Licensing | Oracle Corporation | 2017 |
| 5 | `datarecoverylicensing070587.pdf` | Licensing Data Recovery Environments | Oracle Corporation | Jul 2020 |

---

## Daftar Isi

1. [Oracle\_License\_Metric.pdf — Licensing Metric Model & Concept](#1-oracle_license_metricpdf--licensing-metric-model--concept)
2. [OracleSoftwareLicensingBasics121721.pdf — Oracle Software Licensing Basics](#2-oraclesoftwarelicensingbasics121721pdf--oracle-software-licensing-basics)
3. [Oracle\_Licensing\_Model.pdf — Licensing & Distribution Agreement Model](#3-oracle_licensing_modelpdf--licensing--distribution-agreement-model)
4. [EBSFMWLicensingSlides.pdf — EBS Release 12.2 Overview & Licensing](#4-ebsfmwlicensingslidespdf--ebs-release-122-overview--licensing)
5. [datarecoverylicensing070587.pdf — Licensing Data Recovery Environments](#5-datarecoverylicensing070587pdf--licensing-data-recovery-environments)
6. [Key Takeaways untuk Tim](#6-key-takeaways-untuk-tim)

---

## 1. Oracle_License_Metric.pdf — Licensing Metric Model & Concept

| | |
|---|---|
| **Judul** | Licensing Metric Model & Concept |
| **Penulis / Presenter** | Arief Gunawan |
| **Organisasi** | Oracle Technology Department, PT. Mitra Integrasi Informatika |
| **Kontak** | arief.gunawan@mii.co.id · +62 811-1545355 |
| **Tahun** | 2014 |
| **Format** | Slide presentasi |
| **File** | `Oracle_License_Metric.pdf` |

### Apa itu Lisensi Oracle?

Lisensi adalah **Right To Use (RTU)** software — bukan kepemilikan software itu sendiri. Lisensi tidak terikat pada versi produk tertentu, namun untuk mendapatkan versi baru diperlukan kontrak *maintenance & support* yang aktif.

### Dua Jenis Metrik Lisensi Teknologi

| Metrik | Basis Perhitungan | Digunakan untuk | Minimum |
|---|---|---|---|
| **Named User Plus (NUP)** | Jumlah user (human & non-human) yang authorized | User yang bisa dihitung (*countable*) | SE2: **10 NUP/server** · EE: **25 NUP/Processor** |
| **Processor** | Jumlah processor/core di server | User tidak terbatas (*uncountable*) | **1 Processor/server** |

> **Aturan umum:** Lisensi berdasarkan nilai terbesar antara *user minimum* vs *actual users* — gunakan yang lebih besar.

### Perhitungan Multi-Core (Enterprise Edition)

```
Jumlah Processor × Core × Core Factor = Total Processor License
```

| Jenis Prosesor | Core Factor |
|---|---|
| Intel / AMD | **0.5** |
| Sun T1 | 0.25 |
| Lainnya | 0.75 |

**Contoh:** 2 Processor × 2 Core (Dual Core) × 0.5 (Intel) = **2 Processor License**

> Semua pecahan dibulatkan ke atas ke bilangan bulat berikutnya.

### Multiplexing Environment

Jika banyak end user mengakses sistem melalui *middleware layer* (seperti web server), sehingga jumlah user yang terlihat lebih kecil dari jumlah sebenarnya — **lisensi NUP tetap dihitung dari jumlah actual users di front end multiplexing**, bukan dari jumlah koneksi ke database.

### Harga Global List Price (per Unit)

| Edisi | Metrik | Lisensi | ATS (22%) |
|---|---|---|---|
| Standard Edition 2 | Named User Plus | USD 350 | USD 77 |
| Enterprise Edition | Named User Plus | USD 950 | USD 209 |
| Standard Edition 2 | Processor | USD 17,500 | USD 3,850 |
| Enterprise Edition | Processor | USD 47,500 | USD 10,450 |

> **Annual Technical Support (ATS):** wajib di tahun pertama, dihitung 22% dari harga lisensi.

---

## 2. OracleSoftwareLicensingBasics121721.pdf — Oracle Software Licensing Basics

| | |
|---|---|
| **Judul** | Oracle Software Licensing Basics |
| **Penerbit** | Oracle Corporation |
| **Versi / Tanggal** | Updated December 2021 |
| **Disclaimer** | For information purposes only — may not be incorporated into any contract |
| **URL Referensi** | https://oracle.com/corporate/pricing/pricelists.html |
| **File** | `OracleSoftwareLicensingBasics121721.pdf` |

### Tipe-Tipe Lisensi Oracle

| Tipe | Deskripsi |
|---|---|
| **Full Use** | Paling tidak restriktif — akses penuh semua fungsi, boleh buat custom application |
| **Application Specific Full Use (ASFU)** | Terbatas hanya untuk satu aplikasi partner yang spesifik |
| **Embedded License (ESL)** | Sangat restriktif — untuk ISV yang meng-embed Oracle ke produk mereka |

### License Term

- **Perpetual License** — hak penggunaan selamanya (tanpa batas waktu)
- **Term License** — per 1 tahun, harganya 20% dari harga perpetual. Per September 2020, Oracle menghentikan ketersediaan term license untuk sebagian besar produk on-premise

### Environments yang Wajib Dilisensikan

Penggunaan Oracle Software mewajibkan lisensi di:
- **Production** environments
- **Non-Production** environments: Development, QA/Testing & Staging, **Disaster Recovery**

### Named User Plus (NUP) — Detail

- Mencakup individu yang *authorized* menggunakan program, regardless apakah sedang aktif digunakan atau tidak
- **Human dan non-human devices** keduanya dihitung sebagai NUP
- Automated batching (computer-to-computer) **tidak** perlu lisensi user di front-end
- Manual batching / import-export flat files — user yang melakukan **perlu dilisensikan**

### Processor Metric — Detail

- Untuk populasi user yang tidak bisa dihitung (*uncountable*)
- Standard Edition: Processor = **socket** (bukan core)
- Enterprise Edition: `# of cores × core factor = # of Processor licenses`

### Data Recovery Environments

| Metode DR | Aturan Lisensi |
|---|---|
| **Failover (Clustered)** | 1 failover node boleh tidak dilisensikan hingga **10 × 24-jam terpisah** per tahun kalender. Jika melebihi → wajib dilisensikan |
| **Standby / Remote Mirroring** | **Semua** program Oracle yang ter-install dan/atau berjalan **wajib dilisensikan** |
| **Testing physical backup** | Diperbolehkan hingga **4 kali, maks. 2 hari per testing** per tahun — khusus Oracle Database saja |

> **Catatan failover:** Hanya **1 failover node** yang gratis per clustered environment. Downtime untuk maintenance **dihitung** dalam 10 hari tersebut.

### Server Partitioning

| Tipe | Status | Contoh Teknologi |
|---|---|---|
| **Hard Partitioning** | ✅ Diakui Oracle | Dynamic System Domain, LPAR, Oracle VM, Solaris Containers |
| **Soft Partitioning** | ❌ Tidak diakui | VMware, AIX Workload Manager, HP Resource Manager, Processor Sets |

> Soft Partitioning **tidak dapat digunakan** untuk membatasi jumlah Processor license yang diperlukan.

### Authorized Cloud Environments

| Provider | Aturan Hitungan |
|---|---|
| Amazon EC2 & RDS | 2 vCPU = 1 Oracle Processor (jika multi-threading aktif) |
| Microsoft Azure | 2 vCPU = 1 Oracle Processor (jika multi-threading aktif) |
| Oracle Cloud Infrastructure | Gunakan Oracle Core Factor Table |

---

## 3. Oracle_Licensing_Model.pdf — Licensing & Distribution Agreement Model

| | |
|---|---|
| **Judul** | Licensing & Distribution Agreement Model |
| **Penerbit** | Oracle Corporation |
| **Penulis / Presenter** | Arief Gunawan |
| **Organisasi** | Oracle Technology Department, PT. Mitra Integrasi Informatika |
| **Format** | Slide presentasi |
| **File** | `Oracle_Licensing_Model.pdf` |

### Tiga Tipe Distribution Agreement

| Tipe | Nama Lengkap | Karakteristik |
|---|---|---|
| **FUDA** | Full Use Distribution Agreement | Paling tidak restriktif — boleh develop custom applications sepenuhnya |
| **ESL** | Embedded Software License | Sangat restriktif — end user tidak sadar ada Oracle di dalamnya; tidak bisa di-upgrade ke FUDA |
| **ASFU** | Application Specific Full Use | Terbatas untuk satu aplikasi partner saja (misal: Oracle untuk SAP R/3) — tidak bisa digunakan dengan aplikasi lain |

### Modifikasi E-Business Suite — 3 Level & Implikasi Lisensi

Oracle membedakan tiga level modifikasi EBS yang masing-masing memiliki konsekuensi lisensi berbeda:

#### Level 1 — No Modification
- Deploy EBS *out-of-the-box* tanpa modifikasi apapun
- **Lisensi:** Restricted Use untuk Oracle Database EE + iAS EE (terbatas hanya untuk menjalankan aplikasi EBS)

#### Level 2 — Modification to Application
- Modifikasi Forms, Reports, Workbooks, atau Java programs
- **Lisensi:** Restricted Use Oracle Database EE + **Full-Use Oracle iAS EE** (untuk jumlah user/processor tempat modifikasi di-deploy)

#### Level 3 — Modification to Database
- Menambah/memodifikasi tabel, kolom, stored procedure, trigger di skema EBS
- **Lisensi:** **Full-Use Oracle Database EE** + **Full-Use Oracle iAS EE** (untuk total end users atau processors)

### Cara Mengukur Jumlah Lisensi User EBS

1. Jalankan AWR Scripts secara periodik (terutama saat peak time, misal: End of Month) untuk capture seluruh user yang mengakses EBS
2. Print report / monitoring dari EBS Admin menu
3. Gunakan **Processor-based license** untuk model unlimited users (investasi sekali, cover pertumbuhan user)

### Contoh Perhitungan Lisensi

**Spesifikasi server:** Single Processor × 8 Cores (Intel based) · 200 actual users

| Mode Lisensi | Perhitungan | Hasil |
|---|---|---|
| Processor (EE) | 1 × 8 × 0.5 | **4 Processor License** |
| Processor (SE) | 1 socket | **1 Processor License** |
| NUP (EE) | max(25 × 4 Proc, 200 users) | **200 NUP** |
| NUP (SE) | max(10 NUP minimum, 200 users) | **200 NUP** |

---

## 4. EBSFMWLicensingSlides.pdf — EBS Release 12.2 Overview & Licensing

| | |
|---|---|
| **Judul** | Oracle E-Business Suite Release 12.2 Overview & Licensing |
| **Penerbit** | Oracle Corporation — E-Business Suite Development |
| **Tahun** | 2017 |
| **Berlaku untuk** | EBS versi 11i, 12.0, 12.1, 12.2 |
| **Copyright** | © 2017, Oracle and/or its affiliates. All rights reserved. |
| **File** | `EBSFMWLicensingSlides.pdf` |

### Technology Stack EBS R12.2

| Layer | Komponen |
|---|---|
| **Database** | Oracle 11gR2 (min. 11.2.0.3) dengan RAC & ASM, Edition-Based Redefinition |
| **Middleware** | WebLogic Server 11g (menggantikan OC4J / Fusion Middleware 10g) |
| **Application** | JSP, Forms, BI Publisher, BC4J, WebLogic Server |
| **Integration** | SOA Suite 11g untuk SOA Gateway |

### Technical Requirements EBS 12.2

- Minimum Oracle Database **11g Release 2 (11.2.0.3)**
- Memerlukan **Oracle Access Manager** (Oracle Single Sign-On tidak didukung)
- Certified dengan Oracle **WebCenter Portal** (Oracle Portal sudah deprecated)

### EBS Licensing Guide — Flowchart Keputusan

#### Flowchart 1 — Customization Check *(Berlaku untuk EBS 11i, 12.0, 12.1, 12.2)*

```
Apakah EBS dikustomisasi?
├── TIDAK → Gunakan Restricted iAS EE dan Database licenses
└── YA    → Beli Full-use licenses untuk:
              • Oracle iAS EE
              • Oracle Database
```

#### Flowchart 2 — Integration Protocol Check *(Berlaku untuk EBS 12.2)*

```
Menggunakan SOAP Protocol? (ISG / XML Gateway)
├── TIDAK (REST Services / Integration Repository)
│   └── Tidak perlu lisensi tambahan ✅
└── YA
    └── Beli Full-use licenses untuk:
          • SOA Suite
          • EBS Adapter
          • WLS Suite
```

---

## 5. datarecoverylicensing070587.pdf — Licensing Data Recovery Environments

| | |
|---|---|
| **Judul** | Licensing Data Recovery Environments |
| **Penerbit** | Oracle Corporation |
| **Tanggal Efektif** | July 28, 2020 |
| **Disclaimer** | For educational purposes only — may not be incorporated into any contract |
| **URL Referensi** | https://www.oracle.com/assets/partitioning-070609.pdf |
| **Copyright** | © 2020 Oracle Corporation. All Rights Reserved. |
| **File** | `datarecoverylicensing070587.pdf` |

### Dua Metode Data Recovery

#### Metode A — Clustered Environment (Failover)

- Beberapa node/server berbagi satu Single Storage/SAN
- Berlaku **aturan 10 hari**: satu failover node boleh tidak dilisensikan hingga **10 × 24-jam terpisah** per tahun kalender
- Contoh: failover selama 2 jam di Selasa + 3 jam di Jumat = **2 periode 24-jam**

**Ketentuan tambahan:**
- Hanya **1 failover node** per clustered environment yang gratis (meskipun banyak node dikonfigurasi sebagai failover)
- Setelah 10 hari terlampaui → failover node **wajib dilisensikan**
- Jika primary node sudah diperbaiki → harus *switch back* atau designate ulang
- Downtime untuk **maintenance dihitung** dalam 10 hari tersebut
- Metrik lisensi production dan failover harus **sama**
- Options harus **match** dengan jumlah lisensi database yang terkait
- User minimum NUP **diwaiver** untuk satu failover node saja

#### Metode B — Copying, Synchronizing, or Mirroring (Standby / Remote Mirroring)

- Data (dan opsional Oracle binaries) disalin ke storage lain
- **Semua** Oracle programs yang ter-install dan/atau berjalan **wajib dilisensikan** sesuai kebijakan standar
- Termasuk saat instalasi Oracle programs di server DR untuk testing skenario DR

**Pengecualian:**
- **RAC** tidak perlu dilisensikan di server DR kecuali digunakan di sana
- Untuk production server yang dilisensikan via Oracle Data Management Cloud Services — hanya program options yang *in use* di production yang perlu dilisensikan di DR

### Testing Physical Backup

Untuk keperluan testing physical backup copy:
- Diperbolehkan menjalankan database di komputer yang tidak dilisensikan hingga **4 kali**, maks. **2 hari per testing** dalam satu tahun
- Hak ini **hanya berlaku** untuk Oracle Database (bukan remote mirroring atau metode lain)
- **Tidak berlaku** di virtualized environment

---

## 6. Key Takeaways untuk Tim

> Poin-poin kritis yang paling sering menjadi sumber masalah compliance:

### ⚠️ Jebakan Compliance yang Umum

1. **Soft Partitioning (VMware, dll.)** — tidak diakui Oracle. Seluruh CPU server fisik harus dihitung untuk lisensi, bukan hanya yang dialokasikan ke VM
2. **Modifikasi EBS sekecil apapun** (termasuk custom form/report) dapat men-trigger kewajiban membeli Full-Use license
3. **Failover node gratis hanya 1 node** dan maksimal 10 hari per tahun — downtime maintenance pun dihitung
4. **Standby / Remote Mirroring** — wajib full license, berbeda dengan failover
5. **Multiplexing** — jumlah lisensi NUP tetap dihitung dari actual users, bukan dari jumlah koneksi ke database

### ✅ Aturan Praktis

| Kondisi | Aturan |
|---|---|
| User countable vs minimum | Lisensi **mana yang lebih besar** |
| Hard vs Soft partitioning | Hanya **Hard partitioning** yang diakui untuk batasi lisensi |
| ATS / Support | Wajib tahun pertama, **22%** dari harga lisensi |
| EBS out-of-the-box | Restricted Use DB EE + iAS EE — **tidak perlu Full-Use** |
| EBS customized (Forms/Reports) | Wajib **Full-Use iAS EE** |
| EBS modification to database schema | Wajib **Full-Use DB EE + iAS EE** |
| Integrasi EBS via REST | **Tidak perlu lisensi tambahan** |
| Integrasi EBS via SOAP | Wajib **SOA Suite + EBS Adapter + WLS Suite** |

---

## Referensi Lengkap

| # | File / Dokumen | URL / Lokasi |
|---|---|---|
| 1 | `Oracle_License_Metric.pdf` | Project files — [internal document] (https://github.com/iwanhe/pandawa/blob/main/oracle-licensing/Oracle%20License%20Metric.pdf) |
| 2 | `OracleSoftwareLicensingBasics121721.pdf` | Project files — [oracle.com/corporate/pricing/pricelists.html](https://www.oracle.com/corporate/pricing/pricelists.html) |
| 3 | `Oracle_Licensing_Model.pdf` | Project files — [internal document] (https://github.com/iwanhe/pandawa/blob/main/oracle-licensing/Oracle%20Licensing%20Model.pdf) |
| 4 | `EBSFMWLicensingSlides.pdf` | Project files — [internal document] (https://github.com/iwanhe/pandawa/blob/main/oracle-licensing/EBS-FMW-Licensing-Slides.pdf) |
| 5 | `datarecoverylicensing070587.pdf` | Project files — [oracle.com/assets/partitioning-070609.pdf](https://www.oracle.com/assets/partitioning-070609.pdf) |
| 6 | Oracle Processor Core Factor Table | [oracle.com — Processor Core Factor Table](https://www.oracle.com/contracts/docs/processor-core-factor-table-070634.pdf) |
| 7 | Oracle Technology Price List | [oracle.com — Technology Price List](https://www.oracle.com/a/tech/docs/technology-price-list-070617.pdf) |
| 8 | Oracle Application Licensing Table | [oracle.com — Applications Licensing Table](https://www.oracle.com/a/tech/docs/applications-licensing-table.pdf) |
| 9 | Oracle Partitioning Policy | [oracle.com — Partitioning Policy](https://www.oracle.com/assets/partitioning-070609.pdf) |
| 10 | Oracle Cloud Licensing Policy | [oracle.com — Licensing Oracle Software in Cloud Computing](https://www.oracle.com/a/tech/docs/cloud-licensing-070579.pdf) |

---

*Dokumen ini adalah ringkasan untuk keperluan referensi internal. Untuk kepastian compliance, selalu acu pada kontrak lisensi aktual dan konfirmasi dengan Oracle representative atau Oracle License Management Services (LMS).*
