# Pesantren Digital

**Pesantren Digital** adalah ekosistem aplikasi manajemen dan pembelajaran terpadu berbasis web untuk **pondok pesantren, madrasah, dan lembaga pendidikan Islam modern**. Seluruh aplikasi dirancang dengan bahasa antarmuka **Sky Sanctuary** — nuansa biru muda yang lapang, tenang, ramah anak muda, interaktif, serta dilengkapi **3 pilihan palet warna biru** yang dapat diganti langsung tanpa memuat ulang halaman.

---

## Apa Itu Pesantren Digital?

Banyak pondok pesantren menghadapi tantangan pencatatan yang masih tersebar di buku tulis, spreadsheet terpisah, dan grup pesan: data santri tidak sinkron dengan presensi, rekap setoran tahfidz menumpuk di akhir semester, tagihan SPP dan tabungan santri rawan selisih, pelaksanaan ujian berbasis kertas menyita waktu koreksi, sementara orang tua sulit memantau perkembangan putra/putrinya dari jauh.

**Pesantren Digital** menyatukan seluruh kebutuhan operasional pesantren dalam **satu ekosistem yang saling terhubung**:

1. **[`siakad/`](./siakad)** — *Sistem Informasi Akademik & Manajemen Pesantren* (Data Santri, Akademik & Rapor, Presensi Harian/QR, Kepengasuhan, Keasramaan, Buku Setoran Tahfidz & Nadhom, Keuangan/SPP/Tabungan/Beasiswa, Kepegawaian & Payroll, Donasi, Unit Usaha/POS, Aset & Surat, LMS, SPMB, Portal Santri, Portal Orang Tua, dan Website Publik Pesantren).
2. **[`cbt/`](./cbt)** — *Computer-Based Test (Ujian Digital)* yang terintegrasi SSO langsung dengan SIAKAD (Bank Soal Arab/Latin, Penyusunan Naskah & Acak Soal/Opsi, Papan Token Harian, Pantau Ruang Live, Analisis Butir Soal, Salin Nilai ke SIAKAD, serta Ruang Ujian Santri tahan putus internet).

> **Struktur Folder Kode Sumber (Git Submodules):**
> Folder [`siakad/`](./siakad) dan [`cbt/`](./cbt) di repositori ini terhubung langsung sebagai **Git Submodule** ke repositori resmi masing-masing aplikasi. Untuk mengkloning seluruh ekosistem beserta kode sumbernya:
> ```bash
> git clone --recurse-submodules https://github.com/maftuh23/pesantren-digital.git
> ```

---

## Ringkasan Fitur Utama

### 1. SIAKAD Pesantren Digital (`siakad/`)
- **Dasbor Eksekutif Adaptif:** KPI real-time (santri aktif, tingkat kehadiran, tunggakan jatuh tempo, santri di luar pondok), grafik tren kehadiran & penerimaan keuangan (ApexCharts adaptif 3 palet), serta daftar antrean *Perlu Ditindak*.
- **Data Pokok & Akademik:** Manajemen santri, alumni, guru, wali murid, rombel, jadwal pelajaran, jenis penilaian, rapor PDF, serta kenaikan kelas massal per tahun ajaran.
- **Presensi Harian, Pelajaran & QR Scan:** Pencatatan presensi sekali klik (*Tandai semua hadir*), pemindai QR kartu pelajar, jurnal mengajar guru, dan rekap bulanan otomatis.
- **Tahfidz Al-Qur'an & Nadhom Kitab:** Buku setoran satu tangan untuk musyrif dengan **Select2 pencarian 114 surah** & kitab nadhom (*Alfiyah Ibnu Malik*, dll.), klasifikasi *Ziyadah/Murojaah/Ujian/Awal*, laporan santri belum setor, dan kartu mutabaah PDF.
- **Keasramaan & Kepengasuhan:** Manajemen gedung/kamar/halaqah, izin keluar-masuk gerbang (konfirmasi wali + surat izin), poin pelanggaran & tindak lanjut ambang batas, prestasi, konseling, klinik kesehatan & stok obat, serta buku tamu kunjungan wali.
- **Keuangan, Tagihan & Tabungan Santri:** Distribusi tagihan SPP/bulanan, pencatatan pembayaran & kuitansi PDF, verifikasi bukti transfer wali, **Loket Tabungan Santri** dengan chip nominal cepat & **Terbilang Rupiah otomatis**, beasiswa/keringanan, buku kas & tutup buku periode.
- **Operasional Pendukung:** Kepegawaian & slip gaji (*Payroll*), Donasi Publik & kuitansi, Unit Usaha/Kantin (POS + batas jajan harian santri), Aset & Inventaris, Persuratan (dengan QR verifikasi publik), Perpustakaan Digital, serta Notifikasi & Broadcast WhatsApp/Email.
- **Portal Santri, Portal Orang Tua & Website Publik:** Portal santri (LMS materi/tugas, nilai, jadwal, hafalan, tabungan), Portal Orang Tua mobile-first (masuk cukup dengan NISN + tanggal lahir anak + pemilih multi-anak), dan Website Publik pesantren (Beranda, Program, Berita, Galeri, Agenda, Donasi, SPMB online, Kontak).

