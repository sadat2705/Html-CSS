# Implementation Plan: Website Sekolah Dasar

## Overview

Implementasi website statis multi-halaman menggunakan HTML, CSS, dan JavaScript minimal. Setiap langkah membangun di atas langkah sebelumnya — dimulai dari fondasi struktur dan stylesheet global, lalu setiap halaman dibangun secara bertahap, diakhiri dengan JavaScript interaktif dan wiring akhir.

## Tasks

- [x] 1. Siapkan struktur proyek dan fondasi CSS global
  - Buat direktori: `css/`, `js/`, `images/hero/`, `images/galeri/`, `images/staff/`, `images/placeholders/`, `assets/icons/`
  - Buat `css/style.css` dengan CSS custom properties (design tokens: warna, tipografi, spacing, border-radius, breakpoints) sesuai design document
  - Buat `css/components.css` sebagai file kosong siap diisi komponen
  - Buat `css/responsive.css` sebagai file kosong siap diisi media queries
  - Buat `images/placeholders/avatar.png` (atau SVG inline placeholder)
  - _Requirements: 7.1, 7.3_

- [ ] 2. Buat komponen global: Navigation Bar dan Footer
  - [x] 2.1 Tulis markup HTML dan CSS untuk Navigation Bar
    - Buat template navbar di `css/components.css`: logo + nama sekolah di kiri, menu link (Beranda | Profil | Akademik | Berita | Galeri | Kontak) di kanan
    - Tambahkan `active` class styling untuk menandai halaman aktif secara visual
    - Tambahkan hamburger menu button (tersembunyi di desktop, terlihat di mobile < 768px) dengan atribut `aria-expanded`, `aria-controls`
    - Pastikan semua link dapat difokus via Tab dan diaktifkan via Enter
    - _Requirements: 1.2, 7.5, 7.6, 7.7_

  - [x] 2.2 Tulis markup HTML dan CSS untuk Footer
    - Tiga kolom: nama/alamat/telepon | navigasi cepat | jam operasional ringkas
    - Teks hak cipta di bawah
    - Tambahkan ke `css/components.css`
    - _Requirements: 7.6, 7.7_

  - [-] 2.3 Tulis CSS responsive untuk navbar dan footer
    - Tambahkan media queries di `css/responsive.css` untuk breakpoint < 768px (mobile) dan 768–1024px (tablet)
    - Navbar mobile: menu kolaps jadi hamburger; layout footer berubah menjadi satu kolom
    - _Requirements: 1.6, 7.1_

- [ ] 3. Buat `index.html` — Halaman Utama
  - [-] 3.1 Buat struktur HTML halaman utama
    - Buat `index.html` dengan elemen semantik: `<header>`, `<nav>`, `<main>`, `<footer>`
    - Sertakan: hero section (logo + nama sekolah + tagline), ringkasan profil (< 150 kata, visi & misi), section berita terbaru (maks 3 kartu), CTA button ke `kontak.html`
    - Buat markup artikel berita menggunakan model konten `<article class="berita-card" data-kategori="..." data-tanggal="...">` sesuai design
    - Tambahkan state kosong: `<p class="empty-state">Belum ada berita atau pengumuman terbaru.</p>` jika tidak ada berita
    - _Requirements: 1.1, 1.3, 1.4, 1.5, 1.7_

  - [~] 3.2 Tambahkan CSS untuk halaman utama
    - Style hero section, ringkasan profil, dan card berita di `css/components.css`
    - Pastikan layout responsif: card berita berubah dari 3 kolom (desktop) → 1 kolom (mobile)
    - _Requirements: 1.6_

  - [ ]* 3.3 Tulis property test untuk jumlah kartu berita (Property 1)
    - **Property 1: Jumlah kartu berita di halaman utama sesuai ketersediaan konten**
    - Untuk sembarang N artikel (N ≥ 0), `renderBeritaUtama(articles)` menampilkan tepat `min(N, 3)` kartu tanpa placeholder kosong
    - **Validates: Requirements 1.3, 4.7**

- [ ] 4. Buat `profil.html` — Profil Sekolah
  - [-] 4.1 Buat struktur HTML halaman profil
    - Buat `profil.html` dengan elemen semantik: `<header>`, `<nav>`, `<main>`, `<footer>`
    - Sertakan section: sambutan kepala sekolah (foto + nama + pesan < 200 kata), sejarah sekolah (narasi), visi/misi/tujuan (3 bagian terpisah), akreditasi (badge + tahun), struktur organisasi (`data-jabatan`), fasilitas (daftar/ikon)
    - Gunakan model `<div class="org-node" data-jabatan="...">` untuk struktur organisasi
    - Tambahkan `onerror="this.src='images/placeholders/avatar.png'"` pada `<img>` kepala sekolah
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7_

  - [~] 4.2 Tambahkan CSS untuk halaman profil
    - Style section sambutan, sejarah, visi-misi, akreditasi, struktur org, fasilitas
    - _Requirements: 2.1–2.7_

