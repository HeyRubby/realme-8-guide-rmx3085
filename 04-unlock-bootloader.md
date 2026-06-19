# Bab 4: Unlock Bootloader (UBL)

Setelah Anda menyelesaikan langkah backup total dan menyiapkan basis firmware Realme UI 3.0 C.18 Anda dengan aman, langkah berikutnya adalah membuka kunci bootloader (*Unlock Bootloader* / UBL). 

Karena aplikasi *Deep Testing* resmi Realme sering kali mengalami gangguan server atau tidak mendukung versi Android terbaru secara langsung, kita akan menggunakan cara alternatif yang sangat ampuh dan cepat: **Bypass BROM via `mtkclient`**.

---

## 🚨 Peringatan Penting Sebelum Melakukan UBL

> [!WARNING]
> * **SEMUA DATA AKAN DIHAPUS**: Proses membuka bootloader akan memicu factory reset otomatis yang menghapus seluruh data internal ponsel Anda (foto, video, aplikasi, dll.).
> * **GARANSI RESMI BATAL**: Membuka kunci bootloader secara resmi maupun tidak resmi akan menghapus garansi dari Realme.

---

## 🛠️ Langkah-Langkah Unlock Bootloader

Proses ini dilakukan melalui antarmuka Command Line (CLI) pada tool `mtkclient` resmi yang sudah kita bypass ke mode BROM.

### Langkah 1: Siapkan Ponsel & PC
1. Buka **Command Prompt (CMD)** di PC Anda dan masuk ke direktori folder `mtkclient`.
2. Pastikan ponsel Realme 8 Anda dalam keadaan **mati total** (cabut kabel USB jika masih terhubung).

### Langkah 2: Jalankan Perintah Unlock Bootloader
Jalankan perintah berikut di CMD untuk mengirim instruksi pembukaan konfigurasi keamanan (*security config*) ke bootloader:

```bash
python mtk da seccfg unlock
```

1. CMD akan menampilkan teks: *"Waiting for device in BROM mode..."*
2. Tekan dan tahan tombol **Volume Up (+) + Volume Down (-)** secara bersamaan pada ponsel Anda.
3. Hubungkan ponsel ke PC menggunakan kabel USB.
4. Segera lepaskan kedua tombol volume setelah CMD mendeteksi ponsel Anda.
5. `mtkclient` akan mengirim payload bypass BROM, membuka kunci keamanan, dan memodifikasi konfigurasi perangkat. Jika berhasil, CMD akan menampilkan log sukses seperti berikut:
   ```text
   [da] SecCfg: Unlocking device...
   [da] SecCfg: Device is unlocked!
   ```

### Langkah 3: Bersihkan Partisi Userdata & Metadata (Mencegah Bootloop)
Setelah bootloader berhasil dibuka, partisi penyimpanan internal harus dibersihkan untuk menghindari masalah enkripsi yang menyebabkan bootloop pada saat booting pertama. Jalankan perintah berikut:

```bash
python mtk e metadata,userdata
```

1. CMD akan menampilkan kembali status *"Waiting for device..."*
2. Jika koneksi ponsel terputus, cukup cabut kabel, pastikan ponsel mati, tahan tombol volume (+ dan -), lalu colokkan kabel kembali.
3. Proses ini akan memformat partisi data dan metadata ke kondisi bersih (*clean state*).

---

## 🔍 Cara Memverifikasi Status Bootloader Unlocked

1. Cabut kabel USB dari ponsel Anda.
2. Nyalakan ponsel dengan menekan tombol **Power** selama 3-5 detik.
3. Pada saat ponsel menyala, perhatikan bagian kiri atas layar. Anda harus melihat teks peringatan kecil berwarna oranye selama 5 detik yang bertuliskan:
   ```text
   Orange State
   Your device has been unlocked and can't be trusted.
   Your device will boot in 5 seconds.
   ```
4. Munculnya teks **"Orange State"** ini adalah bukti mutlak bahwa bootloader Realme 8 Anda telah berhasil dibuka (*Unlocked*).
5. Ponsel akan melakukan booting ke sistem Realme UI 3.0 C.18 dan melakukan pengaturan ulang pabrik (*Factory Reset*). Tunggu hingga ponsel masuk ke layar penyiapan bahasa.

Sekarang gerbang keamanan Realme 8 Anda sudah terbuka lebar! Kita bisa melanjutkan ke bab selanjutnya untuk memasang custom recovery: **[Bab 5: Pemasangan Custom Recovery Pilihan](05-custom-recovery.md)**.