### 2. CBT Pesantren Digital (`cbt/`)
- **SSO Terintegrasi SIAKAD:** Guru, panitia, dan pengawas masuk menggunakan satu akun SIAKAD tanpa kata sandi tambahan.
- **Bank Soal Arab & Indonesia:** Mendukung Pilihan Ganda, Benar/Salah, Pilihan Ganda Kompleks, dan Uraian — lengkap dengan perataan teks Arab (*RTL Amiri*), pratinjau langsung, dan pencarian mapel instan (**Select2**).
- **Naskah & Pengacakan Otomatis:** Kunci naskah sebelum ujian dimulai, acak urutan soal & pilihan jawaban per peserta untuk meminimalkan kecurangan.
- **Token Harian & Live Proctoring:** Kartu token besar dengan tombol salin sekali klik, pantau status seluruh peserta secara real-time (belum masuk, mengerjakan, offline, selesai), dan impor cadangan jawaban.
- **Ruang Ujian Santri Tahan Offline:** Cincin hitung mundur berbasis jam server, autosave lokal, tombol *Ragu-ragu*, peta nomor soal interaktif, nyaman di desktop lab maupun layar ponsel.
- **Analisis Nilai & Sinkron SIAKAD:** Rekap nilai, penilaian uraian, distribusi skor, ekspor Excel, analisis butir soal, dan fitur **Salin ke Nilai SIAKAD**.

---

## Wiki & Panduan Fitur Lengkap

Jelajahi dokumentasi detail beserta tangkapan layar setiap modul di folder **[`wiki/`](./wiki/Home.md)**:

| Halaman Wiki | Materi yang Dibahas |
| :--- | :--- |
| **[Beranda Wiki](./wiki/Home.md)** | Peta navigasi dokumentasi seluruh ekosistem Pesantren Digital |
| **[01. Tentang Pesantren Digital](./wiki/01-Tentang-Pesantren-Digital.md)** | Visi, arsitektur sistem, stack teknologi, dan pembagian peran pengguna |
| **[02. SIAKAD: Akademik, Kesantrian & Presensi](./wiki/02-SIAKAD-Akademik-Kesantrian-Presensi.md)** | Login, Dasbor KPI, Data & Profil Santri, Presensi Harian, Asrama, Kepengasuhan, HR & Aset |
| **[03. SIAKAD: Tahfidz, Nadhom & Keuangan](./wiki/03-SIAKAD-Tahfidz-Keuangan-Tabungan.md)** | Buku Setoran Tahfidz/Nadhom (Select2 Surah), Dasbor Keuangan, Tagihan, Tabungan (`MoneyInput` Terbilang), Donasi & POS |
| **[04. Portal Santri, Portal Orang Tua & Website Publik](./wiki/04-Portal-Santri-Orang-Tua-Website-Publik.md)** | Portal Santri (LMS & Hafalan), Portal Orang Tua (Desktop & Mobile), serta Website Publik & SPMB |
| **[05. CBT: Ujian Berbasis Komputer](./wiki/05-CBT-Ujian-Berbasis-Komputer.md)** | Alur lengkap Panitia, Bank Soal, Naskah, Token, Pantau Ruang Live, Analisis Nilai & Ruang Ujian Santri |
| **[06. Sistem Desain Sky Sanctuary](./wiki/06-Sistem-Desain-Sky-Sanctuary.md)** | 3 Palet Biru Muda (*Sky Breeze*, *Aqua Mint*, *Soft Ocean*) & komponen input modern |

---

## Cuplikan Video Demo

### SIAKAD Pesantren Digital
![Preview Demo SIAKAD Sky Sanctuary](./docs/siakad/videos/preview-siakad-sky-sanctuary.gif)

> Video HD penuh (1280×760 MP4, 42 detik): [demo-siakad-sky-sanctuary.mp4](./docs/siakad/videos/demo-siakad-sky-sanctuary.mp4) · [Galeri Lengkap SIAKAD](./docs/siakad/README.md)

### CBT Pesantren Digital
![Preview Demo CBT Sky Sanctuary](./docs/cbt/videos/preview-cbt-sky-sanctuary.gif)

> Video HD penuh (1280×760 MP4, 46 detik): [demo-cbt-sky-sanctuary.mp4](./docs/cbt/videos/demo-cbt-sky-sanctuary.mp4) · [Galeri Lengkap CBT](./docs/cbt/README.md)

---

## 3 Nuansa Biru Muda (Sky Sanctuary)

Setiap halaman — mulai dari Website Publik, SIAKAD, hingga CBT — dilengkapi tombol pemilih **Nuansa** di bilah atas yang tersimpan otomatis di peramban:

| Sky Breeze (`#0ea5e9`) | Aqua Mint (`#06b6d4`) | Soft Ocean (`#2563eb`) |
| :---: | :---: | :---: |
| ![SIAKAD Sky Breeze](./docs/siakad/images/02-dashboard-sky.png) | ![SIAKAD Aqua Mint](./docs/siakad/images/03-dashboard-aqua.png) | ![SIAKAD Soft Ocean](./docs/siakad/images/04-dashboard-ocean.png) |
# pesantren-digital
