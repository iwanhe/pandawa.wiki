# Konvensi Penamaan Oracle

File sumber: naming-convention-oracle.md — https://github.com/iwanhe/pandawa/blob/main/naming-convention-oracle.md

Ringkasan:
- Prefix untuk objek: gunakan prefiks modul (mis. AP_, FA_, GL_) untuk memudahkan identifikasi.
- Tabel: MODULE_ENTITY (contoh: AP_INVOICE)
- Kolom: gunakan snake_case atau UPPER_CASE dengan konsistensi di seluruh repo
- Package/procedure/function: PKG_MODULE_ACTION, PROC_MODULE_ACTION, FUNC_MODULE_ACTION
- Penamaan index/constraint: IDX_<table>_<col>, PK_<table>, FK_<table>_<ref>
- Versi dan change log: sertakan header komentar dengan tanggal, author, dan ringkasan perubahan

Ikuti dokumen lengkap untuk aturan pengecualian, batasan panjang nama, dan contoh praktis.