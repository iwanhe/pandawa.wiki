# Apps Implementation Methodology

Dokumen lengkap: [`apps-implementation-methodology.md`](https://github.com/iwanhe/pandawa/blob/main/apps-implementation-methodology.md) — metodologi implementasi aplikasi Oracle EBS/APEX berbasis **Oracle AIM 3.0**.

## Fase utama

| # | Fase | Kegiatan | Dokumen |
|---|------|----------|---------|
| 1 | **Project Initiation** | Project plan & organisasi, setup environment, vendor selection | Project Charter |
| 2 | **Business Requirement** | Analisis kebutuhan, business blueprint, sign-off | BP070 |
| 3 | **Team Training & Solution Design** | Key user training, proposed solution, sign-off | BP080, BR010 |
| 4 | **Solution Development** | Spesifikasi kustomisasi, development, prototyping, sign-off | MD050, MD060, MD070 |
| 5 | **Security Vulnerability Assessment** | Scan APEX SERT / Advisor, remediasi, security gate | SV010, SC020, SR030 |
| 6 | **Solution Deployment** | Konfigurasi production, system test, user procedure, SLA readiness | DO070, DO080 |
| 7 | **Go-Live Preparation & Execution** | End-user training, UAT, go-live & support | PM010, PM040 |

**Aktivitas pendukung:** data conversion · change management · technical support & infrastructure · PMO · security monitoring.

## Struktur tim

Steering Committee · Project Manager · Application Development Upstream Team (**PANDAWA**) · BPO / Key Users / End Users · Infrastructure Team · Support Team · Security Officer.

## Kontrol project

Jadwal meeting, kanal komunikasi & dokumentasi, kondisi dan matriks eskalasi, serta template progress meeting — lihat bagian *Project Control* di dokumen.

Template AIM 3.0 tersedia di [`om30/`](https://github.com/iwanhe/pandawa/tree/main/om30).
