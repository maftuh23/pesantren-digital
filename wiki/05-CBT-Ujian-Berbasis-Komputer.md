# 05 — CBT: Ujian Berbasis Komputer

**CBT Pesantren Digital** (`cbt/`) adalah aplikasi ujian berbasis komputer yang dirancang khusus untuk lingkungan madrasah dan pondok pesantren — mendukung soal berbahasa **Arab & Indonesia**, **terintegrasi SSO dengan SIAKAD**, dan **tahan putus koneksi internet** di ruang ujian.

---

## 1. Masuk Staf via SSO SIAKAD & Dasbor Panitia

Guru penulis soal, panitia ujian, dan pengawas tidak perlu mengelola akun baru — cukup masuk lewat tombol **SSO SIAKAD**.

![Masuk Staf CBT](../docs/cbt/images/01-login-staf.png)

Di **Dasbor Panitia**, petugas langsung melihat ringkasan sesi ujian hari ini, total peserta terjadwal, status kesiapan naskah terkunci, peserta yang sedang aktif mengerjakan, pemeriksaan pra-ujian, dan linimasa aktivitas terbaru.

![Dasbor Panitia CBT](../docs/cbt/images/02-dashboard-sky.png)

---

## 2. Bank Soal Arab/Latin & Penyusunan Naskah (Select2)

- **Multi-Format Soal:** Mendukung Pilihan Ganda, Benar/Salah, Pilihan Ganda Kompleks, dan Uraian.
- **Tipografi Arab Otomatis (*Amiri RTL*):** Soal kitab kuning, Nahwu, Shorof, Fiqih, atau Bahasa Arab otomatis tampil lega, jelas, dan rata kanan bersama terjemahan Indonesia.
- **Dropdown Select2 Pencarian Instan:** Pencarian mata pelajaran dan periode ujian saat membuat soal maupun menyusun naskah menjadi sangat cepat.
- **Pengacakan & Penguncian Naskah:** Panitia dapat mengaktifkan acak urutan soal dan opsi jawaban per peserta lalu mengunci naskah sebelum ujian dimulai.

![Bank Soal CBT](../docs/cbt/images/05-bank-soal.png)

![Form Soal Baru dengan Select2](../docs/cbt/images/06-soal-baru-select2.png)

---

## 3. Papan Token Harian & Pantau Ruang Ujian (Live Proctoring)

### Papan Token Ujian
Setiap sesi memiliki token unik yang tampil besar dalam kartu tiket Sky Sanctuary lengkap dengan tombol **Salin** sekali klik dan opsi **Ganti token** untuk menjaga keamanan ruang ujian.

![Papan Token Ujian](../docs/cbt/images/08-token-ujian.png)

### Pantau Ruang Live
Pengawas ruang dapat melihat kondisi seluruh peserta secara real-time (*belum login*, *sedang mengerjakan*, *offline*, *selesai*), progres jumlah soal terjawab, serta mengimpor cadangan jawaban bila perangkat santri mengalami kendala teknis.

![Pantau Ruang Live](../docs/cbt/images/09-pantau-ruang.png)

---

## 4. Hasil, Analisis Butir Soal & Salin Nilai ke SIAKAD

Setelah sesi selesai, guru dan panitia memperoleh:
- Rekap nilai otomatis untuk soal objektif + layar penilaian cepat untuk soal uraian.
- Grafik distribusi nilai, analisis tingkat kesukaran butir soal, dan ekspor ke **Excel**.
- Tombol **Salin ke Nilai SIAKAD** untuk mengirim hasil ujian langsung ke buku nilai SIAKAD tanpa rekap manual ulang.

![Hasil dan Analisis Nilai CBT](../docs/cbt/images/10-hasil-analisis.png)

---

## 5. Pengalaman Peserta (Santri) — Desktop & Mobile

### Masuk Kartu Ujian & Konfirmasi Token
Santri masuk memakai nomor peserta (mis. `UTS1-0015`) dan kata sandi pada kartu ujian cetak, lalu memverifikasi identitas & memasukkan token dari pengawas sebelum timer dimulai.

![Masuk Ujian Santri](../docs/cbt/images/11-ujian-masuk-santri.png)

![Konfirmasi Identitas dan Token](../docs/cbt/images/12-ujian-konfirmasi-token.png)

### Ruang Ujian Interaktif Tahan Offline
- **Cincin Hitung Mundur Server-Synced:** Waktu tersisa tetap akurat meski halaman dimuat ulang.
- **Autosave Lokal & Sinkron Otomatis:** Jawaban tersimpan seketika di perangkat santri meski Wi-Fi lab sempat terputus sesaat.
- **Efek Riak Pilihan, Tombol Ragu-ragu & Peta Soal:** Memudahkan santri meninjau kembali nomor yang belum dijawab atau ditandai ragu-ragu.

#### Tampilan Desktop (Lab Komputer)
![Ruang Ujian Santri Desktop](../docs/cbt/images/13-ruang-ujian-santri.png)

#### Tampilan Mobile (HP Santri)
<p align="center">
  <img src="../docs/cbt/images/14-ruang-ujian-mobile.png" alt="Ruang Ujian Santri Mobile" width="340" />
</p>

### Layar Konfirmasi Selesai
Setelah seluruh jawaban terkirim, santri mendapatkan konfirmasi akhir yang tenang dan jelas.

![Jawaban Ujian Terkirim](../docs/cbt/images/15-ujian-selesai.png)

---

Sebelumnya: [← 04 — Portal Santri, Wali & Website](./04-Portal-Santri-Orang-Tua-Website-Publik.md) · Selanjutnya: **[06 — Sistem Desain Sky Sanctuary →](./06-Sistem-Desain-Sky-Sanctuary.md)**
