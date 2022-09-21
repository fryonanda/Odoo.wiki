## PEMBUKAAN 
Buku ini menceritakan bagaimana mulai membuat addons untuk odoo 10 secara lengkap. Pembahasan dimulai dari membuat folder, membuat file identifikasi addon, membuat class, membuat view XML, inherit class, inherit view, advanced view, workflow, security, wizard, dashboard dan report, bahasa, sampai dengan web services

## CONTOH SOAL APLIKASI : ACADEMIC INFORMATION SYSTEM
Contoh soal yang kita jadikan bahan praktek adalah system informasi Akademik. Terdiri dari data Course yang punya banyak Session. Setiap Session dihadiri oleh banyak peserta (Attendee).
Course ada penganggungjawabnya, yang kita link ke User odoo. Setiap Session ada instrukturnya yang link ke Partner odoo.
Setiap Attendee dihadiri oleh peserta yang juga di-link Partner odoo.
Partner yang udah jadi Instrktur pada suatu Session nggak boleh lagi jadi Attendee pada Session itu



