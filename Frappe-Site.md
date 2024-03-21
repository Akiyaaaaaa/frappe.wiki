# Berkenalan dengan Frappe Site

# Apa itu Frappe Site ?

Frappe site mengacu pada instansi atau instalasi aplikasi web yang dibuat menggunakan framework Frappe. Setiap frappe site mewakili penerapan terpisah dari suatu aplikasi web, biasanya disesuaikan untuk organisasi, proyek, atau kasus penggunaan tertentu.

Berikut beberapa poin penting tentang Frappe Site:

1. **Isolasi**: Setiap frappe site terisolasi dari frappe site lain, artinya mereka memiliki database, pengaturan konfigurasi, dan file sendiri. Isolasi ini memastikan privasi dan keamanan data untuk setiap instansi.

2. **Multi-penyewa (Multitenancy)**: Frappe mendukung multi-penyewa, memungkinkan beberapa frappe site dihosting pada satu server. Ini berguna untuk organisasi atau penyedia layanan yang mengelola banyak klien atau proyek.

3. **Konfigurasi**: Frappe site dapat dikonfigurasi secara mandiri, termasuk pengaturan untuk autentikasi, izin, konfigurasi email, dan lainnya. Fleksibilitas ini memungkinkan setiap frappe site untuk disesuaikan agar memenuhi kebutuhan spesifik.

4. **Kustomisasi**: Frappe site dapat dikustomisasi secara ekstensif untuk menambahkan fitur baru, memodifikasi fungsi yang ada, atau mengubah tampilan aplikasi. Ini dicapai menggunakan arsitektur modular dan kemampuan kustomisasi Frappe.

5. **Skalabilitas**: Frappe site dirancang agar dapat diskalakan, memungkinkan mereka menangani berbagai tingkat traffic dan volume data. Dengan konfigurasi dan infrastruktur yang tepat, frappe site dapat diskalakan untuk mendukung basis pengguna yang terus berkembang dan tuntutan beban kerja.

6. **Pemeliharaan**: Setiap frappe site memerlukan tugas pemeliharaan seperti pembaruan perangkat lunak, pencadangan database, dan optimalisasi kinerja. Frappe menyediakan alat dan utilitas untuk menyederhanakan tugas pemeliharaan ini dan memastikan kelancaran operasi frappe site.

7. **Penempatan**: Frappe site dapat diterapkan pada berbagai lingkungan hosting, termasuk server cloud, server khusus, virtual private server (VPS), dan bahkan infrastruktur lokal. Opsi penerapan Frappe memenuhi preferensi dan persyaratan hosting yang berbeda.

> Frappe site menyediakan platform yang fleksibel dan dapat diskalakan untuk membangun dan menerapkan aplikasi web, sehingga organisasi dapat membuat solusi yang disesuaikan untuk kebutuhan spesifik mereka sambil memanfaatkan fitur dan arsitektur Frappe yang kuat.

# Membuat Frappe Site.

> Each site comes with a database. They may be customized through site specific scripting or Apps may be installed on them.

Masuk ke direktori `bench` terlebih dahulu

```bash
cd $YOUR_BENCH_DIRECTORY
```

## Buat Frappe site baru menggunakan Bench.

Buat Frappe Site dengan menjalankan perintah di bawah.

```bash
bench new-site $YOUR_APP_NAME
```

Tentukan nama situs, password root MySQL, dan password administrator saat diminta.

```bash
MySQL root password:

Installing frappe...
Updating DocTypes for frappe        : [========================================] 100%
Updating country info               : [========================================] 100%
Set Administrator password:
Re-enter Administrator password:
*** Scheduler is disabled ***
Current Site set to library.localhost
```

Struktur drektori dari Frappe Site akan seperti di bawah ini.

```bash
sites/your.site
├── indexes
│   └── web_routes
├── locks
├── logs
├── private
│   ├── backups
│   └── files
├── public
│   └── files
└── site_config.json
```

File `site_config.json` berisi konfigurasi khusus untuk site ini yang sebaiknya tidak dimasukkan ke dalam version control (**Git**). Ini mirip dengan file `env`. Jika Anda melihat isi file tersebut, file ini berisi konfigurasi untuk site, salah satunya konfigurasi database.

```json
{
  "db_name": "_ad03fa1a016ca1c4",
  "db_password": "pz1d2gN5y35ydRO5",
  "db_type": "mariadb"
}
```

Untuk membuat Frappe Site masuk ke dalam developer mode, edit file `site_config.json`

```json
{
  "db_name": "_ad03fa1a016ca1c4",
  "db_password": "pz1d2gN5y35ydRO5",
  "db_type": "mariadb",
  "developer_mode": 1
}
```

Atau bisa menggunakan perintah di bawah ini.

```bash
bench set-config -g developer_mode 1
```

## Akses Frappe Site di browser.

