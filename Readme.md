
# 🪪 NIK Parser Telegram Bot

Telegram bot berbasis Python untuk memproses informasi dari Nomor Induk Kependudukan (NIK), menampilkan hasil parsing, serta menghitung informasi tambahan seperti umur, zodiak, dan pasaran Jawa.

Bot menggunakan library PyTelegramBotAPI dan menjalankan modul eksternal `nik_parse.py` untuk memproses NIK.

---

## 👨‍💻 Informasi Proyek

| Informasi | Detail |
|---|---|
| Nama Proyek | NIK Parser Telegram Bot |
| Bahasa Pemrograman | Python |
| Framework Bot | PyTelegramBotAPI |
| Mode Bot | Long Polling |
| Pengolahan NIK | Modul `nik_parse.py` |
| Penyimpanan Log | File TXT |
| Database | Tidak tersedia |
| Sistem Admin | Berdasarkan Telegram User ID |

---

## ✨ Fitur Utama

### 1. Cek NIK

Perintah `/ceknik` digunakan untuk memproses NIK dengan format 16 digit angka.

Informasi yang ditampilkan berdasarkan hasil modul parser:
- NIK.
- Jenis kelamin.
- Tanggal lahir.
- Umur.
- Zodiak.
- Pasaran Jawa.
- Provinsi.
- Kabupaten/Kota.
- Kecamatan.

Hasil ditampilkan melalui pesan Telegram dengan format Markdown.

### 2. Informasi Umur

Bot menghitung umur berdasarkan tanggal lahir yang diperoleh dari hasil parsing.

Perhitungan menggunakan tanggal saat bot dijalankan.

### 3. Informasi Zodiak

Bot menentukan zodiak berdasarkan tanggal dan bulan lahir.

Daftar zodiak yang tersedia:
- Aquarius
- Pisces
- Aries
- Taurus
- Gemini
- Cancer
- Leo
- Virgo
- Libra
- Scorpio
- Sagittarius
- Capricorn

### 4. Pasaran Jawa

Bot menghitung pasaran Jawa berdasarkan selisih hari antara tanggal lahir dan tanggal acuan 1 Januari 1900.

Lima pasaran yang digunakan:
- Legi
- Pahing
- Pon
- Wage
- Kliwon

### 5. Estimasi Lokasi

Perintah `/lacaknik` merupakan fitur khusus admin.

Kode mengambil enam digit awal NIK dan memisahkannya menjadi:
- Kode wilayah.
- Kode provinsi.
- Kode kabupaten.

**Catatan:** Implementasi ini hanya menampilkan potongan kode wilayah. Kode tersebut tidak benar-benar diverifikasi terhadap database wilayah.

### 6. Google Maps

Pada hasil `/ceknik`, bot membuat tautan pencarian Google Maps berdasarkan nama kabupaten/kota dan provinsi yang diberikan oleh modul parser.

Bot juga memiliki daftar koordinat statis untuk beberapa daerah tertentu.

Jika nama daerah cocok dengan daftar tersebut, bot mengirimkan lokasi menggunakan Telegram Location API.

Daerah yang tercantum:
- Kabupaten Bantul.
- Kabupaten Cianjur.
- Kabupaten Bogor.
- Kabupaten Magelang.

### 7. Generate NIK Acak

Perintah `/randomnik` menghasilkan contoh nomor dengan susunan 16 digit.

Komponen yang digunakan:
- Kode wilayah dari daftar yang ditentukan.
- Pilihan jenis kelamin.
- Tanggal acak.
- Empat digit tambahan.

Hasilnya merupakan data sintetis untuk contoh, bukan NIK yang telah diverifikasi atau dijamin valid.

### 8. Sistem Admin

Bot mempunyai sistem pembatasan akses admin menggunakan Telegram User ID.

Fitur khusus admin:
- `/loglast`
- `/topuser`
- `/lacaknik`

User ID admin ditentukan melalui `ADMIN_IDS`.

### 9. Logging Aktivitas

Setelah proses `/ceknik` berhasil, bot menambahkan catatan ke `log.txt`.

Data yang dicatat meliputi:
- Waktu pemeriksaan.
- Username Telegram.
- NIK.
- Provinsi.
- Kabupaten/Kota.

### 10. Statistik Pengguna

Bot menghitung aktivitas pengguna menggunakan `defaultdict(int)`.

Perintah `/topuser` menampilkan maksimal lima pengguna dengan aktivitas terbanyak.

