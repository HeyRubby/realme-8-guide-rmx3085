# Bab 1: Persiapan Lingkungan PC & Driver Resmi

Sebelum memulai proses modifikasi pada Realme 8 Anda, sangat penting untuk menyiapkan PC atau Laptop Anda agar dapat mendeteksi ponsel dalam berbagai mode koneksi (ADB, Fastboot, dan BROM). Driver yang salah atau tidak terpasang dengan benar adalah penyebab 90% kegagalan modifikasi.

Di bab ini, kita akan menyiapkan semua alat tempur menggunakan **sumber unduhan resmi** dari masing-masing developer untuk menjamin keamanan berkas.

---

## 🛠️ Alat Tempur Resmi yang Diperlukan di PC

Anda harus mengunduh dan menyiapkan beberapa perangkat lunak berikut. (Tautan unduhan langsung dari situs resmi/developer dapat ditemukan di halaman **[Daftar Unduhan](daftar-unduhan.md)**).

1. **Python (versi 3.10 ke atas)**: Diperlukan sebagai interpreter untuk menjalankan perkakas `mtkclient`.
2. **Oppo USB Driver (VCOM)**: Driver khusus dari Oppo/Realme agar PC mengenali chip MT6785 (Helio G95) dalam mode serial UART.
3. **UsbDk (USB Development Kit)**: Driver krusial Windows agar Python bisa langsung mengambil alih koneksi USB saat ponsel masuk ke mode BROM tanpa diganggu driver bawaan Windows.
4. **Android SDK Platform-Tools**: Berisi perintah resmi `adb` dan `fastboot` terupdate dari Google.
5. **MTK Client (Official)**: Repositori skrip bypass proteksi BROM buatan developer *bkerler*.

---

## 📋 Langkah-Langkah Instalasi

### Langkah 1: Instalasi Python
1. Unduh installer Python versi terbaru dari [Situs Resmi Python](https://www.python.org/downloads/) atau langsung melalui Microsoft Store.
2. **PENTING**: Jika menggunakan installer manual (`.exe`), pastikan Anda mencentang opsi **"Add Python to PATH"** di bagian bawah jendela installer sebelum menekan tombol *Install*.
3. Buka **Command Prompt (CMD)** di PC Anda dan jalankan perintah berikut untuk memastikan Python terpasang dengan benar:
   ```bash
   python --version
   ```

### Langkah 2: Instalasi Oppo USB Driver (VCOM)
1. Unduh driver dari situs resmi [Oppo USB Driver](https://oppousbdriver.com/).
2. Ekstrak file zip dan jalankan file `.exe` installer.
3. Ikuti petunjuk di layar untuk memasang driver USB VCOM ke sistem Windows Anda.

### Langkah 3: Instalasi UsbDk (Krusial untuk Windows)
Tanpa UsbDk, Windows akan otomatis mendeteksi ponsel BROM mode sebagai port serial biasa (COM Port) dan akan mengunci aksesnya sehingga `mtkclient` tidak bisa berkomunikasi dengan ponsel.
1. Unduh installer `.msi` UsbDk versi terbaru dari repositori resmi [GitHub daynix/UsbDk Releases](https://github.com/daynix/UsbDk/releases).
2. Jalankan installer dan ikuti petunjuknya hingga selesai.
3. **Wajib restart PC Anda** setelah instalasi UsbDk selesai.

### Langkah 4: Setup Platform-Tools (ADB & Fastboot)
1. Unduh Platform-Tools untuk Windows dari [Google Developer Site](https://developer.android.com/tools/releases/platform-tools?hl=id).
2. Ekstrak isi zip (sebuah folder bernama `platform-tools`) ke direktori yang mudah dijangkau, misalnya di `C:\platform-tools`.
3. Agar perintah `adb` dan `fastboot` bisa dijalankan dari folder mana saja, tambahkan jalurnya ke Windows PATH:
   * Cari **"Edit the system environment variables"** di menu Start Windows.
   * Klik tombol **Environment Variables...**.
   * Di bagian *System variables*, cari variabel bernama **Path**, lalu klik **Edit...**.
   * Klik **New**, lalu masukkan jalur folder Anda (contoh: `C:\platform-tools`).
   * Klik **OK** pada semua jendela untuk menyimpan.

### Langkah 5: Setup MTK Client Resmi
1. Unduh kode sumber MTK Client resmi dalam bentuk zip dari [GitHub bkerler/mtkclient](https://github.com/bkerler/mtkclient) atau unduh langsung zip-nya.
2. Ekstrak file zip tersebut ke direktori PC Anda (misalnya di `C:\mtkclient`).
3. Buka CMD di dalam folder hasil ekstrak tersebut, lalu jalankan perintah berikut untuk mengunduh semua library python yang dibutuhkan:
   ```bash
   pip3 install -r requirements.txt
   ```

---

## 📱 Langkah Persiapan di Ponsel (Realme 8)

1. Nyalakan ponsel Anda dan masuk ke **Pengaturan (Settings)**.
2. Masuk ke **Tentang Perangkat (About Device) > Versi (Version)**.
3. Ketuk **Nomor Versi (Build Number)** sebanyak 7 kali berturut-turut hingga muncul pesan *"Anda kini seorang pengembang"*.
4. Kembali ke menu Pengaturan utama, cari dan masuk ke **Pengaturan Tambahan (Additional Settings) > Opsi Developer (Developer Options)**.
5. Aktifkan opsi **OEM Unlocking** (Buka kunci OEM).
6. Aktifkan opsi **USB Debugging**.

---

## 🔗 Verifikasi Koneksi Pertama Anda
1. Hubungkan Realme 8 Anda ke PC menggunakan kabel data USB original.
2. Buka CMD di PC Anda, lalu ketik:
   ```bash
   adb devices
   ```
3. Perhatikan layar ponsel Anda, akan muncul dialog izin kunci USB. Centang **"Always allow from this computer"** lalu pilih **Allow**.
4. Di CMD, perintah tadi harus menghasilkan nomor seri ponsel Anda diikuti dengan tulisan `device`.

Jika koneksi di atas berhasil, PC Anda sekarang sudah siap untuk melangkah ke bab berikutnya!
