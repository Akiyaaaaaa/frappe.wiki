# Instalasi Frappe pada Ubuntu 22.04
Langkah-langkah ini mengasumsikan Anda ingin menginstal Bench dalam mode pengembang. Jika Anda ingin menginstal dalam mode produksi, ikuti [metode instalasi terbaru yang direkomendasikan](https://github.com/frappe/bench#installation).

# Spesifikasi yang di butuhkan
Panduan ini berasumsi Anda menggunakan komputer pribadi, VPS, atau server bare-metal. Anda juga harus menggunakan sistem operasi *nix, sehingga semua distribusi Linux dan MacOS didukung. Namun, kami secara resmi hanya mendukung distribusi berikut ini.

1. [MacOS](https://frappeframework.com/docs/user/en/installation#macos).
2. [Debian/Ubuntu](https://frappeframework.com/docs/user/en/installation#debian-ubuntu).

# Pre-requisites.
 ```plaintext
  Python 3.11+
  Node.js 18+
  
  Redis 5                                       (caching and real time updates)
  MariaDB 10.3.x / Postgres 9.5.x               (to run database driven apps)
  yarn 1.12+                                    (js dependency manager)
  pip 20+                                       (py dependency manager)
  wkhtmltopdf (version 0.12.5 with patched qt)  (for pdf generation)
  cron                                          (bench's scheduled jobs: automated certificate renewal, scheduled backups)
  NGINX                                         (proxying multitenant sites in production)
```

# Install Git
```bash
sudo apt-get install git
```

# Install Python 3.11.XX.
If you are using ubuntu 23.xx or latest the default python version is 3.11.xx. So you can skip the python 3.11 installation steps
***

# Instalasi Python.

##  Pertama, impor repositori Python dengan rilisan terbaru yang stabil.
```bash
  sudo add-apt-repository ppa:deadsnakes/ppa -y
  sudo apt update
```

##  Install Python 3.11 dengan menjalankan perintah berikut di terminal Anda.
```bash
sudo apt install python3.11
```
atau untuk menginstal semua tambahan sekaligus, jalankan perintah berikut.
```bash
  sudo apt install python3.11-full
```
periksa apakah python sudah terinstall.
```bash
python3.11 --version
```

##  Install library pengembang Python 3.
```bash
sudo apt-get install python3-dev
```

##  Install pip (Python Package Manager) dan setup tool.
```bash
sudo apt-get install python3-setuptools python3-pip
```

##  Install virtual environment.
```bash
sudo apt install python3.11-venv
```

# Instalasi MariaDB.
Jalankan perintah dibawah ini satu persatu.
```bash
sudo apt-get install software-properties-common
sudo apt install mariadb-server
```

```plaintext
sudo mysql_secure_installation


  In order to log into MariaDB to secure it, we'll need the current
  password for the root user. If you've just installed MariaDB, and
  haven't set the root password yet, you should just press enter here.

  Enter current password for root (enter for none): # PRESS ENTER
  OK, successfully used password, moving on...
  
  
  Switch to unix_socket authentication [Y/n] Y
  Enabled successfully!
  Reloading privilege tables..
   ... Success!

  Change the root password? [Y/n] Y
  New password: 
  Re-enter new password: 
  Password updated successfully!
  Reloading privilege tables..
   ... Success!

  Remove anonymous users? [Y/n] Y
   ... Success!

   Disallow root login remotely? [Y/n] Y
   ... Success!

   Remove test database and access to it? [Y/n] Y
   - Dropping test database...
   ... Success!
   - Removing privileges on test database...
   ... Success!

   Reload privilege tables now? [Y/n] Y
   ... Success!
```

## MySQL database development files.
```bash
sudo apt-get install libmysqlclient-dev
```

## Edit configurasi MariaDB ( unicode character encoding ).
```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```
tambahkan konfigurasi berikut.
```plaintext
[server]
#add this below the [server]
user = mysql
pid-file = /run/mysqld/mysqld.pid
socket = /run/mysqld/mysqld.sock
basedir = /usr
datadir = /var/lib/mysql
tmpdir = /tmp
lc-messages-dir = /usr/share/mysql
bind-address = 127.0.0.1
query_cache_size = 16M
log_error = /var/log/mysql/error.log

[mysqld]
# add this below #innodb in [mysqld]
innodb-file-format=barracuda
innodb-file-per-table=1
innodb-large-prefix=1
character-set-client-handshake = FALSE
character-set-server = utf8mb4
collation-server = utf8mb4_unicode_ci      
 
# add this in the end of 50-server.cnf file
[mysql]
default-character-set = utf8mb4
```
Setelah menyimpan konfigurasi terbaru, restart mysql server.
```bash
sudo service mysql restart
```

# Instalasi Redis.
```bash
sudo apt-get install redis-server
```

# Instalasi Node.js 18.X.
```bash
sudo apt install curl 
curl https://raw.githubusercontent.com/creationix/nvm/master/install.sh | bash
source ~/.profile
nvm install 18
```

# Instalasi Yarn.
```bash
sudo apt-get install npm

npm install -g yarn
```

# Instalasi wkhtmltopdf.
```bash
sudo apt-get install xvfb libfontconfig wkhtmltopdf
```

# Installasi frappe.

## Instalasi Bench.
```bash
sudo -H pip3 install frappe-bench
```
untuk memastikan bench sudah terinstall, jalankan preintah dibawah.
```bash
bench --version
```

## Inisialisasi bench frappe & install frappe versi 15.
```bash
bench init frappe-bench --frappe-branch version-15 --python python3.11
```

Setelah semua langkah di jalankan, masuk ke direktori bench (frappe-bench) yang sudah anda inisialisasi.
```bash
cd frappe-bench
```
Jalankan bench dengan perinah dibawah.
```bash
bench start
```