Penghitungan ini hanya tersimpan di memori selama proses bot berjalan.

---

## 🧰 Teknologi dan Library

| Library | Fungsi |
|---|---|
| `telebot` | Menghubungkan bot dengan Telegram |
| `subprocess` | Menjalankan modul parser eksternal |
| `json` | Membaca hasil JSON parser |
| `re` | Validasi format NIK |
| `datetime` | Perhitungan tanggal dan umur |
| `defaultdict` | Menghitung aktivitas pengguna |
| `random` | Membuat contoh NIK sintetis |
| `telebot.types` | Membuat tombol inline Telegram |

---

## 📁 Struktur Proyek

```text
nik-parser-bot/
│
├── bot.py
├── nik_parse.py
├── log.txt
└── README.md
```

### Penjelasan File

| File | Fungsi |
|---|---|
| `bot.py` | Program utama Telegram Bot |
| `nik_parse.py` | Modul eksternal untuk parsing NIK |
| `log.txt` | Penyimpanan log pemeriksaan |
| `README.md` | Dokumentasi proyek |

`log.txt` dibuat secara otomatis ketika pemeriksaan berhasil dan log ditambahkan.

File `nik_parse.py` merupakan komponen penting. Implementasinya tidak disertakan dalam kode utama yang dianalisis, sehingga detail algoritma dan sumber datanya belum dapat dipastikan.

---

## ⚙️ Konfigurasi

### BOT_TOKEN

Token autentikasi Telegram Bot yang digunakan untuk menghubungkan program dengan Telegram Bot API.

### ADMIN_IDS

Daftar Telegram User ID yang memiliki akses ke perintah administrator.

Contoh konfigurasi:

```python
ADMIN_IDS = [123456789]
```

### KOORDINAT_DAERAH

Dictionary berisi nama daerah dan koordinat latitude-longitude.

### PASARAN_JAWA

Daftar lima pasaran Jawa yang digunakan dalam perhitungan tanggal.

---

## 🔄 Alur Kerja Sistem

### 1. Inisialisasi

Ketika program dijalankan:
1. Library diimpor.
2. Token Telegram digunakan untuk membuat objek bot.
3. Daftar admin dimuat.
4. Dictionary koordinat daerah disiapkan.
5. Daftar pasaran Jawa disiapkan.
6. Penghitung pengguna dibuat.
7. Bot mulai menjalankan polling.

### 2. Proses Cek NIK

Alur berdasarkan kode:

1. Pengguna mengirim perintah `/ceknik`.
2. Bot mengambil argumen NIK.
3. Fungsi `validasi_nik()` memeriksa apakah input terdiri dari 16 digit angka.
4. Bot menjalankan `nik_parse.py` melalui `subprocess.run()`.
5. Output standar proses dibaca sebagai JSON.
6. Bot memeriksa status hasil parsing.
7. Data tanggal lahir digunakan untuk menghitung umur, zodiak, dan pasaran Jawa.
8. Hasil ditampilkan melalui Telegram.
9. Bot membuat tombol Google Maps.
10. Jika daerah cocok dengan daftar koordinat, bot mengirim lokasi.
11. Aktivitas dan hasil pemeriksaan ditulis ke `log.txt`.

### 3. Proses Lacak NIK

1. Pengguna menjalankan `/lacaknik`.
2. Bot memeriksa apakah pengguna merupakan admin.
3. Bot mengambil enam digit awal input.
4. Bot memisahkan kode wilayah, provinsi, dan kabupaten.
5. Bot menampilkan estimasi berdasarkan potongan kode tersebut.

### 4. Proses Statistik

1. Pengguna menjalankan `/topuser`.
2. Bot memeriksa hak akses admin.
3. Data aktivitas dari `user_counter` diurutkan.
4. Lima pengguna teratas ditampilkan.

---

## ⌨️ Daftar Perintah

| Perintah | Fungsi | Akses |
|---|---|---|
| `/start` | Memulai bot | Semua pengguna |
| `/help` | Melihat daftar perintah | Semua pengguna |
| `/about` | Informasi bot | Semua pengguna |
| `/myid` | Melihat Telegram User ID | Semua pengguna |
| `/ceknik` | Memproses NIK | Semua pengguna |
| `/randomnik` | Membuat contoh NIK sintetis | Semua pengguna |
| `/loglast` | Melihat log terakhir | Admin |
| `/topuser` | Melihat pengguna teraktif | Admin |
| `/lacaknik` | Menampilkan estimasi kode wilayah | Admin |

