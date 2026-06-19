# Bab 6: Flashing Custom ROM Bebas (AOSP)

Ini adalah langkah akhir dari seluruh rangkaian oprek. Kita akan menghapus sistem operasi bawaan Realme UI dan menggantinya dengan **Custom ROM AOSP pilihan Anda** (seperti RisingOS, LineageOS, Pixel Experience, Evolution X, dll.) yang menawarkan performa lebih ringan, bebas bloatware, dan kustomisasi penuh.

Karena Anda sudah melakukan upgrade firmware ke **Realme UI 3.0 C.18** sebelum menginstal recovery, basis driver modem dan sensor ponsel Anda sudah sangat cocok untuk menjalankan ROM Android 12, 13, maupun 14 terbaru.

---

## 📋 Persiapan Sebelum Flashing
1. Pastikan baterai ponsel minimal **50%** untuk menghindari mati mendadak saat proses instalasi.
2. Unduh file **`.zip` Custom ROM pilihan Anda** (pilih versi *GAPPS* jika ingin langsung terpasang Google Play Store secara bawaan, atau versi *VANILLA* jika Anda ingin menginstal paket Google Apps secara terpisah/minimalis).
3. Siapkan media transfer, Anda bisa menggunakan salah satu metode berikut:
   * **Kabel USB PC-Ponsel** (memindahkan file via MTP langsung di recovery).
   * **USB OTG Flashdisk** (sangat direkomendasikan karena paling stabil).
   * **MicroSD Card** yang terpasang di ponsel.
   * **ADB Sideload** (mengirim file via CMD dari PC dengan perintah `adb sideload nama_file.zip`).

---

## 🛠️ Langkah-Langkah Flashing Custom ROM (Clean Flash)

### Langkah 1: Bersihkan Sistem Lama (Wipe)
Pembersihan partisi sangat penting agar tidak ada sisa file konfigurasi Realme UI lama yang menyebabkan konflik sistem (*dirty flash*).
1. Di dalam menu utama recovery Anda, masuk ke menu **Wipe > Advanced Wipe** (atau menu bersimbol tempat sampah).
2. Centang partisi berikut:
   * **Dalvik / Art Cache**
   * **Cache**
   * **Data**
3. Geser (*swipe*) tombol **Swipe to Wipe** di bagian bawah.
4. Setelah selesai, ketuk tombol *Back*.

### Langkah 2: Format Enkripsi Memori (Format Data)
Langkah ini wajib dilakukan agar penyimpanan internal tidak terkunci dan dapat terbaca oleh sistem operasi custom yang baru.
1. Masih di menu *Wipe*, pilih **Format Data**.
2. Ketik kata **`yes`** di kolom teks, lalu klik tanda centang.
3. Tunggu hingga proses selesai.
4. **PENTING**: Masuk ke menu utama recovery, pilih **Reboot**, lalu pilih **Recovery** untuk me-restart recovery agar partisi yang baru diformat terbaca dengan benar.

### Langkah 3: Pindahkan File ROM ke Ponsel
1. Hubungkan ponsel Anda ke PC menggunakan kabel USB.
2. PC Anda akan mendeteksi penyimpanan internal Realme 8 di File Explorer (karena MTP diaktifkan secara bawaan di recovery kustom).
3. Salin berkas `.zip` Custom ROM pilihan Anda ke memori internal ponsel (atau ke MicroSD/OTG).

### Langkah 4: Eksekusi Instalasi ROM (Flashing)
1. Di menu utama recovery, pilih **Install** (atau **Flash**).
2. Arahkan ke tempat Anda menyimpan file zip ROM tadi (Internal Storage, MicroSD, atau USB OTG).
3. Ketuk file zip Custom ROM tersebut.
4. Geser tombol **Swipe to confirm Flash** untuk memulai instalasi.
5. Proses instalasi ROM akan berjalan. Proses ini biasanya memakan waktu sekitar 3 hingga 7 menit. Jangan menekan tombol apa pun selama proses berjalan.
6. Setelah selesai, Anda akan melihat pesan sukses di bagian atas layar.

### Langkah 5: Reboot System!
1. (Opsional) Jika Anda menggunakan versi Vanilla dan ingin menggunakan Google Services, flash zip GApps yang kompatibel sebelum langkah reboot.
2. Jika sudah selesai, pilih tombol **Reboot System** di kanan bawah.
3. Ponsel Anda akan menyala kembali. Booting pertama akan menampilkan boot animation ROM pilihan Anda. Proses ini memakan waktu kurang lebih **5-10 menit**. Harap bersabar.

---

## 🚀 Pilihan Metode Rooting (Opsional)
Jika Anda ingin mendapatkan hak akses root pada Custom ROM pilihan Anda:

1. **Magisk (Universal)**:
   * Unduh **`Magisk.apk`** versi terbaru dari repositori resmi GitHub Magisk.
   * Ubah ekstensi file `Magisk.apk` menjadi **`Magisk.zip`** (ganti `.apk` menjadi `.zip`).
   * Masuk kembali ke Custom Recovery (Power + Volume Down saat ponsel mati).
   * Pilih **Install**, pilih file `Magisk.zip` tadi, lalu swipe untuk flash. Reboot ponsel Anda.
2. **KernelSU**:
   * Jika kernel custom ROM yang Anda pasang mendukung KernelSU secara bawaan, Anda tidak perlu men-flash apa pun di recovery.
   * Cukup unduh dan pasang aplikasi **`KernelSU.apk`** di ponsel Anda untuk mengelola perizinan root.
3. **APatch**:
   * Alternatif modern pengganti Magisk/KernelSU yang bekerja dengan cara menambal (*patching*) berkas `boot.img` atau `init_boot.img` dari ROM Anda secara langsung.

Selamat! Realme 8 Anda kini sudah bertransformasi menggunakan Custom ROM pilihan Anda. Nikmati performa maksimal dan kustomisasi tanpa batas pada ponsel Anda!
