# Panduan Visual & Demo — SIAKAD Pesantren Digital

Dokumentasi penggunaan, galeri tampilan antarmuka (**Sky Sanctuary UI**), dan video demo lengkap untuk **SIAKAD Pesantren Digital** (*Sistem Informasi Akademik, Kesantrian, Tahfidz/Nadhom, Keuangan, Portal Santri, dan Portal Orang Tua*).

---

## Video Demo Lengkap

- **Video HD (MP4, 1280×760, 42 detik):** [`demo-siakad-sky-sanctuary.mp4`](./videos/demo-siakad-sky-sanctuary.mp4)
- **Pratinjau Cepat (GIF):**

![Demo SIAKAD Pesantren Digital](./videos/preview-siakad-sky-sanctuary.gif)

---

## 1. Tiga Pilihan Nuansa Biru Muda (Grafik & Sidebar Adaptif)

Pengguna dapat mengganti nuansa warna langsung dari tombol **Nuansa** di bilah atas tanpa muat ulang halaman — termasuk warna grafik ApexCharts, kartu metrik, tombol, dan aksen sidebar yang ikut menyesuaikan secara langsung:

| Sky Breeze (`#0ea5e9`) | Aqua Mint (`#06b6d4`) | Soft Ocean (`#2563eb`) |
| :---: | :---: | :---: |
| ![Dashboard Sky Breeze](./images/02-dashboard-sky.png) | ![Dashboard Aqua Mint](./images/03-dashboard-aqua.png) | ![Dashboard Soft Ocean](./images/04-dashboard-ocean.png) |

---

## 2. Alur Staf, Guru, Musyrif & Bendahara

### 2.1 Halaman Masuk SIAKAD (Staf & Santri)
Satu gerbang masuk yang bersih dengan latar Sky Sanctuary lembut, input lapang, tombol intip kata sandi (*eye toggle*), dan pemilih **3 nuansa biru** langsung di pojok kanan atas.

![Halaman Masuk SIAKAD](./images/01-login-siakad.png)

### 2.2 Dasbor Utama Pesantren
Menampilkan kartu KPI dengan halo biru lembut (Santri aktif, Hadir hari ini, Tunggakan jatuh tempo, Santri sedang di luar), grafik tren kehadiran 14 hari terakhir, serta daftar antrean **Perlu ditindak**.

![Dasbor Utama SIAKAD](./images/02-dashboard-sky.png)

### 2.3 Data Santri & Pencarian Cepat
Daftar santri dengan filter status berbentuk pil (`Semua`, `Aktif`, `Lulus`, `Pindah`, `Keluar`), pencarian nama/NISN/NIS, serta navigasi cepat ke profil, kartu pelajar, dan ubah data.

![Data Santri](./images/05-data-santri.png)

### 2.4 Profil Santri Terpadu
Header profil santri dengan avatar inisial Sky Sanctuary, status aktif, pintasan QR & Kartu Pelajar, identitas lengkap, serta tautan Wali Murid dengan **Select2 pencarian instan**.

![Profil Santri](./images/06-profil-santri.png)

### 2.5 Presensi Harian
Ringkasan status kehadiran harian (Hadir, Terlambat, Izin, Sakit, Alpa), pemilih kelas Select2, tombol **Tandai semua hadir** sekali klik, dan catatan yang tampil ke portal wali.

![Presensi Harian](./images/07-presensi-harian.png)

### 2.6 Buku Setoran Hafalan Tahfidz (Select2 Pencarian Surah)
Sheet setoran satu tangan untuk musyrif dilengkapi chip jenis setoran (`Hafalan awal`, `Ziyadah`, `Murojaah`, `Ujian`), **Select2 pencarian surah instan** (ketik nama surah seperti `Mul` → `67. Al-Mulk`), chip mutu, serta tombol **Simpan & Berikutnya**.

![Buku Setoran Hafalan dengan Select2](./images/08-hafalan-select2.png)

### 2.7 Dasbor Keuangan Pesantren
Ringkasan penerimaan hari ini, tunggakan jatuh tempo, saldo kas & rekening, titipan tabungan santri, grafik penerimaan 6 bulan terakhir, dan daftar mutasi terbaru.

![Dasbor Keuangan](./images/09-keuangan-dasbor.png)

### 2.8 Loket Tabungan Santri (Chip Nominal Cepat + Terbilang Otomatis)
Input nominal Rupiah (`MoneyInput`) interaktif dengan **chip tambah cepat** (`+50rb`, `+100rb`, `+250rb`, `+500rb`) dan pratinjau **Terbilang bahasa Indonesia secara langsung** (contoh: *Dua ratus ribu rupiah*) untuk mencegah salah ketik nol.

![Loket Tabungan Santri dengan Terbilang](./images/10-tabungan-terbilang.png)

---

## 3. Portal Santri

Santri masuk melalui `/login` menggunakan NISN dan kata sandi untuk memantau presensi bulanan, progres hafalan Tahfidz & Nadhom (*Alfiyah Ibnu Malik*), tugas/materi LMS, nilai rapor, jadwal, dan saldo tabungan.

![Portal Santri](./images/11-portal-santri.png)

---

## 4. Portal Orang Tua / Wali (Desktop & Mobile)

### 4.1 Masuk Portal Orang Tua
Wali masuk praktis menggunakan **NISN anak + tanggal lahir anak** (mendukung OTP WhatsApp opsional), tanpa perlu menghafal kata sandi terpisah.

![Masuk Portal Orang Tua](./images/12-portal-wali-login.png)

### 4.2 Beranda Portal Orang Tua (Desktop & Mobile)
Menyajikan pemilih anak (bagi wali dengan lebih dari satu putra/putri di pondok), notifikasi konfirmasi izin keluar, informasi wali kelas/kamar/musyrif, rekap presensi, hafalan, kesehatan, dan tagihan.

#### Tampilan Desktop
![Portal Orang Tua Desktop](./images/13-portal-wali-desktop.png)

#### Tampilan Mobile (HP Orang Tua / Wali)
<p align="center">
  <img src="./images/14-portal-wali-mobile.png" alt="Portal Orang Tua Mobile" width="340" />
</p>

---

## 5. Website Publik Pesantren (Beranda, Berita, SPMB, Donasi & Kontak)

Seluruh halaman publik pesantren menggunakan desain **Sky Sanctuary** yang selaras dengan panel SIAKAD — lengkap dengan pemilih **3 nuansa biru** di bilah navigasi, sambutan pimpinan, berita, agenda, galeri, pendaftaran santri baru (SPMB), donasi, dan formulir kontak yang lapang.

### 5.1 Beranda Website Publik
![Beranda Website Publik](./images/15-website-publik-beranda.png)

### 5.2 Halaman Kontak & Pesan Publik
![Halaman Kontak Publik](./images/16-website-publik-kontak.png)

