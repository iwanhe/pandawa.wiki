# Standar Pengembangan (Ringkasan)

Repositori sudah menyediakan pedoman pengembangan Oracle/PLSQL. Ringkasan kunci:

Sumber lengkap: oracle-dev-standards.md — https://github.com/iwanhe/pandawa/blob/main/oracle-dev-standards.md

Inti pedoman:
- Struktur objek database: skema, paket, prosedur, view, trigger diberi namespace dan nama sesuai konvensi.
- Error handling: gunakan mekanisme exception handling terstandar dan logging.
- Performance: hindari kursors row-by-row, gunakan bulk collect/forall bila perlu, dan index-aware queries.
- SQL formatting: indentasi, huruf besar untuk kata kunci SQL, komentar yang jelas.
- Deployment: script deploy terpisah (DDL vs DML), idempotent bila memungkinkan.
- Versioning: simpan skrip deploy/version control setiap perubahan struktur atau paket.

Lihat file di repo untuk aturan terperinci dan contoh implementasi.