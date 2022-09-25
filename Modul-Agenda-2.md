## MEMBUAT TREE VIEW COURSE
Tampilan **list view Course** boleh kita modif supaya muncul semua field yang ada di **class Course**.
Caranya, bikin file baru dibawah **addons academic**, kasi nama `course.xml`. Disini nanti kita akan simpan semua definisi yang berkaitan dengan view Course. Salah satunya tampilan list view yang mau kita modif.
Isinya adalah..
![image](https://user-images.githubusercontent.com/114045608/192154622-710f1819-89b7-469e-a190-316896d02f9f.png)

Untuk memodif tampilan list view suatu object, di odoo kita perlu buat definisi tree view di XML terhadap object tersebut.
Contoh di atas kita bikin definisi tree view untuk object `academic.course`, yaitu dengan cara membuat record baru pada object `ir.ui.view` yang terdefinisi pada atribut model.
Atribut `id` sama seperti elemen record XML yang sebelumnya, merupakan referensi bagi elemen XML lainnya.
Record ini secara internal berkaitan dengan tampilan suatu object tergantung dari definisi arsitekturnya nanti.
Record ini perlu field berikut.
Field `name` adalah nama internal tree view ini.
Field `model` adalah nama object model yang mau didefinisikan tampilan list tree view nya.
Field `arch` menentukan bagaimana object ini ditampilkan, apakah secara tree, form, calendar, dan lain sebagainya.
Disini kita buat definisi arsitektur dalam **tree view**, caranya dengan membuat definisi tag tree di dalam tag 'field arch`.
Di dalam `tag tree`, kita tinggal panggil nama-nama field yang mau dimunculin di list tree view. Otomatis karena kita ngomongnya object course, berarti semua field yang ada di object tersebut bisa dimunculkan disini.
Contoh disini kita munculin `field name, description, dan responsible_id.`
Lanjut… Tambahkan `file course.xml pada file __manifest__.py.`
![image](https://user-images.githubusercontent.com/114045608/192154895-e7a3239a-2ff4-438b-be7d-6d5b18d1ecac.png)
Susunan file pada addons academic kita sejauh ini adalah seperti ini… ada tambahan file course.xml.

Lanjut…
Upgrade module, coba lihat tampilan list view Course yang baru…
okee… udah muncul field nya sesuai kemauan kita…
yang menarik disini, kolom Responsible udah langsung muncul nama user yang direlasikan ke Course.



