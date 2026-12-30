# PROMPT.md — Panduan Prompt Siap Pakai untuk AI Coding Agent

Simpan keempat dokumen (`PRD.md`, `DESIGN.md`, `AGENT.md`, dan `PROMPT.md`) di root folder proyek Anda bersama dua gambar referensi (Style Guide & Layout Responsif). Pilih salah satu mode eksekusi di bawah ini: **Master Prompt (sekali jalan)** atau **Prompt Bertahap (lebih presisi)**.

## Opsi 1: Master Prompt (Eksekusi Sekali Jalan)

Salin dan tempel prompt berikut ke AI Agent (Cursor, Windsurf, Claude Code, Codex, dll.):

```text
Kamu adalah Senior Frontend Engineer spesialis HTML5 semantik dan CSS3 modern.
Tugasmu adalah membangun proyek web streaming film & serial "CHILL" secara lengkap menggunakan HTML + CSS murni (tanpa JavaScript dan tanpa framework CSS).

Sebelum menulis kode, WAJIB baca seluruh dokumen spesifikasi berikut di workspace ini:
1. PRD.md (kebutuhan fitur, teks antarmuka, dan alur halaman)
2. DESIGN.md (design tokens warna, tipografi, komponen, dan breakpoint responsif)
3. AGENT.md (aturan teknis, struktur folder, konvensi BEM, dan pola interaksi CSS-only)

Jika ada gambar referensi yang dilampirkan, jadikan gambar tersebut sebagai acuan visual utama untuk proporsi, warna, dan tata letak Desktop serta Mobile.

Langkah kerja yang harus kamu lakukan:
1. Buat struktur proyek sesuai AGENT.md (index.html, login.html, register.html, css/reset.css, css/tokens.css, css/components.css, css/auth.css, css/home.css, dan assets/images/).
2. Implementasikan semua design tokens dari DESIGN.md ke dalam css/tokens.css.
3. Buat komponen reusable (logo CHILL SVG, tombol, input, badge Episode Baru & Top 10, navbar dengan dropdown profil CSS-only, dan footer responsif dengan accordion mobile) di css/components.css.
4. Bangun halaman login.html dan register.html yang responsif (Desktop & Mobile) dengan latar bioskop gelap ber-overlay dan kartu form semi-transparan.
5. Bangun halaman index.html yang responsif (Desktop & Mobile) dengan Hero "Duty After School", 4 baris katalog horizontal (Melanjutkan Tonton Film, Top Rating Film dan Series Hari ini, Film Trending, Rilis Baru), efek hover kartu di Desktop, serta Footer lengkap.
6. Untuk poster dan backdrop yang belum tersedia secara lokal, buatkan aset SVG placeholder sinematik yang rapi di folder assets/images/ agar tidak ada broken image dan mudah diganti nanti.
7. Lakukan audit mandiri terhadap seluruh checklist Definition of Done di AGENT.md, lalu laporkan ringkasan file yang dibuat dan cara membuka/mengujinya.
```

## Opsi 2: Prompt Bertahap (Phased Execution — Direkomendasikan untuk Hasil Maksimal)

Gunakan prompt ini satu per satu agar Anda bisa mengecek hasil tiap tahap sebelum lanjut.

### Tahap 1 — Fondasi, Design Tokens & Komponen Dasar

```text
Baca PRD.md, DESIGN.md, dan AGENT.md terlebih dahulu.
Kerjakan Tahap 1 saja:
1. Buat struktur folder proyek sesuai AGENT.md.
2. Buat css/reset.css dan css/tokens.css berisi seluruh variabel warna, tipografi (Lato & Londrina Solid), spacing, border-radius, dan z-index dari DESIGN.md.
3. Buat css/components.css berisi styling komponen reusable: tombol (primary, secondary, auth submit, google outlined, circular icon), input form, badge (Episode Baru, Top 10, 18+), utilitas chip/checkbox/radio/switch, Navbar (Desktop & Mobile + dropdown profil CSS-only), dan Footer (Desktop 3 kolom + Mobile accordion).

Jangan buat file HTML halaman dulu sebelum fondasi CSS ini rapi. Laporkan setelah selesai.
```

