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

### 3.3 START SERVER DAN UPDATE MODULE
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

### 5.1 BIKIN FOLDER
Bikin new folder dibawah situ, kasi nama `academic`

### 5.2 BIKIN FILE __OPENERP__.PY
Bikin file dengan nama `__openerp__.py`
Isinya seperti ini:
![image](https://user-images.githubusercontent.com/114045608/191676649-2e9abde2-fc28-432c-854d-50657d1e99af.png)

Bagian manifest yang tersedia adalah:

**name (str, required)**
nama modul yang dapat dibaca.
Contoh : "name : "Sistem Akademik",

**version (str)**
versi modul ini, harus mengikuti aturan versi semantik
Contoh : "version : "1.0.0",

**description (str)**
deskripsi tambahan untuk modul, di reStructuredText

**author (str)**
nama penulis modul

**website (str)**
URL situs web untuk penulis modul

**license (str, defaults: LGPL-3)**
lisensi distribusi untuk modul. Nilai yang mungkin:
GPL-2
GPL-2 atau versi yang lebih baru
GPL-3
GPL-3 atau versi yang lebih baru
AGPL-3
LGPL-3
Lisensi lain yang disetujui OSI
OEEL-1 (Odoo Enterprise Edition License v1.0)
OPL-1 (Odoo Proprietary License v1.0)
Other proprietary

**category (str, default: Uncategorized)**
Meskipun disarankan menggunakan kategori yang ada, bidangnya berbentuk bebas dan kategori yang tidak dikenal dibuat saat itu juga. Hirarki kategori dapat dibuat menggunakan pemisah / mis. Foo / Bar akan membuat kategori Foo, kategori Bar sebagai kategori anak dari Foo, dan akan mengatur Bar sebagai kategori modul.

**depends (list(str))**
Modul Odoo yang harus dimuat sebelum modul ini, baik karena modul ini menggunakan fitur yang mereka buat atau karena mengubah sumber daya yang mereka tentukan.
Ketika sebuah modul diinstal, semua dependensinya diinstal sebelumnya. Demikian juga dependensi dimuat sebelum modul dimuat.

**Catatan**
_"Base" modul selalu dipasang di instance Odoo apa pun. Tetapi Anda masih perlu menentukannya sebagai ketergantungan untuk memastikan modul Anda diperbarui ketika "base" diperbarui._

**data (list(str))**
Daftar file data yang harus selalu diinstal atau diperbarui dengan modul. Daftar jalur dari direktori root modul

**demo (list(str))**
Daftar file data yang hanya diinstal atau diperbarui dalam mode demonstrasi

**auto_install (bool or list(str), default: False)**
Jika `True`, modul ini secara otomatis akan diinstal jika semua dependensinya diinstal.
Ini umumnya digunakan untuk "link modules" yang mengimplementasikan integrasi sinergis antara dua modul independen.
Misalnya `sale_crm` bergantung pada `sale` dan `crm` dan disetel ke auto_install. Saat penjualan dan CRM dipasang, secara otomatis menambahkan campaigns tracking CRM ke pesanan penjualan tanpa penjualan atau CRM saling mengetahui satu sama lain.
Jika itu adalah daftar, itu harus berisi subset dari dependensi. Modul ini akan diinstal secara otomatis segera setelah semua dependensi dalam subset diinstal. Dependensi yang tersisa akan diinstal secara otomatis juga. Jika daftar kosong, modul ini akan selalu diinstal secara otomatis terlepas dari dependensinya dan ini juga akan diinstal.

**external_dependencies (dict(key=list(str)))**
Kamus yang berisi python dan/atau dependensi biner.
Untuk dependensi python, kunci python harus ditentukan untuk kamus ini dan daftar modul python yang akan diimpor harus ditetapkan ke kamus ini.
Untuk dependensi biner, kunci bin harus ditentukan untuk kamus ini dan daftar nama biner yang dapat dieksekusi harus diberikan padanya.
Modul tidak akan diinstal jika modul python tidak diinstal di mesin host atau executable biner tidak ditemukan dalam variabel lingkungan PATH mesin host.

**application (bool, default: False)**
Apakah modul harus dianggap sebagai aplikasi yang lengkap (True) atau hanya modul teknis (False) yang menyediakan beberapa fungsionalitas tambahan untuk modul aplikasi yang ada.

**assets (dict)**
Definisi tentang bagaimana semua file statis dimuat dalam berbagai kumpulan asset. Lihat halaman aset untuk detail selengkapnya tentang cara mendeskripsikan bundel.

**installable (bool default: True)**
Apakah pengguna harus dapat menginstal modul dari UI Web atau tidak.

**maintainer (str)**
Orang atau badan yang bertanggung jawab atas pemeliharaan modul ini, secara default diasumsikan bahwa penulis adalah pengelola.

**{pre_init, post_init, uninstall}_hook (str)**
Kait untuk pemasangan/pencopotan pemasangan modul, nilainya harus berupa string yang mewakili nama fungsi yang ditentukan di dalam modul `__init__.py`.
`pre_init_hook` mengambil kursor sebagai satu-satunya argumen, fungsi ini dijalankan sebelum instalasi modul.
`post_init_hook` mengambil kursor dan registri sebagai argumennya, fungsi ini dijalankan tepat setelah instalasi modul.
`uninstall_hook` mengambil kursor dan registri sebagai argumennya, fungsi ini dijalankan setelah penghapusan instalasi modul.
Kait ini hanya boleh digunakan saat penyiapan/pembersihan yang diperlukan untuk modul ini sangat sulit atau tidak mungkin dilakukan melalui api.

**active (bool)**
Tidak digunakan lagi. Digantikan oleh auto_install.

5.3 Membuat FILE __INIT__.PY
Isinya sekarang masih kosong, karena kita belum punya file Python yang mau diimport, yang penting ada dulu filenya.
Struktur folder addons kita harus seperti ini
![image](https://user-images.githubusercontent.com/114045608/191677960-c9c0f338-9085-444c-a7dd-0af237ce75ff.png)

Supaya odoo kenal modul yang baru kita bikin diatas, harus klik menu **Settings > Apps > Update Apps List**

![image](https://user-images.githubusercontent.com/114045608/191678195-e52ea338-afde-4ca9-a70e-465b84a23e1f.png)

Kalau proses pencarian modul baru udah selesai, maka modul yang baru kita buat akan terdaftar waktu kita klik menu **Settings > Apps > Apps**. Cari nama module yaitu `Sistem Informasi Akademik`, hilangkan filter **Installed** jika perlu.
![image](https://user-images.githubusercontent.com/114045608/191681577-84666d53-9805-4b8c-b670-26e785a67a2d.png)

### 5.4 RELOAD ODOO
Selama development addons kita perlu restart odoo supaya dia ngeload ulang perubahan pada modul yang baru dilakukan. Sebetulnya ada fasilitas Upgrade module di odoo tapi nggak bisa dilakukan sepenuhnya untuk update modul.
`Jika ada perubahan di file PY maka perlu restart Odoo. `
`Jika hanya perubahan di file XML, cukup klik Upgrade module.`

### 5.4.1 LINUX
Di linux gunakan command ini di dalam folder instalasi odoo untuk meng-update modul kita.
`./odoo-server -c odoo-server.conf --update=academic`

Pastikan juga kalo odoo udah diinstall secara service, servicenya dimatikan dulu supaya nggak bentrok.

### 5.4.2 WINDOWS
Development addon module lebih baik dilakukan di Linux, tapi memang bisa juga di Windows.
Untuk meng-update addon module, gunakan juga command -- update melalui Command Prompt seperti di Linux…

`cd C:\program files\odoo\server\odoo odoo-server.exe -c odoo-server.conf --update academic`

Untuk di Windows, pastikan odoo di Windows Service sudah di stop, karena kalo nggak distop bisa menyebabkan dua service odoo jalan, yaitu yang di service dan yang di jalankan manual dari Command Prompt untuk development.

## 6 BIKIN MENU DAN ACTIONWINDOW
Langkah pertama setelah membuat folder addons academic dan file __manifest__.py dan __init__.py adalah membuat menu aplikasi dan halaman yang muncul ketika menu itu diklik.

### 6.1 BIKIN MENU
Menu aplikasi yang mau dibuat terdiri dari menu utama dan sub menu. Menu utama ditempatkan di manu bar paling atas odoo, dan kalo di klik muncul sub menu di bawahnya.
Susunan menu yang hendak kita rancang kira-kira seperti ini…
![image](https://user-images.githubusercontent.com/114045608/191907032-d4d28887-4bbd-4a2d-96d7-82f36c528e94.png)
Bikin file menu.xml didalam folder academic. dengan isi berikut:
![image](https://user-images.githubusercontent.com/114045608/191907236-11daafd2-fa58-49cc-b18d-b5c315ed6517.png)

Setiap file XML di odoo berada didalam tag `<odoo>` dan `<data>`. Lalu di setiap `<data>` boleh dimasukkan macam-macam tag yang tujuannya untuk meng-insert data ke table internal dan semua table lain yang ada di odoo.
Dalam hal ini kita meng-insert tag `<menuitem>` yang gunanya untuk menampilkan menu di odoo
Tag `<menuitem>` punya banyak attribute, diantaranya..
* Attribute `id `adalah referensi untuk setiap record menuitem yang nantinya bisa dipakai sebagai referensi buat menu yang lain.
* Attribute `name` gunanya untuk nampilin label menu.
* Attribute `action` gunanya untuk nentuin apa nama action window (semacam halaman) yang akan ditampilkan ketika menu ini diklik.
* Attribute `sequence` gunanya untuk nentuin urutan munculnya menu ini diantara menu lain yang setingkat.
* Attribute `parent` gunanya untuk nentuin induk dari menu ini. Isinya adalah attribute `id` dari menu induk tersebut. Contohnya menu Course, Session, dan Attendee induknya Academic. Sementara menu Academic sendiri induknya adalah menu Adacemic yang ada di top menu.
Jadi sesuai rancangan dan XML yang baru dibuat, kira-kira gini nih mapping nya…
![image](https://user-images.githubusercontent.com/114045608/191907772-0effe670-52cd-4d57-a4a8-d55026b0e7f0.png)

### 6.2 MEMBUAT ACTION WINDOW
Next, kita perlu buat record action window untuk nangkep klik dari menu. Action window boleh kita ibaratkan kayak halaman web yang muncul waktu suatu link diklik.
Contohnya di XML tadi, waktu kita klik menu `Course`, action diarahin ke `action_course_list`. Berarti kita perlu bikin action window dengan id `action_course_list`.
Penentuan id di odoo boleh bebas asal representative dan nggak salah dalam me-referensikan dari elemen lain.
Saat suatu elemen XML direferensikan oleh elemen lain, syaratnya elemen yang direferensikan tersebut harus udah ada di atas yang me-referensikan.
Contohnya `action_course_list` di-refer dari menu `Course`, berarti sebelum menu item Course dibuat, harus udah ada dulu action window action_course_list. Artinya harus ditulis di bagian atas sebelum menu item.
Jadi edit lagi `menu.xml`, tambahi action window untuk masing- masing menu…
Ini action window untuk Course List…
![image](https://user-images.githubusercontent.com/114045608/191908389-66a80c8f-c790-44ee-957b-b00e9e5da0cb.png)
Jangan lupa, tambahan action window harus ditulis di atas deklarasi menu item yang udah kita buat sebelumnya.
Deklarasi action window menggunakan tag `<record>`. Tag ini gunanya untuk menginsert record langsung ke object (table) yang ditulis pada attribute `model`. Attribut lainnya yaitu `id` gunanya sebagai `id` kalau elemen ini mau di-refer oleh elemen XML lain, contohnya di-refer dari menu.
Waktu memakai elemen tag `<record>` untuk meng-insert record ke suatu object, didalamnya harus ditentukan nilai dari setiap field dari record yang akan diinsert.

Contohnya, waktu kita insert record ke object action window (nama lengkapnya `ir.actions.act_window`), field yang mandatory yang harus disertakan adalah `field name, res_model, dan view_mode`.

`* Field name` adalah nama dari action window yang mau diinsert.
* `Field res_model` adalah nama model (object/ table) yang dijadikan sumber data di halaman yang akan tampil. Ini adalah deklarasi model Python dan harus kita buat nanti.
* `Field view_mode` nentuin gimana data itu akan ditampilkan, apakah dalam list (tree) view, form, graph, calendar, dan lainnya… Field ini nantinya menentukan icon-icon apa aja yang muncul di list view Course untuk melihat data dalam list atau form view.
* `Field help `sih sifatnya nggak mandatory, tapi kalo diisi gunanya untuk munculin informasi ketika belum ada record di table sumber data (res_model).

Oh iya, di odoo istilah **object mewakili model class**, dan setiap model class langsung berhubungan dengan suatu table di database. Jadi misalnya kita buat object `Course` pada module addons academic, maka di database otomatis ter-create table dengan nama `academic_course`. Field-fieldnya menyesuaikan dengan model class yang kita buat nanti di Python.

### 6.3 UPDATE __MANIFEST__.PY
Setiap kali nambah suatu file XML, kita perlu cantumin file itu pada file `__manifest__.py` supaya waktu modul diinstall, file XML itu ikut diproses.
Taronya di key `data`, yang berupa list dari file-file XML yang mau disertakan, dipisahkan pake tanda koma kalo udah lebih dari satu file.
Seperti ini caranya…
![image](https://user-images.githubusercontent.com/114045608/191911349-75881a4a-ab83-40b3-a775-75d146d5e8bb.png)

Pada step ini modul belum bisa di update karena kita belum buat file class model yang dipanggil sebagai sumber data di action window di atas.
Lanjut ke bagian model class dulu setelah ini.

## 7 CLASS COURSE
Udah di bahas sebelumnya, action window perlu informasi dari mana sumber data waktu dia dipanggil oleh menu. Ini ditentukan di field `res_model`. Isinya adalah nama model class Python. Format penamaan class ini kita seragamnkan saja dengan `nama_addons.nama_class`, walaupun sebetulnya boleh bebas tapi untuk menghindari kebingunan ke depannya.
Nama addons adalah sama dengan nama folder addon module yang udah kita buat sebelumnya, yaitu academic.

7.1 MEMBUAT CLASS COURSE
Pertama-tama buat file baru dibawah folder addon academic. Kasi nama yang mewakili object yang ada di dalamnya, yaitu `course.py.`
Isi file ini adalah deklarasi `class course` dan semua atribut dan method yang ada pada class tersebut. Sesuai ERD dan spesifikasi table, berikut ini syntax deklarasi `class course` pada file `course.py`.
![image](https://user-images.githubusercontent.com/114045608/191912017-96e8a244-777b-4518-b8dc-b1417ff4210d.png)

Disini, `class course` buatan kita merupakan turunan dari class `models.Model` (bawaan odoo/OpenObject). Otomatis dia bakalan udah punya sifat (method dan properties) sama seperti induknya. Contohnya langsung connect ke table a`cademic_course`, bisa cari data, insert, update, delete, dan sebagainya.

Setiap class harus diset property `_name` dan `_columns` nya.
Property `_name` gunanya sebagai referensi bagi semua modul addons yang ada di odoo. Jadi kalo ada class atau XML lain yang perlu akses ke class ini, dia harus panggil dengan panggilan `academic.course`
Seperti yang udah dilakukan oleh action view `action_course_list` sebelumnya dimana dia perlu field `res_model`, dan disana kita isikan dengan nama class course, yaitu `academic.course`.

Property `_columns` gunanya untuk definisiin kolom class ini. Property ini bentuknya `Pythod dictionary`, dimana ada key `(nama kolom)` dan `value (jenis dan atribut kolom)`. Disini kita definisiin kolom `name, description, dan responsible_id`.

Untuk mudahnya, ibaratkan aja class Python ini langsung sebagai table database, karena nantinya setiap class pasti ada korelasinya dengan sebuah table di database, yang akan dibuat otomatis oleh odoo waktu kita install module addon ini.

Sesuai ERD, kolom name bertype `char` dengan panjang maximal 100, nggak boleh kosong alias `required=True`, dengan label di semua tampilan adalah `Name`.
Lalu ada kolom `description`, bertype `text` (lebih dari satu baris) dengan label di tampilan adalah `Description.`

Lalu ada kolom `responsible_id`. Ini typenya khusus yaitu many2one ke object lainnya yaitu `res.users`, label di tampilan adalah `Responsible`. Artiya, kolom ini punya relasi ke table lain, yaitu `res.users` (yaitu user yang bisa login di odoo) dan sifatnya many2one, artinya banyak course bisa dimiliki oleh satu user, alias satu user bisa punya banyak course. Ini sesuai dengan spesifikasi dan ERD aplikasi kita.

**Konvensi:** semua kolom berjenis relasi many2one kita buat dengan akhiran `_id`, supaya memudahkan kita dalam mengidentifikasi type kolom ini nantinya.
Kalo udah siap, panggil file `course.py` dari file` __init__.py`, supaya class kita diimport oleh odoo waktu dijalankan. Caranya gini
![image](https://user-images.githubusercontent.com/114045608/191913541-b7a85257-6133-4879-adc3-4dd3e5897acb.png)
Susunan file pada addons academic kita sejauh ini adalah seperti ini… ada tambahan `menu.xml` dan `course.xml`.
![image](https://user-images.githubusercontent.com/114045608/191913741-7d518e50-b671-4499-87e8-05bb82786d6d.png)

Mari test tampilan aplikasi kita… Restart odoo-server dan update modul addon academic
*Install module addons academic. 
*Cari modul dari **menu Apps > Apps**
*Klik Install.
*Lihat hasilnya di web browser… 
*klik menu Academic di top menu.
*Muncul list view dari course dimana belum ada data Course dan muncul tulisan help.
Klik tombol **Create**…

Untuk pada sesi ini silahkan untuk login sebagai superuser.
![image](https://user-images.githubusercontent.com/114045608/191914532-1df25708-23ba-4bb9-b6d3-edbbca4f764e.png)

