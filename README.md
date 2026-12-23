# 🪂 Web3 Airdrop Tracker

Aplikasi web **satu file HTML** untuk memantau proyek airdrop Web3: progres task, deadline, akun & wallet yang dipakai, hasil airdrop sampai jadwal vesting-nya. Tanpa server, tanpa instalasi, tanpa database. Cukup buka file di browser.

> Semua data disimpan **di browser kamu sendiri**. Tidak ada yang dikirim ke server mana pun, kecuali kamu mengaktifkan sinkronisasi Google Sheets secara manual.

---

## 📑 Daftar Isi

- [Fitur](#-fitur)
- [Relasi Proyek ⇄ Akun](#-relasi-proyek--akun)
- [Cara Menjalankan](#-cara-menjalankan)
- [Pengaturan Awal](#-pengaturan-awal)
- [Menyimpan & Backup Data](#-menyimpan--backup-data)
- [Sinkronisasi Google Sheets](#-sinkronisasi-google-sheets)
- [Manajemen User & Hak Akses](#-manajemen-user--hak-akses)
- [Alarm Deadline & Notifikasi](#-alarm-deadline--notifikasi)
- [Tema Tampilan](#-tema-tampilan)
- [Kategori & Pilihan Data](#-kategori--pilihan-data)
- [Kompatibilitas Browser](#-kompatibilitas-browser)
- [Pemecahan Masalah](#-pemecahan-masalah)
- [Keamanan](#-keamanan)

---

## ✨ Fitur

### 📊 Dashboard & Analitik
- Kartu ringkasan berwarna: **Progress Task**, **Potensi Reward**, **Hasil Airdrop**, **Masih Terkunci** (vesting), **Tingkat Berhasil**
- Grafik donat **Status Proyek** dan kartu analitik lainnya
- Panel **Perlu Perhatian**: deadline lewat, siap di-claim, vesting yang bisa dibuka, dan proyek yang lama tidak diperbarui
- Tabel proyek dengan pencarian, filter (status, tipe, prioritas, chain, deadline), dan pengurutan kolom

### 🗂 Manajemen Proyek
- Tambah, edit, dan hapus proyek airdrop
- **Logo / gambar proyek** (otomatis dikecilkan; tanpa logo dipakai huruf awal nama)
- **Chain / network custom**: tambah sendiri chain baru yang belum ada di daftar
- Progres task (selesai / total), estimasi reward, prioritas, token, deadline, tanggal input, link, dan catatan
- **Pilih akun yang ikut airdrop** langsung di form proyek (kotak centang, ada tombol *Pilih semua* dan *Kosongkan*). **Jumlah akun dihitung otomatis** dan terhubung dua arah dengan data akun (lihat [Relasi Proyek ⇄ Akun](#-relasi-proyek--akun))
- Detail proyek: daftar task, wallet terdaftar, **akun yang ikut** (klik nama akun untuk membukanya), log aktivitas, dan hasil airdrop per akun

### 👤 Manajemen Akun
- Satu akun = satu identitas yang dipakai untuk ikut airdrop
- **Foto profil / emoji** dan warna untuk tiap akun
- **Kategori / grup akun** (misalnya Farming, Testnet, Burner) lengkap dengan filter dan pengelompokan
- Simpan banyak **wallet** (alamat + label) dan **akun sosial** (Email, X/Twitter, Telegram, Discord, Medium, Reddit, GitHub, LinkedIn, YouTube, TikTok, Instagram, lainnya)
- Pilih proyek apa saja yang diikuti tiap akun. Pilihan ini otomatis tercermin di data proyek, dan sebaliknya
- Kartu akun berwarna mengikuti warna akunnya

### 🔗 Proyek & Akun Saling Terhubung
- Hubungan antara proyek dan akun **tersinkron otomatis di dua arah**, tanpa perlu menghitung manual
- Kolom **Akun** di tabel proyek menampilkan jumlah akun; arahkan kursor untuk melihat nama-namanya
- Menghapus proyek otomatis melepasnya dari semua akun, dan menghapus akun otomatis mengurangi jumlah akun di proyek terkait

### 💰 Hasil Airdrop & Vesting
- Catat hasil airdrop **per akun per proyek**: jumlah token, ticker, harga per token, total USD, status, tanggal, catatan
- **Jadwal vesting**: buat otomatis (TGE %, jumlah termin, jarak antar termin) atau isi manual
- Rincian vesting: bar progres, total / sudah claim / siap claim / masih terkunci, unlock berikutnya beserta hitungan hari
- Tandai tiap termin sebagai **Claimed** dengan satu klik
- Total hasil per akun, per proyek, dan di seluruh aplikasi
- Export hasil airdrop ke CSV

### 🏆 Point Proyek
- Menu **Point** tersendiri untuk mencatat point dari proyek yang kamu ikuti
- **Pilih proyek dari daftar proyek** yang sudah kamu input di menu Proyek
- Tambahkan **jenis point** (misalnya XP, Season 1 Points, Loyalty Points, Rank, Gems; bisa mengetik jenis sendiri) beserta **jumlah point**
- Dua cara mencatat: **Per Akun** (tiap akun punya jumlah point sendiri) atau **Total Proyek** (satu angka untuk seluruh proyek)
- Mode **Per Akun**: daftar akun diambil dari data akun yang mengikuti proyek tersebut. Ada tombol *Terapkan ke semua* untuk mengisi jumlah yang sama, dan akun lain bisa ditambahkan dari data akun (otomatis ditautkan ke proyek)
- Dua tampilan: **🏆 Per Proyek** (kartu proyek berisi rincian point tiap akun) dan **👤 Per Akun** (kartu akun berisi point dari setiap proyek yang diikutinya, lengkap dengan tombol *+ Catat* untuk proyek yang belum punya point)
- Memperbarui jumlah point menyimpan **riwayatnya**, dan perubahan dari catatan sebelumnya tampil sebagai ▲ naik / ▼ turun
- Kartu ringkasan: proyek ber-point, akun ber-point, jenis point, total point, dan proyek dengan point terbanyak
- Cari, filter (proyek, akun, atau jenis point), urutkan (terbanyak, nama, terbaru), dan export ke CSV (termasuk kolom akun)
- Daftar akun **berurutan per grup akun** (grup A–Z, lalu nama; akun tanpa grup di akhir), lengkap dengan judul grup. Di tampilan Per Akun ada opsi urut *Grup akun* sebagai bawaan
- **Nama akun bisa diklik** (di kartu proyek, kartu akun, dan detail proyek) untuk membuka detail akun tanpa meninggalkan halaman Point
- Point juga tampil di detail proyek; menghapus proyek atau akun ikut menghapus point terkait

### 🗓 Rekap Tahunan & Bulanan
- Lihat daftar proyek **per tahun** atau **per bulan**
- Dasar rekap bisa dipilih: **tanggal input** atau **deadline**
- Ringkasan jumlah proyek per status dan rata-rata progres, plus kotak 12 bulan yang bisa diklik
- Export rekap ke CSV

### 🔎 Explorer
- Daftar block explorer berbagai jaringan dengan pencarian cepat

### ✅ Check-in Harian
- Aktifkan check-in harian untuk proyek mana pun (dari menu **Proyek → Check-in Harian**, atau dari detail proyek)
- **Hari check-in berganti setiap pukul 07:00 WIB** (reset otomatis). Status "sudah check-in" dihitung per hari
- Atur **masa check-in**: tanggal mulai dan tanggal berakhir (opsional; kosongkan agar berulang terus)
- Selama belum ditandai selesai, muncul **banner pengingat + nada alarm + notifikasi browser**, berulang sesuai jeda yang dipilih (15 menit sampai 3 jam), dan **otomatis berhenti setelah masa check-in berakhir**
- **Check-in per akun**: setiap akun yang join sebuah proyek punya status check-in sendiri. Kartu proyek menampilkan siapa yang **sudah (✔)** dan **belum (○)**, lengkap dengan bar progres (mis. `3/4 akun sudah check-in`), diurutkan per grup akun. Klik lingkaran untuk menandai satu akun, atau **✔ Semua** untuk semua akun sekaligus
- Panel **📋 Belum check-in hari ini** di halaman Check-in Harian merangkum **proyek mana dan akun mana** yang belum, dengan tombol tandai langsung. Proyek dianggap selesai bila semua akunnya sudah check-in; akun baru yang join otomatis ikut dihitung
- Banner pengingat, notifikasi, dan panel **Perlu Perhatian** dashboard menyebut jumlah dan nama akun yang belum check-in. Di **detail akun** ada bagian *Check-in Hari Ini* untuk semua proyek yang diikuti akun itu
- Proyek yang belum punya akun tetap bisa dicentang per proyek
- Bisa dihentikan manual kapan saja, dan diaktifkan lagi
- Penghitung **streak**, total check-in, riwayat 14 hari terakhir, dan hitung mundur menuju reset berikutnya
- Lencana jumlah proyek yang belum check-in di sidebar, judul tab (`(2) Web3 Airdrop Tracker`), dan panel **Perlu Perhatian** di dashboard
- Tombol **✔ Selesai** langsung di banner, dan tombol **Buka Link** ke halaman proyek

### ⏰ Alarm Deadline
- Pengingat proyek yang mendekati atau melewati deadline
- Notifikasi browser dan suara (opsional), batas hari bisa diatur

### 💾 Data, Backup & Sinkronisasi
- **Auto-save ke file** di harddisk (File System Access API), bisa diarahkan ke folder Google Drive / OneDrive / Dropbox
- **Download Backup** dan **Restore** seluruh data (satu file `.json`)
- Export / import proyek dan akun (CSV & JSON)
- **Sinkronisasi ke Google Sheets** (satu arah, termasuk hasil airdrop dan rekap per proyek)

### 👥 Multi-user & Keamanan Ringan
- Login dengan password, role **Admin** dan **User**
- Hak akses per user: Dashboard, Akun, Explorer, Export, Import, Hapus
- Log aktivitas login

### 🎨 Tampilan
- **11 tema**, termasuk 6 tema premium (lihat [Tema Tampilan](#-tema-tampilan))
- Menu **Collapsible Icon Menu**: sidebar bisa menciut menjadi ikon, responsif untuk desktop, tablet, dan HP
- Kartu berwarna dan mudah dikenali

---

## 🚀 Cara Menjalankan

### Opsi 1 — Langsung buka file (paling mudah)
1. Unduh file `index.html` dari repository ini.
2. Klik dua kali, atau seret ke Chrome / Edge / Firefox.

> Untuk fitur auto-save ke file, gunakan **Chrome atau Edge di komputer**.

### Opsi 2 — Hosting gratis di GitHub Pages
1. Buat repository baru di GitHub, misalnya `web3-airdrop-tracker`.
2. Unggah file aplikasi dan **ubah namanya menjadi `index.html`**, lalu unggah juga `README.md`.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Source: Deploy from a branch**, **Branch: `main`**, folder **`/ (root)`**, lalu **Save**.
5. Tunggu beberapa menit. Alamatnya menjadi `https://USERNAME.github.io/NAMA-REPO/`.

Hosting ini hanya menyajikan file. Data milikmu tetap tersimpan di browser masing-masing pengunjung dan **tidak ikut terunggah** ke GitHub.

### Struktur repository yang disarankan
```
web3-airdrop-tracker/
├── index.html      # aplikasi (satu file)
├── README.md       # dokumentasi ini
├── LICENSE         # lisensi MIT
└── .gitignore      # mencegah file backup data ikut terunggah
```

Contoh `.gitignore`:
```
# jangan unggah data pribadi
w3tracker_data*.json
w3tracker_backup*.json
*.csv
```

---

## ⚙️ Pengaturan Awal

### 1. Login pertama
- Password bawaan: **`w3tracker`**
- Setelah masuk, segera ganti lewat tombol **🔑 Password** di bagian bawah sidebar.

### 2. Tambah akun
1. Buka menu **Akun → + Tambah Akun**.
2. Isi nama, foto atau emoji, dan **kategori / grup**.
3. Di halaman detail akun, tambahkan wallet dan akun sosial.

> Disarankan menambah akun **lebih dulu**, supaya bisa langsung dipilih saat membuat proyek.

### 3. Tambah proyek pertama
1. Klik **+ Tambah Proyek**.
2. Isi nama, chain (atau pilih **➕ Tambah chain baru…**), tipe, status, prioritas, jumlah task, deadline, dan link.
3. Pada **Akun Ikut Airdrop**, centang akun yang kamu pakai. Jumlah akun terisi otomatis.
4. Upload logo jika perlu, lalu **Simpan**.

### 4. Catat point proyek (opsional)
1. Buka menu **Point → + Tambah Point**.
2. Pilih proyek dan isi **jenis point**.
3. Pilih **Per Akun** lalu isi jumlah point tiap akun (atau **Total Proyek** bila tidak dirinci per akun), kemudian **Simpan**.
4. Untuk memperbarui, klik **Edit** pada jenis point tersebut. Riwayat dan selisihnya tersimpan otomatis.
5. Lihat rekap per akun lewat tab **👤 Per Akun**.

### 5. Aktifkan check-in harian (opsional)
1. Buka **Proyek → Check-in Harian**, pilih proyek, lalu klik **+ Aktifkan Check-in**.
2. Isi tanggal mulai dan (jika ada) tanggal berakhir, lalu **Simpan**.
3. Klik **🔔 Aktifkan Notifikasi** dan izinkan saat browser meminta, lalu **▶ Tes Alarm** untuk memastikan suara berbunyi.
4. Tandai check-in setiap hari per akun (klik lingkaran ○ di samping nama akun) atau **✔ Semua Akun Sudah** untuk semuanya. Hari berganti pukul 07:00 WIB.
5. Agar daftar akun muncul, pilih akun yang join proyek tersebut di **Edit Proyek → Akun Ikut Airdrop** atau di **Edit Akun**.

### 6. Catat hasil airdrop & vesting
1. Buka detail akun, lalu bagian **💰 Hasil Airdrop**.
2. Klik **+ Catat** pada proyek yang bersangkutan.
3. Isi jumlah token dan harga. Jika token terkunci, isi bagian **Jadwal Vesting** (otomatis atau manual).
4. Setelah token benar-benar diambil, klik **Tandai Claimed** pada termin tersebut.

---

## 🔗 Relasi Proyek ⇄ Akun

Dua arah, satu sumber data:

| Kamu melakukan | Hasilnya |
|---|---|
| Mencentang akun di form **Proyek** | Proyek itu otomatis masuk ke daftar **Proyek yang Diikuti** milik akun tersebut |
| Memilih proyek di **Edit Akun** | Jumlah akun di proyek tersebut ikut bertambah |
| Mengosongkan semua centang | Jumlah akun proyek menjadi 0 |
| Menghapus proyek | Proyek dilepas dari semua akun |
| Menghapus akun | Jumlah akun di proyek terkait diperbarui |

**Proyek lama yang jumlah akunnya diisi manual** tidak diubah. Form edit menampilkan catatan "Sebelumnya diisi manual". Begitu kamu memilih akun, jumlahnya berpindah menjadi otomatis.

---

## 💾 Menyimpan & Backup Data

Secara bawaan data disimpan di **penyimpanan browser (localStorage)**. Data akan hilang jika cache atau data browser dibersihkan, atau jika kamu berganti browser dan perangkat. Karena itu **buat backup** secara rutin.

Buka tombol **Data & Backup** di pojok kanan atas:

| Fitur | Fungsi |
|---|---|
| **Buat File Baru / Pilih File yang Ada** | Hubungkan ke satu file `.json` di harddisk. Setiap data berubah, file diperbarui otomatis. |
| **Simpan Sekarang** | Paksa tulis ke file yang sudah terhubung. |
| **Hubungkan Ulang** | Browser meminta izin menulis lagi setiap dibuka ulang. Klik sekali. |
| **Download Backup** | Unduh seluruh data sebagai `.json` (jalan di semua browser). |
| **Restore Data** | Pulihkan dari file backup. Data saat ini akan diganti dan kamu perlu login ulang. |

**Tips:** letakkan file data di folder yang disinkronkan **Google Drive untuk Desktop**, OneDrive, atau Dropbox supaya otomatis tercadangkan di cloud.

> Penting: data di `file://` dan di alamat GitHub Pages tersimpan **terpisah**. Untuk memindahkan data, **Download Backup** di satu tempat lalu **Restore** di tempat lain.

---

## 📤 Sinkronisasi Google Sheets

Opsional. Cocok untuk melihat data dari HP atau berbagi tampilan. Sinkronisasi ini **satu arah** (aplikasi → Sheets) dan tidak bisa dipakai untuk memulihkan data.

1. Buka menu **Pengaturan → Google Sheets**.
2. Klik **📋 Copy** pada kode Apps Script di Langkah 1.
3. Buat Google Sheets baru, lalu buka **Extensions → Apps Script**. Hapus isi bawaan, tempel kodenya, dan simpan.
4. Klik **Deploy → New deployment → Web app**, atur **Execute as: Me** dan **Who has access: Anyone**, lalu **Deploy** dan beri izin.
5. Salin **Web app URL**, tempel ke aplikasi, lalu klik **Simpan URL**.
6. Klik **⚡ Sync Semua Sekarang**.

Tab yang dibuat otomatis: **Proyek Airdrop**, **Daftar Akun**, **Hasil Airdrop**, dan **Rekap Hasil per Proyek**.

**Memperbarui kode?** Tempel kode baru, lalu **Deploy → Manage deployments → ✏️ Edit → Version: New version → Deploy**. URL tetap sama.

> Isi tab di Sheets **ditimpa** setiap sync. Jangan mengetik langsung di tab tersebut.
> Siapa pun yang memegang URL Web App bisa menulis ke sheet-mu, jadi **jangan bagikan URL itu** atau mempublikasikannya di repository.

---

## 👥 Manajemen User & Hak Akses

Menu **Users** hanya terlihat oleh Admin.

- **Admin**: akses penuh, termasuk mengelola user.
- **User**: akses sesuai izin yang diberikan, yaitu Dashboard, Akun, Explorer, Export, Import, dan Hapus.
- Admin bisa menambah, mengubah, menangguhkan (suspend), dan menghapus user.

---

## ⏰ Alarm Deadline & Notifikasi

Buka **Proyek → Alarm Deadline**:
- **Batas hari** sebelum deadline (bawaan 3 hari)
- **Suara** alarm (aktif/nonaktif)
- **Notifikasi browser**: klik izinkan saat browser meminta. Notifikasi hanya muncul saat aplikasi terbuka.

---

## 🎨 Tema Tampilan

Ganti lewat **Pengaturan → Ganti Tema**. Pilihan tema disimpan di browser.

| Tema | Gaya |
|---|---|
| Dark Purple | Tema asli, gelap elegan |
| Cyber Neon | Gelap dengan neon glitch |
| Glass Light | Terang dengan efek kaca |
| Obsidian Gold | Gelap mewah dengan aksen emas |
| Aurora Teal | Gelap dengan hijau teal |
| **Midnight Neon** | Navy gelap, cyan, dan biru elektrik |
| **Minimalist Clean** | Putih bersih, lega, tipografi elegan |
| **Cyberpunk Future** | Hitam, pink neon, cyan, dan efek glow |
| **Emerald Finance** | Hijau emerald, hitam, dan aksen silver |
| **Luxury Black Gold** | Hitam pekat dengan aksen emas |
| **Modern Brutalist** | Hitam putih tegas dengan aksen oranye |

> Font tema dimuat dari Google Fonts, jadi butuh internet agar tampilan persis sesuai rancangan. Tanpa internet, aplikasi memakai font cadangan.

---

## 🏷 Kategori & Pilihan Data

**Status proyek:** `Active` · `Claim` · `Waiting` · `Done` · `Dead`

**Tipe airdrop:** `Testnet` · `Mainnet` · `Social Task` · `DeFi` · `NFT` · `Gaming` · `Infrastructure`

**Prioritas:** `High` · `Medium` · `Low` · `Unknown`

**Chain / network:** Ethereum, Solana, Arbitrum, Optimism, Base, zkSync, Sui, Aptos, Cosmos, BNB Chain, Polygon, Starknet, Scroll, Linea, Monad, TON, Lainnya, ditambah **chain custom buatanmu sendiri**.

**Jenis point:** bebas, kamu menentukan sendiri. Saran bawaan: `XP` · `Points` · `Season 1 Points` · `Loyalty Points` · `Quest Points` · `Referral Points` · `Staking Points` · `Rank` · `Gems`

**Status hasil airdrop:** `Belum Claim` · `Vesting` · `Claimed` · `Sudah Dijual` · `Tidak Dapat`

**Status termin vesting:** 🔒 Terkunci · 🔓 Siap Claim · ✅ Sudah Claim

**Kategori akun:** bebas, kamu menentukan sendiri (contoh: Farming Utama, Testnet, Burner, Keluarga).

---

## 🌐 Kompatibilitas Browser

| Fitur | Chrome / Edge (desktop) | Chrome Android | Firefox / Safari |
|---|:---:|:---:|:---:|
| Semua fitur utama | ✅ | ✅ | ✅ |
| Auto-save ke file di harddisk | ✅ | ❌ | ❌ |
| Download Backup & Restore | ✅ | ✅ | ✅ |
| Sinkronisasi Google Sheets | ✅ | ✅ | ✅ |

Di HP, menu tampil sebagai **rail ikon** di sisi kiri. Ketuk ikon ☰ di bagian atas untuk membuka menu lengkap.

---

## 🛠 Pemecahan Masalah

**Lupa password**
Buka halaman login, klik **Lihat petunjuk reset**, lalu ikuti langkahnya. Jika perlu, jalankan di Console browser (F12) pada halaman aplikasi:
```js
localStorage.removeItem('w3_pw_hash');
```
Jika masih belum bisa masuk dan kamu memakai akun user lain, hapus juga `w3_users` (ini mereset daftar user ke bawaan, sedangkan data proyek dan akun tidak terhapus), lalu muat ulang dan login dengan `w3tracker`.

**Data hilang setelah buka di browser lain / alamat lain**
Data tersimpan per browser dan per alamat. Gunakan **Download Backup** lalu **Restore** di tempat baru.

**Menu tidak muncul di HP**
Pastikan memakai versi terbaru dari file. Menu tampil sebagai kolom ikon di kiri. Jika masih bermasalah, muat ulang halaman dan hindari membuka file langsung dari pratinjau file manager.

**Jumlah akun di proyek tidak sesuai**
Jumlah akun dihitung dari akun yang memilih proyek tersebut. Proyek lama yang diisi angka manual tetap memakai angka itu sampai kamu memilih akun di form proyek. Buka **Edit Proyek**, lalu centang akun yang ikut.

**Alarm check-in tidak berbunyi / tidak muncul**
- Aplikasi harus **terbuka di browser** (tab boleh di latar belakang). Pengingat tidak berjalan saat browser atau tab ditutup, karena aplikasi ini tidak punya server.
- Browser baru mengizinkan suara setelah kamu **mengetuk atau mengklik halaman minimal sekali**. Pakai **▶ Tes Alarm** untuk memastikan.
- Pastikan volume perangkat menyala dan tombol **🔊 Suara** di halaman Check-in Harian aktif.
- Di **Chrome Android**, notifikasi sistem tidak didukung untuk halaman seperti ini. Pengingat tetap muncul sebagai banner di dalam aplikasi dan bersuara.
- Sebagian HP menunda tab di latar belakang untuk menghemat baterai, sehingga pengingat bisa terlambat sampai tab dibuka lagi.

**Auto-save minta izin lagi setiap dibuka**
Perilaku normal Chrome. Klik **Hubungkan Ulang** sekali.

**Sinkronisasi Sheets tidak menampilkan tab hasil airdrop**
Kode Apps Script lama masih aktif. Tempel kode terbaru dan deploy sebagai **New version**.

---

## 🔐 Keamanan

- Password login diproses **di sisi browser** dan hanya melindungi dari akses iseng. Ini bukan keamanan setingkat server. **Jangan** menyimpan seed phrase atau private key di aplikasi ini. Gunakan hanya untuk alamat wallet publik dan catatan.
- **Jangan unggah file backup atau data pribadi ke repository publik**. Tambahkan ke `.gitignore`.
- Jangan bagikan URL Apps Script Web App.
- Ganti password bawaan `w3tracker` sebelum dipakai serius.

---

## 📄 Lisensi

Dirilis di bawah lisensi [MIT](LICENSE). Bebas dipakai, diubah, dan dibagikan dengan tetap menyertakan pemberitahuan lisensi.

---

<p align="center">Dibuat untuk membantu mencatat dan memantau airdrop dengan rapi. 🪂</p>
