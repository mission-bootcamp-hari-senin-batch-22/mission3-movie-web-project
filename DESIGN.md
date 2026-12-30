# Design System & Responsive Layout Specification — CHILL

Dokumen ini merupakan acuan visual tunggal (*single source of truth*) yang diturunkan dari panduan gaya (*Style Guide*) dan rancangan layout responsif **CHILL**. Seluruh nilai token warna, tipografi, komponen, dan tata letak wajib diterjemahkan ke CSS Custom Properties.

## 1. Sistem Warna (Color Tokens)

### 1.1 Warna Utama (Main / Primary)

| Token CSS | Nilai Hex | Penggunaan |
| :--- | :--- | :--- |
| `--color-primary-100` | `#3254FF` | Aksen cerah, highlight interaktif |
| `--color-primary-200` | `#243FE0` | Hover state tombol primer |
| `--color-primary-300` | `#192DB7` | Default tombol primer (`Mulai`), fokus kontrol |
| `--color-primary-400` | `#0F1E93` | Pressed state, badge `Episode Baru` |
| `--color-primary-500` | `#09147A` | Aksen biru gelap |

### 1.2 Teks (Text Light & Text Dark)

| Token CSS | Nilai | Penggunaan |
| :--- | :--- | :--- |
| `--text-light-primary` | `#FFFFFF` | Judul utama, teks isi utama di latar gelap |
| `--text-light-secondary` | `#C1C2C4` | Subjudul, sinopsis, label sekunder, tautan footer |
| `--text-light-disabled` | `#9D9EA1` | Placeholder input, teks nonaktif, hak cipta |
| `--text-dark-primary` | `#3A3541` | Teks utama di permukaan terang (chip/alert terang) |
| `--text-dark-secondary` | `#6E6B7B` | Teks sekunder di permukaan terang |
| `--text-dark-disabled` | `#B4B2BA` | Teks nonaktif di permukaan terang |

### 1.3 Permukaan & Latar (Surfaces & Borders)

| Token CSS | Nilai | Penggunaan |
| :--- | :--- | :--- |
| `--bg-page-header` | `#181A1C` | Latar halaman utama (`body`), Navbar, Footer |
| `--bg-paper` | `#22282A` | Tombol sekunder (`Selengkapnya`), latar dropdown & kartu |
| `--bg-body` | `#2F3334` | Hover permukaan, latar tombol form (`Masuk`/`Daftar`) |
| `--bg-extra` | `#3D4142` | Tombol aktif/hover gelap, elemen kontrol tambahan |
| `--bg-auth-card` | `rgba(24, 26, 28, 0.84)` | Kartu form `Masuk` dan `Daftar` di atas foto bioskop |
| `--border-outline` | `rgba(231, 227, 252, 0.23)` | Garis tepi input, tombol Google, badge `18+`, pemisah footer |
| `--border-input-focus` | `#E7E3FC` | Garis tepi input saat `:focus` |

### 1.4 Warna Semantik (Info, Success, Warning, Error)

| Kategori | Pressed | Hover | Default | Background | Penggunaan Umum |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Info | `#0052B4` | `#056BE1` | `#0284FE` | `#E6F4FF` | Informasi, indikator aktif |
| Success | `#538B1A` | `#6DB324` | `#8CE135` | `#F3FCE8` | Status berhasil, validasi sukses |
| Warning | `#A89200` | `#D4B800` | `#FDE000` | `#FFFCE0` | Peringatan, ikon bintang rating |
| Error | `#9E1B18` | `#C92A22` | `#F04438` | `#FEECEB` | Error validasi, ribbon `Top 10` (`#B71F1D`) |

### 1.5 Greyscale

| Skala | 900 | 800 | 700 | 600 | 500 | 400 | 300 | 200 | 100 | 50 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Hex | `#181A1C` | `#2F3334` | `#4A4E50` | `#6E7174` | `#9D9EA1` | `#C1C2C4` | `#D9DADC` | `#E8E9EA` | `#F4F5F6` | `#FAFAFA` |

## 2. Tipografi (Typography)

- **Font Utama (UI & Body)**: `Lato`, sans-serif (Google Fonts bobot `400`, `500`, `600`, `700`).
- **Font Logo Wordmark**: `Londrina Solid` (atau `Lato` ExtraBold uppercase dengan letter-spacing rapat untuk teks `CHILL`).

