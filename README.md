# Dashboard Progres Penilaian Siswa — GitHub Pages Wrapper

Folder ini hanya berisi halaman pembungkus (wrapper) untuk menampilkan Google Apps Script Web App.

## Cara publikasi
1. Buat repository GitHub baru, misalnya `dashboard-progres-siswa`.
2. Upload `index.html` ke root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu Save.
6. Buka URL Pages yang diberikan GitHub.

## Penting
- File `index.html` memuat URL Web App Apps Script yang sudah diberikan.
- Source backend Apps Script (`Code.js`) dan file template asli tidak disertakan di repository publik.
- Jangan unggah `Code.js` ke repository publik tanpa meninjau konfigurasi. File tersebut memuat Spreadsheet ID.
- `Index.html` dan `Script.html` asli bergantung pada template Apps Script (`<?!= ... ?>`, `<?= ... ?>`) dan `google.script.run`; keduanya bukan halaman statis yang dapat langsung dijalankan oleh GitHub Pages.
- Wrapper tidak menghapus banner Google dari sistem. Ia hanya memotong bagian atas iframe secara visual. Jika banner masih terlihat atau isi dashboard terpotong, sesuaikan `--google-banner-height` di `index.html`.
- Apps Script Web App tetap menjadi backend dan tetap menjadi sumber data Google Sheets.
