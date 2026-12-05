<p align="center">
  <img src="logo.png" alt="Logo Posiman" width="180">
</p>

<h1 align="center">Posiman</h1>
<p align="center"><b>Teman Setia Usaha Anda</b></p>
<p align="center">Aplikasi kasir (Point of Sale) Android untuk UMKM — toko kelontong, pakaian, makanan, dan usaha retail lainnya.<br>
<b>100% gratis, bisa offline, multi-outlet.</b></p>

<p align="center">
  <a href="https://github.com/ajisml/posiman-apk/releases/latest"><b>⬇️ Unduh Versi Terbaru</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/ajisml/posiman-apk/releases">Semua Versi</a>
  &nbsp;·&nbsp;
  <a href="https://posiman.kaskuy.com/">Website</a>
</p>

---

## 📱 Tentang Posiman

Posiman adalah aplikasi kasir Android yang dirancang untuk pemilik usaha dan karyawannya. Semua transaksi tercatat **offline di HP** — tidak ada internet pun kasir tetap jalan — lalu tersinkron ke server cloud Posiman saat ada koneksi, sehingga pemilik bisa memantau seluruh cabangnya dari mana saja.

Tidak ada biaya langganan, tidak ada potongan per transaksi.

## ✨ Kelebihan & Fitur Utama

