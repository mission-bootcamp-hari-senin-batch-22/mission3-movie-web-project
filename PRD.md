# Product Requirements Document (PRD) — CHILL Streaming Web App

## 1. Ringkasan Proyek

**CHILL** adalah aplikasi web layanan streaming film dan serial berbasis **HTML5 dan CSS3 murni** (tanpa JavaScript maupun framework CSS eksternal) dengan tampilan gelap (*dark mode*) bergaya sinematik. Proyek ini mencakup tiga halaman utama — **Masuk**, **Daftar**, dan **Beranda** — yang seluruhnya harus responsif untuk tampilan Desktop dan Mobile sesuai referensi sistem desain dan layout.

| Atribut | Detail |
| :--- | :--- |
| Nama Produk | CHILL (Movie & Series Streaming Web) |
| Platform Target | Web Browser (Desktop, Tablet, Mobile) |
| Teknologi Wajib | HTML5 Semantik + CSS3 Murni (Flexbox, Grid, Custom Properties) |
| Bahasa Antarmuka | Bahasa Indonesia |
| Jumlah Halaman | 3 Halaman (`login.html`, `register.html`, `index.html`) |

## 2. Tujuan Produk

1. Menerjemahkan sistem desain CHILL (warna, tipografi, tombol, chip, navbar, dan footer) menjadi arsitektur CSS yang terstruktur, konsisten, dan mudah dipelihara.
2. Menghadirkan antarmuka responsif lintas ukuran layar (Desktop hingga Mobile) tanpa ketergantungan JavaScript.
3. Menyediakan pengalaman autentikasi dan eksplorasi katalog film/serial yang rapi, cepat dimuat, serta ramah aksesibilitas.

## 3. Alur Pengguna (User Flow)

1. **Masuk ke Aplikasi**: Pengguna membuka `login.html`, mengisi *Username* dan *Kata Sandi*, lalu menekan tombol **Masuk** (atau **Masuk dengan Google**) untuk diarahkan ke `index.html`.
2. **Registrasi Akun Baru**: Dari `login.html`, pengguna mengklik tautan **Daftar** menuju `register.html`, mengisi *Username*, *Kata Sandi*, dan *Konfirmasi Kata Sandi*, lalu menekan **Daftar** untuk menuju `index.html` (atau klik **Masuk** untuk kembali ke `login.html`).
3. **Eksplorasi Beranda**: Di `index.html`, pengguna melihat sorotan utama (*Hero Banner*), menjelajahi 4 kategori katalog secara horizontal, melihat efek *hover* pada kartu film/serial di Desktop, membuka menu profil di Navbar, serta mengakses tautan Genre dan Bantuan di Footer.
4. **Keluar**: Dari dropdown profil di Navbar `index.html`, pengguna memilih **Keluar** untuk kembali ke `login.html`.

## 4. Spesifikasi Fitur per Halaman

### 4.1 Halaman Masuk (`login.html`)

Halaman autentikasi dengan latar belakang foto ruang bioskop gelap ber-overlay, serta kartu formulir gelap semi-transparan di tengah layar.

- **Header Kartu**:
  - Logo **CHILL** (ikon clapperboard putih + teks wordmark `CHILL`).
  - Judul: `Masuk`
  - Subjudul: `Selamat datang kembali!`
- **Formulir Input**:
  - Field 1: Label `Username`, input teks dengan placeholder `Masukkan username`.
  - Field 2: Label `Kata Sandi`, input password dengan placeholder `Masukkan kata sandi` dan ikon mata (*visibility*) di sisi kanan dalam input.
- **Tautan Bantuan (1 baris sejajar kiri–kanan)**:
  - Kiri: `Belum punya akun?` diikuti tautan tebal `Daftar` (mengarah ke `register.html`).
  - Kanan: Tautan `Lupa kata sandi?`.
- **Aksi Utama & Alternatif**:
  - Tombol primer: `Masuk` (bentuk pill penuh selebar form, mengarah ke `index.html` pada implementasi statis).
  - Pemisah teks tengah: `Atau`.
  - Tombol sekunder: Ikon Google + teks `Masuk dengan Google` (bentuk pill bergaris tepi).
