# Naming Convention (Oracle)

Halaman ini menjorok pada pedoman penamaan objek di Oracle. Dokumen lengkap:
https://github.com/iwanhe/pandawa/blob/main/naming-convention-oracle.md

Poin penting:
- Nama table: PREFIX_ENTITY (mis. GL_ACCOUNT)
- Nama sequence: SEQ_<TABLE> (mis. SEQ_GL_ACCOUNT)
- Nama constraint: CON_<TYPE>_<TABLE> (mis. CON_PK_GL_ACCOUNT)
- Package: PKG_<DOMAIN>_UTIL atau PKG_<MODULE>_API
- Procedure/function: gunakan verb_noun (mis. create_invoice, calc_tax)
- Gunakan uppercase konsisten di DDL
- Hindari keyword reserved dan spasi; gunakan underscore untuk pemisah

Contoh dan pola per module tersedia di dokumen lengkap.