> Bench memungkinkan Anda untuk membuat beberapa Frappe site dan mengaksesnya secara terpisah di browser pada port yang sama. Fitur ini disebut dukungan multi-tenancy di Bench.

Frappe akan mengidentifikasi situs mana yang akan dilayani dengan cara mencocokkan nama host dari permintaan dengan nama situs. Jadi, Anda seharusnya dapat mengakses situs Anda di `http://your.site:8000`. Namun, hal ini tidak akan berfungsi karena kita perlu memberi tahu sistem operasi bahwa `your.site` harus diarahkan ke `localhost`. Untuk melakukannya, Anda dapat menambahkan entri berikut ke file `/etc/hosts` Anda:

```bash
bench --site $YOUR_SAITE_NAME add-to-hosts
```

Setelah itu akses site di browser.

```
http://your.site:8000
```

Saat pertama kali mengakses site, masukkan credential seperti berikut.

```plaintext
Username: administrator
Password: The password you set when adding the site
```

## Instalasi Frappe App ke dalam Frappe Site

Untuk menambahkan Frappe App ke dalam Frappe Site, jalankan perintah dibawah.

```bash
bench --site your.site install-app your_app_name
```

Untuk melihat apakah Frappe App sudah terinstall ke dalam Frappe Site, jalankan perintah dibawah.

```bash
bench --site your.site list-apps
```

Untuk menghapus Frappe app dari Frappe Site, jalankan perintah dibawa.

```bash
bench --site your.site uninstall-app your_app_name
```

> Ketika membuat site baru, Frappe default app akan otomatis terinstall ke dalam site tersebut.

## Setting mode developer
Untuk mensetting developer mode ini dia command nya.
```bash
bench set-config -g developer_mode 1
```

## Mengapa Aplikasi Frappe Diinstal di Dalam Frappe Site?.

Ada beberapa alasan penting mengapa aplikasi Frappe dirancang untuk diinstal di dalam Frappe site:

1. **Modularitas**: Frappe menggunakan arsitektur modular, di mana setiap aplikasi ("app") dirancang untuk menyediakan fungsi atau fitur tertentu. Dengan menginstal aplikasi di dalam Frappe site, Anda dapat dengan mudah mengelola dan mengatur berbagai komponen aplikasi Anda. Modularitas ini memungkinkan organisasi kode yang lebih baik, perawatan, dan skalabilitas.

2. **Integrasi**: Aplikasi Frappe terintegrasi erat dengan framework Frappe dan aplikasi lain yang terinstal di dalam site. Menginstal aplikasi di dalam site yang sama memastikan komunikasi dan interoperabilitas yang mulus antara berbagai komponen aplikasi Anda. Integrasi ini menyederhanakan berbagi data, alur kerja, dan interaksi pengguna di seluruh aplikasi.

3. **Sharing Data**: Aplikasi Frappe seringkali berbagi data dan sumber daya di dalam site. Misalnya, instalasi ERPNext mungkin menyertakan modul untuk akuntansi, manajemen inventaris, dan manajemen hubungan pelanggan (CRM). Menginstal semua modul ini di dalam site yang sama memungkinkan akses mudah ke data bersama seperti catatan pelanggan, item inventaris, dan transaksi keuangan.

4. **Keamanan**: Frappe site menyediakan lingkungan terkontrol untuk menginstal dan mengelola aplikasi. Dengan menginstal aplikasi di dalam site, Anda dapat menerapkan kebijakan keamanan, kontrol akses, dan izin di tingkat site. Ini memastikan bahwa data dan operasi sensitif dilindungi dan hanya pengguna yang berwenang yang memiliki akses ke fungsionalitas aplikasi tertentu.

5. **Manajemen Konfigurasi**: Frappe site memungkinkan manajemen konfigurasi terpusat. Ketika aplikasi diinstal di dalam site, Anda dapat mengkonfigurasi pengaturan, menyesuaikan alur kerja, dan mengelola izin secara terpusat dari antarmuka administrasi site. Pendekatan terpusat ini menyederhanakan tugas administrasi dan memastikan konsistensi di semua aplikasi yang terinstal.

6. **Skalabilitas**: Menginstal aplikasi di dalam Frappe site memungkinkan skalabilitas yang lebih mudah. Saat aplikasi Anda berkembang, Anda dapat menambahkan aplikasi atau modul tambahan untuk memperluas fungsionalitas tanpa harus mengelola penerapan atau instalasi terpisah. Skalabilitas ini memastikan bahwa aplikasi Anda dapat berkembang dan beradaptasi dengan perubahan kebutuhan bisnis dari waktu ke waktu.

> Menginstal aplikasi Frappe di dalam Frappe site memberikan banyak manfaat, termasuk modularitas, integrasi, berbagi data, keamanan, manajemen konfigurasi, dan skalabilitas. Pendekatan ini mendorong pengembangan, administrasi, dan pemeliharaan aplikasi web yang dibangun di atas framework Frappe secara efisien.
