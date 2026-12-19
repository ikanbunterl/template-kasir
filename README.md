# Kasir Lokal

Template aplikasi kasir berbasis satu file HTML. Tidak perlu server, tidak perlu install Node.js atau database, dan tidak memuat pustaka dari internet.

Seluruh data (produk, transaksi, shift, dan akun) tersimpan di `localStorage` browser perangkat Anda. Cocok dipakai oleh warung, kedai kopi, toko kelontong, atau siapa saja yang ingin kasir sederhana tanpa biaya langganan.

## Isi repositori

Hanya ada tiga file di repositori ini:

- `index.html`: seluruh aplikasi kasir (HTML, CSS, dan JavaScript dalam satu file).
- `README.md`: panduan penggunaan yang sedang Anda baca.
- `LICENSE`: lisensi MIT agar bebas dipakai, diubah, dan dibagikan ulang.

## Cara pakai di komputer (offline)

1. Klik tombol hijau **Code** lalu pilih **Download ZIP**.
2. Ekstrak file ZIP ke folder mana saja.
3. Klik dua kali `index.html`. Aplikasi akan terbuka di browser (Chrome, Edge, atau Firefox).

## Cara pakai online lewat GitHub Pages

Kalau mau dibuka lewat link di tablet atau HP tanpa mindah-mindah file:

1. Upload ketiga file (`index.html`, `README.md`, `LICENSE`) ke root repositori GitHub Anda.
2. Buka **Settings**, pilih **Pages**.
3. Di bagian **Source**, pilih **Deploy from a branch**, lalu pilih branch `main` dan folder `/ (root)`.
4. Tunggu sekitar satu menit sampai URL GitHub Pages aktif.

Keuntungan membuka lewat GitHub Pages adalah protokol HTTPS aktif otomatis, sehingga hashing PIN memakai SHA-256 bawaan browser (Web Crypto API).

## Login awal

Pada pemakaian pertama, masuk dengan akun bawaan:

- Username: `admin`
- PIN: `1234`

Setelah masuk, buka menu **Pengaturan**. Ganti PIN `admin`, sesuaikan nama toko, alamat, nomor telepon struk, dan lebar kertas printer thermal (`80mm` atau `58mm`). Kotak petunjuk PIN bawaan di halaman login akan hilang otomatis setelah PIN diganti.

Ada enam produk contoh agar transaksi bisa langsung dicoba. Hapus atau ubah semuanya dari menu **Produk**.

## Fitur yang tersedia

Kasir dan transaksi:
- Pilih produk lewat klik, ketik pencarian, atau tembak barcode scanner USB (scanner otomatis menekan `Enter`).
- Tombol cepat nominal uang pas dan kembalian otomatis untuk pembayaran tunai.
- Metode pembayaran tunggal per struk: Tunai, QRIS, Transfer, dan Kartu.
- Diskon per transaksi dalam Rupiah (`Rp`) atau persen (`%`).
- Catatan pendek per item (misalnya "tanpa es") dan pilihan tipe pesanan (bisa dimatikan dari Pengaturan kalau tidak diperlukan).
- Tahan dan panggil transaksi (Hold/Recall) saat pembeli depan belum selesai memilih barang.
- Shortcut keyboard: `/` fokus pencarian/barcode, `F9` bayar, `Esc` tutup dialog.

Produk, riwayat, dan shift:
- Manajemen produk dengan kode barcode opsional dan pelacakan stok otomatis. Produk non-stok seperti jasa atau biaya kemasan bisa mematikan opsi lacak stok.
- Riwayat transaksi dengan filter waktu, cetak ulang struk, dan pembatalan transaksi (void) yang mengembalikan stok secara otomatis.
- Export riwayat transaksi ke CSV yang aman dibuka di Excel.
- Shift kasir untuk mencatat modal awal, uang fisik di laci saat tutup toko, selisih kas, dan ringkasan cetak.

Akun dan keamanan lokal:
- Multi-akun dengan dua peran: `admin` (akses penuh) dan `kasir` (transaksi, riwayat, shift, lihat produk, ganti PIN sendiri).
- PIN disimpan dengan salt acak dan SHA-256 di konteks HTTPS/`localhost`.
- Batas 5 kali salah PIN mengunci login selama 15 detik.
- Kunci layar otomatis saat kasir diam tanpa menghapus isi keranjang aktif.
- Konfirmasi dua ketuk untuk aksi hapus, kosongkan keranjang, dan pembatalan transaksi.

## Cara menjaga data agar tidak hilang

Karena data disimpan di `localStorage` satu browser (kunci `kasir_lokal_v1`), membersihkan cache browser atau pindah perangkat akan menghilangkan data yang belum dicadangkan.

Buka menu **Pengaturan** lalu klik **Download Backup JSON** setiap selesai tutup toko. File JSON itu bisa dipulihkan kapan saja lewat tombol **Pulihkan dari Backup JSON** di perangkat yang sama maupun perangkat lain.

## Kustomisasi cepat

Untuk mengubah daftar produk contoh bagi pengunjung yang baru mengunduh template Anda, buka `index.html` dan cari konstanta `DEFAULT_PRODUCTS`.

Untuk mengganti kunci penyimpanan agar tidak bentrok dengan salinan lain di browser yang sama, ubah nilai `STORAGE_KEY`.

## Batasan yang perlu diketahui

- Tidak ada sinkronisasi cloud atau multi-perangkat otomatis. Satu perangkat menyimpan datanya sendiri.
- Saat `index.html` dibuka langsung lewat `file://` atau HTTP biasa, Web Crypto browser tidak aktif. Aplikasi memakai fallback hash deterministik FNV-1a agar tetap bisa jalan offline. Untuk keamanan hashing yang lebih baik, jalankan melalui HTTPS (seperti GitHub Pages) atau `localhost`.
- Fitur kasir sengaja dibuat ringan: satu metode pembayaran per nota, tidak ada pencatatan hutang pelanggan, dan tidak ada integrasi kirim nota ke layanan pesan luar.

## Lisensi

Proyek ini dirilis dengan lisensi MIT. Lihat file `LICENSE`.
