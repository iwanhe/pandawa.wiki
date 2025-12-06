# Modules Overview

Struktur direktori utama:
- ap/          : Accounts Payable
- apex-sert/   : (Apex related sertifikasi / skrip)
- apextoebs/   : Utilities untuk integrasi APEX -> EBS
- dnn/         : (modul DNN, jika digunakan)
- ebtax/       : e-Billing / tax related scripts
- fa/          : Fixed Assets
- frappe/      : (frappe integrations)
- gl/          : General Ledger
- glt/         : (GL tools)
- meta/        : Metadata helpers
- nsti/        : NSTI module
- opc/         : OPC module
- opm/         : OPM module
- po/          : Purchase Order
- standardization/: standar & alat bantu
- sysadmin/    : tooling sysadmin
- training/    : materi training

Catatan:
Setiap folder modul biasanya berisi skrip DDL, package PL/SQL, dan deployment instructions. Jika sebuah modul kosong, tambahkan README modul yang menjelaskan tujuan modul dan lokasi skrip.