# FAQ

**Standar coding mana yang berlaku?**
[Oracle Dev Standards v1.1](Oracle-Development-Standards). File `oracle-dev-standards.md` (v1.0) sudah diarsipkan di `archive/`.

**Prefix apa untuk objek database?**
`XTD_` untuk EBS, `APX_` untuk APEX. Lihat [Naming Conventions](Naming-Conventions).

**Bagaimana memasang P-Track atau Incident Tracking?**
Tambahkan `custom_apps.json` sebagai custom App Gallery — langkahnya di [Aplikasi APEX](APEX-Applications).

**Bolehkah deploy langsung ke Production?**
Tidak, kecuali Emergency Change dengan approval Manager IT + BPO. Jalur normal: DEV → UAT → Production. Lihat [Deployment & CI/CD](Deployment-CICD).

**Perubahan saya masuk kategori apa?**
Gunakan tabel kategori di [Deployment & CI/CD](Deployment-CICD#kategori-perubahan) atau detail di [Kebijakan Manajemen Perubahan](Kebijakan-Manajemen-Perubahan-IT-Upstream-Development).

**Bahasa apa yang paling banyak dipakai?**
Kode inti PANDAWA mayoritas PL/SQL & SQL. Secara statistik GitHub, Python mendominasi karena skill library di `skills/`.

**Kenapa folder `oracons/` dan `pandawa.wiki/` tidak ada saat clone?**
Keduanya repo git terpisah di lokal dan sudah dilepas dari repo utama (Nov 2026) agar GitHub Pages bisa build. Wiki tetap di halaman ini.

**Di mana situs PANDAWA dan bagaimana mengubahnya?**
[iwanhe.github.io/pandawa](https://iwanhe.github.io/pandawa/) — sumbernya di folder `docs/`. Lihat [GitHub Pages](GitHub-Pages).
