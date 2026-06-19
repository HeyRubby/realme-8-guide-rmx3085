# Bab 2: Backup Total Firmware Perawan (Full Dump)

> [!CAUTION]
> **JANGAN LEWATKAN LANGKAH INI!**
> Langkah ini harus dilakukan **SEBELUM** Anda menggunakan SP Flash Tool, melakukan downgrade, upgrade, atau membuka kunci bootloader (UBL). Ponsel Anda saat ini masih dalam kondisi murni bawaan pabrik (perawan/fresh). Jika Anda membuat salinan mentahnya sekarang, Anda memiliki jaminan pemulihan 100% jika terjadi kesalahan fatal (*brick* total atau IMEI hilang) di kemudian hari.

Di bab ini, kita akan membuat salinan mentah (*Full Dump*) dari seluruh partisi sistem Realme 8 Anda menggunakan **mtkclient**.

---

## 💾 Mengapa Harus Backup Total (Full Dump)?

Membackup partisi modem (`nvram`/`nvdata`) saja terkadang tidak cukup jika partisi preloader atau sistem keamanan partisi (`lk`/`seccfg`) Anda rusak parah akibat salah flash. Dengan metode **Full Dump (Read Logical)**, kita menyalin setiap partisi fisik dan logis yang ada di ponsel Anda ke komputer.

Untuk menghemat kapasitas penyimpanan PC dan mempercepat proses, kita akan **mengecualikan partisi `userdata`** (partisi yang menampung file pribadi seperti foto, video, dan unduhan Anda yang berukuran sangat besar). Partisi data pribadi ini sebaiknya Anda cadangkan secara manual ke Google Drive, PC, atau media eksternal lainnya.

---

## 🛠️ Langkah-Langkah Backup Total (Full Dump)

### Langkah 1: Persiapan Folder di PC
1. Buat folder baru di komputer Anda dengan nama **`Realme8_Backup_Perawan`** (misalnya di `C:\Realme8_Backup_Perawan`).
2. Pastikan PC memiliki ruang penyimpanan kosong minimal **30 GB - 50 GB** untuk menampung file dump sistem.

### Langkah 2: Menghubungkan Ponsel ke PC dalam Mode BROM
1. Pastikan ponsel Realme 8 Anda dalam keadaan **mati total** dan tidak terhubung ke USB.
2. Buka Command Prompt (CMD) di dalam folder `mtkclient` di PC Anda.
3. Jalankan perintah berikut untuk menguji koneksi BROM mtkclient:
   ```bash
   python mtk printgpt
   ```
4. Tekan dan tahan tombol **Volume Up (+) + Volume Down (-)** secara bersamaan pada ponsel, lalu colokkan kabel USB dari PC ke ponsel.
5. Segera lepaskan tombol volume setelah CMD menampilkan tabel partisi GPT ponsel Anda. Ini menandakan mtkclient berhasil mengunci port BROM ponsel Anda.

### Langkah 3: Eksekusi Perintah Dump (Read Logical)
Cabut kembali kabel USB dari ponsel, pastikan ponsel mati total. Jalankan perintah berikut di CMD untuk memulai proses backup total dengan melewati partisi data pengguna:

```bash
python mtk rl --skip userdata C:\Realme8_Backup_Perawan
```

1. CMD akan menampilkan kembali status: *"Waiting for device in BROM mode..."*
2. Tekan dan tahan tombol **Volume Up (+) + Volume Down (-)**, hubungkan kabel USB, dan lepaskan tombol volume saat proses deteksi berhasil.
3. Skrip python `mtkclient` akan mulai membaca seluruh partisi satu per satu (seperti `preloader`, `boot`, `recovery`, `super`, `nvram`, `nvdata`, `opporeserve`, dll.) dan menyimpannya sebagai file `.img` di folder target Anda.
4. **Harap Bersabar**: Proses ini memakan waktu sekitar **15 hingga 30 menit** tergantung kecepatan baca penyimpanan ponsel dan port USB PC Anda. Jangan mencabut kabel USB atau menutup CMD selama proses berlangsung.
5. Proses selesai ditandai dengan kembalinya kolom input teks perintah di CMD Anda.

---

## 🔍 Cara Verifikasi Hasil Dump
Buka folder `C:\Realme8_Backup_Perawan` di PC Anda dan pastikan:
1. Terdapat puluhan berkas `.img` yang sesuai dengan daftar partisi sistem.
2. **Ukuran berkas tidak boleh 0 KB**. Berkas besar seperti `super.img` (sistem utama) akan berukuran beberapa Gigabyte, sedangkan berkas penting seperti `nvram.img` atau `recovery.img` biasanya berukuran megabyte (MB).
3. Kompres folder tersebut menjadi format `.zip` atau `.rar` dan simpan di tempat yang aman (misalnya harddisk eksternal atau Google Drive).

---

## 🔄 Cara Restore Total (Unbrick / Emergency Recovery)
Jika di masa mendatang ponsel Anda mengalami mati total (*hard brick*), tidak bisa masuk fastboot, atau IMEI-nya hilang, Anda dapat mengembalikan ponsel Anda ke kondisi murni saat ini dengan perintah restore berikut:

1. Buka CMD di folder `mtkclient`.
2. Jalankan perintah:
   ```bash
   python mtk wl C:\Realme8_Backup_Perawan
   ```
3. Hubungkan ponsel dalam mode BROM (tahan tombol volume + & - dan colok USB).
4. `mtkclient` akan menulis kembali semua partisi perawan tersebut ke ponsel Anda.

Jika verifikasi backup total telah selesai dan aman, Anda sekarang bebas dan aman 100% untuk memulai modifikasi! Mari kita lanjut ke **[Bab 3: Downgrade Firmware ke RUI 2.0 (A.19)](03-downgrade-firmware.md)**.
