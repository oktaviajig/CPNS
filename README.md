# RUANG CPNS — Ruang Belajar & Arena Tryout 2026

Template website statis responsif untuk persiapan SKD CPNS. Dapat dijalankan langsung dari browser dan dipublikasikan gratis melalui GitHub Pages.

## Isi paket
- `README.md` — panduan ini.
- `index.html` — struktur halaman dan komponen aplikasi.
- `style.css` — desain responsif, warna navy/krem/biru pastel, kartu membulat, bayangan lembut, dan animasi.
- `script.js` — navigasi, jam digital, materi, glosarium, bank latihan, timer, penilaian, pembahasan, dan progres.

## Fitur
1. Sidebar: Ruang Belajar, Arena Tryout, Traktir Kopi, Glosarium, Progres Saya.
2. Dashboard: sapaan, tanggal, jam digital, pencarian, target harian, kartu motivasi, ringkasan progres.
3. Materi: kategori TWK, TIU, TKP dan 14 kartu submateri.
4. Arena Tryout: 20 paket, masing-masing 110 soal (30 TWK, 35 TIU, 45 TKP), timer 100 menit, navigasi soal, hasil, dan pembahasan.
5. Traktir Kopi: tab QRIS, BCA, transfer lain, bonus PDF, form klaim demo, dan area kontributor.
6. Progres: grafik nilai, statistik, target harian, dan riwayat aktivitas.
7. Glosarium istilah CPNS.

## Bank soal dan penilaian
Aplikasi menyediakan 20 paket dengan komposisi setiap paket:
- TWK: 30 soal, jawaban benar bernilai 5; salah/tidak dijawab 0.
- TIU: 35 soal, jawaban benar bernilai 5; salah/tidak dijawab 0.
- TKP: 45 soal, bobot pilihan 1–5; tidak dijawab 0.

Nilai maksimal satu paket adalah 550. Waktu tryout umum 100 menit. Bank soal merupakan materi latihan orisinal yang disusun berdasarkan cakupan kompetensi KepmenPANRB 674/2026. Paket memakai variasi dan pengacakan dari kumpulan soal tematik; tema kompetensi dapat muncul kembali di paket lain untuk penguatan belajar. Ini bukan naskah resmi, bocoran, atau soal CAT BKN.

### Cakupan kisi-kisi
- TWK: nasionalisme, integritas, bela negara, empat konsensus kebangsaan, Bahasa Indonesia.
- TIU: verbal (silogisme, penalaran induktif, analitis), numerik (berhitung, deret angka, perbandingan kuantitatif, soal cerita), figural (serial, analogi, penalaran matriks).
- TKP: pelayanan publik, jejaring kerja, sosial budaya, adaptasi terhadap perkembangan TIK, profesionalisme, anti-radikalisme.

### Ambang batas kebutuhan umum
- TWK: 65
- TIU: 80
- TKP: 166

Nilai ambang batas untuk kebutuhan khusus memiliki ketentuan tersendiri. Nilai aplikasi ini adalah hasil latihan dan bukan penetapan kelulusan resmi.

## Penting: atur pembayaran sebelum dipublikasikan
Halaman Traktir Kopi sengaja memakai placeholder QRIS dan BCA, bukan QR/rekening milik orang lain dari gambar referensi.
1. Ganti panel placeholder QRIS di `index.html` dengan gambar QRIS resmi milik Anda.
2. Ganti teks `ISI NOMOR REKENING ANDA` dan `ISI NAMA PEMILIK REKENING` di `index.html`.
3. Hubungkan tombol klaim dukungan dan verifikasi pembayaran ke backend/form resmi. Saat ini interaksi klaim hanya demo front-end.
4. Tambahkan tautan PDF bonus yang Anda miliki pada tombol contoh PDF.
5. Tampilkan pesan/nama kontributor hanya dengan persetujuan mereka.

Tidak ada proses pembayaran yang aktif pada versi template ini. Jangan mengunggah bukti transfer atau data pribadi ke halaman publik.

## Menjalankan secara lokal
1. Ekstrak ZIP.
2. Buka `index.html` dengan Chrome, Edge, Firefox, atau browser modern.
3. Semua fungsi utama berjalan tanpa instalasi server. Progres tersimpan di `localStorage` browser pada perangkat yang sama.
4. Font Google dapat membutuhkan koneksi internet; tersedia font cadangan jika offline.

## Hosting gratis dengan GitHub Pages
1. Buat repository baru di GitHub.
2. Unggah keempat file ke root repository.
3. Buka **Settings → Pages**.
4. Pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
5. Tunggu proses publikasi. URL akan berbentuk `https://USERNAME.github.io/NAMA-REPOSITORY/`.

## Referensi regulasi
Keputusan Menteri PANRB Nomor 674 Tahun 2026 tentang Mekanisme Seleksi Pengadaan PNS dan Nilai Ambang Batas SKD Tahun Anggaran 2026:
- PDF resmi JDIH PANRB: https://data-jdih.menpan.go.id/dokumen/2026kepmenpanrb674.pdf
- JDIH PANRB: https://jdih.menpan.go.id/

Ruang lingkup materi SKD ada pada Lampiran I huruf F; jumlah soal, durasi, dan pembobotan ada pada Lampiran I huruf F angka 2–5; ambang batas ada pada Lampiran II.

## Batasan teknis versi ini
- Website bersifat statis; belum memakai akun/login, database cloud, sinkronisasi antarperangkat, atau panel admin.
- Progress disimpan lokal di browser.
- Form verifikasi pembayaran dan tautan berbagi adalah contoh UI, belum terhubung ke layanan eksternal.
- Simbol figural ditampilkan sebagai pola teks/simbol sederhana, bukan gambar CAT resmi.
- Soal latihan dibuat untuk pembelajaran dan perlu ditinjau kembali oleh pengajar/ahli sebelum digunakan sebagai materi komersial atau sumber resmi.