- **Perilaku Responsif**:
  - Desktop: Kartu berada di tengah layar dengan lebar tetap sekitar `529px` dan padding lega.
  - Mobile: Kartu memenuhi lebar layar dengan margin horizontal aman (`16px`–`24px`), ukuran font dan padding menyesuaikan agar tetap proporsional tanpa scroll horizontal.

### 4.2 Halaman Daftar (`register.html`)

Halaman registrasi dengan latar belakang kursi bioskop merah gelap ber-overlay dan kartu formulir gelap semi-transparan di tengah layar.

- **Header Kartu**:
  - Logo **CHILL** (ikon clapperboard + teks `CHILL`).
  - Judul: `Daftar`
  - Subjudul: `Selamat datang!`
- **Formulir Input**:
  - Field 1: Label `Username`, placeholder `Masukkan username`.
  - Field 2: Label `Kata Sandi`, placeholder `Masukkan kata sandi` + ikon mata.
  - Field 3: Label `Konfirmasi Kata Sandi`, placeholder `Masukkan kata sandi` + ikon mata.
- **Tautan Bantuan**:
  - Kiri: `Sudah punya akun?` diikuti tautan tebal `Masuk` (mengarah ke `login.html`).
- **Aksi Utama & Alternatif**:
  - Tombol primer: `Daftar` (mengarah ke `index.html`).
  - Pemisah teks tengah: `Atau`.
  - Tombol sekunder: Ikon Google + teks `Daftar dengan Google`.
- **Perilaku Responsif**:
  - Desktop & Mobile mengikuti proporsi kartu yang sama dengan `login.html`, dengan ketinggian kartu otomatis menyesuaikan tambahan 1 input field.

### 4.3 Halaman Beranda (`index.html`)

Halaman utama streaming yang terdiri atas 4 komponen besar: **Navbar**, **Hero Section**, **4 Baris Katalog Konten**, dan **Footer**.

#### A. Navbar (Navigasi Atas)
- Posisi tetap/sticky di bagian atas dengan latar gelap (`#181A1C`).
- **Sisi Kiri**:
  - Logo **CHILL**: tampil penuh (ikon + teks `CHILL`) di Desktop, dan hanya ikon clapperboard di Mobile.
  - Tautan navigasi: `Series`, `Film`, `Daftar Saya`.
- **Sisi Kanan**:
  - Avatar pengguna berbentuk lingkaran + ikon panah bawah (*chevron*).
  - **Dropdown Profil (CSS-only)**: menampilkan 3 menu:
    1. `Profil Saya` (dengan ikon profil)
    2. `Ubah Premium` (dengan ikon bintang)
    3. `Keluar` (dengan ikon logout, mengarah ke `login.html`)

#### B. Hero Section
- Gambar latar layar penuh (*backdrop*) serial unggulan: **Duty After School**, dengan gradasi gelap di bagian bawah yang menyatu mulus ke latar halaman.
- **Konten Kiri Bawah**:
  - Judul: `Duty After School`
  - Sinopsis: *"Sebuah benda tak dikenal mengambil alih dunia. Dalam keputusasaan, Departemen Pertahanan mulai merekrut lebih banyak tentara, termasuk siswa sekolah menengah. Mereka pun segera menjadi pejuang garis depan dalam perang."* (di Mobile dipotong rapi maksimal 2–3 baris menggunakan `-webkit-line-clamp`).
  - Baris Tombol Aksi:
    - Tombol biru utama: `Mulai`
    - Tombol abu gelap dengan ikon info: `Selengkapnya`
    - Badge usia melingkar bergaris tepi: `18+`
- **Konten Kanan Bawah**:
  - Tombol lingkaran bergaris tepi dengan ikon *volume/mute*.

#### C. Katalog Film & Series (4 Section Horizontal)

