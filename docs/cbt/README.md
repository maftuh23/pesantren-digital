# Panduan Visual & Demo — CBT Pesantren Digital

Dokumentasi penggunaan, galeri tampilan antarmuka (**Sky Sanctuary UI**), dan video demo lengkap untuk **CBT Pesantren Digital** (*Computer-Based Test* terintegrasi SIAKAD).

---

## Video Demo Lengkap

- **Video HD (MP4, 1280×760, 46 detik):** [`demo-cbt-sky-sanctuary.mp4`](./videos/demo-cbt-sky-sanctuary.mp4)
- **Pratinjau Cepat (GIF):**

![Demo CBT Pesantren Digital](./videos/preview-cbt-sky-sanctuary.gif)

---

## 1. Tiga Pilihan Nuansa Biru Muda

Pengguna (staf maupun santri) dapat mengganti nuansa warna langsung dari tombol **Nuansa** di header tanpa muat ulang halaman:

| Sky Breeze (`#0ea5e9`) | Aqua Mint (`#06b6d4`) | Soft Ocean (`#2563eb`) |
| :---: | :---: | :---: |
| ![Dashboard Sky Breeze](./images/02-dashboard-sky.png) | ![Dashboard Aqua Mint](./images/03-dashboard-aqua.png) | ![Dashboard Soft Ocean](./images/04-dashboard-ocean.png) |

---

## 2. Alur Panitia, Guru & Pengawas

### 2.1 Masuk Staf (SSO SIAKAD)
Guru, panitia, dan pengawas masuk menggunakan satu akun SIAKAD tanpa kata sandi tambahan.

![Halaman Masuk Staf](./images/01-login-staf.png)

### 2.2 Dasbor Panitia
Menampilkan ringkasan sesi hari ini, jumlah peserta terjadwal, kesiapan naskah terkunci, peserta aktif, status pemeriksaan pra-ujian, dan linimasa kejadian terakhir.

![Dasbor Panitia](./images/02-dashboard-sky.png)

### 2.3 Bank Soal & Form Soal Baru (Select2 Pencarian Instan)
Mendukung soal pilihan ganda, benar/salah, pilihan ganda kompleks, dan uraian — lengkap dengan teks Arab otomatis rata kanan (*Amiri*), pratinjau langsung, serta dropdown **Select2 pencarian instan** untuk memilih mapel.

![Daftar Bank Soal](./images/05-bank-soal.png)

![Form Soal Baru dengan Select2](./images/06-soal-baru-select2.png)

### 2.4 Susun Naskah Ujian (Select2 + Pengacakan Soal/Opsi)
Pemilihan periode ujian dan mata pelajaran dilengkapi pencarian cepat serta sakelar acak urutan soal dan opsi per santri.

![Form Naskah Baru dengan Select2](./images/07-naskah-baru-select2.png)

### 2.5 Papan Token Ujian Hari Ini
Token sesi tampil besar dalam kartu tiket biru muda dengan tombol **Salin** sekali klik dan **Ganti token** untuk panitia.

![Papan Token Ujian](./images/08-token-ujian.png)

### 2.6 Pantau Ruang Ujian (Live Proctoring)
Pengawas dapat memantau status seluruh peserta secara real-time (belum login, sedang mengerjakan, offline, selesai), menyalin token, hingga mengimpor cadangan jawaban.

![Pantau Ruang Ujian](./images/09-pantau-ruang.png)

### 2.7 Hasil & Analisis Nilai
Rekap nilai lengkap dengan status uraian menunggu penilaian, sebaran nilai otomatis, ekspor Excel, analisis butir soal, dan fitur **Salin ke Nilai SIAKAD**.

![Hasil dan Analisis Nilai](./images/10-hasil-analisis.png)

---

## 3. Alur Peserta (Santri)

### 3.1 Masuk dengan Kartu Ujian
Santri masuk memakai nomor peserta (mis. `UTS1-0015`) dan kata sandi dari kartu ujian yang dicetak panitia.

![Masuk Ujian Santri](./images/11-ujian-masuk-santri.png)

### 3.2 Konfirmasi Identitas & Input Token Pengawas
Sebelum timer dimulai, santri memverifikasi nama, kelas, dan naskah ujian, lalu memasukkan token dari pengawas.

![Konfirmasi Identitas dan Token](./images/12-ujian-konfirmasi-token.png)

### 3.3 Ruang Ujian Interaktif (Desktop & Mobile)
Ruang ujian menampilkan cincin hitung mundur berbasis jam server, tipografi Arab-Indonesia yang lega, efek riak saat memilih opsi, penanda **Ragu-ragu**, peta nomor soal di sisi kanan, serta simpan otomatis tahan putus internet.

#### Tampilan Desktop
![Ruang Ujian Desktop](./images/13-ruang-ujian-santri.png)

#### Tampilan Mobile (HP Santri)
<p align="center">
  <img src="./images/14-ruang-ujian-mobile.png" alt="Ruang Ujian Mobile" width="340" />
</p>

### 3.4 Konfirmasi Jawaban Terkirim
Setelah seluruh jawaban tersimpan dan dikumpulkan, santri melihat layar konfirmasi yang tenang tanpa menampilkan kunci jawaban.

![Jawaban Terkirim](./images/15-ujian-selesai.png)
