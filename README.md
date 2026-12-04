# Ruang Belajar CPNS

Website belajar CPNS statis berbasis HTML, CSS, dan JavaScript. Dapat di-host gratis menggunakan GitHub Pages.

## Fitur
- Dashboard ringkasan belajar
- Materi TWK, TIU, dan TKP dengan pencarian dan filter
- Latihan soal pilihan ganda dengan pembahasan
- Tryout mini dengan timer 10 menit
- Dashboard progres dan riwayat aktivitas
- Penyimpanan progres di browser menggunakan `localStorage`
- Responsif untuk desktop dan ponsel
- Tidak memerlukan registrasi/login

## Cara memasang di GitHub Pages
1. Buat repository baru bernama `CPNS` di GitHub dan pilih **Public**.
2. Unggah `index.html`, `style.css`, `script.js`, dan `README.md` ke root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses publikasi. Alamatnya akan berbentuk `https://USERNAME.github.io/CPNS/`.

## Cara mengedit
- Konten materi dan soal: edit array `materials` dan `questions` di `script.js`.
- Warna, ukuran, dan tata letak: edit `style.css`.
- Struktur halaman: edit `index.html`.

## Catatan
Versi ini merupakan prototipe front-end. Progres tersimpan pada browser/perangkat yang digunakan, bukan tersinkron antarperangkat. Karena GitHub Pages adalah hosting statis, login multi-pengguna dan database online memerlukan layanan backend terpisah seperti Firebase atau Supabase. Materi dan soal contoh perlu ditinjau serta dikembangkan lagi sebelum digunakan sebagai bahan belajar resmi.
