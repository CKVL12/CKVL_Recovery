# CKVL Recovery v1 — First Public Release

> Software pemulihan data Windows yang **aman**, **cepat**, **adaptif terhadap hardware**, dan berjalan **100% offline** tanpa akun, tanpa server, dan tanpa mengunggah file Anda ke mana pun.

| Informasi Produk | Detail |
|---|---|
| **Nama Produk** | CKVL Recovery |
| **Versi Publik** | **v1** |
| **Jenis Rilis** | First Public Release (Distribusi Publik) |
| **Platform** | Windows 10 / Windows 11 (x64) |
| **Installer Resmi** | `CKVL-Recovery-Setup.exe` |
| **Lisensi** | CKVL Key (Offline Ed25519, 1 Key = 1 Perangkat) |
| **Bot Telegram Resmi** | [@CKVLRecoveryBot](https://t.me/CKVLRecoveryBot) (`https://t.me/CKVLRecoveryBot`) |

---

## 1. Tentang CKVL Recovery

**CKVL Recovery v1** adalah rilis publik pertama dari aplikasi pemulihan data Windows yang dirancang untuk membantu pengguna memulihkan foto, video, dokumen, arsip, dan berbagai format file yang terhapus maupun sulit diakses pada:

- Hard Disk Drive (HDD)
- Solid State Drive (SSD)
- Flashdisk USB
- Kartu Memori (SD Card / microSD)
- File Disk Image (`.img`, `.dd`)

Seluruh operasi pembacaan disk sumber dijalankan dalam mode **Read-Only** ketat sehingga tidak mengubah maupun menimpa data asli Anda.

---

## 2. Latar Belakang Pengembangan & Metode

CKVL Recovery dikembangkan secara **mandiri oleh seorang mahasiswa** dengan tujuan menghadirkan tool pemulihan data Windows yang tetap ringan, transparan, aman, dan bekerja penuh secara lokal tanpa ketergantungan layanan cloud atau biaya langganan mahal.

Dalam proses pengembangan dan penyempurnaan kode, proyek ini memanfaatkan metode **vibe coding** — menggabungkan arahan arsitektur, pengujian berulang, audit keamanan, dan iterasi cepat untuk membangun fondasi native C++ yang kokoh dan mudah digunakan oleh pengguna umum.

---

## 3. Teknologi yang Digunakan

- **Bahasa & Standar:** C++20 native (tanpa runtime berat seperti Electron/Qt)
- **Antarmuka:** Win32 API native (ringan, responsif, mendukung DPI tinggi, Light/Dark Mode, serta Bahasa Indonesia/English)
- **Toolchain Build:** CMake + Ninja + MinGW-w64 GCC 15.2.0
- **Pratinjau Media:** Windows Media Foundation & Windows Imaging Component (WIC)
- **Kriptografi Lisensi:** Monocypher 4.0.3 (RFC 8032 Ed25519, Argon2id, XChaCha20-Poly1305) — verifikasi 100% offline
- **Runtime AI Internal:** ONNX Runtime dengan dukungan akselerasi Universal DirectML (DX12) dan fallback CPU otomatis

---

## 4. Fitur Utama

### Quick Scan
Pemindaian cepat berbasis struktur sistem file (seperti NTFS, FAT/exFAT, dan metadata direktori yang masih tersedia) untuk menemukan file yang baru saja terhapus dalam waktu singkat.

### Basic Deep Scan
Pemindaian menyeluruh berbasis tanda tangan file (*signature carving*) per sektor untuk menemukan kembali file yang sudah tidak memiliki entri direktori lengkap atau berada di partisi yang rusak.

### Fragment Reconstruction
Mekanisme analisis dan penyusunan ulang potongan-potongan file (*fragments*) yang terpisah di lokasi disk berbeda, dilengkapi validasi integritas deterministik sebelum file diekspor ke folder tujuan yang aman.

### Universal Hardware Adaptive Engine
Engine yang secara otomatis menyesuaikan jumlah worker CPU, antrean I/O, ukuran blok baca, dan batas memori (RAM/GPU) sesuai kemampuan perangkat pengguna agar pemindaian tetap cepat namun stabil di laptop maupun PC desktop.

---

## 5. Pengenalan CANRA Internal & Status Pengembangan

**CANRA** (*CKVL Adaptive Neural Recovery Architecture*) adalah subsistem AI **internal lokal** milik CKVL Recovery yang dirancang untuk membantu klasifikasi format file, identifikasi tingkat kerusakan, deteksi kandidat fragmen, analisis hubungan fragmen, dan rekomendasi strategi pemulihan secara **100% offline**.

**Status jujur pada CKVL Recovery v1:**
- **CANRA Internal saat ini masih berada dalam tahap pengembangan dan penyempurnaan aktif.**
- Tidak seluruh kemampuan CANRA diklaim telah selesai sepenuhnya atau siap untuk semua skenario kerusakan disk di dunia nyata.
- **Validasi deterministik (`FileValidator`) selalu memegang otoritas akhir** dalam menentukan kelayakan setiap file yang dipulihkan — AI Internal hanya berperan sebagai asisten analisis tambahan (*advisory*).
- Akselerasi GPU melalui DirectML bersifat opsional; apabila GPU tidak tersedia atau tidak kompatibel, sistem otomatis beralih aman ke CPU.
- Pengguna juga dapat mematikan asisten AI sepenuhnya melalui **Profil Kustom → Mode AI → Off** untuk menjalankan mode pemulihan deterministik standar.

---

## 6. Persyaratan Sistem

- **Sistem Operasi:** Windows 10 (64-bit) atau Windows 11 (64-bit)
- **Prosesor:** CPU x64 modern (disarankan 4 core atau lebih)
- **RAM:** Minimal 4 GB (disarankan 8 GB–16 GB untuk pemindaian disk besar)
- **Hak Akses:** Administrator (wajib untuk memindai drive fisik secara langsung; mode Disk Image tetap bisa dijalankan sebagai pengguna standar)
- **Penyimpanan Tujuan:** Sediakan drive atau partisi **berbeda** dari disk sumber untuk menyimpan file hasil pemulihan
- **Koneksi Internet:** Tidak diperlukan (100% offline)

---

## 7. Cara Instalasi Menggunakan `CKVL-Recovery-Setup.exe`

1. Jalankan **`CKVL-Recovery-Setup.exe`** (klik kanan → *Run as administrator* jika diperlukan).
2. Pilih folder instalasi tujuan (bawaan: `C:\Program Files\CKVL Recovery`).
3. Centang opsi pembuatan shortcut Desktop & Start Menu bila diinginkan.
4. Klik **Install CKVL Recovery v1** (atau **Update CKVL Recovery v1** bila instalasi sebelumnya terdeteksi).
5. Tunggu hingga proses penyalinan file dan pembuatan shortcut selesai, lalu jalankan aplikasi dari shortcut **CKVL Recovery v1**.

> **Catatan keamanan:** Saat melakukan update, pengaturan lokal dan status lisensi Anda di `%LOCALAPPDATA%\CKVL Recovery` tetap terjaga.

---

## 8. Aktivasi CKVL Key & Mode Gratis / Trial

CKVL Recovery v1 menggunakan sistem lisensi offline **CKVL Key** berbasis tanda tangan digital **Ed25519**:

- **Trial Otomatis 1 Hari:** Saat pertama kali dipasang pada perangkat baru, aplikasi otomatis mengaktifkan **Trial 1 Hari Full Fitur** tanpa batas ukuran/jumlah pemulihan.
- **Setelah Masa Trial Berakhir (Mode Gratis):** Anda tetap dapat memindai perangkat dan melihat hasil temuan, dengan batas pemulihan kumulatif maksimal **3 file / 100 MB**.
- **Aktivasi Lisensi Berbayar:**
  1. Buka menu **Pengaturan (Settings) → Lisensi & Aktivasi**.
  2. Tempel (*paste*) kode lisensi **`CKVL2-...`** yang Anda terima setelah pembelian.
  3. Klik **Aktifkan**.
  4. Seluruh verifikasi berlangsung **100% offline** tanpa login akun.

Ketentuan penting CKVL Key:
- **1 CKVL Key berlaku untuk 1 perangkat Windows** (otomatis terikat saat aktivasi pertama).
- Masa aktif lisensi berjangka dihitung sejak **aktivasi pertama**, bukan saat pembelian.
- Sistem dilengkapi perlindungan manipulasi tanggal/waktu perangkat berbasis UTC, *trusted anchor*, dan *monotonic clock*.

---

## 9. Harga Resmi CKVL Key & Cara Pembelian

### Harga Early Access (Periode: 7 Hari)

| Paket | Harga |
|---|---:|
| **1 Minggu** | Rp15.000 |
| **1 Bulan** | Rp45.000 |
| **1 Tahun** | Rp200.000 |
| **Permanen** | Rp350.000 |

### Harga Normal

| Paket | Harga |
|---|---:|
| **1 Minggu** | Rp18.000 |
| **1 Bulan** | Rp59.000 |
| **1 Tahun** | Rp309.000 |
| **Permanen** | Rp1.899.000 |

### Cara Pembelian Resmi
Pembelian dan pengiriman **CKVL Key** dilakukan secara resmi melalui bot Telegram **[@CKVLRecoveryBot](https://t.me/CKVLRecoveryBot)**:
1. Buka **[@CKVLRecoveryBot](https://t.me/CKVLRecoveryBot)** lalu pilih bahasa dan menu **Harga dan Lisensi**.
2. Pilih paket yang diinginkan dan konfirmasi pesanan Anda.
3. Lakukan pembayaran via **QRIS** sesuai nominal aktif, lalu kirim foto/screenshot bukti transfer ke chat bot.
4. Setelah pembayaran diverifikasi secara **manual oleh admin**, kode **`CKVL2-...`** akan dikirim langsung kepada Anda melalui bot tersebut.

---

## 10. Ketentuan Update

- Seluruh paket berbayar (**1 Minggu**, **1 Bulan**, **1 Tahun**) mencakup akses **update aplikasi selama masa lisensi aktif**.
- Paket **Permanen** mencakup akses **update selamanya**.

---

## 11. Dukungan & Kontak Resmi

Untuk informasi produk terbaru, daftar harga aktif, FAQ dwibahasa (Indonesia/English), pembelian **CKVL Key**, bantuan aktivasi, maupun bantuan langsung dari admin, silakan hubungi bot Telegram resmi:

- **Bot Telegram Resmi:** [@CKVLRecoveryBot](https://t.me/CKVLRecoveryBot) (`https://t.me/CKVLRecoveryBot`)

---

## 12. Disclaimer & Batasan Recovery

- **Tidak ada software pemulihan data di dunia yang dapat menjamin 100% keberhasilan pemulihan.** Tingkat keberhasilan sangat bergantung pada kondisi fisik media penyimpanan, status *TRIM* pada SSD, dan apakah sektor bekas file telah tertimpa oleh data baru.
- **Selalu simpan hasil pemulihan ke drive yang BERBEDA** dari disk sumber yang sedang dipindai. Menyimpan ke drive yang sama berisiko menimpa file lain yang belum dipulihkan.
- Jangan menulis, menginstal, atau mengunduh file baru ke disk sumber sebelum proses pemulihan selesai.
- Untuk kerusakan fisik berat (bunyi klik tidak wajar pada HDD, drive tidak terdeteksi BIOS, atau kegagalan chip memori), hentikan penggunaan mandiri dan pertimbangkan layanan lab pemulihan data profesional.
- CKVL Recovery v1 disediakan apa adanya (*as-is*) dengan fokus keselamatan data melalui akses sumber **read-only**; pengguna bertanggung jawab penuh atas pemilihan media, folder tujuan, dan keputusan penggunaan hasil pemulihan.
- Manipulasi jam sistem atau file state lisensi dapat memicu penguncian validasi otomatis ke mode pemeriksaan manual demi menjaga integritas lisensi.

---

*CKVL Recovery v1 — First Public Release (Public Distribution).*
