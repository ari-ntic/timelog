# ⏱️ Penanda Waktu Kerja — Tokyo (JST)

Aplikasi web satu halaman (`index.html`) yang dirancang untuk di-hosting secara statis di **GitHub Pages**. Sistem ini berfungsi untuk menandai jam **Mulai** dan **Selesai** aktivitas **OTW** (perjalanan kerja) dan **Rehat** (istirahat) secara berulang dalam satu hari menggunakan standar waktu **Tokyo, Jepang (JST / UTC+9)**, lengkap dengan struktur database tabel **25 kolom**.

---

## ✨ Daftar Fitur & Aturan Lengkap Sistem

### 1. Standar Zona Waktu Tokyo (`Asia/Tokyo` / JST)
- **Kunci Zona Waktu Jepang (`UTC+9`):** Jam digital utama maupun seluruh stempel waktu pencatatan (`HH:MM` dan `YYYY-MM-DD`) dikunci secara otomatis ke zona waktu `Asia/Tokyo` menggunakan API `Intl.DateTimeFormat`.
- **Independen dari Perangkat:** Pencatatan tetap mengacu pada jam Tokyo secara akurat meskipun pengaturan jam atau zona waktu pada HP maupun PC pengguna berbeda.

### 2. Pencatatan Multi-Sesi Harian (Tanpa Akumulasi Harian)
- Mendukung pencatatan aktivitas berulang dalam satu hari dengan batas kuota harian sesuai kapasitas kolom tabel:
  - **Waktu Rehat:** Maksimal **4 sesi** per hari (`Rehat 1` s.d. `Rehat 4`).
  - **Waktu OTW:** Maksimal **8 sesi** per hari (`OTW 1` s.d. `OTW 8`).
- Setiap sesi yang selesai langsung dicatat jam **Mulai** dan jam **Selesai**-nya (`HH:MM JST`) ke daftar **Log Hari Ini** tanpa menghitung akumulasi total durasi harian.

### 3. Aturan Anti-Tabrakan (*Mutual Exclusion* & *Auto-Stop*)
- **Tidak Bisa Berjalan Bersamaan:** Karena waktu **OTW** juga dihitung sebagai waktu kerja, aktivitas **OTW** dan **Rehat** tidak diperbolehkan aktif secara bersamaan.
- **Penghentian Otomatis (*Auto-Stop*):**
  - Jika **OTW** sedang aktif berjalan lalu pengguna menekan tombol **`▶ Mulai Rehat`**, sistem secara otomatis menghentikan sesi **OTW** pada menit tersebut, menyimpannya ke log dan database, lalu langsung memulai sesi **Rehat**.
  - Aturan yang sama berlaku sebaliknya: jika **Rehat** sedang aktif lalu pengguna menekan tombol **`▶ Mulai OTW`**, sesi **Rehat** otomatis dihentikan dan dicatat sebelum sesi **OTW** dimulai.

### 4. Struktur Database Tabel 25 Kolom (`1 Sel = 1 Jam`, `Kosong = -`)
- Setiap baris pada tabel database mewakili **1 tanggal Tokyo (`YYYY-MM-DD`)** dan tersusun dari kiri ke kanan sebanyak **25 kolom**:
  - **Kolom 1:** `Tanggal` (`YYYY-MM-DD`)
  - **Kolom 2 – 9 (8 kolom / 4 sesi Rehat):** `Rehat 1 Mulai`, `Rehat 1 Selesai`, `Rehat 2 Mulai`, `Rehat 2 Selesai`, `Rehat 3 Mulai`, `Rehat 3 Selesai`, `Rehat 4 Mulai`, `Rehat 4 Selesai`
  - **Kolom 10 – 25 (16 kolom / 8 sesi OTW):** `OTW 1 Mulai`, `OTW 1 Selesai`, `OTW 2 Mulai`, `OTW 2 Selesai`, `OTW 3 Mulai`, `OTW 3 Selesai`, `OTW 4 Mulai`, `OTW 4 Selesai`, `OTW 5 Mulai`, `OTW 5 Selesai`, `OTW 6 Mulai`, `OTW 6 Selesai`, `OTW 7 Mulai`, `OTW 7 Selesai`, `OTW 8 Mulai`, `OTW 8 Selesai`
