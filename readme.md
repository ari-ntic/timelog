# ⏱️ Penanda Waktu Kerja — Tokyo (JST)

Aplikasi web satu kolom untuk mencatat jam **Mulai** dan **Selesai** aktivitas **OTW** serta **Rehat** menggunakan zona waktu **Tokyo, Jepang (JST / UTC+9)**, dengan antarmuka di **GitHub Pages** dan penyimpanan database terpusat di **Google Spreadsheet** melalui **Google Apps Script**.

---

## ✨ Fitur & Aturan Sistem

1. **Standar Waktu Tokyo (`Asia/Tokyo` / JST)**
   - Jam digital dan pencatatan waktu selalu menggunakan zona waktu Tokyo (`UTC+9`), baik di sisi tampilan web maupun server Google Apps Script.
2. **Pencatatan Multi-Sesi (Tanpa Akumulasi Harian)**
   - Maksimal **4 sesi Rehat** dan **8 sesi OTW** dalam sehari. Fokus pencatatan hanya jam **Mulai** dan **Selesai** per sesi tanpa menjumlahkan total durasi harian.
3. **Aturan Anti-Tabrakan (*Mutual Exclusion* & *Auto-Stop*)**
   - **OTW** dan **Rehat** tidak dapat berjalan bersamaan karena **OTW** juga dihitung sebagai waktu kerja.
   - Jika salah satu sedang aktif lalu tombol **Mulai** aktivitas lainnya ditekan, aktivitas yang sedang berjalan akan **otomatis berhenti** dan tercatat ke log sebelum memulai aktivitas baru.
4. **Database Google Spreadsheet — Tabel 25 Kolom (1 Sel = 1 Jam, Sel Kosong = `-`)**
   - Database disimpan di **Google Spreadsheet** (diakses via Web App **Google Apps Script** dengan `LockService` agar aman untuk banyak pengguna bersamaan tanpa perlu token GitHub di browser pengguna).
   - Setiap pengguna memiliki tab/sheet log masing-masing dengan struktur **25 kolom** per baris tanggal dari kiri ke kanan:
     1. **`Tanggal`** (`YYYY-MM-DD`)
     2. **`Rehat 1 Mulai`**, **`Rehat 1 Selesai`** s.d. **`Rehat 4 Mulai`**, **`Rehat 4 Selesai`** (8 sel / maksimal 4 sesi Rehat)
     3. **`OTW 1 Mulai`**, **`OTW 1 Selesai`** s.d. **`OTW 8 Mulai`**, **`OTW 8 Selesai`** (16 sel / maksimal 8 sesi OTW)
   - Setiap jam mulai maupun jam selesai ditulis terpisah di **1 sel masing-masing** (`HH:MM`).
   - Sel yang tidak terpakai pada tanggal tersebut otomatis diisi tanda **`-`**.
   - Dilengkapi tombol **`📑 Salin ke Excel/Sheets`** dan **`⬇ CSV`** di halaman web.
5. **Multi-User, Multi-Perangkat per Pengguna, & Kelanjutan Sesi**
   - **Data Terpisah Per User:** Setiap pengguna memiliki ruang data, status sesi aktif, dan tabel 25 kolom masing-masing di Spreadsheet.
   - **1 Pengguna Banyak Perangkat & Lintas-Browser:**
     - Sistem menghasilkan **ID Perangkat (*Device ID*)** dari karakteristik perangkat keras/layar dan menyimpannya ke tab `Devices` di Spreadsheet (`1 User ID` dapat terhubung ke **banyak `Device ID`**, misalnya HP pribadi, HP kerja, dan PC).
     - Jika pengguna membuka web di **perangkat yang sama** menggunakan **browser berbeda** (misalnya Chrome lalu pindah ke Safari/Edge), perangkat tetap dikenali dan otomatis masuk ke profil pengguna tersebut.
     - Jika pengguna membuka web dari **perangkat baru/kedua**, pengguna cukup memilih namanya dari daftar profil yang sudah ada; perangkat baru tersebut otomatis ikut didaftarkan ke pengguna yang sama tanpa membuat akun terpisah.
   - **Melanjutkan Sesi Berjalan (*Session Resume*):** Status sesi aktif (`Sedang OTW` / `Sedang Rehat` beserta jam mulainya) disimpan di tab `ActiveSessions` pada Spreadsheet, sehingga saat tab ditutup, di-refresh, pindah browser, atau dibuka dari perangkat lain milik pengguna yang sama, timer sesi yang sedang berjalan langsung dilanjutkan.
6. **Perlindungan Anti-Salah Pencet di Layar HP**
   - **Anti-Tertekan Saat Geser Layar (*Scroll*):** Tombol tidak terpicu saat jari hanya menggeser (*scroll*) layar ponsel melewati tombol, disertai jeda pengaman (*cooldown*) **2 detik** agar tidak terjadi ketukan ganda tidak sengaja.
   - **Konfirmasi 2 Kali Ketuk (3 Detik):** Ketukan pertama pada tombol **Mulai** atau **Selesai** meminta konfirmasi di tombol tersebut selama **3 detik**; aksi baru dicatat pada ketukan kedua.
   - **Tombol Batalkan (*Undo* 10 Detik):** Setelah pencatatan berhasil, muncul tombol **`↩ Batalkan`** selama **10 detik** untuk mengembalikan status seperti semula jika tetap salah tekan.
7. **Desain Responsif 1 Kolom & *Pinch-to-Zoom***
   - Tata letak 1 kolom tunggal dengan lebar fleksibel (`max-width: 480px`) yang selalu berada presisi di tengah layar pada PC maupun HP, serta mendukung cubit layar (*pinch-to-zoom*) untuk memperbesar tulisan.

---

## 📁 Struktur Sistem

### Repositori GitHub Pages (Frontend)
```text
├── index.html   # Aplikasi lengkap (UI 1 kolom, multi-user, multi-device, anti-salah pencet)
└── README.md    # Dokumentasi fitur & aturan sistem
