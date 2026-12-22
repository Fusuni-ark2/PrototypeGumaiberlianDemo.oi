# TOKO GUMAI BERLIAN — Prototype GitHub Pages

Prototype statis yang diadaptasi dari tampilan aplikasi PHP + JSON asli.

## Demo login
- Owner: `owner` / `demo1234`
- Admin: `admin01` / `demo1234`
- Admin: `admin02` / `demo1234`

## Batasan penting
- Ini hanya prototype frontend.
- Login demo bukan autentikasi aman.
- Data disimpan di LocalStorage browser masing-masing.
- Data tidak dibagikan antarperangkat dan dapat dihapus oleh pengguna/browser.
- Endpoint PHP, session server, CSRF server, dan database JSON server tidak berjalan di GitHub Pages.
- Jangan memasukkan data pelanggan, password asli, transaksi nyata, atau informasi rahasia.

## Publish dengan GitHub Pages
1. Buat repository publik bernama `toko-gumai-berlian-demo`.
2. Upload `index.html` dan `README.md` ke root branch `main`.
3. Buka Settings → Pages.
4. Pada Build and deployment pilih Deploy from a branch.
5. Pilih branch `main` dan folder `/ (root)`, lalu Save.
6. Tunggu proses deployment selesai. URL akan berbentuk:
   `https://USERNAME.github.io/toko-gumai-berlian-demo/`
