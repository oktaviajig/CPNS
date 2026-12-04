# Ruang Belajar CPNS — SAKU CPNS

Template website statis yang dapat dibuka langsung di browser dan di-host gratis melalui GitHub Pages.

## Isi ZIP
- `README.md` — panduan penggunaan dan publikasi.
- `index.html` — struktur halaman.
- `script.js` — 20 paket latihan, timer, navigasi, penilaian, pembahasan, dan penyimpanan progres.
- `style.css` — desain responsif dan animasi.

## Menjalankan
1. Ekstrak ZIP.
2. Buka `index.html` di Chrome, Edge, Firefox, atau browser modern.
3. Pilih paket pada bagian Arena Latihan.
4. Jawab soal dan tekan Selesaikan Latihan untuk melihat hasil dan pembahasan.

Tidak membutuhkan instalasi, database, atau API. Font eksternal memakai Google Fonts; jika offline, browser memakai font cadangan.

## Isi bank soal
Terdapat 20 paket latihan mini. Setiap paket berisi 6 soal: 2 TWK, 2 TIU, dan 2 TKP. Ini adalah paket latihan ringkas, bukan simulasi SKD penuh. Soal dan pembahasan adalah konten latihan orisinal, bukan soal resmi BKN. Pengelola dapat mengembangkan bank soal melalui konstanta `PACKAGES` di `script.js`.

Penilaian internal:
- TWK dan TIU: benar = 5, salah/tidak dijawab = 0.
- TKP: pilihan memiliki bobot latihan 1–5; tidak dijawab = 0.
- Persentase hasil merupakan indikator latihan internal, bukan prediksi kelulusan resmi.
- Progres tersimpan di localStorage browser/perangkat.

## Acuan regulasi
Ruang lingkup materi dan parameter SKD diselaraskan dengan **KepmenPANRB Nomor 674 Tahun 2026**, Lampiran I bagian F dan Lampiran II:
- TWK: nasionalisme, integritas, bela negara, empat konsensus kebangsaan, Bahasa Indonesia.
- TIU: verbal (silogisme, penalaran induktif, analitis), numerik (berhitung, deret angka, perbandingan kuantitatif, soal cerita), dan figural (serial, analogi, penalaran matriks).
- TKP: pelayanan publik, jejaring kerja, sosial budaya, adaptasi TIK, profesionalisme, anti-radikalisme.
- SKD penuh: 110 soal (30 TWK, 35 TIU, 45 TKP); waktu 100 menit atau 130 menit bagi pelamar penyandang disabilitas sensorik netra pada kebutuhan khusus.
- Bobot resmi: TWK/TIU benar 5 dan salah/tidak dijawab 0; TKP bernilai 1–5 dan tidak dijawab 0. Nilai kumulatif maksimal 550.
- Ambang batas kebutuhan umum: TWK 65, TIU 80, TKP 166. Kebutuhan khusus mempunyai ketentuan ambang batas tersendiri.

Dokumen resmi: https://data-jdih.menpan.go.id/dokumen/2026kepmenpanrb674.pdf
JDIH PANRB: https://jdih.menpan.go.id/dokumen-hukum/keputusan-menteri-pendayagunaan-aparatur-negara-dan-reformasi-birokrasi-nomor-674-tahun-2026-tentang-2140

## Deploy gratis ke GitHub Pages
1. Buat repository baru di GitHub.
2. Unggah keempat file ke root repository.
3. Buka Settings → Pages.
4. Pilih Deploy from a branch, branch `main`, folder `/ (root)`, lalu Save.
5. Setelah deploy, alamat situs berbentuk `https://USERNAME.github.io/NAMA-REPOSITORY/`.

## Catatan
KepmenPANRB 674/2026 menjadi acuan ruang lingkup dan mekanisme SKD, bukan sumber teks soal latihan. Periksa selalu pengumuman resmi instansi dan BKN karena kebijakan seleksi dapat berubah.
