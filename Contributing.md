# Panduan Kontribusi

Terima kasih telah berminat berkontribusi. Berikut alur kontribusi yang disarankan:

1. Fork repositori dan buat branch fitur dari `main` (mis. feature/<area>-<deskripsi>).
2. Tambahkan/ubah skrip di direktori yang sesuai. Beri header komentar pada file PL/SQL: penulis, tanggal, ringkasan perubahan.
3. Sertakan skrip deploy (DDL/DML) yang terpisah dan idempotent bila memungkinkan.
4. Tambahkan unit test atau contoh penggunaan bila relevan.
5. Buka Pull Request dengan deskripsi perubahan, daftar file yang diubah, dan langkah testing.
6. Reviewer akan memeriksa: standar penamaan, kualitas SQL, potensi dampak kinerja, dan cara deploy.

Aturan commit message:
- Gunakan konvensi: <MODUL>: <ringkasan pendek>
  Contoh: AP: add matching procedure to support invoice batches

Jika perlu template PR atau template issue, saya bisa menambahkannya ke folder .github/.