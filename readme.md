# ⏱️ Penanda Waktu Kerja — Tokyo (JST)

Aplikasi web statis berbasis satu halaman (`index.html`) yang dirancang untuk di-hosting di **GitHub Pages**. Sistem ini berfungsi untuk menandai jam **Mulai** dan **Selesai** aktivitas **OTW** (perjalanan kerja) serta **Rehat** (istirahat) secara berulang dalam satu hari menggunakan standar waktu **Tokyo, Jepang (JST / UTC+9)**.

---

## ✨ Fitur Utama

1. **Jam Digital Real-Time Zona Waktu Tokyo (`Asia/Tokyo` / JST)**
   - Seluruh tampilan jam, tanggal, dan stempel pencatatan waktu dikunci ke waktu Tokyo (`UTC+9`) menggunakan API `Intl.DateTimeFormat`, sehingga tetap akurat meskipun pengaturan jam pada perangkat pengguna berada di zona waktu lain.
2. **Pencatatan Multi-Sesi Harian (Mulai & Selesai)**
   - Mendukung pencatatan **OTW** dan **Rehat** berkali-kali dalam sehari (`OTW #1`, `OTW #2`, `Rehat #1`, dst.).
   - Setiap sesi yang telah selesai langsung masuk ke daftar **Log Jam Mulai & Selesai** lengkap dengan jam mulai, jam selesai (`HH:MM JST`), serta durasi masing-masing sesi (tanpa akumulasi total harian).
3. **Aturan Anti-Tabrakan (*Mutual Exclusion* & *Auto-Stop*)**
   - Karena waktu **OTW** juga dihitung sebagai bagian dari aktivitas kerja, **OTW** dan **Rehat** tidak dapat berjalan bersamaan.
   - Apabila salah satu aktivitas sedang aktif lalu tombol **Mulai** pada aktivitas lainnya ditekan, sistem akan **otomatis menghentikan** aktivitas yang sedang berjalan dan mencatatnya ke dalam log sebelum memulai aktivitas yang baru.
4. **Penyimpanan Lokal Otomatis (`localStorage`)**
   - Status sesi aktif maupun log harian tersimpan otomatis di memori browser perangkat. Data tetap aman apabila halaman ditutup atau dimuat ulang (*refresh*), dan otomatis memulai lembar log baru saat berganti tanggal di Tokyo (`00:00 JST`).
5. **Utilitas Manajemen Log**
   - **Salin Log (`📋 Salin Log`):** Menyalin seluruh daftar log jam mulai–selesai hari berjalan ke *clipboard* dalam format teks rapi yang siap ditempel ke WhatsApp, LINE, atau laporan harian.
   - **Hapus Satuan (`✕`) & Reset Harian (`🗑 Reset`):** Menghapus satu baris log yang keliru atau membersihkan seluruh catatan hari berjalan.
6. **Desain Responsif 1 Kolom & Dukungan *Pinch-to-Zoom***
   - Tata letak menggunakan **1 kolom tunggal** dengan lebar fleksibel (`max-width: 480px`) yang selalu berada presisi di tengah layar, baik saat dibuka melalui monitor PC/laptop maupun layar ponsel.
   - Konfigurasi *viewport* (`user-scalable=yes`) mengizinkan pengguna mencubit layar ponsel (*pinch-to-zoom*) untuk memperbesar ukuran tulisan dengan nyaman.

---

## 🔄 Alur Kerja Sistem

### 1. Memulai & Mengakhiri Aktivitas Secara Normal
1. Pengguna menekan tombol **`▶ Mulai OTW`** atau **`▶ Mulai Rehat`**.
2. Kartu aktivitas berubah warna (biru untuk OTW, kuning/oranye untuk Rehat), status berubah menjadi aktif, dan penghitung waktu berjalan (*elapsed timer*) tampil secara *real-time*.
3. Setelah aktivitas selesai, pengguna menekan tombol **`⏹ Selesai`**.
4. Sistem mencatat jam mulai dan jam selesai (waktu Tokyo) ke bagian **Log Jam Mulai & Selesai**, lalu mengembalikan status kartu ke **`Standby`**.

### 2. Penanganan Tabrakan Aktivitas (*Auto-Stop*)
1. Misal status **OTW** sedang aktif berjalan sejak pukul `08:30 JST`.
2. Tanpa menekan tombol Selesai pada OTW terlebih dahulu, pengguna langsung menekan **`▶ Mulai Rehat`** pada pukul `09:15 JST`.
3. Sistem secara otomatis:
   - Menghentikan sesi **OTW** pada pukul `09:15 JST` dan menyimpannya ke daftar log (`08:30 — 09:15 JST`).
   - Langsung memulai sesi **Rehat** pada pukul `09:15 JST`.
   - Menampilkan notifikasi singkat bahwa aktivitas sebelumnya telah otomatis dihentikan.
4. Alur yang sama berlaku sebaliknya (jika **Rehat** sedang aktif lalu **`▶ Mulai OTW`** ditekan).

---

## 📁 Struktur Repositori

```text
├── index.html   # Aplikasi utama (HTML, CSS, dan JavaScript terintegrasi dalam 1 file)
└── README.md    # Dokumentasi fitur, aturan sistem, dan alur penggunaan
