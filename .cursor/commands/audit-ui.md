# audit-ui

/audit-ui

Lakukan audit UI untuk file yang sedang aktif (prioritas `kasir.html`) dengan fokus UCD, aksesibilitas dasar, dan regresi visual.

Mode penggunaan:
- `/audit-ui quick` -> audit cepat 2-3 menit untuk validasi setelah perubahan harian.
- `/audit-ui full` -> audit lengkap 10-15 menit untuk pre-release / pre-demo.
- Jika mode tidak disebutkan, default ke `quick`.

Format output wajib:
1) Status akhir: `PASS` / `PASS with Notes` / `FAIL`
2) Temuan prioritas (maks 5 poin, dari paling kritis)
3) Checklist hasil (centang)
4) Saran perbaikan singkat yang bisa dieksekusi

Checklist `quick`:
- [ ] Navigasi tab `Kasir`, `Barang`, `Riwayat` berfungsi dan judul header berubah sesuai context.
- [ ] Alur kasir inti lancar: scan/input manual -> item masuk keranjang -> qty +/- -> total terupdate.
- [ ] Tombol aksi utama terlihat jelas dan konsisten (`Input`, `Bayar`, `Tambah Produk`, `Tutup Buku`).
- [ ] Empty state tampil rapi dan informatif pada `Produk`, `Keranjang`, `Riwayat`.
- [ ] Kontras warna teks utama/sekunder dan tombol cukup terbaca di desktop + mobile.
- [ ] Tidak ada overlap elemen pada viewport kecil (cek area bottom nav dan panel keranjang).

Checklist `full`:
- [ ] Seluruh poin di checklist `quick` lolos.
- [ ] Form produk validasi basic berjalan (nama/harga wajib, duplikasi barcode/nama terdeteksi).
- [ ] Modal utama stabil: Pengaturan, Produk, Pembayaran, Konfirmasi, Alert, Receipt.
- [ ] Fokus keyboard terlihat di elemen interaktif penting (nav, input, tombol qty, aksi utama).
- [ ] Touch target mobile cukup nyaman (terutama tombol qty dan aksi bawah layar).
- [ ] Konsistensi komponen terjaga lintas tab (button, input, card, heading, spacing).
- [ ] Hierarki visual jelas (judul > subtitle > action primary > informasi sekunder).
- [ ] State loading/empty/error/success tidak membingungkan user.
- [ ] Tidak ada regresi visual mayor antara desktop dan mobile.

Kriteria PASS umum:
- Semua alur inti transaksi berhasil tanpa bug blocking.
- Tidak ada masalah kontras/fokus yang mengganggu penggunaan normal.
- Tidak ada regresi visual mayor setelah perubahan terakhir.