| No | Judul Section | Format Kartu | Daftar Konten Contoh | Elemen Tambahan |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Melanjutkan Tonton Film | Landscape (16:9) | Don't Look Up (`4.5/5`), All of Us Are Dead (`4.2/5`), Blue Lock (`4.6/5`), A Man Called Otto (`4.4/5`) | Overlay judul (kiri bawah) + bintang & rating (kanan bawah), tombol panah kiri/kanan di Desktop |
| 2 | Top Rating Film dan Series Hari ini | Portrait (2:3) | Suzume, Jurassic World Dominion, Sonic the Hedgehog 2, All of Us Are Dead, Big Hero 6 | Badge biru `Episode Baru` (kiri atas pada judul tertentu), efek hover kartu di Desktop |
| 3 | Film Trending | Portrait (2:3) | The Tomorrow War, Ant-Man: Quantumania, Guardians of the Galaxy Vol. 3, A Man Called Otto, The Little Mermaid | Ribbon merah `Top 10` (kanan atas) |
| 4 | Rilis Baru | Portrait (2:3) | The Little Mermaid (`Top 10`), Duty After School (`Episode Baru`), Big Hero 6, All of Us Are Dead (`Episode Baru`), Missing | Kombinasi badge `Episode Baru` dan `Top 10` |

- **Interaksi Hover Kartu (Desktop)**: Saat kursor diarahkan ke kartu film/series (khususnya di Desktop), kartu menampilkan efek elevasi halus (sedikit membesar, bayangan lebih dalam, dan opsional panel pratinjau cepat berisi tombol putar, tambah daftar, durasi/episode, dan genre) menggunakan CSS murni.
- **Navigasi Horizontal**: Di Desktop tampil tombol panah melingkar di tepi kiri dan kanan baris; di Mobile mendukung geser horizontal (*horizontal scroll*) dengan `scroll-snap` tanpa scrollbar yang mengganggu tampilan.

#### D. Footer
- **Desktop**: Layout 3 bagian sejajar:
  1. Kiri: Logo `CHILL` + teks hak cipta `@2023 Chill All Rights Reserved.`
  2. Tengah (`Genre`): 4 kolom berisi 14 genre — `Aksi`, `Anak-anak`, `Anime`, `Britania`, `Drama`, `Fantasi Ilmiah & Fantasi`, `Kejahatan`, `KDrama`, `Komedi`, `Petualangan`, `Perang`, `Romantis`, `Sains & Alam`, `Thriller`.
  3. Kanan (`Bantuan`): 4 tautan — `FAQ`, `Kontak Kami`, `Privasi`, `Syarat & Ketentuan`.
- **Mobile**: Layout bertumpuk vertikal:
  1. Logo `CHILL` + teks hak cipta.
  2. Menu lipat (*accordion*) menggunakan `<details>` dan `<summary>`: `Genre` (dengan panah `>`) dan `Bantuan` (dengan panah `>`).

## 5. Kebutuhan Non-Fungsional

1. **Pure HTML5 & CSS3**: Tidak menggunakan JavaScript, jQuery, React, Tailwind CSS, Bootstrap, atau library UI pihak ketiga.
2. **HTML Semantik & Aksesibilitas**: Menggunakan tag `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<footer>`, `<form>`, `<label>`, serta atribut `alt` dan `aria-label` yang tepat. Kontras teks minimal memenuhi WCAG AA.
3. **Responsivitas Penuh**: Tampilan rapi di rentang lebar `360px` (Mobile), `768px` (Tablet), `1280px`–`1440px` (Desktop) tanpa *horizontal overflow* pada halaman utama.
4. **Performa & Fallback Visual**: Menggunakan `aspect-ratio` dan `object-fit: cover` agar poster tidak gepeng atau menyebabkan pergeseran layout (*layout shift*), serta fallback latar gradasi gelap jika gambar belum dimuat.

## 6. Kriteria Penerimaan (Acceptance Criteria)

- [ ] Ketiga halaman (`login.html`, `register.html`, `index.html`) terhubung dengan navigasi yang berfungsi normal.
- [ ] Seluruh warna, font (`Lato`), radius, dan komponen tombol/badge mengikuti spesifikasi di `DESIGN.md`.
- [ ] Tidak ada satu pun baris JavaScript (`<script>` maupun inline `onclick`).
- [ ] Dropdown profil Navbar dan accordion Footer mobile berfungsi menggunakan CSS/HTML native (`<details>`/`<summary>` atau `:focus-within`).
- [ ] Hero section dan 4 baris katalog di `index.html` tampil proporsional di Desktop (`1440px`) dan Mobile (`375px`) tanpa elemen terpotong atau bertabrakan.
- [ ] Kartu film/series menampilkan efek hover yang halus di Desktop.
