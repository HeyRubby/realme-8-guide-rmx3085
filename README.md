# Panduan Lengkap Modifikasi & Custom Realme 8 (RMX3085) 🇮🇩

Selamat datang! Panduan ini dirancang untuk memandu Anda melakukan modifikasi (*oprek*) pada perangkat **Realme 8 (codename: RMX3085 / nashc)** dengan benar, aman, dan teruji.

Berbeda dengan panduan lain yang mengikat Anda pada satu sistem tertentu, **panduan ini bersifat fleksibel dan netral**. Anda dibebaskan untuk memilih Custom ROM pilihan Anda (seperti RisingOS, LineageOS, Pixel Experience, dll.) serta Custom Recovery pilihan Anda (seperti TWRP, OrangeFox, PitchBlack, dll.). Panduan ini menyajikan kerangka kerja (*framework*) langkah demi langkah yang aman, sehingga Anda dapat mengeksplorasi modifikasi sesuai keinginan Anda sendiri.

---

## 📱 Spesifikasi Singkat Target Perangkat
Sebelum memulai, pastikan perangkat Anda sesuai dengan spesifikasi berikut:
* **Model Perangkat**: Realme 8 (4G)
* **Codename**: `RMX3085` / `nashc`
* **Chipset**: MediaTek Helio G95 (MT6785V/CD)
* **Tipe Partisi**: *A-only* dengan *Dynamic Partitions* (Super Partition)

---

## 🚨 PENTING: Manajemen Risiko & Kehilangan Sinyal (IMEI)
> [!CAUTION]
> **Pencegahan Lebih Baik Daripada Mengobati!**
> Proses modifikasi pada perangkat MediaTek memiliki risiko menyebabkan hilangnya partisi modem/sinyal (`nvram` & `nvdata`). Jika partisi ini rusak atau terhapus, ponsel Anda akan mengalami **IMEI Hilang (Null)** dan tidak akan mendapatkan sinyal seluler.
> 
> **Aturan Emas Panduan Ini:**
> 1. **JANGAN PERNAH** melewatkan langkah **Backup Total Perawan** di Bab 2 sebelum menyentuh tool penulisan data seperti SP Flash Tool.
> 2. **JANGAN PERNAH** memilih opsi *Format All + Download* di SP Flash Tool saat downgrade di Bab 3. Selalu gunakan opsi *Download Only*.
> 3. Simpan file backup total Anda di tempat yang sangat aman (misalnya: Google Drive pribadi, Flashdisk, atau PC).
> 
> *Catatan Darurat: Jika Anda terlanjur melakukan kesalahan dan kehilangan IMEI tanpa memiliki backup, satu-satunya solusi komunitas adalah menyewa alat pihak ketiga seperti **UnlockTool** (alat berbayar yang dapat disewa harian dengan harga sangat murah) untuk melakukan re-write IMEI. Namun, mari kita hindari hal ini dengan mengikuti langkah backup secara disiplin.*

---

## 🗺️ Alur Kerja Modifikasi (Workflow)

```mermaid
graph TD
    A[01. Persiapan PC & Driver Resmi] --> B[02. BACKUP Total ROM Perawan]
    B --> C[03. Downgrade ke RUI 2.0 A.19]
    C --> D[04. Upgrade ke RUI 3.0 C.18]
    D --> E[05. Unlock Bootloader]
    E --> F[06. Flash Recovery Pilihan & vbmeta]
    F --> G[07. Clean Flash Custom ROM Pilihan]
    G --> H[Selesai & Booting ke Custom ROM]
```

---

## 📂 Daftar Isi & Navigasi Panduan

1. **[Bab 1: Persiapan Awal & Driver Resmi](01-persiapan-dan-driver.md)**
   * Instalasi Python, UsbDk, Driver Oppo USB, dan Platform-Tools (ADB & Fastboot) menggunakan tautan resmi developer.
2. **[Bab 2: Backup Total Firmware Perawan (Full Dump)](02-backup-total-perawan.md)**
   * LANGKAH PERTAMA & WAJIB: Cara membackup seluruh isi ponsel orisinal (*fresh stock*) menggunakan perintah `mtkclient` sebelum melakukan modifikasi apapun.
3. **[Bab 3: Downgrade Firmware ke RUI 2.0 (A.19)](03-downgrade-firmware.md)**
   * Langkah aman melakukan flashing downgrade menggunakan SP Flash Tool untuk basis modifikasi.
4. **[Bab 4: Unlock Bootloader (UBL)](04-unlock-bootloader.md)**
   * Membuka kunci bootloader menggunakan eksploit bypass BROM `mtkclient` CLI.
5. **[Bab 5: Pemasangan Custom Recovery Pilihan](05-custom-recovery.md)**
   * Konsep flashing Custom Recovery (TWRP/OrangeFox/PBRP) dan menonaktifkan enkripsi verifikasi (*vbmeta disable-verity*).
6. **[Bab 6: Flashing Custom ROM Bebas (AOSP)](06-flash-custom-rom.md)**
   * Langkah universal pembersihan sistem (*clean flash*), format data, dan instalasi ROM ZIP (RisingOS, LineageOS, dll.).
7. **[Alat Tempur: Daftar Unduhan Terpusat](daftar-unduhan.md)**
   * Kumpulan tautan download langsung dari situs resmi dan developer asli untuk semua perkakas oprek.

---

## ⚖️ Disclaimer (Pernyataan Penolakan Risiko)
*Segala bentuk modifikasi sistem Android dilakukan atas keinginan dan risiko Anda sendiri. Penulis panduan ini tidak bertanggung jawab atas kerusakan perangkat (bootloop, bricked, mati total) atau kehilangan data pribadi Anda. Pastikan Anda membaca dan memahami setiap langkah sebelum mempraktikkannya.*
