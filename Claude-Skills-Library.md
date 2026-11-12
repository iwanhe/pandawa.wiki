# Claude Skills Library

Folder [`skills/`](https://github.com/iwanhe/pandawa/tree/main/skills) berisi skill bundle untuk AI-assisted development dengan Claude.

## Skill PANDAWA & Oracle

| Skill | Fungsi |
|-------|--------|
| `adt.skill`, `adt-setup.skill` | Operasional & instalasi ADT (export, patch, deploy, recompile) |
| `apex.skill` | Export/patch/import komponen APEX via SQLcl |
| `apex-component-modifier/` | Pola global modifikasi komponen APEX (IR, IG, cards, chart, DA, dll.) |
| `apex-qa-pandawa.skill` | Standar QA APEX PANDAWA (MVC, naming `APX_`, page design) |
| `apex-rest-pandawa.skill` | Standar REST/ORDS PANDAWA |
| `apex-sert.skill` | Evaluasi & remediasi keamanan APEX SERT |
| `apexlang-*.zip` | Skill APEXlang — terbaru `apexlang-2026.08.01.zip` |
| `redwood-apex.skill` | Oracle Redwood Design System untuk APEX |
| `oracle-dev-standards.skill` | Standar development Oracle EBS & APEX |
| `upstream-change-management.skill` | Change Management Policy |
| `sqlcl.skill` | SQLcl & SQLcl MCP |
| `oracle-db/` | 150 referensi Oracle Database dalam 17 kategori |
| `impeccable-skill.zip` | Desain UI |

## Koleksi skill umum

±196 skill dalam folder `engineering/`, `engineering-team/`, `c-level-advisor/`, `marketing-skill/`, `product-team/`, `ra-qm-team/`, `project-management/`, `finance/`, `business-growth/`.

## Cara pakai

- File `.skill` / `.zip` dapat di-upload sebagai skill di Claude.
- Skill APEX Component Modifier diperbarui dengan [`update-apex-component-modifier.ps1`](https://github.com/iwanhe/pandawa/blob/main/update-apex-component-modifier.ps1).

> Skill pihak ketiga mengikuti lisensi masing-masing sumbernya.
