# Bab 3: Downgrade Firmware ke Realme UI 2.0 (A.19)

Untuk melakukan unlock bootloader secara tidak resmi (*unofficial*) menggunakan bypass BROM dan menghindari error ketidakcocokan partisi saat flashing recovery, basis firmware paling aman dan stabil untuk Realme 8 (RMX3085) adalah **Realme UI 2.0 versi A.19 (Android 11)**. 

Di bab ini, kita akan melakukan downgrade dari versi Realme UI Anda saat ini (RUI 3.0 atau RUI 4.0) ke versi A.19 menggunakan **SP Flash Tool**.

---

## ⚠️ Peringatan Sangat Penting Sebelum Memulai

> [!CAUTION]
> **BAHAYA KEHILANGAN IMEI (SINYAL MATI TOTAL)**
> Di dalam SP Flash Tool, ada pilihan menu drop-down mode flashing. 
> 
> * **HANYA GUNAKAN mode "Download Only"**.
> * **JANGAN PERNAH** memilih mode **"Format All + Download"** atau **"Firmware Upgrade"**.
> 
> Memilih opsi *Format All + Download* akan memformat habis seluruh partisi flash ponsel Anda, termasuk partisi khusus NVRAM dan NVDATA yang menyimpan nomor IMEI unik ponsel Anda. Jika ini terhapus, ponsel Anda akan kehilangan sinyal selamanya (IMEI Null) kecuali Anda melakukan re-write IMEI dengan alat khusus di konter.
> 
> **PASTIKAN** Anda sudah menyelesaikan **[Bab 2: Backup Total Firmware Perawan](02-backup-total-perawan.md)** sebelum melanjutkan flashing ini.

---

## 📥 Persiapan File
Pastikan Anda sudah mengunduh file-file berikut di PC Anda (Tautan ada di **[Daftar Unduhan](daftar-unduhan.md)**):
* ROM Stock Realme UI 2.0 A.19 (format file scatter, biasanya di dalamnya terdapat file `MT6785_Android_scatter.txt`).
* SP Flash Tool khusus MediaTek.
* `mtkclient` untuk mem-bypass keamanan DA/SLA MediaTek.

---

## 🛠️ Langkah-Langkah Flashing Downgrade

### Langkah 1: Ekstrak ROM dan SP Flash Tool
1. Ekstrak file ROM Stock A.19 ke dalam sebuah folder di PC Anda.
2. Ekstrak SP Flash Tool (versi terbaru yang kompatibel untuk MT6785) ke folder lain.

### Langkah 2: Konfigurasi SP Flash Tool
1. Buka folder SP Flash Tool dan jalankan aplikasi **`flash_tool.exe`** dengan cara klik kanan lalu pilih *Run as Administrator*.
2. Pada bagian **Scatter-loading File**, klik tombol **Choose** di sebelah kanan.
3. Arahkan ke folder hasil ekstrak ROM A.19 tadi, lalu pilih file scatter **`MT6785_Android_scatter.txt`**.
4. Tunggu beberapa saat hingga SP Flash Tool selesai memproses dan menampilkan daftar partisi di kolom bawah.
5. **VERIFIKASI KEMBALI**: Pastikan opsi mode flashing di bagian atas daftar partisi menunjukkan **"Download Only"**.

<p align="center">
  <i>Pastikan mode terpilih adalah "Download Only". Jangan pernah mencentang opsi format.</i>
</p>

### Langkah 3: Melakukan Bypass Proteksi BROM
Ponsel MediaTek modern dilengkapi dengan proteksi Boot ROM (SLA/DA) agar tidak bisa sembarangan di-flash dengan alat gratis. Kita perlu mem-bypass proteksi ini agar SP Flash Tool bisa menulis data ke ponsel.
1. Buka Command Prompt (CMD) di dalam folder `mtkclient`.
2. Jalankan perintah bypass payload berikut:
   ```bash
   python mtk payload
   ```
3. CMD akan menampilkan pesan: *"Waiting for device in BROM mode..."*
4. Pastikan Realme 8 Anda dalam keadaan **mati total**.
5. Tekan dan tahan tombol **Volume Up (+) + Volume Down (-)** secara bersamaan, lalu hubungkan ponsel ke PC menggunakan kabel USB.
6. Lepaskan tombol volume segera setelah CMD mendeteksi ponsel Anda dan menampilkan teks proses bypass sukses (ditandai dengan munculnya informasi koneksi chip MT6785).

### Langkah 4: Memulai Proses Flashing
1. Kembali ke aplikasi **SP Flash Tool** yang sudah kita siapkan di Langkah 2.
2. Klik tombol **Download** (ikon panah hijau mengarah ke bawah).
3. Karena proteksi BROM sudah di-bypass oleh `mtkclient` di latar belakang, SP Flash Tool akan langsung mengenali ponsel dan memulai proses flashing (bar kemajuan berwarna kuning/merah akan mulai berjalan di bagian bawah).
4. Tunggu hingga proses flashing selesai 100%. Setelah selesai, akan muncul jendela pop-up dengan lingkaran hijau kecil bertuliskan **"Download Ok"**.
5. Cabut kabel USB dari ponsel Anda.
6. Tekan dan tahan tombol **Power** selama kurang lebih 10-15 detik untuk menyalakan ponsel Anda. Proses booting pertama setelah flash ulang biasanya memakan waktu sekitar 3 hingga 5 menit.

---

## ⚡ Langkah Setelah Downgrade Sukses: Upgrade ke RUI 3.0 C.18

Setelah ponsel Anda menyala di Realme UI 2.0 (Android 11):
1. **Lakukan Upgrade ke Realme UI 3.0 C.18 (Android 12)**:
   * **Metode OTA**: Sambungkan ke Wi-Fi, lalu periksa pembaruan sistem bawaan Realme UI dan lakukan update hingga ponsel berada di versi **RUI 3.0 C.18**.
   * **Metode Lokal (Manual)**: Unduh berkas OTA C.18 (tautan ada di **[Daftar Unduhan](daftar-unduhan.md)**), pindahkan ke penyimpanan internal ponsel, lalu lakukan instalasi pembaruan lokal melalui menu pembaruan bawaan ponsel.
   * *Catatan: Upgrade ke C.18 sangat krusial agar driver modem, sensor, dan firmware internal ponsel diperbarui ke versi Android 12, yang merupakan basis yang tepat dan stabil untuk menjalankan Custom ROM Android 12/13/14.*
2. Setelah ponsel menyala di Realme UI 3.0 C.18, aktifkan kembali **USB Debugging** dan **OEM Unlocking** di Opsi Developer (lihat Bab 1 jika lupa caranya).
3. Sambungkan ponsel ke PC dan ketik `adb devices` di CMD untuk memastikan koneksi siap untuk langkah berikutnya.

Sekarang ponsel Anda sudah berada di versi firmware basis yang tepat. Kita akan berlanjut ke bab berikutnya: **[Bab 4: Unlock Bootloader (UBL)](04-unlock-bootloader.md)**.