- [ ] 5. Buat `akademik.html` — Informasi Akademik
  - [-] 5.1 Buat struktur HTML halaman akademik dengan sistem tab
    - Buat `akademik.html` dengan elemen semantik: `<header>`, `<nav>`, `<main>`, `<footer>`
    - Buat 4 tab panels: Kurikulum, Jadwal, Kalender, Ekskul
    - Tab Kurikulum: daftar mata pelajaran kelas 1–6
    - Tab Jadwal: dropdown pilih kelas (1–6) + tabel jadwal mingguan menggunakan model `<table class="jadwal-tabel" data-kelas="N">` dengan kolom: Hari, Jam Mulai, Jam Selesai, Mata Pelajaran
    - Tab Kalender: tabel/list atau pesan "Kalender akademik sedang diperbarui..."
    - Tab Ekskul: kartu/daftar atau pesan "Informasi ekstrakurikuler sedang diperbarui."
    - Tambahkan state kosong per tab sesuai design error handling table
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7_

  - [~] 5.2 Tambahkan CSS untuk halaman akademik
    - Style tab navigation, jadwal tabel, kartu ekskul, empty state messages
    - _Requirements: 3.1–3.7_

  - [ ]* 5.3 Tulis property test untuk jadwal kelas (Property 6)
    - **Property 6: Jadwal pelajaran per kelas mengandung semua kolom wajib**
    - Untuk sembarang kelas (1–6) yang datanya tersedia, `renderJadwal(kelas)` menghasilkan tabel dengan 4 kolom: hari, jam mulai, jam selesai, mata pelajaran — tidak ada kolom kosong
    - **Validates: Requirements 3.3**

- [ ] 6. Buat `berita.html` dan `berita-detail.html` — Berita & Pengumuman
  - [ ] 6.1 Buat struktur HTML halaman daftar berita
    - Buat `berita.html` dengan elemen semantik: `<header>`, `<nav>`, `<main>`, `<footer>`
    - Tambahkan filter buttons: [Semua] [Berita] [Pengumuman]
    - Buat daftar artikel menggunakan model `<article class="berita-card" data-kategori="..." data-tanggal="...">` — thumbnail 16:9, judul (maks 2 baris), ringkasan (maks 100 kata), tanggal, badge kategori, link "Baca Selengkapnya"
    - Tambahkan empty state: `<p class="empty-state">Belum ada berita atau pengumuman terbaru.</p>`
    - _Requirements: 4.1, 4.3, 4.5, 4.6_

  - [~] 6.2 Buat struktur HTML halaman detail berita
    - Buat `berita-detail.html` dengan elemen semantik: `<header>`, `<nav>`, `<main>`, `<footer>`
    - Sertakan: judul (`<h1>`), meta (tanggal + penulis + kategori), gambar utama (dengan `alt`), konten lengkap, tombol "← Kembali ke Daftar Berita"
    - _Requirements: 4.2_

  - [~] 6.3 Tambahkan CSS untuk halaman berita
    - Style filter buttons, card berita, badge kategori, halaman detail
    - _Requirements: 4.1–4.6_

  - [ ]* 6.4 Tulis property test untuk sorting berita (Property 2)
    - **Property 2: Daftar berita selalu terurut dari terbaru ke terlama**
    - Untuk sembarang array artikel dengan tanggal acak, `sortByDate(articles)` menghasilkan array descending: setiap `article[i].date >= article[i+1].date`
    - **Validates: Requirements 4.1**

  - [ ]* 6.5 Tulis property test untuk filter kategori (Property 3)
    - **Property 3: Filter kategori hanya menampilkan konten yang sesuai**
    - Untuk sembarang array artikel dan nilai filter kategori, `filterByKategori(articles, kategori)` mengembalikan array yang seluruh elemennya memiliki `data.kategori === kategori`
    - **Validates: Requirements 4.3, 4.4**

  - [ ]* 6.6 Tulis property test untuk ringkasan berita (Property 4)
    - **Property 4: Ringkasan berita pada halaman daftar tidak melebihi 100 kata**
    - Untuk sembarang artikel, `getWordCount(article.ringkasan) <= 100`
    - **Validates: Requirements 4.5**

  - [ ]* 6.7 Tulis property test untuk detail berita (Property 5)
    - **Property 5: Halaman detail berita mengandung semua field wajib**
    - Untuk sembarang artikel valid, `renderDetailBerita(article)` mengandung: judul, tanggal, penulis, kategori, isi
    - **Validates: Requirements 4.2**

