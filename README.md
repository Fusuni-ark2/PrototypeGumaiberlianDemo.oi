# TOKO GUMAI BERLIAN — Prototype Aplikasi Kasir

## 1. Tentang Prototype

**TOKO GUMAI BERLIAN** adalah prototype aplikasi manajemen toko dan kasir berbasis web. Prototype ini dibuat untuk memperlihatkan rancangan antarmuka (UI), alur penggunaan, dan simulasi fitur utama sebelum aplikasi backend PHP dan penyimpanan JSON digunakan pada lingkungan hosting.

Versi GitHub Pages merupakan **prototype frontend statis**. Halaman dijalankan menggunakan HTML, CSS, dan JavaScript di browser.

> **Penting:** Prototype ini hanya untuk demonstrasi. Jangan gunakan untuk transaksi toko sebenarnya, menyimpan data pelanggan, atau memasukkan password yang digunakan pada akun asli.

## 2. Tujuan Prototype

Prototype ini digunakan untuk:

- Memperlihatkan tampilan aplikasi kepada dosen, pemilik toko, atau calon pengguna.
- Mencoba alur kerja Admin/Kasir dan Owner.
- Mendapatkan masukan mengenai tata letak, navigasi, dan kemudahan penggunaan.
- Menguji simulasi produk, stok, transaksi, dan laporan di browser.
- Menjadi bahan evaluasi sebelum integrasi dengan backend.

## 3. Teknologi

| Teknologi | Kegunaan |
|---|---|
| HTML | Struktur halaman aplikasi |
| CSS | Tata letak, warna, dan tampilan responsif |
| JavaScript | Interaksi dan simulasi fitur |
| LocalStorage | Menyimpan data demo di browser |
| GitHub Pages | Mempublikasikan prototype secara gratis |

Versi ini tidak menjalankan PHP, PHP Session, API server, atau file JSON di hosting.

## 4. Peran Pengguna

Prototype menyediakan dua jenis peran:

### Owner
Digunakan untuk mencoba tampilan dan alur pengelolaan toko secara menyeluruh, termasuk bagian pengelolaan Admin apabila tersedia pada prototype.

### Admin
Digunakan untuk mencoba aktivitas operasional toko, terutama proses kasir dan pengelolaan data operasional yang tersedia.

## 5. Akun Demo

Gunakan akun berikut untuk mencoba prototype:

| Peran | Username | Password |
|---|---|---|
| Owner | `owner` | `demo1234` |
| Admin 01 | `admin01` | `demo1234` |
| Admin 02 | `admin02` | `demo1234` |

Akun tersebut hanya akun demonstrasi. Kredensial ini ditanam pada JavaScript yang dapat dilihat oleh pengunjung website, sehingga **bukan mekanisme login yang aman**.

## 6. Fitur yang Dapat Dicoba

Fitur yang terlihat dan tersedia pada antarmuka prototype dapat mencakup:

- Dashboard dan ringkasan informasi toko.
- Halaman kasir dan simulasi transaksi.
- Daftar produk serta informasi persediaan.
- Pengelolaan kategori atau data pendukung.
- Riwayat transaksi.
- Ringkasan penjualan dan laporan.
- Tampilan invoice atau struk untuk demonstrasi.
- Halaman profil dan navigasi berdasarkan peran.

Ketersediaan dan perilaku setiap fitur mengikuti implementasi pada file `index.html` versi prototype. Beberapa tindakan mungkin hanya berupa simulasi frontend dan tidak memiliki proses server.

## 7. Cara Menggunakan

1. Buka URL GitHub Pages prototype.
2. Masukkan username dan password demo pada tabel akun.
3. Tekan tombol **Masuk ke Sistem**.
4. Gunakan menu navigasi untuk membuka halaman yang ingin dicoba.
5. Tambahkan atau ubah data contoh jika fitur tersebut tersedia.
6. Coba alur transaksi menggunakan produk dummy.
7. Keluar dari akun setelah selesai mencoba.