- **Aturan Pengisian Sel:**
  - Setiap jam **Mulai** dan jam **Selesai** ditulis terpisah di **1 sel masing-masing** dalam format `HH:MM`.
  - Sel sesi yang tidak terpakai pada tanggal tersebut (misalnya dalam sehari hanya rehat 1 kali) otomatis diisi tanda hubung **`-`**.

| Tanggal | Rehat 1 Mulai | Rehat 1 Selesai | Rehat 2 Mulai | Rehat 2 Selesai | ... | OTW 1 Mulai | OTW 1 Selesai | OTW 2 Mulai | OTW 2 Selesai | ... | OTW 8 Selesai |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `2026-12-03` | `12:00` | `13:00` | `-` | `-` | ... | `07:45` | `08:25` | `17:30` | `18:10` | ... | `-` |

### 5. Penyimpanan Lokal & Utilitas Ekspor Data
- **Persistensi Otomatis (`localStorage`):** Seluruh sesi aktif dan riwayat tabel multi-hari tersimpan otomatis di memori browser perangkat sehingga aman saat halaman di-refresh atau ditutup.
- **Utilitas Log & Spreadsheet:**
  - **`📋 Salin Teks`:** Menyalin ringkasan log jam mulai–selesai hari ini dalam format teks rapi untuk dikirim ke WhatsApp/LINE.
  - **`📑 Salin ke Excel/Sheets`:** Menyalin seluruh isi tabel 25 kolom (termasuk header dan sel berisi `-`) dalam format *Tab-Separated* (TSV) sehingga saat di-paste ke Microsoft Excel atau Google Sheets langsung terpisah presisi ke 25 sel.
  - **`⬇ CSV`:** Mengunduh seluruh data tabel 25 kolom dalam bentuk file `.csv` (UTF-8).
  - **`✕` & `🗑 Reset Hari Ini`:** Menghapus satu catatan tertentu atau mereset seluruh catatan pada tanggal berjalan.

### 6. Desain Antarmuka 1 Kolom & Dukungan *Pinch-to-Zoom*
- **Konsisten di PC & HP:** Menggunakan tata letak **1 kolom tunggal** dengan lebar fleksibel (`max-width: 480px`) yang selalu berada presisi di tengah layar baik saat dibuka di monitor PC maupun layar ponsel.
- **Cubit untuk Perbesar Tulisan (*Pinch-to-Zoom*):** Konfigurasi `<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">` memastikan pengguna dapat mencubit layar HP untuk memperbesar ukuran tulisan dengan leluasa.

---

## 🔄 Alur Penggunaan Sistem

1. **Memulai Aktivitas:** Tekan **`▶ Mulai OTW`** atau **`▶ Mulai Rehat`**. Kartu aktivitas akan menyala dan menampilkan jam mulai (JST) beserta penghitung waktu berjalan.
2. **Mengakhiri Aktivitas:** Tekan **`⏹ Selesai`** pada aktivitas yang sedang berjalan. Jam selesai otomatis tercatat ke daftar **Log Hari Ini** dan langsung mengisi kolom yang sesuai pada **Database Tabel (25 Kolom)**.
3. **Berpindah Aktivitas Langsung (Anti-Tabrakan):** Jika sedang **OTW** lalu langsung menekan **`▶ Mulai Rehat`** (atau sebaliknya), sistem otomatis menyelesaikan sesi sebelumnya dan memulai sesi baru pada menit yang sama.
4. **Mengambil Data Tabel:** Gulir ke bagian **Database Tabel (25 Kolom)**, lalu gunakan tombol **`📑 Salin ke Excel/Sheets`** atau **`⬇ CSV`** untuk memindahkan data ke spreadsheet.

---

## 📁 Struktur Repositori

```text
├── index.html   # Aplikasi utama (HTML, CSS, & JavaScript terintegrasi dalam 1 file)
└── README.md    # Dokumentasi spesifikasi, aturan sistem, & struktur tabel 25 kolom
