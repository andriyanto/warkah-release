# Warkah

Unduhan resmi **Warkah**, aplikasi pengolah kata untuk Windows, macOS, dan Linux.

- **Unduh:** buka [Releases](https://github.com/andriyanto/warkah-release/releases) dan pilih berkas untuk sistem Anda.
- **Kode sumber, panduan, dan laporan masalah:** [andriyanto/warkah](https://github.com/andriyanto/warkah).

## Sekilas

Warkah membuka dan menyimpan .docx, berjalan luring, tanpa akun dan tanpa telemetri. Selain
menulis, format, tabel, referensi, tinjauan, dan surat massal, Warkah punya:

- **AI Agent (opsional):** Claude membantu menulis dan menyunting dokumen yang terbuka, lewat
  akun Claude atau API key Anda sendiri, dan meminta izin sebelum mengubah dokumen.
- **Notulen dari rekaman:** rekaman rapat ditranskripsikan di komputer Anda lalu disusun menjadi
  rangkuman atau draf notulen. **Notulen Offline** mengerjakan semuanya tanpa internet setelah
  mesinnya dipasang sekali (unduhan sekitar 1,8 GB di Windows x64 atau 0,5 GB di ARM64, ditambah
  model 4,8 GB); pemasangan otomatisnya saat ini untuk Windows.
- **Baris perintah dan MCP:** `warkah-cli` mengonversi dan mengolah dokumen tanpa antarmuka.

Rinciannya ada di [README Warkah](https://github.com/andriyanto/warkah#apa-yang-bisa-dilakukan).

## Berkas mana yang diunduh

| Sistem | Berkas |
|---|---|
| Windows x64 | `warkah-<ver>-windows-x64.msi` (pemasang) atau `…-windows-x64-portable.zip` |
| Windows ARM64 (Snapdragon) | `warkah-<ver>-windows-arm64.msi` atau `…-windows-arm64-portable.zip` |
| macOS (Apple silicon dan Intel) | `warkah-<ver>-macos-universal.dmg` |
| Linux x86_64 dan aarch64 | `.AppImage`, `.deb`, `.rpm`, atau `.tar.gz` |

Berkas rilis belum ditandatangani (code signing), jadi Windows SmartScreen dan macOS Gatekeeper
memberi peringatan saat pertama dibuka.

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

**Paket Microsoft Store.** Workflow yang sama juga membuat paket untuk Store dari program yang
sama: dua berkas `.msix` (x64 dan ARM64), tidak ditandatangani karena Store yang menandatanganinya.
Keduanya tidak masuk ke draf rilis. Ambil dari halaman run workflow, bagian Artifacts:
`store-windows-x64` dan `store-windows-arm64`, lalu unggah keduanya ke satu pengajuan di Partner
Center. Cara mencobanya sebelum diajukan, dan hal yang perlu disebut saat mengajukan, ada di
[`packaging/msix/README.md`](https://github.com/andriyanto/warkah/blob/main/packaging/msix/README.md)
di repo Warkah. Bila langkah ini gagal, run tetap selesai dengan peringatan dan pemasang lain
tidak terpengaruh.

Kalau workflow dijalankan lagi untuk versi yang drafnya sudah ada, berkasnya diganti tetapi
catatannya dibiarkan (mungkin sudah Anda sunting). Daftar What's Changed yang baru ada di
ringkasan jalannya workflow.