| Gaya Teks | Ukuran Desktop | Ukuran Mobile | Weight | Line Height | Penggunaan |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Heading 1 | `48px` (`3rem`) | `24px` (`1.5rem`) | `700` | `1.15` | Judul Hero (`Duty After School`) |
| Heading 2 | `32px` (`2rem`) | `20px` (`1.25rem`) | `700` | `1.2` | Judul kartu Auth (`Masuk`, `Daftar`), judul section Beranda |
| Heading 3 | `24px` (`1.5rem`) | `18px` (`1.125rem`) | `700` | `1.25` | Sub-heading utama, judul modal/pratinjau |
| Heading 4 | `20px` (`1.25rem`) | `16px` (`1rem`) | `700` | `1.3` | Judul kartu besar |
| Heading 5 | `18px` (`1.125rem`) | `14px` (`0.875rem`) | `600` | `1.4` | Label form Auth, nama kartu landscape |
| Heading 6 | `16px` (`1rem`) | `14px` (`0.875rem`) | `700` | `1.4` | Judul kolom Footer (`Genre`, `Bantuan`) |
| Body Large | `18px` (`1.125rem`) | `12px` (`0.75rem`) | `500` | `1.45` | Sinopsis Hero, tautan Navbar |
| Body Medium | `16px` (`1rem`) | `12px` (`0.75rem`) | `400` / `500` | `1.45` | Input text, tombol utama, link Footer |
| Body Small | `14px` (`0.875rem`) | `12px` (`0.75rem`) | `400` / `600` | `1.4` | Teks bantuan form, rating, menu dropdown |
| Caption | `12px` (`0.75rem`) | `10px` (`0.625rem`) | `400` / `600` | `1.35` | Badge `Episode Baru`, `Top 10`, hak cipta |

## 3. Spesifikasi Komponen UI

### 3.1 Tombol (Buttons)
Semua tombol utama menggunakan bentuk kapsul (`border-radius: 24px` atau `9999px`) dengan transisi halus (`0.2s ease`).

- **Primary Button** (`Mulai`): Latar `#0F1E93` (atau `#192DB7`), teks `#FFFFFF`, padding `10px 26px` (Desktop) / `6px 14px` (Mobile), hover `#243FE0`.
- **Secondary Button** (`Selengkapnya`): Latar `#22282A`, teks `#FFFFFF`, ikon info `20px` di kiri, hover `#3D4142`.
- **Auth Submit Button** (`Masuk` / `Daftar`): Lebar `100%`, latar `#3D4142`, border `1px solid var(--border-outline)`, teks `#FFFFFF`, tinggi `48px` (Desktop) / `36px` (Mobile), hover `#4A4E50`.
- **Outlined / OAuth Button** (`Masuk dengan Google`): Lebar `100%`, latar transparan, border `1px solid var(--border-outline)`, ikon Google di kiri teks, hover `rgba(255, 255, 255, 0.08)`.
- **Circular Icon Button** (Volume Hero & Panah Carousel): `44px x 44px` (Desktop) / `28px x 28px` (Mobile), `border-radius: 50%`, border `1px solid var(--border-outline)`, latar `rgba(47, 51, 52, 0.85)`.

### 3.2 Input Form
- Tinggi `50px` (Desktop) / `36px` (Mobile), `border-radius: 24px`, latar transparan, border `1px solid var(--border-outline)`, padding horizontal `20px` (kanan `44px` jika ada ikon mata).
- Placeholder warna `#C1C2C4`; saat `:focus` border berubah menjadi `#E7E3FC` dengan `outline: none` dan *focus-visible ring* halus.

### 3.3 Badge & Chip
- **Episode Baru**: Posisi `top: 12px; left: 12px`, latar `#0F1E93`, teks `#FFFFFF`, `border-radius: 24px`, padding `4px 10px`, font `Caption` Bold.
- **Top 10**: Posisi `top: 0; right: 12px`, latar `#B71F1D`, teks `#FFFFFF` 2 baris (`Top` / `10`), `border-radius: 0 4px 0 4px`, padding `4px 6px`, teks rata tengah.
- **Age Rating (`18+`)**: Bentuk kapsul/lingkaran, border `1px solid #C1C2C4`, teks `#C1C2C4`, padding `6px 10px`.
- **Kontrol Dasar (Opsional/Utility dari Style Guide)**: Sediakan gaya dasar untuk `.chip`, `.checkbox`, `.radio`, dan `.switch` di `components.css` menggunakan warna Primary dan Greyscale agar sistem desain lengkap.

## 4. Spesifikasi Layout Responsif

### 4.1 Breakpoints

| Nama Breakpoint | Rentang Lebar | Karakteristik Utama |
| :--- | :--- | :--- |
| Mobile (Default / Base) | `< 768px` (referensi `360px`–`390px`) | 1 kolom, logo ikon-only di Navbar, carousel swipe horizontal, Footer accordion |
| Tablet | `768px` – `1023px` | Padding menengah (`40px`), kartu lebih lebar, Navbar penuh |
| Desktop | `>= 1024px` (referensi `1440px`) | Container maksimal `1440px`, padding horizontal `80px`, panah carousel aktif, Footer 3 kolom, hover preview kartu |

