# 06 — Sistem Desain Sky Sanctuary & Komponen Interaktif

Seluruh ekosistem **Pesantren Digital** (SIAKAD, Website Publik, Portal Santri, Portal Orang Tua, dan CBT) dibangun di atas satu bahasa desain modern bernama **Sky Sanctuary** — dirancang agar nyaman dipakai berjam-jam oleh staf pesantren sekaligus terasa segar dan kekinian bagi generasi muda.

---

## 1. Tiga Pilihan Nuansa Biru Muda Adaptif

Setiap pengguna dapat mengganti nuansa warna langsung dari tombol **Nuansa** di bilah atas tanpa memuat ulang halaman. Preferensi tersimpan otomatis di peramban (`pesantren-sky-palette`) dan langsung menyelaraskan warna sidebar, tombol, kartu, cincin fokus, hingga warna grafik ApexCharts:

1. **Sky Breeze (`#0ea5e9`)** — Biru langit cerah, lapang, dan segar *(bawaan)*.
2. **Aqua Mint (`#06b6d4`)** — Biru toska sejuk dan menenangkan untuk sesi kerja panjang.
3. **Soft Ocean (`#2563eb`)** — Biru samudra lembut dengan kontras tegas.

### Perbandingan pada SIAKAD (Termasuk Grafik ApexCharts Adaptif)
| Sky Breeze (`#0ea5e9`) | Aqua Mint (`#06b6d4`) | Soft Ocean (`#2563eb`) |
| :---: | :---: | :---: |
| ![SIAKAD Sky Breeze](../docs/siakad/images/02-dashboard-sky.png) | ![SIAKAD Aqua Mint](../docs/siakad/images/03-dashboard-aqua.png) | ![SIAKAD Soft Ocean](../docs/siakad/images/04-dashboard-ocean.png) |

### Perbandingan pada CBT
| Sky Breeze (`#0ea5e9`) | Aqua Mint (`#06b6d4`) | Soft Ocean (`#2563eb`) |
| :---: | :---: | :---: |
| ![CBT Sky Breeze](../docs/cbt/images/02-dashboard-sky.png) | ![CBT Aqua Mint](../docs/cbt/images/03-dashboard-aqua.png) | ![CBT Soft Ocean](../docs/cbt/images/04-dashboard-ocean.png) |

---

## 2. Komponen Input Modern & Ramah Pengguna

Untuk mengatasi masalah umum formulir aplikasi administrasi yang terlalu sempit dan sulit dicari, Sky Sanctuary menerapkan standar komponen input berikut di seluruh halaman:

- **Input Lega Anti-Mepet:** Tinggi minimal `44px–46px`, sudut membulat `rounded-xl`, jarak tepi lega (`px-4 py-2.5`), latar biru sangat muda (`bg-brand-25/40`) yang menjadi putih bersih dengan cincin fokus lembut saat aktif.
- **Select2 Pencarian Instan (`SearchableSelect` & `SelectField` Auto-Select2):** Dropdown pencarian instan dengan dukungan navigasi keyboard (`ArrowUp`, `ArrowDown`, `Enter`, `Escape`) — aktif di pencarian surah Al-Qur'an, mata pelajaran CBT, wali murid, dan otomatis aktif pada `SelectField` dengan daftar ≥ 7 pilihan.
- **Input Nominal Rupiah Interaktif (`MoneyInput`):** Dilengkapi chip tambah nominal cepat (`+50rb`, `+100rb`, `+250rb`, `+500rb`) serta **Terbilang Bahasa Indonesia real-time** untuk meminimalkan human error kasir/bendahara.
- **Multi-Select, Tag Chip & OTP Input:** Komponen pemilih multi-opsi dengan chip penghapus, input tag bebas, dan kotak OTP 6 digit dengan dukungan tempel (*paste*) otomatis.
- **Tipografi Modern:** Memakai **Plus Jakarta Sans** untuk antarmuka utama yang bersih, **DM Mono** untuk angka tabular/token/kode, dan **Amiri** untuk teks Arab pada bank soal & ruang ujian CBT.

---

Kembali ke: **[Beranda Wiki](./Home.md)** · **[README Utama](../README.md)**
