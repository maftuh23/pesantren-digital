# 03 — SIAKAD: Tahfidz, Nadhom, Keuangan & Tabungan Santri

Dua pilar paling krusial di pondok pesantren adalah **perkembangan hafalan santri (Tahfidz Al-Qur'an & Nadhom Kitab)** serta **transparansi pengelolaan keuangan (SPP, Kas & Tabungan Santri)**. SIAKAD menyediakan alur kerja cepat yang nyaman dipakai baik di layar komputer maupun satu tangan di ponsel.

---

## 1. Buku Setoran Tahfidz Al-Qur'an & Nadhom Kitab

Dirancang khusus mengikuti kebiasaan nyata musyrif ba'da Subuh/Maghrib:
- **Satu Layar untuk Tahfidz & Nadhom:** Mendukung setoran Al-Qur'an (per surah & ayat, otomatis mengonversi estimasi juz) dan setoran nadhom kitab kuning (per kitab & bait, mis. *Alfiyah Ibnu Malik*, *Imrithi*, *Aqidatul Awam*).
- **Sheet Setoran Cepat dengan Select2 Pencarian Surah:** Saat musyrif mengetuk tombol **Setor** pada kartu santri, form setoran otomatis meneruskan dari ayat terakhir santri. Kolom **Dari surah** dilengkapi **Select2 pencarian instan** — cukup ketik `Mul` untuk langsung memilih `67. Al-Mulk`.
- **Jenis Setoran & Chip Mutu:** Pilih jenis (*Hafalan awal*, *Ziyadah*, *Murojaah*, *Ujian*) dan mutu (*Lancar*, *Kurang Lancar*, *Mengulang*) sekali sentuh.
- **Tombol "Simpan & Berikutnya":** Setelah menyimpan setoran satu santri, sistem otomatis membuka kartu santri berikutnya di halaqah yang sama untuk memangkas waktu pencatatan.
- **Target, Laporan Belum Setor & Kartu Mutabaah PDF:** Memantau santri yang tidak menyetor lebih dari *N* hari, melacak ketercapaian target per semester, dan mencetak kartu mutabaah resmi.

![Buku Setoran Hafalan dengan Select2 Pencarian Surah](../docs/siakad/images/08-hafalan-select2.png)

---

## 2. Dasbor Keuangan & Manajemen Tagihan SPP

Bendahara pesantren mendapatkan kendali penuh atas arus kas dan piutang santri:
- **4 Ringkasan Keuangan Real-Time:** Penerimaan hari ini & bulan berjalan, total tunggakan jatuh tempo (beserta jumlah santri), saldo kas tunai & rekening bank, serta total titipan tabungan santri (dipisahkan secara jelas dari kas bebas pondok).
- **Grafik Penerimaan 6 Bulan & Mutasi Terakhir:** Memantau tren pembayaran tunai dan transfer beserta 10 mutasi buku kas terbaru.
- **Distribusi Tagihan & Kuitansi PDF:** Membuat tagihan bulanan/insidental secara massal dengan pratinjau sebelum eksekusi, mencatat pembayaran langsung, memverifikasi **bukti transfer yang diunggah wali**, menerapkan **beasiswa/keringanan**, hingga **tutup buku periode** dengan jejak audit lengkap.

![Dasbor Keuangan Pesantren](../docs/siakad/images/09-keuangan-dasbor.png)

---

## 3. Loket Tabungan Santri (Chip Cepat + Terbilang Otomatis)

Santri di pesantren umumnya tidak memegang uang tunai dalam jumlah besar, melainkan menitipkannya pada **Tabungan Santri** dengan batas tarik harian agar pengeluaran terkontrol:
- **Informasi Saldo & Batas Tarik Harian:** Menampilkan saldo terkini, batas penarikan harian (global/per santri), sisa saldo minimal, dan nominal yang sudah ditarik hari ini.
- **Input Nominal Interaktif (`MoneyInput`):** Dilengkapi **chip tambah nominal sekali klik** (`+50rb`, `+100rb`, `+250rb`, `+500rb`) serta teks **Terbilang Bahasa Indonesia otomatis** (*contoh: `Dua ratus ribu rupiah`*) di bawah kolom input untuk mencegah kesalahan ketik nol oleh kasir/bendahara.
- **Struk 58mm & Kuitansi A5:** Setiap transaksi setor/tarik memiliki kunci idempotensi anti-dobel klik serta dapat dicetak ke printer kasir thermal 58mm atau kertas A5.

![Loket Tabungan Santri dengan Chip Cepat dan Terbilang](../docs/siakad/images/10-tabungan-terbilang.png)

---

## 4. Donasi Publik & Unit Usaha / Kantin (POS)

- **Donasi & Wakaf:** Mengelola program galang dana pesantren (pembangunan masjid, beasiswa yatim, dll.), menerima konfirmasi bukti transfer dari masyarakat di website publik, verifikasi petugas, dan kuitansi digital bertanda tangan.
- **Unit Usaha / Kantin (POS):** Sistem kasir cepat untuk koperasi/kantin pondok yang terhubung dengan saldo tabungan & batas jajan harian santri, lengkap dengan manajemen produk, stok barang, dan laporan penjualan.

---

Sebelumnya: [← 02 — SIAKAD: Akademik & Kesantrian](./02-SIAKAD-Akademik-Kesantrian-Presensi.md) · Selanjutnya: **[04 — Portal Santri, Orang Tua & Website Publik →](./04-Portal-Santri-Orang-Tua-Website-Publik.md)**
