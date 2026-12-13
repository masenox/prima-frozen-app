PRIMA FROZEN - CLOUD BETA

Isi paket:
- index.html: aplikasi PWA dengan login email/password Supabase.
- manifest.webmanifest, sw.js, ikon aplikasi.

Konfigurasi Supabase sudah dimasukkan ke index.html menggunakan Project URL dan Publishable key proyek Prima Frozen.
Jangan pernah menambahkan Secret key atau service_role key ke file browser.

Fitur cloud pada versi ini:
- Daftar/login email dan password.
- Membaca master produk dari public.products.
- Menyimpan pesanan ke pf_orders dan rincian ke pf_order_items.
- Riwayat dan laporan membaca data cloud sesuai akun login.
- RLS membatasi data transaksi per pengguna.

Sebelum dipakai:
1. Deploy isi folder ini ke hosting HTTPS (misalnya GitHub Pages).
2. Di Supabase Authentication > URL Configuration, set Site URL dan Redirect URLs ke alamat hosting.
3. Bila email confirmation aktif, pengguna harus mengonfirmasi email sebelum login.
4. Uji buat akun, login, baca produk, simpan satu transaksi percobaan, dan cek riwayat dari perangkat lain.

Catatan beta:
- OCR tetap perlu internet untuk memuat Tesseract/language data pertama kali.
- Periksa hasil OCR dan kecocokan produk sebelum menyimpan.
- Fitur pemulihan cadangan lokal lama belum terhubung ke cloud.
- Jangan gunakan untuk transaksi penting sebelum tes end-to-end berhasil.
