# Cafe Cashier System (Mini POS)

Aplikasi kasir sederhana untuk coffeeshop. Satu halaman web, tanpa backend dan tanpa instalasi, dengan tampilan layar penuh yang nyaman dipakai di tablet maupun laptop.

**Demo:** https://cafe-cashier-system.vercel.app

## Fitur

- **Kasir layar penuh:** pesanan di kiri, kategori dan menu bergambar di kanan.
- **Pencarian dan kategori:** cari menu dengan cepat, filter per kategori.
- **Pesanan:** tambah, kurangi, dan hapus item; pilihan *Makan di tempat* atau *Bawa pulang*.
- **Diskon:** persentase 0 sampai 100%. Diskon 100% menghasilkan pesanan gratis (Rp0).
- **Simpan Pesanan:** tahan pesanan yang belum dibayar, lalu buka lagi lewat ikon lonceng.
- **Pembayaran:** pilih **Tunai** (keypad dan kembalian otomatis), **QRIS** (kode contoh untuk demo), atau **Kartu**.
- **Struk:** tampil otomatis setelah bayar dan bisa dibuka lagi dari riwayat.
- **Riwayat dan omzet:** omzet hari ini, jumlah transaksi, dan daftar semua transaksi.
- **Kelola menu:** tambah menu, hapus menu, dan ubah stok. Stok berkurang otomatis tiap transaksi.
- **Foto menu dari folder:** cukup taruh foto di `images/`, tanpa ubah kode.

## Struktur proyek

```
cafe-cashier-system/
├── index.html      # seluruh aplikasi (HTML, CSS, JavaScript)
├── images/         # foto menu
│   └── README.txt  # daftar nama file foto
└── README.md
```

## Menjalankan di komputer

1. Unduh atau clone repository ini.
2. Buka folder di VS Code.
3. Klik kanan `index.html`, lalu pilih **Open with Live Server** (extension Live Server).
4. Atau klik dua kali `index.html` untuk membukanya langsung di browser.

## Menambah atau mengganti foto menu

Foto dicari otomatis dari folder `images/` berdasarkan **nama menu**, dengan huruf kecil dan spasi diganti tanda minus.

| Menu | Nama file |
| --- | --- |
| Americano | `americano.jpg` |
| Cafe Latte | `cafe-latte.jpg` |
| Es Kopi Susu | `es-kopi-susu.jpg` |
| Brown Sugar Boba | `brown-sugar-boba.jpg` |
| Matcha Latte | `matcha-latte.jpg` |
| Lemon Tea | `lemon-tea.jpg` |
| Es Jeruk | `es-jeruk.jpg` |
| Mie Goreng | `mie-goreng.jpg` |
| Nasi Ayam Geprek | `nasi-ayam-geprek.jpg` |
| Spaghetti Carbonara | `spaghetti-carbonara.jpg` |
| Sandwich | `sandwich.jpg` |
| French Fries | `french-fries.jpg` |
| Donut | `donut.jpg` |
| Croissant | `croissant.jpg` |
| Cookies | `cookies.jpg` |
| Cheesecake | `cheesecake.jpg` |
| Cupcake | `cupcake.jpg` |
| Ice Cream | `ice-cream.jpg` |

Aturan penting:
- Untuk mengganti foto, timpa file dengan nama yang sama persis.
- Gunakan format `.jpg`. Foto `.HEIC` dari iPhone atau `.webp` harus diubah dulu ke `.jpg`.
- Ukuran ideal sekitar 600 px dan di bawah 200 KB, dengan rasio 4:3.
- Menu yang fotonya belum ada tampil dengan emoji.
- Menu baru yang ditambah lewat aplikasi juga mencari foto dengan aturan nama yang sama.

## Menambah menu

**Lewat aplikasi:** tekan ☰, pilih **Menu**, isi form **Tambah menu**, lalu klik **Simpan menu**. Menu ini tersimpan di browser perangkat yang dipakai.

**Lewat kode (permanen untuk semua perangkat):** di `index.html`, tambahkan satu baris ke dalam daftar `const L=[ ... ]` dengan format berikut.

```js
["Kategori","emoji","Nama menu",harga_dalam_ribuan],
// contoh: Flat White Rp25.000
["Coffee","☕","Flat White",25],
```

Lalu ganti nilai `KEY` (misalnya dari `minipos.v4` ke `minipos.v5`) supaya browser yang sudah pernah membuka aplikasi memuat daftar menu terbaru. Perhatikan bahwa ini mengosongkan riwayat transaksi di browser tersebut.

## Deploy ke Vercel

1. Upload `index.html` dan folder `images/` ke repository GitHub.
2. Di [vercel.com](https://vercel.com), pilih **Add New → Project**, lalu impor repository tersebut.
3. Biarkan pengaturan bawaan (tanpa framework, tanpa build command), lalu klik **Deploy**.
4. Setiap kali Anda menyimpan perubahan ke GitHub, Vercel memperbarui web secara otomatis.

## Catatan

- **Penyimpanan data:** menu, stok, pesanan tersimpan, dan riwayat disimpan di `localStorage` browser. Data tidak dibagi antar perangkat dan hilang kalau data browser dihapus.
- **QRIS hanya demo:** kodenya contoh dan bukan pembayaran QRIS sungguhan. Untuk dipakai berjualan, ganti dengan kode QRIS toko Anda.
- **Cetak struk:** struk hanya tampil di layar, belum terhubung ke printer.

## Teknologi

HTML, CSS, dan JavaScript murni tanpa library. Tidak ada proses build.

## Pembuat

[@gitaacahyaaa](https://github.com/gitaacahyaaa)
