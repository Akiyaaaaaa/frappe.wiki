# Membuat Custom Rest HTTP Api

> Semua command `bench` harus di lakukan di dalam folder _frappe-bench_ atau folder _init_ dari `bench`

## List docs

- [Membuat Custom Rest HTTP Api](#membuat-custom-rest-http-api)
  - [List docs](#list-docs)
  - [1.0 Membuat App baru](#10-membuat-app-baru)
    - [1.1 Bench Command new-app](#11-bench-command-new-app)
    - [1.2 Installing app to site](#12-installing-app-to-site)
    - [1.3 Pastikan app sudah terinstall di site](#13-pastikan-app-sudah-terinstall-di-site)
  - [2.0 Membuat DocType](#20-membuat-doctype)
    - [2.1 Masuk ke dalam frappe ui](#21-masuk-ke-dalam-frappe-ui)
    - [2.2 Masuk ke dalam Page Build](#22-masuk-ke-dalam-page-build)
    - [2.3 Click shortcut DocType](#23-click-shortcut-doctype)
    - [2.4 Click add DocType](#24-click-add-doctype)
    - [2.5 Add new DocType](#25-add-new-doctype)
    - [2.6 Setup Table](#26-setup-table)
    - [2.7 Menambahkan Role ke Doctype](#27-menambahkan-role-ke-doctype)
  - [3.0 Membuka VS-Code ke dalam apps](#30-membuka-vs-code-ke-dalam-apps)
    - [3.1 Masuk ke directory `frappe-bench` atau _init name_ kamu, setelah itu buka dir `apps`, dan buka dir app kamu](#31-masuk-ke-directory-frappe-bench-atau-init-name-kamu-setelah-itu-buka-dir-apps-dan-buka-dir-app-kamu)
    - [3.2 Membuka VS-Code](#32-membuka-vs-code)
  - [4.0 Membuat file api](#40-membuat-file-api)
  - [5.0 CRUD Dasar](#50-crud-dasar)
    - [5.1 Test API](#51-test-api)
    - [5.2 Read](#52-read)
    - [5.3 Create](#53-create)
    - [5.4 Update](#54-update)
    - [5.5 Delete](#55-delete)
    - [5.6 Referensi](#56-referensi)
  - [6.0 Final](#60-final)
    - [6.1 Final Directory structure](#61-final-directory-structure)
    - [6.2 Final Example Postman](#62-final-example-postman)

## 1.0 Membuat App baru

### 1.1 Bench Command new-app

```bash
bench new-app nama_app # tidak boleh ada spasi
```

ini yang akan di minta oleh `bench`

```txt
App Title [Nama App]: Nama App
App Description: Deskripsi app
App Publisher: nyuuk
App Email: nyuuk@email.com
App License (agpl-3.0, apache-2.0, bsd-2-clause, bsd-3-clause, bsl-1.0, cc0-1.0, epl-2.0, gpl-2.0, gpl-3.0, lgpl-2.1, mit, mpl-2.0, unlicense) [mit]:
Create GitHub Workflow action for unittests [y/N]:
'test_app' created at /workspace/frappe-bench/apps/test_app
```

| Name                          | Keterangan                                                                                |
| ----------------------------- | ----------------------------------------------------------------------------------------- |
| Title                         | Isi nama app kamu yang akan di Publish, atau yang akan tampil nanti di Dashboard UI about |
| Description                   | Deskripsi App                                                                             |
| Publisher                     | Nama Publisher app                                                                        |
| License                       | skip (enter) dengan default menggunakan MIT License                                       |
| Workflow action for unittests | No                                                                                        |
| Branch Name                   | by default it's develop, change it if yout want                                           |

---

### 1.2 Installing app to site

```bash
bench --site your_site.local install-app nama_app
```

ganti `your_site.local` dengan _site_ mu, dan `nama_app` dengan nama app yang tadi sudah di create. jawaban nya akan seperti ini

```txt
Installing nama_app...
Updating Dashboard for nama_app
```

### 1.3 Pastikan app sudah terinstall di site

Masuk ke UI/Dashboard Frappe, Click _Help_-> _About_.

> Di sini saya membuat app dengan title _Tutorial App_ dengan branch _dev_

![image](https://github.com/Akiyaaaaaa/frappe/assets/76798963/6f13de67-95c5-428a-9f4c-f790b398da8e)

Done

## 2.0 Membuat DocType

### 2.1 Masuk ke dalam frappe ui

Biasanya URL nya adalah: `http://site_kamu.local:8000` [http://site_kamu.local:8000](http://site_kamu.local:8000)

### 2.2 Masuk ke dalam Page Build

![image](https://github.com/Akiyaaaaaa/frappe/assets/76798963/ead1fb19-d2b6-4be8-b15a-f43821ea2c37)

### 2.3 Click shortcut DocType

![image](https://github.com/Akiyaaaaaa/frappe/assets/76798963/ae59597d-e7cf-4dd6-ab23-0c9d3c0908d3)

### 2.4 Click add DocType

![image](https://github.com/Akiyaaaaaa/frappe/assets/76798963/59c816f0-e803-4112-8817-b628ffe94a65)

### 2.5 Add new DocType

![image](https://github.com/Akiyaaaaaa/frappe/assets/76798963/89cb531c-37ec-423f-8993-3ccfec74c0c6)

| Name         | Keterangan                                                                                                                       |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------- |
| Doctype Name | Di isi sembarang sesuai dengan nama yang di inginkan dari doctype tersebut, doctype ini sama dengan tabel jika di dalam database |
| Module       | Title dari app kalian                                                                                                            |

Jika sudah click Create & Continue.

### 2.6 Setup Table

![1710890016232](image/Build-Custom-Rest-HTTP-API/1710890016232.png)

**Add a new section > Add field > Data**

![1710890224623](image/Build-Custom-Rest-HTTP-API/1710890224623.png)

**Save**

### 2.7 Menambahkan Role ke Doctype

![1710890467421](image/Build-Custom-Rest-HTTP-API/1710890467421.png)

**Permission Rules > Add Row**

![1710890503608](image/Build-Custom-Rest-HTTP-API/1710890503608.png)

![1710890535525](image/Build-Custom-Rest-HTTP-API/1710890535525.png)

**Save**

## 3.0 Membuka VS-Code ke dalam apps

### 3.1 Masuk ke directory `frappe-bench` atau _init name_ kamu, setelah itu buka dir `apps`, dan buka dir app kamu

```bash
cd frappe-bench/apps/tutorial_app/
```

### 3.2 Membuka VS-Code

```bash
code .
```

![image](https://github.com/Akiyaaaaaa/frappe/assets/76798963/8bf45da4-53c2-45fa-bf36-3c3bced5ac0b)

**Done**

## 4.0 Membuat file api

Dalam Structure default frappe app

```bash
/workspace/frappe-bench/apps/tutorial_app/
├── license.txt
├── pyproject.toml
├── README.md
└── tutorial_app
    ├── config
    │   └── __init__.py
    ├── hooks.py
    ├── __init__.py
    ├── modules.txt
    ├── patches.txt
    ├── public
    │   ├── css
    │   └── js
    ├── __pycache__
    │   ├── hooks.cpython-311.pyc
    │   └── __init__.cpython-311.pyc
    ├── templates
    │   ├── includes
    │   ├── __init__.py
    │   └── pages
    │       └── __init__.py
    ├── tutorial_app
    │   ├── __init__.py
    │   └── __pycache__
    │       └── __init__.cpython-311.pyc
    └── www
```

masuk ke dalam folder `tutorial_app`, lalu create new folder `api`. setelah nya nanti kita akan membuat method method api di dalam folder tersebut

> `tutorial_app` ini akan menyesuaikan dengan nama app yang di create

## 5.0 CRUD Dasar

Setelah membuat folder `api` sebelumnya, sekarang kita akan masuk ke materi inti yaitu CRUD Dasar.

Sebelum lanjut CRUD, alangkah baiknya kita men testing terlebih dahulu

### 5.1 Test API

buat file baru di folder `api` dengan nama `test.py`
lalu isikan seperti ini

```python
import frappe

@frappe.whitelist( allow_guest=True,methods=['GET'])
def hello():
    frappe.response['message'] = "Hello World"
    return
```

`import frappe` : mengimport module frappe

`@frappe.whitelist( allow_guest=True,methods=['GET'])` : whitelist guest, dengan method GET

`def hello():` : mendefinisikan function hello

`frappe.response['message'] = "Hello World"` : mengganti response message dengan Hello World

`return` : function sudah selesai

Mari kita test di postman dengan endpoint `/api/method/tutorial_app.api.test.hello` dan method GET:
![image](https://github.com/Akiyaaaaaa/frappe/assets/76798963/8f4f10e5-01d8-4c0b-a36f-0f85b6a164ee)
![image](https://github.com/Akiyaaaaaa/frappe/assets/76798963/e757b955-378b-444f-9f4c-60fd6b8244c0)

jika sudah dapat response dari API yang memberikan nilai JSON

```json
{
    "message": "Hello World"
}
```

maka kita bisa lanjut ke tahap selanjut nya, yaitu **READ**

### 5.2 Read

Buat dahulu file `read.py` di dalam folder api tersebut. lalu isi kan code seperti ini

```python
import frappe


@frappe.whitelist( allow_guest=True,methods=['GET'] )
def querryParam():
    request = frappe.form_dict
    data = request.get("data")
    frappe.response['message'] = data
    return


@frappe.whitelist( allow_guest=True,methods=['GET'] )
def toDoctype():
	request = frappe.form_dict
	namaDoctype = request.get("nama_doctype")
	data = frappe.get_all(namaDoctype)
	frappe.response['message'] = "OK!"
	frappe.response['data'] = data
	return

@frappe.whitelist( allow_guest=True,methods=['GET'] )
def getData():
    data = frappe.get_all("Tutorial API")
    frappe.response['data'] = data
    frappe.response['message'] = "OK!"
    return

```

### 5.3 Create

> Filename: create.py

```python
import frappe

@frappe.whitelist( allow_guest=True, methods=['POST'] )
def create(nama):
    new_data = frappe.new_doc("Tutorial API")
    new_data.nama = nama
    try:
            new_data.insert()
            frappe.response['message'] = "OK!"
            frappe.response['data'] = new_data
            return
    except:
           frappe.response['message'] = "Failed to insert data"
           return

```

### 5.4 Update

> Filename: update.py

```python
import frappe

@frappe.whitelist( allow_guest=True, methods=['PUT'] )
def update(id):
    request = frappe.form_dict
    nama = request.get("nama")
    id = request.get("id")
    try:
        if nama != "":
            frappe.db.set_value("Tutorial API", id, "nama", nama)
            new_data = frappe.get_doc("Tutorial API", id)
            frappe.response['message'] = "OK!"
            frappe.response['data'] = new_data
            return
        else:
            frappe.response['message'] = "Failure"
            frappe.response['data'] = "Name is empty"
            return
    except:
           frappe.response['message'] = "Failed to update data"
           return


```

### 5.5 Delete

> Filename: delete.py

```python
import frappe


@frappe.whitelist( allow_guest=True, methods=['DELETE'] )
def delete(id):
	try:
		frappe.db.delete("Tutorial API", {"name": id})
		frappe.response['message'] = "OK!"
		return
	except:
		frappe.response['message'] = "Failed to delete data"
		return
```

### 5.6 Referensi

[Frappe Docukemntasi - Database Api](https://frappeframework.com/docs/user/en/api/database)

## 6.0 Final

### 6.1 Final Directory structure

```bash
/workspace/frappe-bench/apps/tutorial_app/
├── license.txt
├── pyproject.toml
├── README.md
└── tutorial_app
    ├── api
    │   ├── create.py
    │   ├── delete.py
    │   ├── __pycache__
    │   │   ├── create.cpython-311.pyc
    │   │   ├── delete.cpython-311.pyc
    │   │   ├── read.cpython-311.pyc
    │   │   ├── test.cpython-311.pyc
    │   │   └── update.cpython-311.pyc
    │   ├── read.py
    │   ├── test.py
    │   └── update.py
    ├── config
    │   └── __init__.py
    ├── hooks.py
    ├── __init__.py
    ├── modules.txt
    ├── patches.txt
    ├── public
    │   ├── css
    │   └── js
    ├── __pycache__
    │   ├── hooks.cpython-311.pyc
    │   └── __init__.cpython-311.pyc
    ├── templates
    │   ├── includes
    │   ├── __init__.py
    │   └── pages
    │       └── __init__.py
    ├── tutorial_app
    │   ├── __init__.py
    │   └── __pycache__
    │       └── __init__.cpython-311.pyc
    └── www
```

### 6.2 Final Example Postman

[Nyuuk - Frappe Tutorial](https://documenter.getpostman.com/view/27727363/2sA358cQem#e9b958a6-f7a6-4d65-8756-cf313f94fbbd)
