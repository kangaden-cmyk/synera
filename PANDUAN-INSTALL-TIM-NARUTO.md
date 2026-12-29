# Panduan Install Tim Naruto Kangaden (Windows 10, laptop ringan)

Fork dari SYNERA v0.14.4 (MIT), dimodifikasi aman untuk Tim Naruto Kangaden.

## Sebelum install
1. Unduh installer hanya dari rilis fork `kangaden-cmyk/synera`.
2. Verifikasi SHA-256 file installer cocok dengan yang tercantum di rilis:
   PowerShell: `Get-FileHash .\installer.exe -Algorithm SHA256`
3. Installer tidak code-signed, Windows SmartScreen bisa muncul. Klik
   "More info" lalu "Run anyway" hanya jika hash cocok.

## Install
1. Jalankan installer, mode per-user, tidak butuh admin.
2. Buka aplikasi, bahasa default Bahasa Indonesia.
3. Login manual tiap anggota (Muse, ChatGPT, Gemini, Claude) di browser
   bawaan aplikasi. Aplikasi tidak menyimpan password, profil login
   tersimpan lokal di PC, jaga folder profil seperti sesi login.
4. Buat anggota sesuai `preset-tim-naruto.json`: Naruto manager QC final,
   lalu Sakura, Hinata, Boruto, Itachi, Kakashi, Obito, Madara, Tsunade,
   Himawari, Hashirama, Sarada, Sasuke.
5. Pilih SATU folder proyek. Izin default folder itu saja.

## Default aman versi ini
- Full access mati, file sensitif (.env, SSH, credential) diblokir.
- Shell/PowerShell mati default per anggota (allowShell harus dinyalakan
  eksplisit oleh pemilik).
- Auto approval, turbo, supervisor, rotate mati. Mode hemat (sleep) nyala.
- Silent update mati. Update manual dari fork Kangaden + verifikasi SHA-256.
- Browser CDP hanya 127.0.0.1.
- Parallel default 2, maksimal 3 di laptop Core 2 RAM 4GB.

## Update
Tidak ada update diam-diam. Cek rilis fork, unduh manual, verifikasi
SHA-256, install manual.