- **Offline-first** — jualan tetap lancar tanpa internet; data tersimpan aman di HP dan tersinkron otomatis saat online.
- **Dua mode pengguna** — *Pemilik* (kelola usaha & pantau semua cabang) dan *Karyawan* (fokus jualan di outlet tempatnya bertugas).
- **Multi-outlet** — satu usaha, banyak cabang. Produk bisa berlaku di semua outlet atau dipilih per outlet.
- **Master produk fleksibel** — variasi bertingkat (mis. Warna → Ukuran) maupun variasi tunggal, tiap varian punya stok, HPP, dan margin sendiri. Margin bisa **persen (%)** atau **rupiah (Rp)** — harga jual terhitung otomatis.
- **Kode produk otomatis** — tombol *Generate* membuat kode urut 8 digit (10000001, 10000002, …) dan ada peringatan bila kode dobel.
- **Barcode** — isi barcode produk dengan mengetik atau **scan kamera** (tracking langsung); di kasir, scan barcode dan produk langsung masuk keranjang.
- **Shift harian** — kasir wajib *Buka Shift* di awal hari dan *Tutup Shift* di akhir hari, jadi uang kas selalu terkontrol.
- **Retur Sales** — pelanggan batal/tukar barang? Pilih item dari riwayat transaksi, tentukan jumlah dan alasannya (Tukar Item / Salah Barang / Tidak Jadi / Lainnya) — stok otomatis kembali dan nilai transaksi tampil bersih (net).
- **Cetak struk** — printer thermal **Bluetooth atau WiFi**, kertas 58mm/80mm, dua format struk (Teks Saja atau Gaya Minimarket), ada tombol Tes Cetak.
- **Dashboard Penjualan (Pemilik)** — pantau semua outlet dalam satu layar: total penjualan bersih, jumlah transaksi, grafik garis harian, grafik batang per outlet, dan peringkat outlet — bisa dipilih rentang tanggalnya.
- **Akun cukup nomor HP** — daftar/masuk hanya pakai No. HP, nama, dan password. Karyawan bergabung memakai **kode undangan** dari pemilik.
- **Backup unduhan** — pemilik bisa mengunduh seluruh data usaha sebagai satu file ZIP berisi CSV (outlet, produk, karyawan, transaksi, retur, dll).
- **Stok per Outlet** — stok kini dicatat terpisah per cabang. Produk ditandai **Stock** (dilacak) atau **Nonstock** (bebas dijual). Kasir otomatis **memblokir** transaksi bila stok outlet tidak cukup — stok tidak akan minus.
- **Stok Produk & Riwayat** — pemilik bisa mengubah stok per outlet dengan alasan wajib (Koreksi Hitung / Rusak-Buang / Hilang / Lainnya); semua perubahan tercatat di riwayat. Karyawan bisa melihat stok outletnya.
- **BPB (Bukti Penerimaan Barang)** — terima barang dari supplier jadi dokumen resmi: pilih supplier, isi No. Surat, tambah item (scan barcode/klik, kumulatif), stok langsung bertambah, dan supplier **tanda tangan di layar HP**.
- **Stock Opname (SO)** — opname **Item Tertentu** (checklist) atau **All** satu outlet, hitungan kumulatif + scan barcode, hasil NK/NL/**NKL (NK + NL)** dari harga jual, stok langsung disesuaikan saat SO selesai.
- **Monitoring SO** — pemilik memantau hasil opname tiap outlet, rekap semua outlet, dan item minus tertinggi.
- **Untung Hari Ini** — satu angka besar laba hari ini langsung di Beranda (dari margin penjualan, setelah diskon & retur; rincian omzet/modal/transaksi per outlet tinggal ketuk), plus **Rekap WhatsApp** — ringkasan harian siap bagikan ke WhatsApp.

## 🔄 Alur Penggunaan

**Pemilik (pertama kali):**

1. Buka Posiman → pilih mode **Pemilik**
2. Di tab **Akun**, daftar dengan No. HP, nama, dan password
3. Buat **Outlet** (cabang), **Kategori**, lalu **Master Produk** beserta variasinya
4. Buat **Kode Undangan**, berikan ke karyawan untuk bergabung
5. Tekan **Sync** agar semua data tersimpan di cloud

**Karyawan (pertama kali):**

1. Buka Posiman → pilih mode **Karyawan**
2. Di tab **Akun**, daftar memakai **Kode Undangan** dari pemilik
3. Tekan **Sync** — produk & data outlet otomatis turun ke HP

**Jualan sehari-hari:**

1. **Buka Shift** → buka **Kasir** → tap produk atau **scan barcode** → terima pembayaran (tunai/QRIS/transfer) → **Cetak Struk** bila perlu
2. Ada pembatalan? Buka **Riwayat** → pilih transaksi → **Retur Sales**
3. Selesai jualan → **Tutup Shift** → **Sync**

**Pemilik memantau:** buka **Dashboard Penjualan** — semua outlet, semua angka, satu layar.

## ⬇️ Cara Download & Install

1. Buka halaman **[Releases](https://github.com/ajisml/posiman-apk/releases)** dan pilih versi (disarankan yang bertanda **Latest**)
2. Unduh file `Posiman-vX.Y.Z.apk` sampai selesai penuh
3. Buka file APK dari aplikasi File/Downloads di HP, lalu izinkan *"Install dari sumber tidak dikenal"* bila diminta
4. Tap **Install** — selesai. Bila sebelumnya sudah ada Posiman, versi baru langsung menimpa tanpa menghapus data

> Syarat: Android 5.0 (Lollipop) atau lebih baru.

## 🗂️ Riwayat Versi

| Versi | Tanggal | Sorotan |
|---|---|---|
| **v2.9.2** | 5 Des 2026 | Login & daftar pakai email + lupa password via OTP email, Kelola Karyawan (pemilik bisa reset password karyawan), kode undangan terikat outlet, panduan pemilik pertama + tour menu (bisa dilewati), penempatan karyawan wajib outlet asli, kode produk tepat 8 karakter + Generate ngurut dari data tersimpan, tanda tangan supplier BPB diperbaiki, dropdown outlet rapi di semua modal; backend v2.9 live |
| **v2.5.1** | 4 Des 2026 | Perbaikan izin Bluetooth di Pengaturan Printer: dialog izin "Perangkat di sekitar" kini benar-benar muncul dan status Bluetooth terbaca benar di Android 12+ (sebelumnya bisa terbaca "mati" padahal menyala) |
| **v2.5.0** | 30 Nov 2026 | Satu Angka "Untung Hari Ini" di Beranda + rincian per outlet + Rekap WhatsApp harian (app-saja, backend tetap v2.4) |
| **v2.4.0** | 30 Nov 2026 | Stok per Outlet (prodmast Stock/Nonstock, stok lama bermigrasi ke outlet pertama), Stok Produk + riwayat beralasan, kasir memblokir stok kurang, Kelola Supplier, BPB dengan TTD supplier, Stock Opname (Item Tertentu & All, NKL = NK + NL) + Monitoring SO; backend v2.4 live |
| **v2.3.0** | 30 Nov 2026 | Rekonsiliasi Kas saat Tutup Shift: Uang Seharusnya (Modal Awal + Tunai NET setelah retur) dibandingkan uang fisik di laci, selisih Pas/Lebih/Kurang, opsi Lewati—Belum Dihitung, kartu Shift Terakhir di Beranda |
| **v2.2.1** | 30 Nov 2026 | Perbaikan izin & status Bluetooth/WiFi printer (tidak lagi loading terus); format struk kini 2 pilihan |
| **v2.2.0** | 30 Nov 2026 | Pengaturan Printer (Bluetooth/WiFi, format struk, tes cetak, cetak struk & cetak ulang); menu "Kelola Outlet" |
| **v2.1.1** | 30 Nov 2026 | Perbaikan tampilan kartu Outlet |
| **v2.1.0** | 30 Nov 2026 | Retur Sales; barcode + scan kamera; Dashboard Penjualan pemilik; Kode Produk otomatis; Akun Masuk/Daftar |
| **v2.0.0** | 29 Nov 2026 | Akun No. HP & sinkronisasi server Posiman; unduh backup ZIP; kode undangan karyawan |

Detail setiap versi ada di catatan rilis masing-masing di halaman [Releases](https://github.com/ajisml/posiman-apk/releases).

## ❓ Pertanyaan Umum

**Apakah Posiman benar-benar gratis?**
Ya, 100% gratis — tanpa langganan dan tanpa potongan per transaksi.

**Apakah harus selalu online?**
Tidak. Kasir, produk, dan shift berjalan penuh secara offline. Internet hanya dibutuhkan saat sinkronisasi, daftar/masuk akun, dan unduh backup.

**Printer apa yang didukung?**
Printer thermal ESC/POS yang terhubung lewat Bluetooth atau WiFi (kertas 58mm/80mm).

**Di mana data saya disimpan?**
Di HP Anda (offline) dan di server Posiman (hasil sinkronisasi). Pemilik dapat mengunduh salinan lengkap datanya kapan saja dalam format ZIP/CSV. Lihat juga [Kebijakan Privasi](https://posiman.kaskuy.com/privacy.html).

## 📬 Kontak

- Website: [posiman.kaskuy.com](https://posiman.kaskuy.com/)
- Email: on.ajismla@gmail.com

---

<p align="center">Posiman — Teman Setia Usaha Anda 🧾</p>
