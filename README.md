# Kalender Falak v40

Proyek Android *Kalender Falak* siap build otomatis melalui **GitHub Actions** (tanpa perlu install Android Studio).

## Pembaruan Utama (v40)
- **Notifikasi Berjalan Bilah Status Lebih Ringkas (`FalakLiveNotifService.java`):**
  - Menghapus tombol **Matikan** pada notifikasi (tetap dapat diatur dari *Pengaturan → 6. Pengingat dan Alarm*).
  - Baris atas menampilkan **`Kalender Falak • [Desa/Lokasi]`** (menggantikan jam WIB).
  - Baris utama langsung menampilkan **`[Waktu WIS] | [Sholat Berikutnya] -[Sisa Waktu]`** (misal: `10:58:56 WIS | Subuh -05:28`).
- **Info Perkiraan Awal Bulan di Halaman Utama Ijtima':**
  - Menampilkan kartu ringkas **Perkiraan 1 [Bulan] [Tahun] H** (hari, pasaran, tanggal Masehi, dan status Imkan/Istikmal/Isbat) langsung di halaman utama Ijtima' untuk ketiga metode (**Hisab Qath'i Al Anwar**, **Hisab Taqribi Al Anwar**, dan **Ephemeris Jean Meeus**).
- **Cara Menghitung Lengkap Ephemeris Jean Meeus:**
  - Tombol **`Perhitungan Rinci →`** pada kartu Jean Meeus kini membuka halaman langkah perhitungan lengkap (JD, T, ΔT, Konjungsi, Matahari, Bulan, GST/LST/HA, Irtifa' Hakiki Kemenag, Paralaks/Refraksi/Dip, Irtifa' Mar'i BMKG, Azimut, Elongasi, Iluminasi & Mukts) seragam dengan Qath'i & Taqribi Al Anwar.
- **Hapus Pilihan Uji Hilal & Banner Waktu Sholat Berjalan:**
  - Seluruh pilihan *Uji Hilal* dihapus dari Pengaturan & panel tarik atas karena sudah otomatis mengunci **Sore ke-29 Hakiki** (dan Sore ke-30 saat Istikmal).
  - Banner *Waktu Sholat Berjalan* dan lencana kuning *Berjalan* dihapus dari tab Waktu Sholat agar tampilan 8 jadwal sholat lebih bersih.
  - Sinkronisasi bilah atas tab Ijtima' pada mode Qath'i diperbaiki agar selalu serasi dengan bulan yang ditampilkan.

## Cara Build APK di GitHub
1. Unggah seluruh isi folder proyek ini ke repositori GitHub Anda.
2. Buka tab **Actions** pada repositori GitHub Anda.
3. Pilih workflow **Build Kalender Falak APK** lalu tunggu selesai (hijau).
4. Unduh file **`Kalender-Falak-APK`** (`Kalender-Falak-v40.apk`) pada bagian **Artifacts**.
