# AGENT.md — Panduan Eksekusi & Aturan AI Coding Agent

Dokumen ini menetapkan aturan teknis, struktur proyek, pola implementasi pure HTML + CSS, dan standar verifikasi yang wajib dipatuhi oleh AI Agent saat mengerjakan proyek web **CHILL**.

## 1. Sumber Kebenaran (Source of Truth)

Sebelum menulis kode apa pun, baca dan ikuti prioritas referensi berikut:
1. `DESIGN.md` — untuk warna, tipografi, ukuran komponen, breakpoint, dan proporsi layout.
2. `PRD.md` — untuk daftar halaman, teks persis (copywriting), alur navigasi, dan kriteria penerimaan.
3. Gambar referensi visual (Style Guide & Responsive Layout) jika dilampirkan pengguna.

## 2. Batasan Teknologi (Strict Constraints)

- **WAJIB**: Hanya gunakan **HTML5** dan **CSS3 murni**.
- **DILARANG**:
  - Menulis JavaScript (`<script>`, file `.js`, atau inline event handler seperti `onclick`).
  - Menggunakan framework CSS (Tailwind CSS, Bootstrap, Bulma, MUI) atau preprocessor (Sass/Less) kecuali pengguna meminta eksplisit.
  - Hardcode nilai hex warna secara langsung di file halaman (`auth.css`, `home.css`) — semua warna, radius, dan skala font wajib mengambil variabel dari `css/tokens.css`.
  - Menggunakan `!important` kecuali untuk utilitas aksesibilitas (`.sr-only`).

## 3. Struktur Direktori Proyek

Bangun proyek dengan struktur folder yang rapi dan modular berikut:

```text
chill-web/
├── index.html              # Halaman Beranda (3.1 Beranda + Hover Series)
├── login.html              # Halaman Masuk (1.1 Masuk)
├── register.html           # Halaman Daftar (2.1 Daftar)
├── css/
│   ├── reset.css           # Modern CSS reset & box-sizing
│   ├── tokens.css          # CSS Custom Properties (warna, font, spacing, radius)
│   ├── components.css      # Komponen reusable (logo, button, input, badge, navbar, footer)
│   ├── auth.css            # Styling khusus login.html & register.html
│   └── home.css            # Styling khusus index.html (hero, carousel, hover card)
└── assets/
    ├── icons/              # Ikon SVG jika dipisah (atau inline SVG di HTML)
    └── images/             # Poster film, backdrop hero, background bioskop, avatar
```

## 4. Konvensi Kode & Arsitektur CSS

### 4.1 HTML Semantik
- Gunakan landmark semantik: `<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`.
- Setiap `<input>` wajib terhubung dengan `<label for="...">`.
- Gunakan `<button type="submit">` atau `<a class="btn ...">` sesuai fungsinya (pada proyek statis tanpa JS, form `action="index.html"` dengan `method="get"` boleh digunakan agar klik tombol `Masuk`/`Daftar` langsung menavigasi ke Beranda).
- Muat Google Fonts `Lato` (400, 500, 600, 700) dan `Londrina Solid` (400) di `<head>` pada ketiga file HTML.

### 4.2 Penamaan Class CSS
- Gunakan konvensi **BEM** (`block__element--modifier`) yang deskriptif, misalnya:
  - `.navbar`, `.navbar__brand`, `.navbar__links`, `.navbar__profile`
  - `.auth-card`, `.auth-card__form`, `.auth-card__divider`
  - `.movie-card`, `.movie-card--landscape`, `.movie-card--portrait`, `.movie-card__badge--new`, `.movie-card__badge--top`
- Terapkan pendekatan **Mobile-First** (`@media (min-width: 768px)` dan `@media (min-width: 1024px)`).

## 5. Pola Interaktivitas Pure CSS (Tanpa JavaScript)

Gunakan pola HTML+CSS native berikut untuk fitur interaktif:

1. **Dropdown Profil Navbar**:
   - Gunakan elemen `<details class="profile-menu">` dengan `<summary>` berisi avatar + ikon chevron, dan `<ul class="profile-menu__dropdown">` di dalamnya.
   - Hilangkan marker bawaan (`summary::-webkit-details-marker { display: none; } list-style: none;`) dan putar ikon chevron saat `details[open]`.