## 8. Penyimpanan Data Demo

Prototype menggunakan **LocalStorage** pada browser.

Konsekuensinya:

- Data hanya tersimpan pada browser dan perangkat yang digunakan.
- Data tidak otomatis tersinkronisasi ke perangkat lain.
- Owner dan Admin yang membuka website dari browser berbeda tidak berbagi data.
- Menghapus data situs/browser dapat menghapus data prototype.
- Mode penyamaran (Incognito/Private) dapat memiliki perilaku penyimpanan berbeda.
- LocalStorage bukan database produksi dan tidak memiliki kontrol akses server.

Untuk mengulang demo dari kondisi awal, hapus data situs untuk domain GitHub Pages ini melalui pengaturan browser. Tindakan tersebut menghapus data demo lokal pada browser tersebut.

## 9. Batasan dan Keamanan

Hal-hal berikut **belum tersedia pada GitHub Pages**:

- Backend PHP dan endpoint `api/*.php`.
- Autentikasi server dan PHP Session.
- Validasi password menggunakan `password_hash()` / `password_verify()` di server.
- CSRF protection server.
- Database JSON bersama yang tersimpan di server.
- Sinkronisasi transaksi antarperangkat.
- Backup dan audit log server.
- Kontrol akses yang aman untuk penggunaan operasional.

GitHub Pages hanya menyajikan file statis. Karena itu, login demo dan data LocalStorage hanya simulasi antarmuka, bukan sistem keamanan sesungguhnya.

Jangan mengunggah file rahasia seperti `users.json`, `database.json`, file backup, token, password asli, atau data transaksi nyata ke repository publik.

## 10. Struktur Repository

```text
PrototypeGumaiberlianDemo.oi/
├── index.html
└── README.md
```

- `index.html`: halaman utama prototype, termasuk style dan JavaScript frontend.
- `README.md`: dokumentasi tujuan, akun demo, fitur, cara penggunaan, dan batasan prototype.

## 11. Cara Menjalankan Secara Lokal

Prototype dapat dijalankan tanpa XAMPP:

1. Unduh atau clone repository.
2. Buka folder project.
3. Buka `index.html` menggunakan browser, atau gunakan ekstensi Live Server di Visual Studio Code.
4. Login menggunakan akun demo.

Karena versi ini statis, PHP dan MySQL tidak diperlukan untuk menjalankan prototype.

## 12. Publikasi melalui GitHub Pages

Repository dipublikasikan menggunakan GitHub Pages dengan pengaturan:

- **Source:** Deploy from a branch
- **Branch:** `main`
- **Folder:** `/ (root)`

Setelah file di-commit dan deployment berhasil, website dapat dibuka melalui alamat GitHub Pages yang ditampilkan pada bagian **Settings → Pages**.

## 13. Pengembangan Selanjutnya

Tahapan pengembangan setelah evaluasi prototype:

1. Mengumpulkan masukan dari calon pengguna.
2. Memperbaiki UI dan alur yang membingungkan.
3. Menguji responsivitas pada desktop dan perangkat mobile.
4. Mengintegrasikan frontend dengan backend PHP.
5. Memindahkan penyimpanan demo ke penyimpanan server yang aman.
6. Menerapkan autentikasi, otorisasi, validasi, dan perlindungan CSRF di server.
7. Menguji backup, pemulihan data, serta konsistensi transaksi.

## 14. Status Proyek

**Status:** Prototype / Demo UI

**Platform demo:** GitHub Pages

**Platform aplikasi utama:** Web (PHP + JSON pada lingkungan pengembangan lokal)

**Penggunaan:** Demonstrasi, evaluasi antarmuka, dan pengujian alur frontend — bukan operasional toko.

---

**TOKO GUMAI BERLIAN**  
Prototype Sistem Manajemen Toko dan Kasir Digital.