### 4.2 Layout Halaman Autentikasi (`login.html` & `register.html`)
- **Wrapper**: `min-height: 100vh`, `display: grid; place-items: center`, latar belakang foto bioskop (`background-size: cover; background-position: center`) dengan lapisan gelap `rgba(0, 0, 0, 0.45)`.
- **Card**:
  - Desktop: `width: 100%; max-width: 529px; padding: 40px; border-radius: 16px; background: var(--bg-auth-card); backdrop-filter: blur(4px);`.
  - Mobile: `width: calc(100% - 32px); max-width: 360px; padding: 24px; border-radius: 8px;`.
- **Spacing Internal**: Gap antar grup form `24px`–`32px` (Desktop) / `16px`–`20px` (Mobile); gap label ke input `6px`.

### 4.3 Layout Halaman Beranda (`index.html`)

#### Navbar
- Desktop: Tinggi `94px`, padding horizontal `80px`, gap antar link `80px`.
- Mobile: Tinggi `56px`, padding horizontal `20px`, gap antar link `12px`–`16px`, teks `CHILL` disembunyikan sehingga hanya ikon clapperboard yang tampil.
- Dropdown profil: Posisi `absolute` di kanan bawah avatar, lebar `156px`, latar `#181A1C`, `border-radius: 4px`, shadow `0 8px 24px rgba(0,0,0,0.6)`.

#### Hero Section
- Desktop: Tinggi `587px`, konten teks maksimal lebar `668px`, padding horizontal `80px`, padding bawah `80px`.
- Mobile: Tinggi `225px`–`260px`, padding horizontal `20px`, padding bawah `24px`, sinopsis dibatasi 2 baris (`-webkit-line-clamp: 2`).
- Overlay gradasi: `linear-gradient(180deg, rgba(24,26,28,0.15) 0%, rgba(24,26,28,0.55) 60%, #181A1C 100%)`.

#### Baris Katalog (Carousel Sections)
- Padding section: `40px 80px` (Desktop) / `20px 0 20px 20px` (Mobile, sehingga kartu terakhir terlihat mengintip di tepi kanan).
- Track horizontal: `display: flex; gap: 24px` (Desktop) / `gap: 16px` (Mobile), `overflow-x: auto; scroll-snap-type: x mandatory; scrollbar-width: none;`.
- **Kartu Landscape (Melanjutkan Tonton Film)**:
  - Desktop: `flex: 0 0 302px; aspect-ratio: 302 / 162; border-radius: 8px;`.
  - Mobile: `flex: 0 0 309px; aspect-ratio: 309 / 151; border-radius: 8px;`.
  - Overlay bawah: `linear-gradient(180deg, transparent 40%, rgba(0,0,0,0.85) 100%)`, judul di kiri bawah, rating bintang di kanan bawah.
- **Kartu Portrait (Top Rating, Trending, Rilis Baru)**:
  - Desktop: `flex: 0 0 234px; aspect-ratio: 234 / 365; border-radius: 8px;`.
  - Mobile: `flex: 0 0 95px`–`110px; aspect-ratio: 2 / 3; border-radius: 4px;`.
- **Efek Hover Kartu (Desktop `>= 1024px`)**:
  - Transisi `transform: scale(1.06)`, `z-index: 10`, `box-shadow: 0 16px 32px rgba(0, 0, 0, 0.75)`.
  - Panel informasi singkat muncul halus di bagian bawah kartu (tombol play bulat, tombol `+` daftar, badge usia, jumlah episode/durasi, dan tag genre).
- **Panah Carousel**: Tampil di Desktop di sisi kiri dan kanan container (`position: absolute; top: 50%; transform: translateY(-50%)`); disembunyikan di Mobile (`display: none`).

#### Footer
- Border atas: `1px solid var(--border-outline)`.
- Desktop: Padding `60px 80px`, `display: grid; grid-template-columns: 1.2fr 2.2fr 0.8fr; gap: 40px;`. Daftar Genre dibagi menjadi `grid-template-columns: repeat(4, minmax(max-content, 1fr))` dengan `row-gap: 12px; column-gap: 28px;`.
- Mobile: Padding `24px 20px`, 1 kolom vertikal. Bagian `Genre` dan `Bantuan` menggunakan elemen `<details>` dengan `<summary>` bergaya baris klik penuh dan ikon panah kanan yang berputar `90deg` saat `[open]`.
