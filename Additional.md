# Additional
## HTMX x Jinja
1. [Build With Husain](https://github.com/BuildWithHussain/htmx_portal)
2. [Example From Adnan](https://git.incenter.id/tripwe-app/tripwe-boat-api)
## ERPNext
1. [Removing ERPNext Footer](https://git.incenter.id/tripwe-app/tripwe-boat-api/-/issues/46)
Letak file ada di `frappe-bench/apps/erpnext/erpnext/templates/includes/footer`

* penyelesaian
```bash
$ tree
.
|-- footer_extension.html
|-- footer_extension.html.back
|-- footer_powered.html
`-- footer_powered.html.back
```
menghapus semua baris di dalam `footer_*`. tetapi jangan menghapus file nya.
```bash
frappe@4449734ccac7:/workspace/frappe-bench/apps/erpnext/erpnext/templates/includes/footer
$ cat footer_extension.html

frappe@4449734ccac7:/workspace/frappe-bench/apps/erpnext/erpnext/templates/includes/footer
$ cat footer_powered.html
frappe@4449734ccac7:/workspace/frappe-bench/apps/erpnext/erpnext/templates/includes/footer
$
```