- [ ] 7. Buat `galeri.html` — Galeri Kegiatan
  - [~] 7.1 Buat struktur HTML halaman galeri
    - Buat `galeri.html` dengan elemen semantik: `<header>`, `<nav>`, `<main>`, `<footer>`
    - Tambahkan filter album/kategori
    - Buat grid foto minimal 2 kolom menggunakan model `<figure class="galeri-item" data-album="...">` dengan `<img loading="lazy" data-full="...">` dan `<figcaption>` (maks 100 karakter)
    - Tambahkan markup lightbox overlay: `[←Prev] [Foto Besar] [Next→] [✕ Tutup]`
    - Tambahkan empty state: "Foto kegiatan akan segera ditambahkan."
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.6, 5.7_

  - [~] 7.2 Tambahkan CSS untuk halaman galeri
    - Style grid foto (CSS Grid/Flexbox), lightbox overlay (fixed positioning, backdrop), tombol navigasi, figcaption
    - Pastikan grid responsif: 4 kolom (desktop) → 2 kolom (mobile)
    - _Requirements: 5.1, 5.5_

  - [ ]* 7.3 Tulis property test untuk keterangan foto galeri (Property 8)
    - **Property 8: Keterangan foto galeri tidak melebihi 100 karakter**
    - Untuk sembarang foto di galeri, `caption.length <= 100`
    - **Validates: Requirements 5.3**

  - [ ]* 7.4 Tulis property test untuk batas navigasi lightbox (Property 9)
    - **Property 9: Navigasi lightbox mematuhi batas album**
    - Untuk sembarang album dengan N foto (N ≥ 1): `isPrevDisabled(album, 0) === true` dan `isNextDisabled(album, N-1) === true`
    - **Validates: Requirements 5.4**

- [ ] 8. Buat `kontak.html` — Halaman Kontak
  - [~] 8.1 Buat struktur HTML halaman kontak
    - Buat `kontak.html` dengan elemen semantik: `<header>`, `<nav>`, `<main>`, `<footer>`
    - Sertakan: informasi kontak (alamat + telepon + email), tabel jam operasional, iframe Google Maps dengan `<address>` sebagai fallback, formulir kontak
    - Formulir: nama* + email* + telepon (opsional) + subjek* + pesan* (textarea)
    - Setiap field wajib diberi `aria-describedby` ke elemen error span, `aria-invalid`, `required`
    - Tambahkan `<span class="form-error" role="alert">` per field sesuai pola design
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5, 6.6, 6.7, 6.8_

  - [~] 8.2 Tambahkan CSS untuk halaman kontak
    - Style informasi kontak, tabel jam operasional, form group, form-error, pesan konfirmasi
    - _Requirements: 6.1–6.8_

- [~] 9. Checkpoint — Verifikasi semua halaman HTML
  - Pastikan semua 7 halaman (`index.html`, `profil.html`, `akademik.html`, `berita.html`, `berita-detail.html`, `galeri.html`, `kontak.html`) dapat dibuka di browser tanpa error
  - Verifikasi setiap halaman memiliki `<header>`, `<nav>`, `<main>`, `<footer>` dan link navigasi ke semua halaman
  - Tanyakan kepada user jika ada pertanyaan sebelum melanjutkan ke JavaScript

- [ ] 10. Implementasi JavaScript — `nav.js` (Hamburger Menu)
  - [~] 10.1 Tulis `js/nav.js` untuk toggle navigasi mobile
    - Toggle class `is-open` pada menu nav saat hamburger button diklik
    - Update `aria-expanded` pada button sesuai state
    - Tutup menu saat link diklik (mobile UX)
    - _Requirements: 7.5, 7.6_

