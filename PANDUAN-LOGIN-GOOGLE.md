# Mengaktifkan Login Google – Asrori Fam's v3.5

Login Google bersifat opsional. Tanpa langkah ini aplikasi tetap berjalan seperti sebelumnya.

## A. Buat Client ID di Google Cloud (sekali saja, gratis)
1. Buka https://console.cloud.google.com dengan akun Google admin keluarga.
2. Buat proyek baru, misalnya "Asrori Fams".
3. Menu **Google Auth Platform** (atau "APIs & Services > OAuth consent screen"):
   - Nama aplikasi: Asrori Fam's, email dukungan: email Anda.
   - Audience / User type: **External**.
   - Scope: cukup yang bawaan (email, profile, openid). Tidak perlu verifikasi Google.
   - Status publikasi: klik **Publish app** (In production) agar semua anggota bisa masuk.
4. Menu **Clients** (atau "Credentials > Create credentials > OAuth client ID"):
   - Application type: **Web application**.
   - Authorized JavaScript origins: `https://asrori-fams.github.io`
     (hanya domain, tanpa garis miring dan tanpa nama folder).
   - Simpan, lalu salin **Client ID** (berakhiran `.apps.googleusercontent.com`).

## B. Pasang di pembungkus PWA (GitHub)
1. Buka `index.html` PWA yang baru. Isi:
   - `APP_URL` = URL /exec Anda (salin dari index.html lama).
   - `GOOGLE_CLIENT_ID` = Client ID dari langkah A.
2. Unggah `index.html` dan `sw.js` ke repo PWA, menimpa yang lama.

## C. Pasang di spreadsheet
1. Menu **Asrori Fam's > 7. Atur login Google**.
2. Tempel Client ID yang sama, lalu isi alamat halaman PWA (misalnya `https://asrori-fams.github.io/nama-repo-pwa/`).
3. Pilih YA bila semua anggota wajib login Google, TIDAK bila opsional.
4. Jalankan **5. Cek instalasi**.

## Cara kerja untuk anggota
- Ketuk **Masuk dengan Google**, pilih akun. Bila email sudah tercatat di Data Keluarga, aplikasi langsung menyapa.
- Bila belum, anggota memilih namanya sekali ("Hubungkan akun Google"). Email otomatis tersimpan di kolom `email`.
- Sesi berlaku 30 hari. Setelah itu cukup ketuk tombol lagi.
- Admin bisa mengisi kolom `email` di sheet Anggota lebih dulu agar anggota langsung dikenali tanpa memilih nama.
- Nama yang sudah terhubung dengan email lain tidak bisa diklaim orang lain. Untuk memindahkan, Admin mengganti kolom email.
