# Deployment & CI/CD

Standar lengkap: [`ci-cd-oracle-apex-ebs/cicd_deployment_standard.md`](https://github.com/iwanhe/pandawa/blob/main/ci-cd-oracle-apex-ebs/cicd_deployment_standard.md). Tool utama: [ADT](https://github.com/jkvetina/ADT) untuk objek database & APEX, FNDLOAD untuk objek AOL EBS.

## Jalur environment

**DEV → UAT → Production.** Tidak ada perubahan langsung ke Production di luar prosedur Emergency Change.

## Alur kerja

```mermaid
flowchart LR
    A["Task + acceptance criteria"] --> B["Feature branch"]
    B --> C["Develop di DEV"]
    C --> D["adt export_db / export_apex"]
    D --> E["Commit dengan prefix TASK_ID"]
    E --> F["adt patch -create"]
    F --> G["Pull request + code review"]
    G --> Q{"QG010 Pre-UAT Quality Gate"}
    Q -->|Lolos| H{"UAT"}
    Q -->|Gagal| C
    H -->|BPO sign-off| I{"CR approved?"}
    H -->|Gagal| C
    I -->|Ya| J["Deploy Production di luar jam operasional"]
    I -->|Tidak| C
    J --> K["PG010 Post Go-Live Review"]
```

## Perintah ADT

```bash
adt export_db -recent 7
adt export_apex -app 216180 -only -split -readable -recent 0
adt patch -target UAT -patch TASK_ID
adt patch -target UAT -patch TASK_ID -create -deploy
adt recompile
```

## Checklist deployment

- [ ] Code review selesai
- [ ] Script sudah dites di DEV
- [ ] Lolos Pre-UAT Quality Gate ([QG010](https://github.com/iwanhe/pandawa/blob/main/standardization/2026/QG010-Pre-UAT-Quality-Gate-Checklist_.md))
- [ ] UAT sign-off dari BPO
- [ ] Rollback script tersedia
- [ ] Change Request (CR) approved
- [ ] Deploy di luar jam operasional (jika production)
- [ ] Post Go-Live Review ([PG010](https://github.com/iwanhe/pandawa/blob/main/standardization/2026/PG010-Post-GoLive-Review-Feedback.md))

## Kategori perubahan

| Kategori | Kapan | Lead time | Approver |
|----------|-------|-----------|----------|
| 🚨 Emergency | Production down / dampak kritis | < 4 jam | Manager IT + BPO |
| 🟢 Standard | Rutin, risiko rendah, prosedur baku | 1–3 hari | Analyst + PMO |
| 🟡 Normal | Perubahan biasa | 5–10 hari | BPO + PMO |
| 🔴 Major | Lintas modul / proyek besar | > 10 hari | Steering Committee |

Detail: [Kebijakan Manajemen Perubahan](Kebijakan-Manajemen-Perubahan-IT-Upstream-Development).
