# Contributing

## Alur kontribusi

1. Pastikan ada **task** dengan acceptance criteria dan, untuk perubahan production, **Change Request** sesuai [Kebijakan Manajemen Perubahan](Kebijakan-Manajemen-Perubahan-IT-Upstream-Development).
2. Buat **feature branch** dari `main`.
3. Develop di **DEV** (database + APEX Builder) mengikuti [Standar Pengembangan](Development-Standards).
4. Export perubahan dengan ADT (`adt export_db`, `adt export_apex`).
5. **Commit** dengan prefix `TASK_ID`, contoh: `FRITS-123: tambah validasi tanggal request`.
6. Buat patch (`adt patch -create`) dan buka **Pull Request**: deskripsi perubahan, file terdampak, langkah testing, rollback.
7. Reviewer memeriksa naming, kualitas SQL/PL/SQL, dampak performa, keamanan, dan script deploy.
8. Lanjut ke Quality Gate QG010 → UAT → Production (lihat [Deployment & CI/CD](Deployment-CICD)).

## Aturan file

- Header komentar di setiap file PL/SQL: author, tanggal, ringkasan perubahan.
- Pisahkan script DDL dan DML; buat idempotent bila memungkinkan; sertakan rollback.
- Folder baru wajib punya `README.md`.
- **Jangan** commit password, wallet, `connections.yaml` berisi kredensial, atau data produksi.

## Dokumentasi

- Perubahan struktur repo → update README utama dan [Indeks Direktori](Directory-Index).
- Aplikasi APEX baru untuk gallery → [Aplikasi APEX](APEX-Applications#menambah-aplikasi-ke-gallery).
- Pertanyaan, bug, atau permintaan fitur → [GitHub Issues](https://github.com/iwanhe/pandawa/issues).
