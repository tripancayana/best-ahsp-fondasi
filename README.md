# BESt Estimator · AHSP Fondasi Batu Belah

Aplikasi web satu file untuk menghitung Analisis Harga Satuan Pekerjaan (AHSP) pemasangan 1 m³ fondasi batu belah, lengkap dengan estimasi kebutuhan bahan, tenaga kerja, dan regu.

Dikembangkan oleh Tri Pancayana. Versi saat ini: Revisi 10.

## Fitur
- 10 analisis fondasi batu belah sesuai tabel acuan AHSP standar PU (2.2.2.1.2 sampai 2.2.2.1.11): mortar tipe M, S, N, O, dan campuran 1 SP : 6 PP, masing-masing cara manual dan semi mekanis.
- Satu database harga satuan yang dipakai bersama oleh semua analisis.
- Rekap A–F (tenaga kerja, bahan, peralatan, biaya umum dan keuntungan 10–15%) dan cetak/PDF dari browser.
- Menu Advance: kebutuhan bahan dan tenaga kerja menurut volume, dengan **tukang sebagai dasar durasi**, perbandingan susunan regu, kontrol limit budget, dan saran efisiensi anggaran.

## Cara memakai
Buka alamat GitHub Pages aplikasi ini di browser. Isi harga satuan di menu Database atau langsung pada tabel AHSP, lalu pilih analisis yang dibutuhkan.

## Data dan privasi
- Harga dan pengaturan **disimpan di browser perangkat masing-masing**, tidak di repositori ini dan tidak dikirim ke server.
- Data terikat pada alamat web dan browser yang dipakai. Berpindah alamat atau perangkat berarti data tidak ikut.
- Buat **cadangan** secara berkala: menu Tools → Backup. Pulihkan lewat Tools → Impor.

## Catatan teknis
- Tidak memerlukan internet setelah halaman terbuka dan tidak memuat pustaka dari CDN.
- Koefisien tiap analisis dikunci sesuai tabel acuan. Periksa kembali koefisien, harga, dan satuan sebelum hasil dipakai sebagai dasar anggaran atau penawaran.

## Hak cipta
Hak Cipta (c) 2026 Tri Pancayana. Seluruh hak dilindungi; lihat berkas `LICENSE`.
