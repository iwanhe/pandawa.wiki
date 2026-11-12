# Oracle Dev Standards v1.1

Dokumen lengkap: [`oracle-dev-standards-v1.1.md`](https://github.com/iwanhe/pandawa/blob/main/oracle-dev-standards-v1.1.md) — berlaku untuk Oracle APEX dan Oracle EBS.

## Isi dokumen

1. **Konvensi penamaan** — prinsip umum, variabel & konstanta PL/SQL, objek database
2. **Coding style** — format umum, `package_version`, komentar JavaDoc, logging dengan Logger
3. **Best practices** — aturan G-1010 s.d. G-6030 (variabel & tipe, DML & SQL, control structure, exception handling, dynamic SQL)
4. **Panduan khusus APEX** — page items, processes, dynamic actions, validations, PL/SQL dalam APEX
5. **Panduan khusus EBS** — custom tables, packages, concurrent programs, trigger, penggunaan API, Multi-Org
6. **Keamanan** — pencegahan SQL injection, privilege, data masking
7. **Performa** — bulk operations, result cache, deterministic function, hint
8. **Version control & deployment** — organisasi script, header, deployment script
9. **Code review checklist**
10. **Tools** — development tools & static analysis

## Prefix variabel PL/SQL

| Identifier | Prefix / suffix | Contoh |
|-----------|-----------------|--------|
| Global variable | `g_` | `g_version` |
| Local variable | `l_` | `l_employee_name` |
| Constant | `k_` | `k_max_salary` |
| Record | `r_` | `r_employee` |
| Array / table | `t_` | `t_employees` |
| IN parameter | `p_` / `in_` | `p_employee_id` |
| OUT parameter | `x_` / `out_` | `x_total_salary` |
| IN OUT parameter | `x_` / `io_` | `io_employee_data` |
| Exception | `e_` | `e_invalid_data` |
| Type | suffix `_type` | `t_employee_type` |
| Cursor | suffix `_cur` | `employee_cur` |

## Format kode

- Semua kode **lowercase**, indentasi **3 spasi**, satu perintah per baris
- `loop`, `else`, `elsif`, `end if`, `when` di baris baru
- Koma di depan elemen; parameter, operator, dan nilai di-align
- Komentar baris dengan `--`

```sql
procedure post_invoice (
   p_invoice_id     in  ap_invoices_all.invoice_id%type
,  x_return_status  out varchar2
) is
   l_vendor_name  ap_suppliers.vendor_name%type;
begin
   select sup.vendor_name
     into l_vendor_name
     from ap_invoices_all inv
        , ap_suppliers    sup
    where inv.vendor_id  = sup.vendor_id
      and inv.invoice_id = p_invoice_id;

   x_return_status := 'S';
end post_invoice;
```

Lihat juga: [Naming Conventions](Naming-Conventions).
