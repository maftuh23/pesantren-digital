# 02 — SIAKAD: Akademik, Kesantrian, Presensi & Operasional

Modul inti **SIAKAD Pesantren Digital** dirancang untuk menyatukan pengelolaan administrasi harian seluruh civitas pesantren di satu dasbor yang ringan, cepat, dan terstruktur berdasarkan hak akses.

---

## 1. Gerbang Masuk Terpadu (Staf & Santri)

Halaman `/login` menjadi pintu masuk tunggal bagi **Staf, Guru, Musyrif, Bendahara, dan Santri** (menggunakan Email atau NISN). Dilengkapi dengan keamanan khusus komputer lab bersama (`autoComplete="off"`), tombol intip kata sandi (*eye toggle*), tautan langsung ke Portal Orang Tua, serta pemilih **3 nuansa biru Sky Sanctuary**.

![Halaman Masuk SIAKAD](../docs/siakad/images/01-login-siakad.png)

---

## 2. Dasbor Eksekutif Pesantren

Begitu staf masuk, dasbor utama langsung menyajikan gambaran kondisi pesantren hari ini:
- **4 Kartu KPI Utama:** Jumlah Santri Aktif, Persentase Kehadiran Hari Ini (beserta rincian izin/sakit/alpa), Total Tunggakan Jatuh Tempo, dan Santri Sedang di Luar Pondok.
- **Grafik Kehadiran 14 Hari Terakhir:** Kurva spline lembut berbasis ApexCharts yang warnanya berubah otomatis mengikuti palet aktif (*Sky Breeze*, *Aqua Mint*, atau *Soft Ocean*).
- **Antrean "Perlu Ditindak":** Daftar item prioritas yang menunggu persetujuan — bukti transfer wali, permohonan izin keluar, tindak lanjut pelanggaran, pendaftar SPMB baru, dan surat masuk belum didisposisi.
- **Pencarian Global (`⌘K`):** Mencari santri berdasarkan nama, NISN, atau NIS langsung dari bilah atas tanpa pindah halaman.

![Dasbor Utama SIAKAD](../docs/siakad/images/02-dashboard-sky.png)

---

## 3. Data Pokok & Profil Santri Terpadu

### Daftar Santri
Menampilkan seluruh data santri dengan filter status berbentuk pil (`Semua`, `Aktif`, `Lulus`, `Pindah`, `Keluar`), pencarian real-time, filter kelas, serta tombol aksi cepat (Lihat Profil, Cetak Kartu Pelajar QR, Ubah Data).

![Data Santri SIAKAD](../docs/siakad/images/05-data-santri.png)

### Profil Santri 360°
Setiap santri memiliki halaman profil terpadu yang merangkum:
- **Header Profil & Pintasan Cepat:** Foto/inisial, status aktif, NISN/NIS, kelas, kamar asrama, tombol **Perbesar QR**, **Kartu Pelajar**, **Buat Surat**, dan **Ubah Data**.
- **Identitas & Data Wali Murid:** Terhubung ke satu atau lebih wali (Ayah/Ibu/Wali Utama) dengan **Select2 pencarian instan** untuk menautkan akun wali.
- **Riwayat Akademik, Neraca Poin, Kesehatan & Asrama:** Seluruh histori santri tersimpan rapi selama masa belajar hingga menjadi alumni.

![Profil Santri](../docs/siakad/images/06-profil-santri.png)

---

## 4. Presensi Harian, Pelajaran & Pemindai QR

Sistem presensi mendukung 3 mode pencatatan yang saling tersinkronisasi:
1. **Presensi Harian Kelas:** Pemilih kelas instan, ringkasan 5 status (*Hadir*, *Terlambat*, *Izin*, *Sakit*, *Alpa*), tombol **Tandai semua hadir** sekali klik, dan catatan opsional yang otomatis tampil di Portal Orang Tua.
2. **Pemindai QR Gerbang/Kelas:** Memindai QR di kartu pelajar santri untuk mencatat jam masuk dan pulang secara akurat.
3. **Presensi Jam Pelajaran & Jurnal Mengajar:** Guru mencatat kehadiran per jam pelajaran sekaligus kemajuan materi/kitab yang diajarkan.

![Presensi Harian](../docs/siakad/images/07-presensi-harian.png)

---

## 5. Modul Akademik, Asrama, Kepengasuhan & Operasional Lainnya

Selain modul di atas, SIAKAD menyediakan rangkaian fitur lengkap yang terhubung dengan data santri yang sama:
- **Akademik & Rapor:** Pengelolaan tahun ajaran & semester, jenjang/jurusan, mata pelajaran, master kitab, jadwal pelajaran, penugasan guru, input nilai massal, cetak **Rapor PDF**, dan **Kenaikan Kelas Massal** lengkap dengan fitur *undo*.
- **Keasramaan:** Struktur gedung & kamar asrama, penempatan & mutasi kamar, serta pengelompokan halaqah dan presensi kegiatan halaqah.
- **Kepengasuhan & Klinik:** Pengajuan & persetujuan izin keluar (dengan kontrol petugas gerbang & konfirmasi wali), pencatatan pelanggaran & ambang batas poin, penghargaan prestasi, rujukan & sesi konseling privat, rekam medis klinik + stok obat, dan buku tamu kunjungan wali.
- **Kepegawaian, Aset, Perpustakaan & Persuratan:** Data pegawai & presensi harian berbasis peta area (*geofencing*), penggajian & slip gaji PDF, inventaris aset + cetak label QR, katalog buku & peminjaman perpustakaan, surat masuk/keluar dengan template & QR verifikasi publik, serta pengumuman & broadcast WhatsApp/Email.

---

Sebelumnya: [← 01 — Tentang Pesantren Digital](./01-Tentang-Pesantren-Digital.md) · Selanjutnya: **[03 — SIAKAD: Tahfidz, Nadhom & Keuangan →](./03-SIAKAD-Tahfidz-Keuangan-Tabungan.md)**
