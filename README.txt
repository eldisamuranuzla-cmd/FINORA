FINORA V5.8 - SIMULATOR PINJAMAN & PREVIEW SPK

Perubahan:
- Menambahkan menu terpisah "Simulasi Pinjaman".
- Simulasi menggunakan input nama, pokok, skema, tenor, tanggal, dan bulan pelunasan pokok.
- Preview SPK dibuka di tab baru; pengguna dapat meninjau sebelum mencetak/menyimpan PDF.
- Simulasi tidak menulis data ke Firebase, tidak mengubah saldo, dan tidak mencairkan pinjaman.

Pemasangan:
Ganti index.html di repository dengan file index.html dari paket ini.
Pertahankan firebase-config.js, sw.js, manifest.json, ikon, dan konfigurasi hosting yang sudah ada.

Catatan:
Perubahan ini menambahkan simulasi tanpa menyentuh skema penyimpanan pinjaman yang ada. Uji di staging terlebih dahulu sebelum deploy produksi.
