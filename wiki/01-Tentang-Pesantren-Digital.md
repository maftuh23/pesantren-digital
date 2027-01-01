# 01 — Tentang Pesantren Digital & Arsitektur Ekosistem

## Mengapa Pesantren Digital Dibangun?

Pondok pesantren memiliki keunikan operasional dibanding sekolah umum: selain kegiatan belajar-mengajar formal di kelas, pesantren juga mengelola **asrama 24 jam**, **halaqah tahfidz Al-Qur'an & nadhom kitab**, **perizinan gerbang santri**, **tabungan & batas jajan harian**, **klinik kesehatan**, serta **komunikasi intensif dengan orang tua** yang tinggal di luar kota.

**Pesantren Digital** hadir sebagai platform terpadu yang menjawab seluruh kebutuhan tersebut tanpa memaksa pengasuh, ustadz/ustadzah, bendahara, maupun wali santri berpindah-pindah aplikasi yang tidak saling terhubung.

---

## Arsitektur Ekosistem

Ekosistem publik Pesantren Digital terdiri dari dua aplikasi inti yang saling terintegrasi melalui Single Sign-On (SSO) dan API sinkronisasi nilai:

```
┌────────────────────────────────────────────────────────────────────┐
│                    EKOSISTEM PESANTREN DIGITAL                     │
├─────────────────────────────────┬──────────────────────────────────┤
│   SIAKAD Pesantren Digital      │    CBT Pesantren Digital         │
│   Folder: siakad/               │    Folder: cbt/                  │
├─────────────────────────────────┼──────────────────────────────────┤
│ • Website Publik & SPMB         │ • SSO Login Staf dari SIAKAD     │
│ • Panel Admin, Guru & Musyrif   │ • Bank Soal Arab & Indonesia     │
│ • Akademik, Jadwal & Rapor PDF  │ • Naskah & Acak Soal/Opsi        │
│ • Presensi Harian, Mapel & QR   │ • Papan Token & Jadwal Sesi      │
│ • Tahfidz & Nadhom Kitab        │ • Pantau Ruang Ujian (Live)      │
│ • Keasramaan & Kepengasuhan     │ • Ruang Ujian Tahan Offline      │
│ • Keuangan, SPP & Tabungan      │ • Analisis Butir Soal & Excel    │
│ • Kepegawaian, Payroll & Aset   │ • Salin Nilai langsung ke SIAKAD │
│ • Portal Santri & Portal Wali   │                                  │
└─────────────────────────────────┴──────────────────────────────────┘
```

---

## Stack Teknologi

| Lapisan | Teknologi yang Digunakan |
| :--- | :--- |
| **Backend** | PHP 8.2+, Laravel 12, Spatie Permission (RBAC & kapabilitas per pengguna), DomPDF, Maatwebsite Excel |
| **Frontend** | React 19, TypeScript, Inertia.js v2, Tailwind CSS v4, Lucide Icons, ApexCharts |
| **Desain UI** | **Sky Sanctuary UI** (*Plus Jakarta Sans*, 3 palet warna biru adaptif, Select2 pencarian instan, `MoneyInput` Terbilang) |
| **Database** | MySQL / MariaDB / PostgreSQL (mendukung SQLite untuk demo & pengujian cepat) |
| **Pengujian** | Pest / PHPUnit (backend) & Vitest + React Testing Library (frontend) |

---

## Peran Pengguna dalam Ekosistem

1. **Super Admin & Tata Usaha:** Mengatur struktur tahun ajaran, rombel, data induk santri/guru/wali, persuratan, aset, website publik, serta hak akses.
2. **Guru & Wali Kelas:** Mengisi presensi pelajaran, jurnal mengajar, materi & tugas LMS, nilai akademik, rapor, dan menyusun bank soal di CBT.
3. **Musyrif / Pembina Asrama:** Mencatat setoran harian tahfidz Al-Qur'an & nadhom kitab, memantau kamar/halaqah, mengurus perizinan keluar, pelanggaran, dan prestasi.
4. **Bendahara & Kasir Unit Usaha:** Mengelola distribusi tagihan SPP, verifikasi bukti transfer wali, loket tabungan santri, buku kas, penggajian pegawai, hingga kasir kantin/koperasi (POS).
5. **Panitia & Pengawas Ujian (CBT):** Mengelola jadwal sesi ujian, papan token harian, pemantauan ruang secara real-time, serta publikasi nilai ke SIAKAD.
6. **Santri:** Mengakses Portal Santri (LMS, nilai, jadwal, progres hafalan, saldo tabungan) dan mengikuti ujian di Ruang Ujian CBT.
7. **Orang Tua / Wali:** Memantau presensi, capaian tahfidz, catatan kesehatan, konfirmasi izin keluar, dan tagihan anak melalui Portal Orang Tua di ponsel.

---

Selanjutnya: **[02 — SIAKAD: Akademik, Kesantrian & Presensi →](./02-SIAKAD-Akademik-Kesantrian-Presensi.md)**
