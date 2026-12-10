# Work-in Desktop

Aplikasi desktop Windows (`.exe`) berbasis **Tauri v2 (Rust + Edge WebView2)** untuk **Work-in** — dashboard pelacak kerjaan freelance & kreator konten yang berjalan **100% lokal** dengan antarmuka monokrom.

- **Download Windows (`.exe`):** [**Releases**](https://github.com/reinalda123/Work-In-Desktop/releases)
- **Versi Web / HP (PWA):** [reinalda123.github.io/Work-In](https://reinalda123.github.io/Work-In/)

---

## Fitur Utama

- **100% lokal & offline** — seluruh data kerjaan, brand, jadwal, catatan, dan keuangan tersimpan di perangkat tanpa akun atau server eksternal.
- **Ringan di Windows** — installer NSIS berukuran ~2,34 MB, berjalan di jendela native Tauri v2 dengan *single-instance lock* agar jendela tidak terbuka ganda dan database lokal tetap aman.
- **Manajemen kerjaan terpadu** — kelola daftar kerjaan, jadwal deadline, arus pembayaran (*paid* & barter), target bulanan, catatan/script konten, link aset, kontak PIC brand, hingga statistik performa.
- **Tampilan monokrom & multi-bahasa** — mendukung mode Terang, Gelap, dan Sistem serta pilihan bahasa (Indonesia, Inggris, Jepang, Korea).
- **Tautan eksternal aman** — tautan WhatsApp, email, atau link aset otomatis dibuka di browser default Windows.

---

## Download & Instalasi

1. Buka halaman [**Releases**](https://github.com/reinalda123/Work-In-Desktop/releases) dan unduh **`Work-in_1.0.0_x64-setup.exe`** (~2,34 MB).
2. Jalankan installer. Aplikasi dipasang *per-user* (**tidak membutuhkan hak Administrator**) dengan shortcut otomatis di Desktop dan Start Menu.
3. **Jika muncul peringatan Windows Defender SmartScreen** (*"Windows protected your PC"*): hal ini wajar karena installer belum memiliki sertifikat *code-signing* berbayar. Klik **More info → Run anyway** untuk melanjutkan.

### Kebutuhan Sistem

- **Windows 11 (64-bit):** siap pakai.
- **Windows 10 (64-bit):** memerlukan Microsoft Edge WebView2 Runtime (jika belum terpasang, installer akan mengunduhnya otomatis pada instalasi pertama).

---

## Pindah Data (Web ↔ Desktop)

Data di versi browser dan aplikasi `.exe` disimpan terpisah agar data tetap aman ketika cache browser dibersihkan. Untuk memindahkan data:

1. Buka menu **Pengaturan** di Work-in sumber, lalu klik **Ekspor Backup JSON**.
2. Buka menu **Pengaturan** di Work-in tujuan, klik **Impor / Restore JSON**, lalu pilih file backup tersebut *(backup data lama otomatis diunduh terlebih dahulu sebelum data ditimpa)*.

---

<details>
<summary><strong>Build dari Source (Developer)</strong></summary>

Prasyarat:
- **Node.js** (lihat `.nvmrc`) & **Rust** (`rustup` / `cargo`)
- **Microsoft Visual Studio C++ Build Tools** (*Desktop development with C++*)
- Folder source web `Work-In` di direktori sejajar (`../Work-In`) atau atur environment variable `WORKIN_WEB_DIR`

```powershell
npm install
npm run dev     # Build renderer lokal & buka jendela Tauri dev
npm run build   # Build NSIS installer ke src-tauri/target/release/bundle/nsis/
```

</details>
