# 04 — Portal Santri, Portal Orang Tua & Website Publik

Ekosistem Pesantren Digital tidak hanya melayani pengurus di dalam kantor, tetapi juga menghadirkan pengalaman digital yang ramah bagi **santri**, **orang tua/wali**, dan **masyarakat umum**.

---

## 1. Portal Santri

Santri masuk lewat `/login` memakai **NISN + kata sandi** (akun santri baru otomatis diminta mengganti kata sandi bawaan saat pertama kali masuk). Di dalam Portal Santri tersedia:
- **Beranda Terpadu:** Ringkasan NISN, persentase presensi bulan berjalan, rata-rata nilai, status presensi hari ini, **progres hafalan Tahfidz & Nadhom terbaru**, saldo tabungan, serta riwayat jajan kantin.
- **Tugas & Materi (LMS):** Mengunduh materi pelajaran (PDF/tautan), melihat tenggat tugas, mengunggah jawaban, dan membaca nilai serta umpan balik guru.
- **Nilai, Rapor PDF, Jadwal & Perpustakaan:** Akses transparan ke jadwal kelas, daftar nilai, unduh rapor resmi, serta katalog buku & status peminjaman perpustakaan.

![Portal Santri Beranda](../docs/siakad/images/11-portal-santri.png)

---

## 2. Portal Orang Tua / Wali (Mobile-First)

Dirancang agar orang tua tidak kesulitan menghafal banyak kata sandi dan nyaman membukanya langsung dari ponsel.

### Masuk Tanpa Kata Sandi (NISN + Tanggal Lahir)
Wali cukup memasukkan **NISN 10 digit** dan **tanggal lahir anak** (dengan opsi keamanan tambahan **OTP WhatsApp 6 digit** yang dapat dinyalakan oleh admin pesantren).

![Halaman Masuk Portal Orang Tua](../docs/siakad/images/12-portal-wali-login.png)

### Beranda Multi-Anak & Navigasi Bawah Mobile
- **Pemilih Anak Otomatis:** Bila seorang wali memiliki dua atau lebih putra/putri di pondok yang sama, cukup satu kali masuk dan ganti anak dari dropdown di bagian atas.
- **Notifikasi Penting:** Pemberitahuan langsung ketika ada permohonan izin keluar yang menunggu konfirmasi wali.
- **Ringkasan Lengkap:** Profil singkat anak (kelas, kamar, wali kelas, musyrif), presensi bulanan, progres hafalan, catatan kesehatan klinik, tagihan SPP (beserta unggah bukti transfer), saldo tabungan, nilai & rapor PDF, hingga kontak WhatsApp resmi pondok.

#### Tampilan Desktop
![Portal Orang Tua Desktop](../docs/siakad/images/13-portal-wali-desktop.png)

#### Tampilan Mobile (HP Orang Tua / Wali)
<p align="center">
  <img src="../docs/siakad/images/14-portal-wali-mobile.png" alt="Portal Orang Tua Mobile" width="340" />
</p>

---

## 3. Website Publik Pesantren & SPMB Daring

SIAKAD sudah menyertakan **Website Publik Pesantren** bawaan yang dikelola langsung dari menu CMS di panel admin — tanpa perlu memasang WordPress terpisah. Seluruh halaman publik mewarisi desain **Sky Sanctuary** dan tombol **3 nuansa biru** yang tersinkronisasi dengan SIAKAD:
- **Beranda & Profil:** Banner slider, sambutan pimpinan, statistik aktif pesantren, program pendidikan, berita terbaru, agenda kegiatan, dan galeri foto.
- **Pendaftaran Santri Baru (SPMB):** Informasi gelombang pendaftaran, kuota tersisa, persyaratan berkas, formulir pendaftaran daring calon santri, hingga cetak kartu bukti pendaftaran.
- **Donasi Publik & Verifikasi Surat:** Halaman kampanye donasi dengan progress bar real-time & formulir konfirmasi transfer, serta halaman verifikasi keaslian surat pesantren lewat pemindaian QR.
- **Halaman Kontak:** Informasi alamat, telepon, WhatsApp, jam layanan, peta lokasi, dan formulir pesan publik dengan proteksi anti-spam.

### Beranda Website Publik
![Beranda Website Publik](../docs/siakad/images/15-website-publik-beranda.png)

### Halaman Kontak Publik
![Halaman Kontak Publik](../docs/siakad/images/16-website-publik-kontak.png)

---

Sebelumnya: [← 03 — SIAKAD: Tahfidz & Keuangan](./03-SIAKAD-Tahfidz-Keuangan-Tabungan.md) · Selanjutnya: **[05 — CBT: Ujian Berbasis Komputer →](./05-CBT-Ujian-Berbasis-Komputer.md)**
