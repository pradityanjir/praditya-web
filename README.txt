KARYAKU — WEBSITE TANPA DATABASE

Cara menjalankan:
1. Ekstrak ZIP.
2. Jika memakai XAMPP, pindahkan folder ini ke C:\xampp\htdocs\
3. Jalankan Apache saja (MySQL tidak diperlukan).
4. Buka http://localhost/KaryaKu_Tanpa_Database/ atau buka index.html langsung.

Fitur: katalog TKR/DKV/TITL, pencarian, filter, keranjang, checkout demo, halaman admin CRUD produk, daftar pesanan demo.

Menambah foto:
- Admin > Tambah Produk > isi URL gambar langsung.
- Atau taruh foto dalam assets/img/produk/ (buat foldernya jika belum ada), lalu masukkan path assets/img/produk/foto.jpg ke kolom URL gambar.

PENTING: data menggunakan localStorage browser. Tidak ada database, login sungguhan, pembayaran otomatis, atau sinkronisasi antarperangkat. Cocok untuk demo lokal/prototipe, bukan transaksi produksi.