# FaGra Reader

Pembaca manga & komik berbasis web yang ringan, hemat RAM, dan berjalan langsung di browser (tanpa backend).

## Fitur
- Upload & drag-and-drop hingga **1000 halaman** (PNG, JPG, WEBP, GIF, BMP, AVIF, PDF, ZIP, CBZ, RAR, CBR).
- **Lazy Render / Windowing (±5 halaman)** — menjaga resolusi asli 100% sambil tetap ringan di HP (hanya ~11 halaman di sekitar layar yang di-decode di RAM). PDF juga dirender on-demand.
- **Tema Katedral Biru–Emas** dengan frame sulur pedang SVG, kartu upload di tengah layar, dan karakter sudut bawah yang otomatis menghilang halus saat file dibuka.
- **Bilah Kontrol Tengah Bawah (Ikon Saja):**
  - **Auto Scroll** (`play` / `pause`) dengan 3 pilihan kecepatan: Lambat (siput), Sedang (orang), Cepat (petir).
  - **Indikator Halaman** (`0/0` → `X/Y`) yang selalu tampil dan bisa diketuk untuk **lompat ke halaman**.
  - **Fit / Auto Fit** menyesuaikan lebar halaman ke layar (termasuk saat ukuran jendela berubah atau layar diputar).
  - **Ganti File** (ikon folder) untuk membuka file lain kapan saja.
  - Indikator warna konsisten: biru saat nonaktif, kuning emas saat digunakan/diklik (kecuali indikator halaman).
- Notifikasi toast di **pojok kanan atas**.

## Cara Menjalankan
Buka file `index.html` langsung di browser, atau aktifkan **GitHub Pages** dari tab **Settings → Pages → Branch: `main` / `/ (root)`**.
