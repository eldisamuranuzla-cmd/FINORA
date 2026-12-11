FINORA V5.6 – Flexible Collection

Isi paket: index.html saja.

Cara update GitHub Pages:
1. Backup index.html lama.
2. Ganti index.html di repository dengan file dari paket ini.
3. JANGAN mengganti atau menghapus firebase-config.js, konfigurasi Firebase, manifest.json, sw.js, atau aset lain yang sudah ada.
4. Commit dan tunggu GitHub Pages selesai deploy.
5. Buka ulang aplikasi dan lakukan hard refresh jika masih menampilkan versi lama.

Perubahan V5.6:
- Pembayaran pokok sebagian atau pelunasan seluruh sisa pokok.
- Pembayaran pokok tidak mewajibkan pemilihan periode bunga.
- Pembayaran bunga dapat penuh atau sebagian.
- Periode bunga berikutnya dapat dipilih untuk pembayaran lebih awal.
- Tanggal pembayaran dicatat sesuai tanggal uang diterima; tidak ditolak hanya karena lebih awal dari tanggal jatuh tempo.
- Bulk payment juga menerima tanggal aktual sebelum tanggal periode.
- Sorting Collection V5.5 tetap dipertahankan.
