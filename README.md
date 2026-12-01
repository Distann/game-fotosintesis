# Media Pembelajaran Game Edukasi Fotosintesis (Kelas V SD)

Aplikasi web edukasi interaktif materi **Fotosintesis IPA Kelas V SD Negeri Rejosari Kota Surakarta**, karya **Destrawan Pramana Dewa**.

Dibangun sebagai aplikasi web statis mandiri (*single-file web app*) tanpa dependensi eksternal agar ringan, responsif, dan dapat langsung dijalankan di browser maupun di-hosting secara gratis di **Vercel**.

## Fitur Utama

1. **Halaman Beranda (Home)**
   - Ilustrasi vektor SVG proses fotosintesis lengkap.
   - Navigasi utama menuju Materi, Lab Simulasi, Kuis Tantangan, dan Petunjuk Media.
2. **Materi Interaktif (5 Topik Bertahap)**
   - Pengertian Fotosintesis & Konsep Dapur Tumbuhan
   - Bahan yang Diperlukan (Air/Xilem, CO₂/Stomata, Klorofil & Cahaya)
   - Proses & Reaksi Kimia Sederhana
   - Hasil Fotosintesis (Glukosa & Oksigen)
   - Manfaat Bagi Bumi & Siklus Kehidupan
3. **Laboratorium Simulasi Fotosintesis**
   - Simulasi interaktif menyalakan sinar matahari, memberi pasokan air (H₂O), dan gas CO₂ ke tanaman di dalam pot hingga menghasilkan gelembung oksigen (O₂) dan buah glukosa.
4. **Kuis Tantangan (15 Soal Evaluasi)**
   - 15 butir soal pilihan ganda materi fotosintesis kelas V SD dengan skor otomatis, bintang evaluasi, dan pembahasan edukatif di setiap soal.
5. **Audio Sintetis (Web Audio API)**
   - Efek suara klik, jawaban benar, jawaban salah, perayaan akhir, serta musik latar santai tanpa file MP3 eksternal (dilengkapi tombol kontrol Audio).

## Teknologi yang Digunakan

- **HTML5**, **CSS3**, **Vanilla JavaScript**
- **Inline SVG** murni untuk seluruh ilustrasi & ikon
- **Web Audio API** untuk efek suara & musik latar sintetis
- **Zero External Dependencies** (tidak memerlukan `npm install` atau proses build)

## Struktur Proyek

```text
game-fotosintesis/
├── index.html     # Aplikasi game edukasi lengkap (HTML + CSS + JS + SVG)
├── vercel.json    # Konfigurasi static hosting Vercel
├── .gitignore     # Daftar file/folder yang diabaikan Git
└── README.md      # Dokumentasi proyek
```

## Cara Menjalankan Secara Lokal

Cukup klik dua kali file `index.html` untuk membukanya langsung di Google Chrome / browser modern lainnya, atau gunakan ekstensi **Live Server** di VS Code.

## Cara Deploy ke GitHub & Vercel

1. Buat repository baru di [GitHub](https://github.com/new) (misalnya `game-fotosintesis`), biarkan kosong tanpa centang README.
2. Hubungkan folder ini ke repository GitHub Anda lalu push branch `main`.
3. Buka [Vercel](https://vercel.com/new), login dengan akun GitHub, pilih repository `game-fotosintesis`, lalu klik **Deploy** (Framework Preset: `Other`, tanpa build command).
