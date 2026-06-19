# Bab 5: Pemasangan Custom Recovery Pilihan

Dengan bootloader yang sudah terbuka (*Unlocked*), ponsel Realme 8 (RMX3085) Anda sekarang siap dipasangi recovery kustom (*custom recovery*). 

Di panduan ini, **Anda bebas memilih custom recovery** yang ingin digunakan sesuai preferensi Anda. Beberapa pilihan terpopuler di komunitas Realme 8 (nashc) antara lain:
*   **TWRP (Team Win Recovery Project)**: Pemulihan kustom klasik yang ramah pengguna.
*   **OrangeFox Recovery**: Sangat direkomendasikan karena memiliki fitur bawaan untuk melewati enkripsi dan antarmuka bertema gelap yang cantik.
*   **PitchBlack Recovery Project (PBRP)**: Modifikasi dari TWRP dengan segudang fitur tambahan dan kustomisasi.

---

## 🚨 Penting: Persyaratan Berkas `vbmeta.img`

Realme menggunakan sistem keamanan **Android Verified Boot (AVB)** untuk mendeteksi apakah sistem bawaan diubah. Jika Anda langsung mem-flash Custom Recovery tanpa menonaktifkan pemeriksaan ini, sistem keamanan akan mendeteksi modifikasi dan ponsel Anda akan loop di layar peringatan **"dm-verity corruption"**.

Untuk mengatasinya, Anda harus mengunduh berkas **`vbmeta.img`** khusus untuk menonaktifkan verifikasi (*disable verity & verification*).

---

## 🛠️ Langkah-Langkah Flashing Recovery & vbmeta

### Langkah 1: Persiapan Berkas di PC
1. Unduh berkas `.img` recovery pilihan Anda (twtp, orangefox, atau pbrp). Ubah nama file tersebut menjadi **`recovery.img`** untuk mempermudah pengetikan.
2. Unduh file **`vbmeta.img`** disable-verity (tautan ada di **[Daftar Unduhan](daftar-unduhan.md)**).
3. Salin berkas `recovery.img` dan `vbmeta.img` ke dalam folder **`platform-tools`** di PC Anda (folder tempat file `fastboot.exe` berada).

### Langkah 2: Masuk ke Mode Fastboot
1. Matikan ponsel Realme 8 Anda secara total.
2. Hubungkan kabel USB dari PC ke ponsel.
3. Tekan dan tahan tombol **Volume Down (-) + Power** secara bersamaan hingga layar ponsel menampilkan tulisan kecil di kiri bawah: **"FASTBOOT"** (atau Fastboot Mode).
4. Di PC Anda, buka Command Prompt (CMD) di dalam folder `platform-tools`.
5. Ketik perintah berikut untuk memastikan ponsel terdeteksi dalam mode Fastboot:
   ```bash
   fastboot devices
   ```
   *CMD harus memunculkan nomor seri ponsel Anda dengan keterangan `fastboot`.*

### Langkah 3: Eksekusi Flashing vbmeta (Disable Verity)
Jalankan perintah berikut untuk mem-flash `vbmeta` sekaligus mematikan fitur keamanan dm-verity:

```bash
fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img
```

*Tunggu hingga proses selesai, ditandai dengan log `OKAY` di CMD.*

### Langkah 4: Eksekusi Flashing Custom Recovery
Jalankan perintah berikut untuk menginstal recovery kustom pilihan Anda:

```bash
fastboot flash recovery recovery.img
```

*Tunggu hingga bar kemajuan selesai dan menampilkan log `OKAY`.*

---

## 🚨 PENTING: Langkah Booting Pertama ke Custom Recovery

> [!IMPORTANT]
> **JANGAN NYALAKAN PONSEL SECARA NORMAL!**
> Jika ponsel booting kembali ke sistem stock Realme UI secara normal, sistem operasi akan mendeteksi recovery kustom dan secara otomatis menulis ulang partisi recovery kembali ke Stock Recovery bawaan Realme. Anda harus langsung masuk ke Custom Recovery secara manual saat pertama kali selesai flash.

**Cara Masuk ke Custom Recovery Pertama Kali:**
1. Cabut kabel USB dari ponsel Anda.
2. Tekan dan tahan tombol **Volume Down (-) + Power** secara bersamaan.
3. Segera lepaskan tombol **Power** saat ponsel bergetar dan menampilkan logo Realme, tetapi **TETAP TAHAN tombol Volume Down (-)**.
4. Teruskan menahan tombol Volume Down (-) hingga layar menampilkan logo Custom Recovery pilihan Anda (TWRP/OrangeFox/PBRP).

---

## 🛠️ Langkah Awal di Dalam Custom Recovery

Setelah Anda berhasil masuk ke menu utama recovery:
1. Jika recovery meminta kata sandi (karena data terenkripsi), klik tombol **Cancel** atau **Skip**.
2. Masuk ke menu **Wipe > Format Data** (di beberapa recovery seperti OrangeFox, ada menu ikon tempat sampah lalu pilih Format Data).
3. Ketik kata **`yes`** di kolom yang disediakan, lalu tekan tombol centang biru di keyboard layar. Langkah ini akan menghapus seluruh sistem enkripsi partisi penyimpanan bawaan Realme UI agar recovery bisa membaca memori internal ponsel.
4. Setelah selesai, kembali ke menu utama recovery, pilih **Reboot**, lalu pilih **Recovery** untuk memulai ulang langsung ke recovery dengan memori internal yang bersih dan tidak terenkripsi.

Sekarang Custom Recovery pilihan Anda sudah terpasang secara permanen! Kita siap menuju langkah akhir di bab berikutnya: **[Bab 6: Flashing Custom ROM Bebas (AOSP)](06-flash-custom-rom.md)**.
