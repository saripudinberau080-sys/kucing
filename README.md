# Asisten Meeting Ari (APK)

## Cara membuat APK di GitHub
1. Buat repositori baru di GitHub (boleh private).
2. Unggah SEMUA isi folder ini (termasuk folder `.github`, `www`, dan `assets`).
3. Buka tab **Actions**. Proses "Build APK" jalan otomatis (sekitar 5-8 menit). Bila tidak, pilih Build APK lalu Run workflow.
4. Setelah centang hijau, buka proses itu, turun ke **Artifacts**, unduh `Asisten-Meeting-Ari-APK`.
5. Ekstrak zip-nya, kirim `app-debug.apk` ke HP, buka, izinkan "pasang dari sumber ini".

## Perlu diketahui
- Suara ditulis oleh pengenal suara bawaan Android (butuh aplikasi Google dan internet).
- Di APK, penyimpanan klip suara dimatikan (bentrok dengan pengenal suara).
- AI: tanpa kunci, tanya-jawab dan notulen memakai mesin bawaan. Untuk AI Claude, buka Beranda > Pengaturan AI dan tempel kunci API Anthropic.
- Mengubah tampilan: ganti `www/index.html`, unggah lagi, APK dibangun ulang.