---

## 📊 Sistem Penyimpanan

Proyek ini menggunakan dua jenis penyimpanan:

### 1. File Log

Menggunakan file `log.txt` untuk menyimpan catatan pemeriksaan.

Penyimpanan bersifat permanen selama file tidak dihapus.

### 2. Memori Program

Menggunakan `defaultdict(int)` untuk menyimpan jumlah aktivitas setiap pengguna.

Karakteristik:
- Tidak menggunakan database.
- Tidak bertahan setelah bot restart.
- Tidak memiliki riwayat statistik permanen.

---

## ⚠️ Keterbatasan Implementasi

1. Modul `nik_parse.py` tidak disertakan dalam kode utama, sehingga sumber data dan akurasi parsing belum dapat diverifikasi.
2. Validasi NIK hanya memeriksa panjang dan karakter angka, bukan memastikan NIK benar-benar terdaftar.
3. Generate NIK acak tidak menjamin nomor yang dihasilkan merupakan NIK valid.
4. Estimasi lokasi hanya mengambil potongan enam digit awal dan tidak melakukan verifikasi database wilayah.
5. Koordinat hanya tersedia untuk empat daerah yang ditentukan secara manual.
6. Statistik pengguna hanya disimpan dalam memori.
7. Log hanya menampilkan satu baris terakhir melalui `/loglast`.
8. Tidak ada sistem pembatasan frekuensi penggunaan.
9. Tidak ada sistem database pengguna.
10. Tidak ada mekanisme penghapusan log otomatis.

---

## 🔐 Keamanan dan Privasi

### 1. Token Telegram

Token bot ditulis langsung di source code.

Token yang sudah dibagikan atau terekspos sebaiknya segera dirotasi melalui BotFather.

### 2. Perlindungan NIK

NIK merupakan informasi identitas pribadi yang sensitif.

Kode saat ini menyimpan NIK lengkap dalam `log.txt`. Hal ini menimbulkan risiko apabila file dapat diakses oleh pihak yang tidak berwenang.

Pengembangan selanjutnya sebaiknya mempertimbangkan:
- Tidak menyimpan NIK lengkap.
- Melakukan masking pada data identitas.
- Membatasi akses file log.
- Menambahkan kebijakan penghapusan data.
- Memberikan informasi pemrosesan data kepada pengguna.

### 3. Pengamanan Subprocess

Program menjalankan file Python eksternal melalui `subprocess.run()`.

Hasil proses langsung diproses sebagai JSON. Kode belum memiliki pemeriksaan timeout, validasi struktur respons secara menyeluruh, maupun penanganan khusus jika proses eksternal gagal.

### 4. Sistem Admin

Pembatasan admin menggunakan User ID Telegram.

Pastikan daftar admin hanya berisi ID yang memang berwenang.

---

## 🛠️ Rekomendasi Pengembangan

Pengembangan yang dapat dipertimbangkan:

- Memisahkan konfigurasi dari source code.
- Memperbaiki penanganan error modul parser.
- Menambahkan timeout untuk proses eksternal.
- Menambahkan validasi struktur JSON.
- Menambahkan rate limit.
- Mengganti penyimpanan statistik sementara dengan database.
- Membatasi dan mengamankan akses log.
- Menambahkan masking informasi identitas.
- Menambahkan penghapusan data otomatis.
- Memperbaiki validasi tanggal dan hasil parsing.
- Menambahkan pengujian untuk setiap fungsi.

---

## 📌 Kesimpulan

NIK Parser Telegram Bot merupakan proyek Python yang menggabungkan Telegram Bot API dengan modul parser eksternal untuk mengolah informasi berdasarkan input NIK.

Fitur utamanya meliputi:
1. Pemrosesan NIK.
2. Perhitungan umur.
3. Penentuan zodiak.
4. Perhitungan pasaran Jawa.
5. Estimasi kode wilayah.
6. Tautan Google Maps.
7. Generate data NIK sintetis.
8. Sistem admin.
9. Logging aktivitas.
10. Statistik pengguna.

**Catatan akhir:** Akurasi hasil parsing sangat bergantung pada implementasi dan sumber data `nik_parse.py`. Kode utama saja belum cukup untuk memastikan validitas identitas maupun lokasi seseorang.