- [ ] 11. Implementasi JavaScript — `tabs.js` (Tab Akademik & Filter Berita)
  - [~] 11.1 Tulis `js/tabs.js` untuk logika tab di halaman Akademik
    - Tampilkan panel tab yang aktif, sembunyikan yang lain menggunakan CSS class
    - Handle dropdown kelas: tampilkan `<table data-kelas="N">` yang sesuai, sembunyikan yang lain
    - Pastikan semua tab dapat diaktifkan via keyboard (Enter/Space)
    - _Requirements: 3.3, 7.5_

  - [~] 11.2 Tulis logika filter kategori untuk halaman Berita (tambahkan ke `tabs.js` atau file terpisah)
    - Saat filter dipilih, sembunyikan artikel yang `data-kategori`-nya tidak sesuai
    - Pastikan perubahan terjadi dalam < 1 detik (DOM-only, tanpa fetch)
    - _Requirements: 4.3, 4.4_

  - [ ]* 11.3 Tulis property test untuk filter kategori — logika JS (Property 3 lanjutan)
    - **Property 3: Filter kategori hanya menampilkan konten yang sesuai**
    - Uji fungsi filter JS secara terisolasi dengan fast-check
    - **Validates: Requirements 4.3, 4.4**

- [ ] 12. Implementasi JavaScript — `lightbox.js` (Galeri Lightbox)
  - [~] 12.1 Tulis `js/lightbox.js` untuk buka/tutup lightbox
    - Saat foto galeri diklik, set `data-full` sebagai `src` gambar di lightbox overlay, tampilkan overlay
    - Tombol tutup (✕) dan klik area luar menutup lightbox dan kembali ke grid
    - Track indeks foto aktif dalam album
    - Nonaktifkan tombol Prev pada indeks 0, tombol Next pada indeks N-1 (set `disabled`)
    - _Requirements: 5.2, 5.4, 5.7_

  - [ ]* 12.2 Tulis property test untuk lightbox buka dan tutup (Property 7)
    - **Property 7: Lightbox membuka foto yang dipilih dan dapat ditutup**
    - Untuk sembarang foto yang dipilih, `openLightbox(foto)` menampilkan foto; `closeLightbox()` mengembalikan ke grid
    - **Validates: Requirements 5.2, 5.7**

  - [ ]* 12.3 Tulis property test untuk batas navigasi lightbox (Property 9 — JS logic)
    - **Property 9: Navigasi lightbox mematuhi batas album**
    - Uji fungsi `isPrevDisabled` dan `isNextDisabled` secara terisolasi dengan fast-check
    - **Validates: Requirements 5.4**

- [ ] 13. Implementasi JavaScript — `form-validation.js` (Validasi Formulir Kontak)
  - [~] 13.1 Tulis `js/form-validation.js` dengan fungsi validasi
    - `validateEmail(str)`: kembalikan `false` jika string bukan format email valid; sertakan pesan error dengan contoh format
    - `validateForm(input)`: kembalikan objek `{ errors: { nama?, email?, subjek?, pesan? } }` jika field wajib kosong/whitespace-only
    - `handleSubmit(event)`: panggil `validateForm`, cegah submit jika ada error (tanpa page reload), set `aria-invalid="true"` dan tampilkan `<span class="form-error">` per field, tampilkan pesan konfirmasi jika semua valid
    - _Requirements: 6.4, 6.5, 6.6_

  - [ ]* 13.2 Tulis property test untuk validasi field wajib kosong (Property 10)
    - **Property 10: Validasi formulir menolak field wajib yang kosong atau hanya whitespace**
    - Untuk sembarang kombinasi input di mana nama/email/pesan kosong atau whitespace-only, `validateForm(input)` mengembalikan objek errors dengan key yang bersesuaian
    - **Validates: Requirements 6.5**

  - [ ]* 13.3 Tulis property test untuk validasi format email (Property 11)
    - **Property 11: Validasi email menolak semua format yang tidak valid**
    - Untuk sembarang string bukan email valid, `validateEmail(str)` mengembalikan `false` dan menyertakan pesan dengan contoh format
    - **Validates: Requirements 6.6**

  - [ ]* 13.4 Tulis property test untuk submit valid → konfirmasi (Property 12)
    - **Property 12: Submit formulir valid menghasilkan pesan konfirmasi**
    - Untuk sembarang set input valid (nama non-empty, email valid, subjek non-empty, pesan non-empty), `handleSubmit(input)` menghasilkan state konfirmasi = true
    - **Validates: Requirements 6.4**

- [~] 14. Checkpoint — Verifikasi fungsionalitas JavaScript
  - Jalankan semua property-based tests dan unit tests; pastikan semua lulus
  - Buka setiap halaman di browser, uji: hamburger menu, tab akademik, filter berita, lightbox galeri, validasi formulir kontak
  - Tanyakan kepada user jika ada pertanyaan sebelum lanjut ke finishing

