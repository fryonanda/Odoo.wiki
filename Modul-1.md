## PEMBUKAAN 
Buku ini menceritakan bagaimana mulai membuat addons untuk odoo 15 secara lengkap. 
Pembahasan dimulai dari membuat folder, membuat file identifikasi addon, membuat class, membuat view XML, inherit class, inherit view, advanced view, workflow, security, wizard, dashboard dan report, bahasa, sampai dengan web services

## CONTOH SOAL APLIKASI : ACADEMIC INFORMATION SYSTEM
Contoh soal yang kita jadikan bahan praktek adalah system informasi Akademik. Terdiri dari data Course yang punya banyak Session. Setiap Session dihadiri oleh banyak peserta (Attendee).
Course ada penganggungjawabnya, yang kita link ke User odoo. Setiap Session ada instrukturnya yang link ke Partner odoo.
Setiap Attendee dihadiri oleh peserta yang juga di-link Partner odoo.
Partner yang udah jadi Instrktur pada suatu Session nggak boleh lagi jadi Attendee pada Session itu

## DESAIN ERD
Berikut gambar entity relationsip diagram sesuai spesifikasi yang udah dibahas diatas…
![image](https://user-images.githubusercontent.com/114045608/191461384-cfa708ca-5598-4b85-85c5-05bdf3a7a533.png)

### 2.1 COURSE
Berikut ini detail field table Course. Setiap Course ada penanggungjawabnya (responsible) yang link ke table User odoo.
![image](https://user-images.githubusercontent.com/114045608/191461694-ace7db03-7fef-4de1-aa8f-b3d4f245fbf0.png)

### 2.2 SESSION
Berikut ini detail field table Session, table yang mencatat Session yang dimiliki oleh suatu Course.
Setiap Session ada Instructor-nya yang link ke table Partner odoo.
![image](https://user-images.githubusercontent.com/114045608/191462016-ad3e36f6-17c3-4ce0-8a2b-8047579d29a6.png)
![image](https://user-images.githubusercontent.com/114045608/191462140-39824771-d433-4af5-b7db-df202ad00cf2.png)

### 2.3 ATTENDEE
Berikut ini detail field table Attendee, table yang mencatat siapa- siapa aja Partner OperERP yang menghadiri suatu Session
![image](https://user-images.githubusercontent.com/114045608/191462536-60bf9404-b0c1-447c-a859-fe4441385bff.png)
![image](https://user-images.githubusercontent.com/114045608/191462656-60882e19-6f50-4a18-a62b-13aff2a16d8a.png)

### 2.4 INSTRUCTOR PARTNER
Instructor diturunkan dari table Partner, jadi memiliki semua field yang ada di Partner, dengan tambahan field berikut ini…
![image](https://user-images.githubusercontent.com/114045608/191462829-e10faa63-2b97-4584-932a-44478b310832.png)

## 3 PERSIAPAN
### 3.1 INSTALL DATABASE
Install database odoo baru. Dari halaman login odoo klik link [Manage Database](localhost:8069/web/database/manager). Jika belum ada database, maka langsung masuk ke halaman Manage Database.
![image](https://user-images.githubusercontent.com/114045608/191464114-52971b2e-dca8-446a-8d9f-093d76dceca9.png)

Buat database dengan nama yang dikehendaki misalnya academic.

### 3.2 ACTIVATE DEVELOPER MODE
Login ke database yang baru dibuat, activate Developer Mode melalui menu Settings agar muncul semua fitur teknikal Odoo
![image](https://user-images.githubusercontent.com/114045608/191472950-576da714-db6f-4aed-a548-328852d09937.png)

### 3.3 START SERVER DAN UPDATE MODULE Selama
Selama development kita akan menjalankan odoo server secara manual melalui terminal Linux atau command prompt Windows.
Disini kita perlu tentukan file konfigurasi yang akan digunakan melalui argument -c, supaya kita bisa atur konfigurasi waktu development lebih flexible dan cepat.

`./odoo-server -c odoo-server.conf`

## 4 STRUKTUR ADDONS
### 4.1 STRUKTUR FILE
Addons odoo tersimpan dalam satu folder yang berada di folder addons server odoo.
Addons terdiri dari komponen-komponen :
**Business Object:** berupa class Python yang merupakan turunan dari models.Model, class bawaan odoo/OpenObject.
**Data:** bisa berupa file XML atau CSV yang berisi meta-data (view dan workflow), konfigurasi parameter module, atau data demo.
**Wizard:** kotak dialog yang berguna untuk memudahkan user dalam menginput data.
**Report:** bisa berupa QWEB template, yaitu untuk menampilan report dari semua data untuk ditampilkan dalam HTML atau PDF.
Setiap

Setiap addons modul harus punya file `__manifest__.py` dan `__init__.py`. kalo nggak, folder tersebut nggak dianggap sebagai modul oleh odoo.

### 4.1.1 FILE __MANIFEST__.PY
Adalah tempat untuk kita mendefinisikan segala informasi tentang modul addons, seperti nama, keterangan, daftar modul odoo lain yang harus ada, referensi ke file XML atau CSV yang diperlukan oleh module. Data itu dituliskan dalam satu dictionary Python

### 4.1.2 FILE __INIT__.PY
Adalah file Python module descriptor berisi semua file Python yang diperlukan dan termasuk dalam satu paket addon module.

### 4.2 PENEMPATAN FOLDER
By default, modul addon harus ditempatkan dibawah folder addons di struktur directory odoo, misalnya kalo odoo kita diinstall di folder ../odoo 15/
`odoo-15/odoo/addons`
Tapi sebetulnya addons yang kita buat boleh aja disimpan di sembarang folder asalkan folder itu di-set sebagai folder addons yang perlu dicari oleh odoo saat di jalankan.
Caranya adalah dengan nambahin addons_path pada file konfigurasi odoo, yaitu `odoo.conf.`
`addons_path = odoo\addons\,D:\addons\`

Artinya kita minta odoo untuk nyari addons di folder bawaannya yaitu odoo\addons dan juga folder kita yaitu D:\addons

## 5 MEMBUAT ADDONS ACADEMIC
Kita asumsikan bikin folder addonsnya di lokasi addons standard odoo, yaitu odoo\addons.




