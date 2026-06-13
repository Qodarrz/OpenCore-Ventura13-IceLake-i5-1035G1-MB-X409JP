# Hackintosh macOS Ventura - Intel Core i5-1035G1 (Ice Lake)

Repositori ini berisi folder EFI OpenCore untuk instalasi macOS Ventura pada laptop dengan prosesor Intel Generasi ke-10 (Ice Lake). EFI ini dirancang khusus untuk mengatasi *kernel panic* bawaan Ice Lake dan memastikan instalasi bisa mencapai GUI (macOS Recovery).

## 💻 Spesifikasi Hardware

| Komponen | Spesifikasi | Status di macOS |
| :--- | :--- | :--- |
| **Prosesor** | Intel Core i5-1035G1 (Ice Lake) | ✅ Bekerja |
| **iGPU** | Intel Iris Plus Graphics G1 | ✅ Bekerja |
| **dGPU** | NVIDIA GeForce MX330 | ❌ Tidak Didukung (Disabled) |
| **SATA Controller**| Intel Ice Lake-LP SATA (`8086:34d3`) | ⚠️ Isu Ventura (Lihat Catatan) |
| **NVMe Controller**| Realtek RTS5765DL | ❌ Tidak Didukung (Kernel Panic/Hidden)|
| **Wi-Fi** | Intel CNVi Wi-Fi | ✅ Bekerja (`AirportItlwm.kext` versi Ventura) |

---

## 🛠️ Perbaikan & Modifikasi Khusus (Changelog)

Konfigurasi ini memiliki beberapa penyesuaian *advanced* yang tidak ada di *guide* standar:

### 1. Fix Kernel Panic `Non-monotonic time` (Ice Lake Bug)
macOS Ventura memiliki *bug* manajemen *multithreading* pada prosesor Ice Lake yang menyebabkan *kernel panic* saat proses *booting*.
- **Solusi:** Menambahkan driver `ResetTSCAdjust.efi` ke dalam struktur `EFI/OC/Drivers` dan menonaktifkan `CpuTscSync.kext` serta `TSCAdjustReset.kext` agar sinkronisasi *clock* CPU bisa berjalan normal sebelum macOS mengambil alih.

### 2. Fix Wi-Fi Intel di Ventura
- Menggunakan `AirportItlwm.kext` versi khusus Ventura. Kext ini memungkinkan Wi-Fi untuk langsung bekerja secara *native* di dalam menu Recovery tanpa memerlukan aplikasi tambahan (seperti HeliPort) atau USB Tethering.

### 3. Patch SATA Controller (Ice Lake `8086:34d3`)
Apple telah menghapus dukungan untuk *driver* SATA lawas di macOS Ventura.
- **Modifikasi:** Menggunakan Kext dan patch ACPI `SAT0 to SATA` yang disesuaikan untuk memaksa macOS membaca controller bawaan motherboard (meskipun sistem Ventura sangat agresif memblokirnya).

---

## ⚠️ Catatan Penting Mengenai Penyimpanan (Storage)

### Isu NVMe (Realtek)
Drive NVMe bermerk Realtek (seperti `RTS5765DL`) atau Micron **TIDAK DIDUKUNG** oleh macOS. Drive ini dapat menyebabkan *kernel panic* secara acak atau benar-benar tidak terdeteksi oleh Disk Utility. Sangat disarankan untuk menonaktifkan drive ini melalui kustomisasi ACPI (SSDT) atau menggantinya dengan NVMe yang didukung (misal: WD Blue SN550/SN570).

### Isu SATA (HDD/SSD Internal)
Kernel macOS Ventura sangat agresif dalam memblokir *controller* SATA Ice Lake. Jika harddisk/SSD SATA Anda tetap tidak muncul di Disk Utility:
1. Pastikan BIOS sudah diatur ke **AHCI Mode** (Bukan Intel RST/VMD).
2. Format partisi target instalasi menjadi **FAT32** melalui Linux/Windows sebelum masuk ke installer macOS.
3. **WORKAROUND PASTI BERHASIL:** Gunakan kabel atau *enclosure* **SATA to USB 3.0**. Colokkan HDD/SSD Anda melalui port USB. Karena driver USB bersifat universal di macOS, disk akan 100% terbaca untuk diinstal. Setelah instalasi selesai, kembalikan disk ke dalam laptop.

---

## ⚙️ Pengaturan BIOS yang Wajib

Pastikan konfigurasi BIOS Anda sudah diatur seperti berikut sebelum melakukan *booting* menggunakan USB OpenCore:

*   **SATA Mode:** `AHCI`
*   **VMD / Intel Rapid Storage:** `Disabled`
*   **VT-d:** `Disabled`
*   **Secure Boot:** `Disabled`
*   **Fast Boot:** `Disabled`
*   **CFG Lock:** `Disabled` (Jika tidak ada opsinya, biarkan Quirk `AppleXcpmCfgLock` = `True` di `config.plist`)

---

## 🚀 Persiapan USB & Cara Penggunaan

Sebelum menyalin EFI ini, Anda memerlukan *flashdisk* yang berisi _Recovery Image_ dari macOS Ventura.

### 1. Membuat USB Recovery macOS Ventura
Jika Anda pengguna Linux/Windows, Anda bisa mengunduh _Recovery Image_ resmi Apple menggunakan script `macrecovery.py` bawaan OpenCore:
1. Format *flashdisk* Anda dengan skema **FAT32** (MBR atau GPT).
2. Download **[OpenCorePkg](https://github.com/acidanthera/OpenCorePkg/releases)** terbaru. Ekstrak dan buka folder `Utilities/macrecovery/`.
3. Buka Terminal/Command Prompt di folder tersebut, lalu jalankan perintah ini (untuk Ventura):
   ```bash
   python3 macrecovery.py -b Mac-4B682C642B45593E -m 00000000000000000 download
   ```
   *(Ganti Board ID `-b` jika Anda menggunakan versi OpenCore terbaru yang mereferensikan model lain untuk Ventura).*
4. Setelah selesai, akan muncul file `BaseSystem.dmg` dan `BaseSystem.chunklist`.
5. Buat folder baru bernama `com.apple.recovery.boot` di *root flashdisk* Anda. Pindahkan kedua file tersebut ke dalam folder ini.

### 2. Memasang EFI
1. *Clone* atau *Download* repositori ini.
2. Salin folder `EFI` dari repositori ini dan letakkan berdampingan dengan folder `com.apple.recovery.boot` di *flashdisk* Anda.
3. Struktur *flashdisk* akhir harus terlihat seperti ini:
   ```text
   USB Flashdisk/
   ├── com.apple.recovery.boot/
   │   ├── BaseSystem.chunklist
   │   └── BaseSystem.dmg
   └── EFI/
       ├── BOOT/
       └── OC/
   ```

### 3. Proses Instalasi
1. *Restart* laptop dan masuk ke *Boot Menu*, pilih USB *Flashdisk*.
2. Pada menu OpenCore, **WAJIB** tekan spasi lalu pilih opsi **Reset NVRAM** pada percobaan pertama (Laptop akan restart otomatis).
3. Boot kembali dari USB, pilih **macOS Base System** atau **Recovery**.
4. Lakukan instalasi macOS Ventura seperti biasa.

---

*Dibuat dengan keringat, air mata, dan secangkir kopi hitam.* ☕
