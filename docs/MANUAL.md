# Manual Pemakaian Stokgent (Prima Motor Intelligence)

Program siap pakai: https://primamotor-intelligence.vercel.app (aplikasi web/PWA, tidak perlu instalasi). Cara menjalankan sendiri ada di [README.md](../README.md). Syarat perangkat untuk asisten chat ada di [system-requirements.md](system-requirements.md).

Manual ini disusun dari kode program. Nama tombol dan menu mengikuti tampilan aplikasi berbahasa Indonesia.

## Peran pengguna

| Peran | Bisa buka |
|---|---|
| Staf Kasir | Asisten Stok, Kasir (POS) |
| Owner | Asisten Stok, Kasir, Portal Admin |
| Super Admin | semua, termasuk Kelola Tenant |

## 1. Masuk
1. Buka `/login`.
2. Isi **Kode Toko** (contoh: `prima-motor-volvo`), **Username**, dan **PIN** (angka saja).
3. Tekan **Masuk**. Kalau PIN salah berkali-kali, akun terkunci sementara dan muncul waktu buka kunci.
4. Setelah masuk kamu diarahkan ke **Pilih modul** (`/menu`). Kartu yang tampil sesuai peranmu.

Toko baru mendaftar lewat **Daftar di sini** (`/signup`), lalu disetujui Super Admin.

## 2. Asisten Stok (chat) — `/chat`
Tanya atau catat stok dengan bahasa sehari-hari. Model bahasa jalan di browser kamu (butuh Chrome/Edge dengan WebGPU). Pertama kali, model diunduh sekali lalu tersimpan di cache browser.

- **Cek stok**: ketik nama barang, misalnya "Ada radiator 240 gak?" atau "Stok filter oli berapa?".
- **Tren penjualan**: "Penjualan kampas rem 3 bulan terakhir".
- **Barang masuk/keluar**: tulis jumlah dan barang, misalnya "Masuk barang 10 pcs filter oli". Kalau lokasi belum disebut, pilih lokasi di kotak **Pilih lokasi transaksi** (Toko atau Gudang), atau **Batal**.
- **Pindah stok**: "pindahin 4 wiper dr toko ke gdg".
- **Konfirmasi PIN**: setiap perubahan stok harus dikonfirmasi. Masukkan PIN (minimal 6 angka), tekan **Konfirmasi**. Kalau **Batal**, stok tidak berubah.
- **Stop** atau tombol Esc menghentikan jawaban. **Percakapan Baru** memulai obrolan baru, **Riwayat** membuka obrolan lama.
- Tanpa internet, cek stok memakai data tersimpan. Mencatat perubahan stok butuh internet.

![Asisten Stok menjawab pertanyaan stok](screenshots/chat-answer.png)

![Konfirmasi PIN sebelum stok berubah](screenshots/chat-pin-confirm.png)

## 3. Kasir (POS) — `/pos`
1. Pilih lokasi (Toko atau Gudang).
2. Cari produk di kolom pencarian (nama, nomor part, atau scan barcode; pintasan F2 atau `/`), lalu tambahkan ke keranjang.
3. Atur jumlah dengan tombol +/−, atau **Hapus dari keranjang**. **Tahan** menyimpan transaksi sementara (hilang kalau halaman dimuat ulang).
4. Isi nama pelanggan (opsional), **Diskon Nota (Rp)** kalau ada, lalu pilih **Metode Pembayaran**: Tunai, Split (gabungan metode), atau Piutang (bayar nanti, hanya untuk pelanggan yang punya limit kredit; **Tambah pelanggan baru** bila perlu).
5. Tekan **Bayar** (F9). Muncul **Penjualan Berhasil** dengan kembalian. **Cetak** struk, ukuran kertas 58 mm atau 80 mm.

**Shift kasir** (opsional):
- **Buka Shift**: isi **Kas Awal (Rp)**, lalu **Buka Shift**.
- **Tutup Shift (Z Report)**: isi **Kas Fisik Dihitung (Rp)**, lalu **Konfirmasi Tutup**. Shift yang sudah ditutup tidak bisa dibuka lagi.

<img src="screenshots/pos-cart.png" alt="Keranjang kasir" width="260">

Detail aturan POS ada di [POS_README.md](../POS_README.md).

## 4. Portal Admin — `/admin` (Owner dan Super Admin)
![Dasbor Portal Admin](screenshots/admin-dashboard.jpg)

Menu samping: Dashboard, Produk, Stok per Lokasi, Saran Belanja Ulang, Lokasi, Supplier, Staf, Stock Opname, Riwayat Penjualan, Riwayat Shift Kasir, Pelanggan Piutang, Review Bon, Laporan, Riwayat Aksi Agent, Notifikasi, Model Mobil. Super Admin juga melihat Tenant.

| Tugas | Caranya |
|---|---|
| Lihat stok | **Stok per Lokasi**, lalu **Kartu stok** per barang. Filter **Hanya stok menipis**. |
| Koreksi stok | **Stok per Lokasi**, tombol **Ubah Stok** pada baris barang. Isi **Jumlah baru** (bilangan bulat, tidak boleh di bawah jumlah yang ditahan) dan **Alasan** (wajib), lalu **Simpan**. Tidak minta PIN. Selisih ditampilkan sebelum disimpan. |
| Stock opname | **Stock Opname**: pilih produk dan lokasi, isi **Jumlah Hasil Hitung Fisik**, catatan (opsional), lalu **Catat Hasil Opname**. |
| Barang masuk/keluar/pindah | Lewat Asisten Stok (bagian 2), bukan lewat Portal Admin. |
| Belanja ulang | **Saran Belanja Ulang**: **Sudah dipesan**, **Abaikan**, atau **Tandai dilihat**. |
| Impor bon | **Review Bon**: pilih bon, atur status tiap baris (Belum cocok, Cocok, Konfirmasi, Tolak baris ini), lalu **Commit ke Stok**. |
| Laporan | **Laporan**: pilih produk untuk melihat tren penjualan. |
| Kelola staf | **Staf**, **+ Tambah Staf**, **Buat Akun** (peran Owner atau Staf). Ada **Reset PIN** dan **Nonaktifkan/Aktifkan**. |
| Batalkan nota | **Riwayat Penjualan**, **Detail**, **Batalkan Nota Ini**, lalu **Konfirmasi Void** dengan PIN. Super Admin hanya dalam 24 jam, Owner kapan saja. |
| Piutang | **Pelanggan Piutang**, **Detail**, **Catat Pelunasan**. |
| Tenant (Super Admin) | **Tenant**: pilih tenant aktif dan setujui pendaftaran toko baru. |

## 5. Akun, pengaturan, notifikasi
- **Akun Saya** (`/account`): lihat nama, peran, toko; **Ganti PIN** lalu **Simpan PIN baru**.
- **Pengaturan** (`/settings`): Tema, Kerapatan tampilan, saklar detail model dan proses di chat.
- **Notifikasi** (`/notifications`): peringatan stok menipis dan saran belanja ulang. Ketuk notifikasi untuk membukanya.

## Batasan yang perlu diketahui
- Tidak ada input pajak, diskon per item, atau laporan POS harian selain grafik dashboard.
- Pengembalian uang garansi dilakukan manual di luar sistem.
- Halaman `/eval` (evaluasi model) hanya aktif di tenant evaluasi.
