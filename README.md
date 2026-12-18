# Kala Living — E-Commerce Template

Template toko online artisan home goods Indonesia dengan sisi pembeli dan penjual yang tersambung dalam satu halaman. Dibangun sebagai karya portofolio, satu file `index.html` tanpa build step.

**Live demo:** https://yanuarmdhn.github.io/kala-living-e-commerce-template/

## Preview

### Desktop
![Preview desktop](screenshots/preview-desktop.png)

### Mobile
![Preview mobile](screenshots/preview-mobile.png)

### Seller Centre
![Seller Centre desktop](screenshots/seller-desktop.png)

### Katalog Mobile
![Katalog mobile](screenshots/catalog-mobile.png)

## Fitur Pembeli

- Beranda dengan produk terlaris, kategori, cerita brand, dan testimoni
- Halaman katalog khusus: 42 produk, filter kategori, harga, rating, promo, pencarian, sortir, grid/list, pagination
- Halaman detail produk: galeri, varian, stok, berat, spesifikasi, produk terkait
- Keranjang dengan kode voucher (KALA10, WELCOME15, HEMAT20, GRATISONGKIR)
- Checkout dengan alamat berjenjang Provinsi → Kota/Kabupaten → Kecamatan → Kelurahan/Desa → Kode Pos otomatis
- Pilihan kurir JNE, J&T Express, SiCepat, AnterAja, layanan express, dan ojek online GoSend/GrabExpress khusus Jabodetabek
- Rincian ongkir transparan berdasarkan zona tujuan, berat paket, kurir, dan promo subsidi ongkir
- Lacak pesanan dengan kode pesanan dan email, timeline status, salinan kode via email
- Ulasan pembeli: bintang, teks, unggah foto, filter ulasan, aturan edit 1 kali dalam 7 hari

## Fitur Penjual (Seller Centre)

- Ringkasan KPI dan grafik penjualan 7/30 hari
- Input barang baru, edit harga dan stok, aktif/nonaktif, hapus produk
- Sortir produk berdasarkan sisa stok, terlaris, harga, nama, dan rating, dengan badge Habis/Menipis
- Pesanan yang harus dikirim: input resi, cetak label, kirim, tandai selesai
- Transaksi selesai dengan rincian dana penjual, status pencairan, dan ekspor CSV
- Balas dan sembunyikan ulasan pembeli
- Pesanan pembeli masuk ke Seller Centre, status kirim penjual memperbarui lacak pesanan pembeli

## Desain

Palet "Tenang Earthy": Cloud Dancer `#F0EEE9`, Transformative Teal `#1C7E84`, clay, khaki, dan sage. Area foto produk netral agar warna barang tidak bias. Tipografi Plus Jakarta Sans untuk UI toko, serif hanya pada logo dan aksen headline. Responsif mobile-first dengan header dua baris, drawer keranjang ringkas, dan toast yang tidak menutupi navigasi ponsel.

## Catatan

Template statis satu file. Data keranjang, pesanan, ulasan, dan produk tersimpan di `localStorage` browser. Pengiriman email otomatis, tarif kurir real-time, pembayaran, dan moderasi ulasan memerlukan backend atau layanan pihak ketiga pada toko produksi.