2. **Accordion Footer Mobile vs Kolom Desktop**:
   - Untuk Mobile (`< 1024px`), gunakan `<details class="footer__accordion">` untuk `Genre` dan `Bantuan`.
   - Untuk Desktop (`>= 1024px`), tampilkan seluruh daftar `Genre` (4 kolom) dan `Bantuan` secara terbuka penuh (bisa menggunakan atribut `open` secara default di HTML atau layout desktop terpisah yang tersembunyi di mobile agar tidak memerlukan JS untuk membuka `<details>`).
3. **Carousel Horizontal & Tombol Panah**:
   - Gunakan container `overflow-x: auto; scroll-snap-type: x mandatory; scroll-behavior: smooth;` dengan scrollbar tersembunyi (`scrollbar-width: none; ::-webkit-scrollbar { display: none; }`).
   - Tombol panah kiri/kanan di Desktop dapat menggunakan tautan anchor (`#card-id`) atau tombol visual terposisi rapi di tepi container.
4. **Efek Hover Kartu Film/Series (Desktop)**:
   - Aktifkan hanya pada perangkat dengan pointer presisi (`@media (hover: hover) and (min-width: 1024px)`) agar tidak mengganggu tap di layar sentuh Mobile.
   - Pastikan container carousel memberi ruang vertikal (`padding-block: 16px`) agar kartu yang membesar saat `:hover` tidak terpotong oleh `overflow-x: auto`.

## 6. Strategi Aset & Gambar

- **Logo & Ikon UI**: Buat dengan **inline SVG** yang bersih dan tajam (logo clapperboard `CHILL`, ikon Google multi-warna, ikon mata password, info, volume, bintang, chevron, panah carousel, profil, keluar).
- **Poster Film, Backdrop Hero & Background Bioskop**:
  - Jika pengguna tidak menyediakan file gambar lokal di `assets/images/`, jangan biarkan `<img>` rusak (*broken image*).
  - Buat placeholder visual yang estetik dan rapi (misalnya SVG poster sinematik lokal di `assets/images/` yang memuat judul film, palet warna khas, dan rasio aspek tepat) sehingga seluruh halaman langsung terlihat lengkap saat dibuka di browser, sekaligus mudah diganti pengguna dengan gambar poster asli.

## 7. Alur Kerja Agent (Execution Workflow)

Kerjakan tugas secara berurutan tanpa melompati tahap:

1. **Inisialisasi**: Buat struktur direktori (`css/`, `assets/images/`) dan siapkan `css/reset.css` serta `css/tokens.css`.
2. **Komponen Inti**: Bangun `css/components.css` (tipografi, tombol, input, badge, navbar, footer).
3. **Halaman Autentikasi**: Buat `login.html`, `register.html`, dan `css/auth.css`. Pastikan latar bioskop, kartu transparan, dan responsivitas Mobile/Desktop sesuai `DESIGN.md`.
4. **Halaman Beranda**: Buat `index.html` dan `css/home.css` lengkap dengan Hero *Duty After School*, 4 baris katalog, efek hover kartu, dropdown profil, dan Footer responsif.
5. **Verifikasi Mandiri**: Periksa seluruh checklist pada bagian Definition of Done sebelum melaporkan selesai.

## 8. Definition of Done (Checklist Verifikasi)

Sebelum mengakhiri pengerjaan, AI Agent wajib memverifikasi:
- [ ] Tidak ada file `.js`, tag `<script>`, atau inline JS di seluruh proyek.
- [ ] Semua tautan antar halaman (`login.html` ↔ `register.html` → `index.html` → `login.html`) valid dan tidak rusak.
- [ ] Tidak ada horizontal scroll tak diinginkan pada `html`/`body` di lebar `360px`, `390px`, `768px`, `1280px`, dan `1440px`.
- [ ] Seluruh warna dan ukuran font menggunakan variabel dari `css/tokens.css`.
- [ ] Kontras teks terbaca jelas di atas backdrop Hero dan latar bioskop Auth.
- [ ] Dropdown profil di Navbar dan accordion Footer di Mobile berfungsi normal saat diklik.
- [ ] Setiap poster memiliki rasio tepat (`16:9` untuk landscape, `2:3` untuk portrait) tanpa distorsi (`object-fit: cover`).