- [ ] 15. Tambahkan CSS Responsive dan Aksesibilitas Final
  - [~] 15.1 Lengkapi `css/responsive.css` dengan semua media queries
    - Breakpoint mobile (< 768px): single-column layout, hidden desktop nav, hamburger visible
    - Breakpoint tablet (768–1024px): 2-column grids
    - Pastikan tidak ada horizontal scroll pada lebar < 768px
    - _Requirements: 1.6, 7.1_

  - [~] 15.2 Tambahkan CSS focus indicators untuk semua elemen interaktif
    - Pastikan `:focus-visible` outline terlihat pada semua `<a>`, `<button>`, `<input>`, `<select>`, `<textarea>`
    - _Requirements: 7.5_

  - [ ]* 15.3 Tulis property test untuk elemen semantik di semua halaman (Property 13)
    - **Property 13: Setiap halaman memiliki elemen semantik dan navigasi yang konsisten**
    - Untuk sembarang halaman HTML website, dokumen mengandung `<header>`, `<nav>`, `<main>`, `<footer>` dan link navigasi ke semua halaman lain
    - **Validates: Requirements 7.6, 7.7**

  - [ ]* 15.4 Tulis property test untuk atribut alt gambar (Property 14)
    - **Property 14: Semua gambar konten memiliki atribut `alt` yang tidak kosong**
    - Untuk sembarang elemen `<img>` konten, atribut `alt` ada dan bukan string kosong
    - **Validates: Requirements 7.2, 2.7**

  - [ ]* 15.5 Tulis property test untuk rasio kontras warna (Property 15)
    - **Property 15: Rasio kontras warna teks terhadap latar belakang memenuhi standar WCAG AA**
    - Untuk sembarang pasangan warna teks/background di stylesheet, `contrasRatio >= 4.5`
    - **Validates: Requirements 7.3**

  - [ ]* 15.6 Tulis property test untuk elemen interaktif keyboard-navigable (Property 16)
    - **Property 16: Semua elemen interaktif dapat difokus dan diaktifkan via keyboard**
    - Untuk sembarang elemen interaktif, elemen dapat menerima fokus Tab dan memiliki indikator fokus visual
    - **Validates: Requirements 7.5**

- [~] 16. Tambahkan `loading="lazy"` dan optimasi gambar
  - Pastikan semua `<img>` di bawah fold memiliki `loading="lazy"`
  - Verifikasi semua elemen `<img>` konten memiliki atribut `alt` non-empty
  - Pastikan semua `<img>` staf/galeri memiliki `onerror` fallback ke placeholder
  - _Requirements: 5.5, 7.1, 7.2_

- [~] 17. Final Checkpoint — Wiring dan verifikasi menyeluruh
  - Pastikan semua file JS di-link ke semua halaman yang membutuhkan (`<script src="js/...">`)
  - Verifikasi navigasi antar halaman berfungsi di semua 7 halaman (active state sesuai halaman aktif)
  - Pastikan semua property-based tests dan unit tests lulus
  - Tanyakan kepada user jika ada pertanyaan sebelum dianggap selesai

## Notes

- Task yang ditandai `*` bersifat opsional dan dapat dilewati untuk pengerjaan MVP yang lebih cepat
- Property-based tests menggunakan **fast-check** (JavaScript PBT library), unit tests menggunakan **Jest**
- Setiap task mereferensikan requirements spesifik untuk keterlacakan
- Tidak ada backend, database, atau server-side rendering — semua konten di-hardcode di HTML
- Checkpoint memastikan validasi bertahap sebelum melanjutkan ke fase berikutnya

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1"] },
    { "id": 1, "tasks": ["2.1", "2.2"] },
    { "id": 2, "tasks": ["2.3", "3.1", "4.1", "5.1", "6.1", "6.2", "7.1", "8.1"] },
    { "id": 3, "tasks": ["3.2", "4.2", "5.2", "6.3", "7.2", "8.2"] },
    { "id": 4, "tasks": ["3.3", "5.3", "6.4", "6.5", "6.6", "6.7", "7.3", "7.4"] },
    { "id": 5, "tasks": ["10.1", "11.1", "11.2", "12.1", "13.1"] },
    { "id": 6, "tasks": ["11.3", "12.2", "12.3", "13.2", "13.3", "13.4", "15.1", "15.2"] },
    { "id": 7, "tasks": ["15.3", "15.4", "15.5", "15.6", "16.1"] }
  ]
}
```
