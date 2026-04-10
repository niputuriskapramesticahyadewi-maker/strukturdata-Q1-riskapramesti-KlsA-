# strukturdata-Q1-riskapramesti-KlsA


### 1. Karakteristik Memori dan Akses Data

Array bisa mengakses data dengan sangat cepat, yaitu O(1), karena data disimpan secara berurutan (kontinu) di memori. Jadi setiap elemen punya posisi indeks, dan komputer bisa langsung menghitung lokasi data tanpa harus mencari satu per satu.

Berbeda dengan Singly Linked List, datanya tidak disimpan berurutan di memori. Setiap elemen (node) hanya menyimpan data dan alamat ke elemen berikutnya. Jadi kalau mau ambil data di posisi tertentu, harus mulai dari awal lalu jalan satu per satu sampai ketemu. Itu sebabnya waktunya jadi O(n).

---

### 2. Analisis Efisiensi Operasi Manipulasi


Linked List lebih unggul dibanding Array kalau sering melakukan penambahan (insert) atau penghapusan (delete) data, terutama di tengah.

Kalau di Array, setiap kali insert atau delete, elemen lain harus digeser supaya tetap rapi. Ini butuh waktu lama, yaitu O(n).

Sedangkan di Linked List, kita tidak perlu menggeser data. Cukup ubah pointer saja. Jadi prosesnya bisa lebih cepat, bahkan bisa O(1) kalau posisi datanya sudah diketahui.

---

### 3. Konsep Doubly Linked List

Doubly Linked List adalah Linked List yang setiap node-nya punya tiga bagian:

* pointer ke node sebelumnya (prev)
* data
* pointer ke node berikutnya (next)

Karena ada pointer tambahan (prev), kita bisa bergerak maju dan mundur dalam list. Ini lebih fleksibel dibanding Singly Linked List yang hanya bisa satu arah.

Tapi kekurangannya, penggunaan memori jadi lebih besar karena menyimpan dua pointer sekaligus.

---

### 4. Mekanisme Circular Linked List

Circular Linked List itu hampir sama seperti Linked List biasa, tapi bedanya node terakhir tidak menunjuk ke NULL, melainkan kembali ke node pertama.

Jadi bentuknya seperti lingkaran dan bisa diputar terus tanpa berhenti.

Contoh penggunaannya adalah pada sistem Round Robin, misalnya dalam pembagian waktu CPU. Setiap proses dijalankan secara bergiliran, dan setelah yang terakhir selesai, kembali lagi ke yang pertama.

---

### 5. Array Dinamis di Python

Di Python, list itu sebenarnya adalah Dynamic Array, artinya ukurannya bisa bertambah otomatis.

Kalau kita menambahkan data (append) dan kapasitasnya sudah penuh, Python akan:

1. Membuat array baru yang lebih besar
2. Menyalin semua data lama ke tempat baru
3. Menambahkan data baru

Memang proses ini butuh waktu O(n), tapi tidak terjadi setiap saat. Jadi secara keseluruhan, append tetap dianggap cepat (O(1)).

---

### Kesimpulan

Array lebih cepat untuk akses data karena langsung pakai indeks. Linked List lebih fleksibel untuk tambah dan hapus data. Doubly Linked List lebih mudah digunakan karena bisa dua arah, tapi lebih boros memori. Circular Linked List cocok untuk sistem yang berulang. Sedangkan Python list itu pintar karena bisa menyesuaikan ukuran secara otomatis.

