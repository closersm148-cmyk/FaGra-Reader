# FaGra Reader

Pembaca manga & komik berbasis web (PWA) yang ringan, hemat RAM, dan bisa di-install langsung di HP Android seperti aplikasi.

## Fitur
- **Bisa Di-install (PWA):** Lengkap dengan `manifest.json`, Service Worker `network-first` (agar update langsung masuk di HP), dan ikon aplikasi.
- Upload & drag-and-drop hingga **1000 halaman** (PNG, JPG, WEBP, GIF, BMP, AVIF, PDF, ZIP, CBZ, RAR, CBR).
- **Lazy Render / Windowing (±5 halaman)** — menjaga resolusi asli 100% sambil tetap ringan di HP. PDF dirender on-demand.
- **Tema Katedral Biru–Emas** dengan frame sulur pedang SVG dan karakter sudut bawah yang menghilang otomatis saat file dibuka.
- **Menu Tengah Bawah (Ikon Saja):** Auto Scroll (3 kecepatan), Indikator & Lompat Halaman, Fit / Auto Fit, dan Ganti File (folder).

## Cara Deploy ke GitHub Pages
Upload **semua** isi folder ini (`index.html`, `manifest.json`, `sw.js`, folder `icons/`, dan `README.md`) ke root repositori GitHub, lalu aktifkan **Settings → Pages → Branch: `main` / `/ (root)`**.

- **Library (Hemat Penyimpanan)**: Menyimpan cover thumbnail + metadata + halaman terakhir secara lokal via IndexedDB tanpa menduplikasi file asli.
