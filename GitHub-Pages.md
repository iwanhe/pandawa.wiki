# GitHub Pages

Situs PANDAWA: **[https://iwanhe.github.io/pandawa/](https://iwanhe.github.io/pandawa/)**

## Konfigurasi

- **Source:** Settings → Pages → *Deploy from a branch* → `main` / `/docs`
- **Sumber situs:** folder [`docs/`](https://github.com/iwanhe/pandawa/tree/main/docs) — HTML/CSS/JS statis, tanpa generator
- `docs/.nojekyll` mematikan pemrosesan Jekyll
- Setiap push ke `main` memicu workflow *pages build and deployment* (tab **Actions** / **Deployments → github-pages**)

## Isi situs

| Bagian | Sumber data |
|--------|-------------|
| Aplikasi APEX | `custom_apps.json` (dibaca langsung dari GitHub) + array `OTHER_APPS` |
| Modul Oracle EBS | array `EBS` di `docs/js/app.js` |
| Claude Skills | array `SKILLS` |
| Standar & Governance | array `STANDARDS` |
| DevOps & Tools | array `DEVOPS` |

## Mengubah isi

- **Aplikasi baru di gallery:** cukup tambahkan ke `custom_apps.json`.
- **Section lain:** edit array terkait di `docs/js/app.js`, commit, push.
- **Tampilan:** `docs/css/style.css`.

## Troubleshooting

| Gejala | Penyebab & solusi |
|--------|-------------------|
| Build gagal: *No url found for submodule path …* | Ada gitlink (submodule) tanpa `.gitmodules`. Hapus dari index: `git rm --cached <folder>` lalu tambahkan ke `.gitignore` |
| Halaman 404 | Pastikan Pages aktif dengan source `main` / `/docs` dan `docs/index.html` ada |
| Kartu aplikasi tidak update | Cek JSON `custom_apps.json` valid; GitHub raw bisa ter-cache beberapa menit |
