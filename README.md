# Warkah

Unduhan resmi **Warkah**, aplikasi pengolah kata untuk Windows, macOS, dan Linux.

- **Unduh:** buka [Releases](https://github.com/andriyanto/warkah-release/releases) dan pilih berkas untuk sistem Anda.
- **Kode sumber, panduan, dan laporan masalah:** [andriyanto/warkah](https://github.com/andriyanto/warkah).

**Unduhan resmi Warkah hanya dari halaman Releases repo ini dan Microsoft Store.** Kode Warkah
terbuka, jadi pemasang dari tempat lain bisa saja sudah diubah orang. Cocokkan berkas yang Anda
unduh dengan `SHA256SUMS.txt` di rilisnya; caranya, dan alamat dukungan resmi, ada di
[README Warkah](https://github.com/andriyanto/warkah#unduhan-dan-dukungan-resmi).

Warkah adalah nama baru WordKu. Versi yang masih bernama WordKu (sampai v2.1.0) ada di
[andriyanto/wordku-release](https://github.com/andriyanto/wordku-release/releases).

Warkah adalah perangkat lunak bebas berlisensi GPL-3.0-or-later.

## Untuk pemilik repo: membuat rilis

Rilis dibangun oleh workflow **Release** di repo ini dari kode di `andriyanto/warkah`, lalu
disimpan sebagai draf. Tidak ada yang terbit otomatis.

1. Actions → Release → Run workflow. Isi cabang, tag, atau commit Warkah yang dibangun (bawaan:
   `main`) dan biarkan "draft" dicentang.
2. Setelah selesai, buka draf `Warkah v<versi>` di Releases. Isinya pemasang untuk macOS,
   Windows (x64 dan ARM64), dan Linux, `SHA256SUMS.txt`, dan daftar **What's Changed**: semua
   pull request yang masuk ke `andriyanto/warkah` sejak rilis sebelumnya.
3. Sunting catatannya bila perlu, lalu terbitkan.

Kalau workflow dijalankan lagi untuk versi yang drafnya sudah ada, berkasnya diganti tetapi
catatannya dibiarkan (mungkin sudah Anda sunting). Daftar What's Changed yang baru ada di
ringkasan jalannya workflow.
