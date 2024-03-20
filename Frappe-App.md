# Berkenalan dengan Frappe App

## Apa itu Frappe App ?

Aplikasi Frappe adalah berbagai aplikasi atau modul yang dibangun di atas framework Frappe. Frappe sendiri adalah framework pengembangan aplikasi web full-stack yang ditulis dalam Python dan JavaScript. Framework ini dirancang untuk memudahkan pembuatan dan kustomisasi aplikasi web. Frappe menyediakan rangkaian fitur yang kaya, termasuk lapisan ORM (Object Relational Mapping) yang handal, autentikasi pengguna, manajemen izin, dan framework UI yang komprehensif.

## Jenis aplikasi Frappe App.

Aplikasi Frappe biasanya dikembangkan menggunakan framework Frappe dan dapat berupa:
* Sistem ERP (Enterprise Resource Planning)
* Sistem CRM (Customer Relationship Management)
* Alat manajemen proyek
* Sistem manajemen HR (Human Resources)
* Platform e-commerce
* Aplikasi web kustom yang disesuaikan dengan kebutuhan bisnis tertentu

Aplikasi ini memanfaatkan fungsionalitas yang disediakan oleh framework Frappe dan memperluasnya untuk memenuhi kebutuhan spesifik dari berbagai domain dan industri. Aplikasi Frappe sering dikembangkan dan dikelola oleh komunitas, sehingga dapat dengan mudah disesuaikan dan diperluas untuk memenuhi kebutuhan unik bisnis atau organisasi.

## Contoh aplikasi yang dapat di kembangkan dengan Frappe.

* ERPNext (sistem ERP open-source)
* Sistem Manajemen Rumah Sakit
* Sistem Manajemen Sekolah
* Aplikasi eCommerce

# Membuat Frappe App dengn CLI (Command Line Interface).

Pastikan kamu berada dalam direktori bench.
```bash
bench find .
# /home/frappe/frappe-bench is a bench directory!
cd /home/frappe/frappe-bench
```

## Mulai bench mu.
```bash
bench start
```

## Buat Frappe App dengan menjalankan perintah dibawah ini.
```bash
bench new-app [your_app_name]
# ganti [your_app_name] dengan nama aplikasimu
```

Setelah kamu akan diminta untuk mengisi detail aplikasi. Lengkapi informasi tersebut dan aplikasi bernama your_app_name akan dibuat di folder apps.
```plaintext
App Title (default: your_app_name): (fill this if you want to have a a title)
App Description: Test App
App Publisher: Bento
App Email: bento@example.com
App Icon (default 'octicon octicon-file-directory'):
App Color (default 'grey'):
App License (default 'MIT'):
'your_app_name' created at /home/frappe/frappe-bench/apps/your_app_name

Installing your_app_name
```
Berikut struktur folder aplikasimu.
```plaintext
apps/your_app_name
├── README.md
├── your_app_name
│   ├── hooks.py
│   ├── your_app_name
│   │   └── __init__.py
│   ├── modules.txt
│   ├── patches.txt
│   ├── public
│   │   ├── css
│   │   └── js
│   ├── templates
│   │   ├── __init__.py
│   │   ├── includes
│   │   └── pages
│   │       └── __init__.py
│   └── www
└── pyproject.toml
```

## Struktur Direktori Aplikasi Frappe
* your_app_name: Direktori ini akan berisi semua kode sumber untuk aplikasi Anda.

* public: Menyimpan file statis seperti gambar, CSS, dan JavaScript yang akan disajikan oleh Nginx dalam lingkungan produksi.

* templates: Berisi template Jinja yang digunakan untuk membuat tampilan web (halaman HTML) dinamis.

* www: Direktori ini berisi halaman web aktual yang akan diakses pengguna. Setiap halaman web diidentifikasi oleh jalur direktori mereka.

* your_app_name (Modul Default): Modul default yang dibuat bersamaan dengan pembuatan aplikasi.

* modules.txt: File teks yang berisi daftar modul tambahan yang didefinisikan dalam aplikasi Anda.

* patches.txt: File teks yang berisi entri patch untuk migrasi database. Patch digunakan untuk memperbarui skema database yang ada.

* hooks.py: File Python yang memungkinkan Anda untuk memperluas atau mengubah fungsionalitas standar yang disediakan oleh framework Frappe.

* pyproject.toml: File konfigurasi yang menentukan bagaimana aplikasi Anda dibangun. Anda dapat secara opsional menambahkan dependensi Python pihak ketiga di sini yang akan diinstal saat aplikasi Anda diinstal.

***

> Prev: [Frappe App](https://github.com/Akiyaaaaaa/frappe/wiki/Frappe-App)

***

> Next: [API](https://github.com/Akiyaaaaaa/frappe/wiki/Build-Custom-Rest-HTTP-API)