### Tahap 2 — Halaman Masuk & Daftar (`login.html`, `register.html`)

```text
Lanjutkan ke Tahap 2 berdasarkan PRD.md, DESIGN.md, dan AGENT.md.
Buat halaman autentikasi responsif:
1. login.html (1.1 Masuk — Desktop & Mobile)
2. register.html (2.1 Daftar — Desktop & Mobile)
3. css/auth.css

Pastikan:
- Menggunakan inline SVG untuk logo CHILL, ikon Google, dan ikon mata pada input Kata Sandi.
- Latar belakang bioskop gelap ber-overlay rapi (gunakan placeholder SVG/CSS sinematik jika gambar belum ada di assets/images/).
- Tautan "Daftar", "Masuk", dan submit form terhubung dengan benar ke register.html, login.html, dan index.html tanpa JavaScript.
- Proporsi kartu, font, dan spacing pas di viewport 360px dan 1440px.
```

### Tahap 3 — Halaman Beranda (`index.html`, `home.css`)

```text
Lanjutkan ke Tahap 3 berdasarkan PRD.md, DESIGN.md, dan AGENT.md.
Buat halaman Beranda responsif (index.html dan css/home.css):
1. Navbar sticky (logo penuh di Desktop, ikon-only di Mobile, menu Series/Film/Daftar Saya, dan dropdown profil CSS-only berisi Profil Saya, Ubah Premium, Keluar -> login.html).
2. Hero Section "Duty After School" lengkap dengan backdrop gradasi, sinopsis (2 baris terpotong rapi di Mobile), tombol Mulai, Selengkapnya, badge 18+, dan tombol mute di kanan.
3. Empat baris katalog horizontal dengan scroll-snap:
   - Melanjutkan Tonton Film (kartu landscape 16:9 + judul & rating bintang)
   - Top Rating Film dan Series Hari ini (kartu portrait 2:3 + badge Episode Baru)
   - Film Trending (kartu portrait 2:3 + ribbon merah Top 10)
   - Rilis Baru (kartu portrait 2:3 + kombinasi badge Episode Baru & Top 10)
4. Efek hover kartu di Desktop (@media (hover: hover) and (min-width: 1024px)) yang halus dan tidak terpotong container.
5. Footer 3 kolom (4 sub-kolom Genre + Bantuan) di Desktop dan accordion <details>/<summary> di Mobile.
6. Buat aset poster/backdrop SVG sinematik di assets/images/ agar tampilan langsung lengkap dan bebas broken image.
```

### Tahap 4 — Audit QA & Polishing Responsif

```text
Lakukan audit menyeluruh terhadap seluruh kode di proyek ini berdasarkan checklist Definition of Done pada AGENT.md dan kriteria penerimaan pada PRD.md.

Periksa dan perbaiki jika ditemukan masalah berikut:
1. Pastikan nol JavaScript di seluruh proyek.
2. Pastikan tidak ada horizontal overflow pada body di viewport 360px, 390px, 768px, 1280px, dan 1440px.
3. Pastikan kartu yang di-hover di Desktop tidak terpotong bagian atas/bawahnya.
4. Pastikan semua warna menggunakan variabel dari css/tokens.css dan kontras teks aman dibaca.
5. Pastikan atribut alt, label form, dan fokus keyboard (focus-visible) lengkap.

Tampilkan laporan hasil audit dan daftar perbaikan yang sudah dilakukan.
```

## Opsi 3: Prompt Perbaikan Cepat (Jika Ada Bagian Layout yang Kurang Pas)

```text
Cek kembali [sebutkan halaman, misal: index.html bagian Hero & Carousel] pada viewport [sebutkan ukuran, misal: Mobile 375px / Desktop 1440px] dibandingkan dengan DESIGN.md dan gambar referensi.
Masalah yang terlihat: [jelaskan singkat, misal: jarak antar kartu terlalu rapat / teks sinopsis terlalu panjang di mobile / dropdown profil tertutup hero].
Perbaiki hanya menggunakan HTML dan CSS murni tanpa merusak layout breakpoint lainnya.
```
