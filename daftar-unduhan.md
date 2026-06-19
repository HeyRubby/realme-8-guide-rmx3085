# Alat Tempur: Daftar Unduhan Terpusat 📥

Halaman ini berisi daftar tautan unduhan (*download links*) resmi langsung dari pengembang asli (*developer*) untuk semua berkas, driver, firmware, dan perkakas yang dibutuhkan sepanjang proses modifikasi Realme 8 (RMX3085) ini. 

Daftar ini ditata agar mudah diperbarui jika sewaktu-waktu ada tautan yang kedaluwarsa (*outdated*).

---

## 💻 1. Perkakas & Driver Sistem PC (Resmi)

| Nama Berkas / Alat | Tautan Unduhan Resmi | Deskripsi / Kegunaan |
| :--- | :--- | :--- |
| **Python (3.10+)** | [Python Official Website](https://www.python.org/downloads/) | Lingkungan eksekusi untuk menjalankan skrip `mtkclient`. |
| **Oppo USB Driver (VCOM)** | [Oppo USB Driver Official Site](https://oppousbdriver.com/) | Driver USB VCOM agar Windows mengenali chip MTK di ponsel Oppo/Realme. |
| **UsbDk (USB Development Kit)** | [GitHub daynix/UsbDk Releases](https://github.com/daynix/UsbDk/releases) | Driver agar Windows memberikan izin penuh bagi Python untuk berkomunikasi langsung dengan BROM port. |
| **Android Platform-Tools** | [Google Developer Platform-Tools](https://developer.android.com/tools/releases/platform-tools?hl=id) | Berisi utility command-line penting `adb` dan `fastboot` terupdate dari Google. |
| **MTK Client (Official)** | [GitHub bkerler/mtkclient](https://github.com/bkerler/mtkclient) | Repositori resmi pengembang mtkclient. Unduh source code sebagai ZIP untuk dijalankan di Python. |
| **SP Flash Tool** | [Smart Phone Flash Tool](https://androidmtk.com/smart-phone-flash-tool) | Perkakas untuk melakukan flashing Stock ROM dan downgrade firmware. |

---

## 💾 2. Firmware Stock Realme (RMX3085)

*   **Realme UI 2.0 A.19 Stock Firmware (Scatter Format)**:
    *   Tautan Unduhan: [Mirror Google Drive A.19](https://drive.google.com/file/d/1Iy2hwZ0mHQtpHgpyRDRHMZv13FTTvups/view?usp=share_link) atau cari berkas berkode `RMX3085_11_A.19` di repositori firmware komunitas (seperti Android File Host atau firmware.vip).
*   **Realme UI 3.0 C.18 OTA/Firmware**:
    *   Tautan Unduhan: [Mirror Google Drive C.18](https://drive.google.com/file/d/1YHSIr4itg_5dPE2IbWAH9N8g6L5CGmaG/view?usp=drive_link) atau update manual melalui menu pembaruan sistem bawaan Realme UI setelah berhasil menyalakan A.19.

---

## 🧩 3. Custom Recovery & Keamanan (Bypass Verity)

*   **Custom Recovery RMX3085 (TWRP/OrangeFox/PBRP)**:
    *   Tautan Unduhan: [Realme 8 4G Recoveries Page](https://realme8.dry.nl.eu.org/Recoveries) atau cari di situs resmi [TWRP Project](https://twrp.me/) / [OrangeFox Website](https://orangefox.download/).
*   **Blank / Patched vbmeta.img**:
    *   Tautan Unduhan: [vbmeta image by bengris32](https://github.com/bengris32/releases/releases/download/arrow-1.1/vbmeta.img) (berfungsi untuk menonaktifkan deteksi verifikasi sistem agar custom recovery tidak menyebabkan bootloop).

---

## ⚡ 4. Custom ROM & Rooting

*   **Custom ROM AOSP untuk Realme 8**:
    *   Tautan Unduhan: [Realme 8 4G Community Site](https://realme8.dry.nl.eu.org) atau gabung ke [Telegram Group Realme 8 AOSP](https://t.me/Realme8AOSPGroup) untuk mendapatkan katalog custom ROM terbaru (RisingOS, LineageOS, Pixel Experience, dll.).
*   **Magisk Manager (Aplikasi Pengelola Root)**:
    *   Tautan Unduhan: [Official GitHub Magisk Releases](https://github.com/topjohnwu/Magisk/releases/) (selalu gunakan tautan ini untuk menghindari Magisk palsu/malware).
*   **KernelSU (Root tingkat Kernel)**:
    *   Tautan Unduhan: [Official GitHub KernelSU Releases](https://github.com/tiann/KernelSU/releases) (jika didukung oleh kernel custom ROM Anda).

---

> [!TIP]
> Jika ada salah satu tautan mirror di atas yang mati, silakan tanyakan di forum komunitas [Realme 8 AOSP Group di Telegram](https://t.me/Realme8AOSPGroup). Anggota komunitas biasanya sangat aktif membagikan mirror baru untuk file driver atau firmware stock RMX3085.
