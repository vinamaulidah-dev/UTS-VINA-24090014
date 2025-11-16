# UTS Pemrograman Web

Nama: Vina Maulidah
NIM: 24090014

# Link Project

- Repository GitHub: [https://github.com/vinamaulidah-dev/UTS-VINA-24090014.git]
- GitHub Pages: —

# Deskripsi Singkat

Project ini dibuat sebagai tugas UTS mata kuliah Pemrograman Web.
Aplikasi yang dikembangkan merupakan aplikasi sederhana dengan tiga halaman utama: Login, Dashboard, dan Products.
Seluruh fitur berjalan di sisi frontend menggunakan JavaScript, tanpa dukungan backend maupun database (hanya simulasi).



# 1. Halaman Login (index.html)

Halaman awal yang digunakan pengguna untuk mengakses aplikasi.

Form login terdiri dari:

- Input email
- Input password (diisi dengan NIM, sesuai instruksi tugas uts pdf)

Fungsi utama halaman ini:

- Memvalidasi apakah kedua input (email dan password) sudah terisi.
- Jika salah satu atau keduanya kosong → muncul pesan error, misalnya:
  "Email dan password tidak boleh kosong."
- Jika kedua input sudah diisi dengan benar → muncul notifikasi “Login berhasil” dan pengguna otomatis diarahkan ke "dashboard.html."



# 2. Halaman Dashboard (ashboard.html)

Setelah proses login berhasil, pengguna akan masuk ke halaman Dashboard.

Pada halaman ini ditampilkan tiga ringkasan utama:

- Total Produk
- Total Penjualan
- Total Revenue

Nilai-nilai tersebut diambil dari data dummy yang telah didefinisikan di dalam file "script.js".

Di bagian bawah terdapat tombol “Lihat Data Produk” yang akan mengarahkan pengguna ke halaman daftar produk ("products.html").



# 3. Halaman Products (products.html)

Halaman ini menampilkan tabel berisi daftar produk.

Data produk bersumber dari array dummy di JavaScript, contohnya:

- Kopi Gayo
- Teh Hitam
- Coklat Aceh
- dan produk lain yang didefinisikan di "script.js"

Setiap baris produk memiliki dua aksi:

- Edit → menampilkan "alert" yang berisi nama produk yang dipilih untuk diedit.
- Delete → memunculkan kotak konfirmasi.
  Jika pengguna menekan OK/Setuju, baris produk tersebut akan dihapus dari tabel (penghapusan hanya terjadi pada tampilan/DOM, bukan database).



Nama Repository:UTS-VINA-24090014
