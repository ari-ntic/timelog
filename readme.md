# ⏱️ Penanda Waktu Kerja — Tokyo (JST)

Aplikasi web satu halaman (`index.html`) yang dirancang untuk di-hosting secara statis di **GitHub Pages** dengan penyimpanan database langsung ke repositori **GitHub** (`database.json` & file `.csv` tabel 25 kolom). Sistem ini digunakan untuk menandai jam **Mulai** dan **Selesai** aktivitas **OTW** (perjalanan kerja) serta **Rehat** (istirahat) secara berulang dalam satu hari menggunakan standar waktu **Tokyo, Jepang (JST / UTC+9)**, dilengkapi sistem pengenalan perangkat lintas-browser, isolasi data per pengguna, kelanjutan sesi aktif (*session resume*), serta perlindungan sentuhan anti-salah pencet di layar ponsel.

---

## 📋 Daftar Isi
1. [Spesifikasi Antarmuka & Tampilan (UI/UX)](#1-spesifikasi-antarmuka--tampilan-uiux)
2. [Standar Waktu & Pencatatan Sesi](#2-standar-waktu--pencatatan-sesi)
3. [Aturan Anti-Tabrakan (Mutual Exclusion & Auto-Stop)](#3-aturan-anti-tabrakan-mutual-exclusion--auto-stop)
4. [Aturan Multi-User, Pengenalan Perangkat, & Kelanjutan Sesi](#4-aturan-multi-user-pengenalan-perangkat--kelanjutan-sesi)
5. [Aturan Perlindungan Anti-Salah Pencet (Accidental Tap & Scroll Guard)](#5-aturan-perlindungan-anti-salah-pencet-accidental-tap--scroll-guard)
6. [Struktur Database Tabel (25 Kolom) & JSON](#6-struktur-database-tabel-25-kolom--json)
7. [Arsitektur Penyimpanan & Sinkronisasi GitHub](#7-arsitektur-penyimpanan--sinkronisasi-github)
8. [Alur Kerja Lengkap Pengguna & Sistem](#8-alur-kerja-lengkap-pengguna--sistem)
9. [Panduan Deployment & Rekonstruksi Ulang](#9-panduan-deployment--rekonstruksi-ulang)

---

## 1. Spesifikasi Antarmuka & Tampilan (UI/UX)

1. **Tata Letak 1 Kolom Tunggal (PC & HP Identik):**
   - Seluruh komponen aplikasi disusun dalam **1 kolom vertikal tunggal** dengan lebar fleksibel (`width: 100%; max-width: 480px`) yang selalu berada presisi di tengah layar (`display: flex; justify-content: center;`) baik saat dibuka di monitor PC maupun layar ponsel.
2. **Dukungan Cubit untuk Perbesar Tulisan (*Pinch-to-Zoom*):**
   - Tag meta *viewport* wajib dikonfigurasi tanpa penguncian skala:
     ```html
     <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
     ```
   - Pengguna pada perangkat ponsel dapat mencubit layar (*pinch-to-zoom*) untuk memperbesar tulisan dengan leluasa.
3. **Elemen Antarmuka Utama:**
   - **Kartu Header Jam Tokyo & Status Sinkronisasi:** Menampilkan jam digital real-time (`HH:MM:SS`), tanggal lengkap bahasa Indonesia dalam waktu Tokyo (`JST`), identitas pengguna aktif, indikator status sinkronisasi GitHub, tombol muat ulang (`↻`), dan tombol pengaturan (`⚙️ GitHub DB`).
   - **Kartu Kontrol Aktivitas (OTW & Rehat):** Berisi catatan singkat aturan anti-tabrakan, kotak kontrol **Waktu OTW** (kuota `0/8`), dan kotak kontrol **Waktu Rehat** (kuota `0/4`), masing-masing dilengkapi tombol **`▶ Mulai`** dan **`⏹ Selesai`** yang memiliki jarak aman antar-tombol (`gap: 12px`) agar tidak mudah tersentuh bersamaan.
   - **Kartu Log Hari Ini:** Menampilkan daftar kronologis sesi yang telah selesai pada tanggal Tokyo berjalan (terbaru di paling atas) lengkap dengan jam mulai, jam selesai (`HH:MM JST`), tombol hapus satuan (`✕`), serta tombol **`📋 Salin Teks`** dan **`🗑 Reset Hari Ini`**.
   - **Kartu Database Tabel (25 Kolom):** Menampilkan tabel horizontal yang dapat digulir (*horizontal scroll*) dengan kolom `Tanggal` menempel di kiri (`position: sticky; left: 0`), dilengkapi tombol **`📑 Salin Excel/Sheets`** dan **`⬇ CSV`**.

---

## 2. Standar Waktu & Pencatatan Sesi

1. **Kunci Zona Waktu Tokyo (`Asia/Tokyo` / JST / UTC+9):**
   - Seluruh pembacaan tanggal (`YYYY-MM-DD`) dan jam (`HH:MM` serta `HH:MM:SS`) wajib menggunakan `Intl.DateTimeFormat` dengan opsi `timeZone: 'Asia/Tokyo'`.
   - Sistem tidak bergantung pada pengaturan jam atau zona waktu lokal perangkat pengguna.
2. **Kuota & Multi-Sesi Harian:**
   - Dalam satu hari tanggal Tokyo, pengguna dapat melakukan pencatatan berkali-kali dengan batas maksimal sesuai kapasitas database:
     - **Waktu Rehat:** Maksimal **4 sesi** per hari (`Rehat 1` s.d. `Rehat 4`).
     - **Waktu OTW:** Maksimal **8 sesi** per hari (`OTW 1` s.d. `OTW 8`).
   - Jika kuota harian sudah penuh (`4/4` atau `8/8`), tombol **`▶ Mulai`** pada kategori tersebut otomatis dinonaktifkan (`disabled`).
3. **Tanpa Akumulasi Harian:**
   - Sistem tidak menghitung atau menampilkan penjumlahan total durasi kerja/OTW/Rehat harian. Fokus pencatatan adalah stempel **Jam Mulai** dan **Jam Selesai** per sesi.

---

## 3. Aturan Anti-Tabrakan (*Mutual Exclusion* & *Auto-Stop*)

1. **Tidak Bisa Berjalan Bersamaan:**
   - Karena waktu **OTW** juga dihitung sebagai bagian dari waktu kerja, status **OTW** dan **Rehat** tidak diperbolehkan aktif secara bersamaan.
2. **Penghentian Otomatis (*Auto-Stop*):**
   - Apabila **OTW** sedang aktif berjalan lalu pengguna menekan tombol **`▶ Mulai Rehat`** (dan mengonfirmasinya), sistem wajib:
     1. Menghentikan sesi **OTW** yang sedang berjalan pada menit tersebut (`HH:MM JST`).
     2. Menyimpan sesi **OTW** tersebut ke daftar log dan baris tabel database tanggal berjalan.
     3. Langsung memulai sesi **Rehat** pada menit yang sama (`HH:MM JST`).
     4. Menampilkan notifikasi singkat (*toast*) bahwa OTW otomatis dihentikan dan Rehat dimulai.
   - Aturan yang sama berlaku persis secara kebalikan apabila **Rehat** sedang aktif lalu tombol **`▶ Mulai OTW`** ditekan.

---

## 4. Aturan Multi-User, Pengenalan Perangkat, & Kelanjutan Sesi

1. **Isolasi Data Per Pengguna (*Multi-User Separation*):**
   - Setiap pengguna memiliki profil dan ruang penyimpanan terpisah (`users[userId]`) yang berisi nama pengguna, status sesi aktif, daftar log harian, dan tabel database 25 kolom miliknya sendiri.
   - Aktivitas atau penghapusan log oleh satu pengguna tidak memengaruhi data pengguna lain.
2. **Identifikasi & Penyimpanan Perangkat (*Device Fingerprint*):**
   - Sistem menghasilkan **ID Perangkat (*Device ID*)** secara deterministik berdasarkan kombinasi karakteristik perangkat keras dan lingkungan perangkat (bukan bergantung pada *cookie* satu browser), meliputi:
     - Resolusi layar (`screen.width` × `screen.height`) & kedalaman warna (`screen.colorDepth`)
     - Rasio piksel layar (`window.devicePixelRatio`)
     - Platform sistem operasi (`navigator.platform` / OS family)
     - Jumlah inti prosesor (`navigator.hardwareConcurrency`) & memori perangkat (`navigator.deviceMemory`)
     - Dukungan sentuhan (`navigator.maxTouchPoints`) & *Canvas fingerprint* ringan
   - Pemetaan perangkat disimpan di objek `devices[deviceId]` pada database (`{ lastUserId, deviceLabel, updatedAt }`).
3. **Pengenalan Lintas-Browser di Perangkat yang Sama:**
   - Karena *Device ID* dihitung dari karakteristik perangkat yang sama, apabila pengguna membuka web melalui **Browser A** (misalnya Chrome) lalu berpindah ke **Browser B** (misalnya Safari, Firefox, atau Edge) pada **HP atau PC yang sama**, sistem otomatis mencocokkan `deviceId` dan langsung mengenali serta memuat profil pengguna yang terhubung dengan perangkat tersebut tanpa perlu mendaftar ulang.
   - Pengguna tetap disediakan tombol ganti/tambah pengguna apabila satu perangkat digunakan bergantian oleh lebih dari satu orang.
4. **Melanjutkan Sesi yang Sedang Berjalan (*Session Resume*):**
   - Status sesi aktif (`active: { dateKey, type, startTime, startTs }`) disimpan melekat pada objek masing-masing pengguna (`users[userId].active`), baik di `localStorage` maupun di file `database.json` pada GitHub.
   - Jika pengguna menutup browser, me-refresh halaman, berpindah ke browser lain di perangkat yang sama, atau membuka akunnya di perangkat lain saat sesi **OTW** atau **Rehat** masih berjalan:
     - Sistem otomatis memulihkan status aktif (`Sedang OTW` atau `Sedang Rehat`).
     - Penghitung waktu berjalan (*live timer*) langsung melanjutkan hitungan selisih dari `startTs` awal hingga waktu Tokyo saat ini, dan tombol **`⏹ Selesai`** tetap siap digunakan untuk menutup sesi tersebut.

---

## 5. Aturan Perlindungan Anti-Salah Pencet (*Accidental Tap & Scroll Guard*)

Untuk mencegah pencatatan waktu palsu akibat jari tersentuh saat menggulir (*scroll*) layar ponsel, HP tersentuh di dalam saku, atau ketukan ganda tidak sengaja:

1. **Anti-Tertekan Saat Menggeser Layar (*Scroll-Safe Touch Guard*):**
   - Tombol aksi tidak dipicu oleh peristiwa sentuhan awal (`touchstart`) maupun gerakan menggeser halaman (`touchmove` dengan pergeseran > `10px`). Menggulir layar HP melewati area tombol tidak akan mengaktifkan atau menghentikan sesi.
   - Area pinggir kartu dan jarak antar-tombol diberi ruang aman minimal `12px–16px` agar tidak tertekan oleh telapak tangan saat menggenggam tepi layar ponsel.
2. **Jeda Pengaman Ketukan Ganda (*Cooldown* 2 Detik):**
   - Setelah perubahan status berhasil dijalankan, sistem memberlakukan jeda kunci pengaman (*cooldown*) selama **2 detik** sebelum tombol aksi berikutnya dapat merespons, sehingga ketukan ganda tidak sengaja tidak langsung menghentikan sesi yang baru saja dimulai.
3. **Konfirmasi Ketuk Ganda Pada Tombol (*Two-Step Inline Confirm*):**
   - Ketukan pertama pada **`▶ Mulai OTW`**, **`▶ Mulai Rehat`**, atau **`⏹ Selesai`** tidak langsung mencatat waktu, melainkan mengubah tampilan tombol tersebut menjadi mode konfirmasi sementara (**`Ketuk lagi untuk konfirmasi`**) selama **3 detik**.
   - Aksi baru dieksekusi apabila pengguna mengetuk tombol tersebut untuk kedua kalinya dalam rentang **3 detik**. Jika dibiarkan melewati 3 detik, tombol otomatis kembali ke tampilan semula tanpa mencatat perubahan apa pun.
4. **Pembatalan Cepat (*10-Second Undo Toast*):**
   - Setiap pencatatan yang sudah dieksekusi (Mulai, Selesai, maupun *Auto-Stop* akibat tabrakan aktivitas) memunculkan notifikasi *toast* di bagian bawah layar dengan tombol **`↩ Batalkan`** selama **10 detik**.
   - Menekan **`↩ Batalkan`** dalam jendela waktu 10 detik akan memulihkan status sesi aktif, daftar log harian, baris tabel 25 kolom, dan sinkronisasi GitHub ke kondisi persis sebelum aksi terakhir terjadi.

---

## 6. Struktur Database Tabel (25 Kolom) & JSON

### A. Struktur Tabel 25 Kolom (`database.csv` & Tampilan Tabel Web)
Setiap baris mewakili **1 tanggal Tokyo (`YYYY-MM-DD`)** untuk masing-masing pengguna, terdiri dari **25 kolom** dengan urutan baku dari kiri ke kanan:

| No. Kolom | Nama Header Kolom | Keterangan Isi |
| :---: | :--- | :--- |
| **1** | `Tanggal` | Tanggal waktu Tokyo format `YYYY-MM-DD` |
| **2 – 3** | `Rehat 1 Mulai`, `Rehat 1 Selesai` | Jam mulai & selesai Rehat ke-1 (`HH:MM`), atau `-` jika kosong |
| **4 – 5** | `Rehat 2 Mulai`, `Rehat 2 Selesai` | Jam mulai & selesai Rehat ke-2 (`HH:MM`), atau `-` jika kosong |
| **6 – 7** | `Rehat 3 Mulai`, `Rehat 3 Selesai` | Jam mulai & selesai Rehat ke-3 (`HH:MM`), atau `-` jika kosong |
| **8 – 9** | `Rehat 4 Mulai`, `Rehat 4 Selesai` | Jam mulai & selesai Rehat ke-4 (`HH:MM`), atau `-` jika kosong |
| **10 – 11** | `OTW 1 Mulai`, `OTW 1 Selesai` | Jam mulai & selesai OTW ke-1 (`HH:MM`), atau `-` jika kosong |
| **12 – 13** | `OTW 2 Mulai`, `OTW 2 Selesai` | Jam mulai & selesai OTW ke-2 (`HH:MM`), atau `-` jika kosong |
| **14 – 15** | `OTW 3 Mulai`, `OTW 3 Selesai` | Jam mulai & selesai OTW ke-3 (`HH:MM`), atau `-` jika kosong |
| **16 – 17** | `OTW 4 Mulai`, `OTW 4 Selesai` | Jam mulai & selesai OTW ke-4 (`HH:MM`), atau `-` jika kosong |
| **18 – 19** | `OTW 5 Mulai`, `OTW 5 Selesai` | Jam mulai & selesai OTW ke-5 (`HH:MM`), atau `-` jika kosong |
| **20 – 21** | `OTW 6 Mulai`, `OTW 6 Selesai` | Jam mulai & selesai OTW ke-6 (`HH:MM`), atau `-` jika kosong |
| **22 – 23** | `OTW 7 Mulai`, `OTW 7 Selesai` | Jam mulai & selesai OTW ke-7 (`HH:MM`), atau `-` jika kosong |
| **24 – 25** | `OTW 8 Mulai`, `OTW 8 Selesai` | Jam mulai & selesai OTW ke-8 (`HH:MM`), atau `-` jika kosong |

**Aturan Wajib Pengisian Sel Tabel:**
- **1 Sel = 1 Jam:** Jam mulai dan jam selesai tidak digabung dalam satu sel, melainkan dipisah ke kolom `... Mulai` dan `... Selesai` masing-masing (`HH:MM`).
- **Sel Kosong = `-`:** Apabila pada suatu tanggal hanya tercatat 1 kali Rehat dan 2 kali OTW, maka seluruh sel sisa (`Rehat 2 Mulai` s.d. `Rehat 4 Selesai` dan `OTW 3 Mulai` s.d. `OTW 8 Selesai`) otomatis diisi karakter tanda hubung **`-`**.

### B. Struktur Master Database JSON (`database.json` di GitHub)
```json
{
  "devices": {
    "dev_a1b2c3d4": {
      "lastUserId": "usr_ari",
      "deviceLabel": "Mobile • 412x915",
      "updatedAt": 1796262600000
    }
  },
  "users": {
    "usr_ari": {
      "name": "Ari",
      "active": {
        "dateKey": "2026-12-03",
        "type": "otw",
        "startTime": "08:15",
        "startTs": 1796253300000
      },
      "days": {
        "2026-12-03": [
          { "id": "log_01", "type": "rehat", "startTime": "10:00", "endTime": "10:15" },
          { "id": "log_02", "type": "otw", "startTime": "07:30", "endTime": "08:00" }
        ]
      },
      "updatedAt": 1796262600000
    }
  }
}
