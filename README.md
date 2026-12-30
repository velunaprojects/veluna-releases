<div align="center">

# 🌙 Veluna Releases

**Rilis resmi aplikasi Android Veluna**

Tempat resmi mengunduh APK Veluna dan memeriksa pembaruan dari dalam aplikasi.

[![Status](https://img.shields.io/badge/status-rilis%20resmi-F2B705?style=flat-square)](#aplikasi)
[![Platform](https://img.shields.io/badge/platform-Android-7C5CFF?style=flat-square)](#cara-install)
[![Verifikasi](https://img.shields.io/badge/verifikasi-SHA--256-22C7D6?style=flat-square)](#verifikasi-file)

[VerseLuna](https://verseluna.my.id) ·
[VelunaHub](https://velunahub.my.id) ·
[Semua rilis](https://github.com/velunaprojects/veluna-releases/releases)

</div>

---

## Tentang repo ini

Repo ini adalah **rumah rilis publik** aplikasi Veluna. Isinya hanya file
APK rilis dan catatan perubahannya. Kode sumber dikembangkan di repo
private terpisah dan tidak diterbitkan di sini.

Setiap rilis diberi tag per aplikasi dan versi, misalnya
`ceria-v0.1.14` atau `school-v0.3.4`, lengkap dengan ukuran file dan
SHA-256 agar file yang kamu unduh bisa diverifikasi keasliannya.

> Hanya unduh APK Veluna dari repo ini, dari
> [verseluna.my.id](https://verseluna.my.id), atau dari
> [velunahub.my.id](https://velunahub.my.id). File dari sumber lain bukan
> rilis resmi dan tidak dijamin keamanannya.

## Aplikasi

| Aplikasi | Keterangan | Jalur pembaruan |
| --- | --- | --- |
| 🎮 **Veluna Ceria** | Game edukasi anak TK 4–6 tahun: warna, angka, huruf, dan suara hewan. Offline, tanpa iklan, tanpa login, tanpa data anak. | [Rilis terbaru](https://github.com/velunaprojects/veluna-releases/releases/tag/ceria-v0.1.14), lalu dari dalam aplikasi, area orang tua → **Periksa Pembaruan** |
| 🏫 **Veluna School** | Sandbox sekolah 3D aman anak: kota Taman Bulan, misi, dan portal challenge. | [Unduh dari GitHub Release](https://github.com/velunaprojects/veluna-releases/releases/tag/school-v0.3.4) |

Aplikasi Veluna lain belum dibuka untuk publik. Daftar ini hanya memuat
aplikasi yang memang disediakan untuk diunduh.

## Cara install

1. Unduh file `.apk` dari halaman
   [Releases](https://github.com/velunaprojects/veluna-releases/releases)
   atau lewat tombol pembaruan di dalam aplikasi.
2. Buka file tersebut. Bila Android meminta izin, aktifkan
   **Izinkan install dari sumber ini** untuk aplikasi yang kamu pakai
   membuka file, misalnya browser atau file manager.
3. Tekan **Install**. Untuk pembaruan, install menimpa versi lama dan data
   aplikasi tetap aman selama tanda tangan digitalnya sama.

### Peringatan Play Protect

Karena APK ini dipasang di luar Google Play Store, Play Protect mungkin
menampilkan peringatan aplikasi tidak dikenal. Itu perilaku normal untuk
semua aplikasi sideload, bukan berarti file ini berbahaya. Bila kamu
mengunduhnya dari alamat resmi di atas dan SHA-256-nya cocok, pilih
**Detail lainnya → Tetap install**.

## Pembaruan dari dalam aplikasi

Veluna Ceria dapat memeriksa pembaruan sendiri:

1. Buka **area orang tua** di dalam aplikasi.
2. Tekan **Periksa Pembaruan**. Pemeriksaan hanya berjalan saat tombol ini
   ditekan, tidak ada koneksi diam-diam di latar belakang.
3. Bila ada versi baru, aplikasi menampilkan catatan perubahan dan ukuran
   file sebelum mengunduh.
4. Unduhan berjalan di background dengan notifikasi progres. Selesai
   mengunduh, aplikasi memverifikasi file lalu membuka installer Android.
   Konfirmasi install terakhir selalu oleh kamu.

Permainan tetap sepenuhnya offline. Internet hanya dipakai pada saat orang
tua memeriksa dan mengunduh pembaruan.

## Verifikasi file

Setiap rilis mencantumkan SHA-256 file APK-nya. Untuk memeriksanya:

```bash
# Linux / macOS
sha256sum veluna-ceria-v0.1.14.apk

# Windows PowerShell
Get-FileHash .\veluna-ceria-v0.1.14.apk -Algorithm SHA256
```

Hasilnya harus sama persis dengan yang tercantum di catatan rilis. Bila
berbeda, jangan install file tersebut dan unduh ulang dari alamat resmi.

Selain SHA-256, pembaruan dari dalam aplikasi juga memeriksa nama package
dan sertifikat penandatangan. File yang tidak cocok akan ditolak dan tidak
dipasang.

## Privasi

- Aplikasi anak Veluna tidak mengumpulkan data anak, tidak menampilkan
  iklan, dan tidak meminta login.
- Pemeriksaan pembaruan hanya mengambil file manifest kecil berisi nomor
  versi, alamat unduhan, ukuran, dan SHA-256. Tidak ada data pribadi yang
  dikirim.
- Izin tiap aplikasi dijelaskan di catatan rilisnya.

## Untuk pengelola rilis

Konvensi rilis di repo ini:

- **Tag:** `<aplikasi>-v<versi>`, contoh `ceria-v0.1.14`, `school-v0.3.4`.
- **Asset:** satu APK per rilis, nama `veluna-<aplikasi>-v<versi>.apk`.
- **Catatan rilis:** perubahan utama, ukuran file, SHA-256, versi Android
  minimum, dan izin baru bila ada.
- **Manifest pembaruan:** `verseluna.my.id/updates/<aplikasi>.json` memuat
  `versionCode`, `versionName`, `apkUrl`, `sizeBytes`, `sha256`, dan
  `changelog`. Manifest diperbarui hanya sesudah asset rilis terunggah dan
  terverifikasi.
- **Tanda tangan:** keystore yang sama untuk semua versi satu aplikasi,
  `versionCode` selalu naik. Keystore tidak pernah masuk repo mana pun.

## Lisensi

File APK di repo ini disediakan untuk dipasang dan digunakan sebagaimana
adanya. Kode sumber dan aset Veluna tidak dilisensikan untuk
didistribusikan ulang, kecuali dinyatakan lain di catatan rilis.
Komponen open source di dalam aplikasi tetap tunduk pada lisensinya
masing-masing.

---

<div align="center">

🌙 **Veluna** — satu bulan, banyak satelit proyek.

</div>
