# Design Document

## Website Sekolah Dasar

---

## Overview

Website Sekolah Dasar adalah website statis informasional yang dibangun menggunakan HTML dan CSS murni (tanpa framework atau library JavaScript eksternal yang berat). Website ini berfungsi sebagai platform informasi digital resmi sekolah yang dapat diakses oleh orang tua murid, calon wali murid, dan masyarakat umum.

Website terdiri dari enam halaman utama:
- **Halaman Utama** (`index.html`) — landing page dengan identitas sekolah dan preview konten
- **Profil Sekolah** (`profil.html`) — sejarah, visi-misi, struktur organisasi, akreditasi
- **Informasi Akademik** (`akademik.html`) — kurikulum, jadwal pelajaran, kalender, ekstrakurikuler
- **Berita & Pengumuman** (`berita.html`) — daftar dan detail berita/pengumuman
- **Galeri Kegiatan** (`galeri.html`) — grid foto dengan lightbox
- **Halaman Kontak** (`kontak.html`) — informasi kontak, peta, formulir pesan

### Pendekatan Teknis

Karena ini adalah website statis (HTML + CSS), konten akan di-*hardcode* langsung ke dalam file HTML. JavaScript minimal digunakan hanya untuk fitur interaktif yang tidak dapat dicapai dengan CSS saja:
- Tab/filter pada halaman Akademik dan Berita
- Lightbox pada Galeri
- Validasi formulir kontak sisi klien

Tidak ada backend, database, atau server-side rendering. Semua konten bersifat statis.

---

## Architecture

Website ini menggunakan arsitektur **Multi-Page Static Site** dengan struktur file flat:

```
Html-CSS/
├── index.html              # Halaman Utama
├── profil.html             # Profil Sekolah
├── akademik.html           # Informasi Akademik
├── berita.html             # Berita & Pengumuman
├── berita-detail.html      # Template Detail Berita (per artikel)
├── galeri.html             # Galeri Kegiatan
├── kontak.html             # Halaman Kontak
├── css/
│   ├── style.css           # Stylesheet global (layout, tipografi, warna)
│   ├── components.css      # Komponen reusable (nav, card, footer, dll.)
│   └── responsive.css      # Media queries untuk responsivitas
├── js/
│   ├── nav.js              # Toggle navigasi mobile
│   ├── tabs.js             # Logika tab/filter
│   ├── lightbox.js         # Lightbox galeri
│   └── form-validation.js  # Validasi formulir kontak
├── images/
│   ├── logo.png            # Logo sekolah
│   ├── hero/               # Gambar hero halaman utama
│   ├── galeri/             # Foto kegiatan per album
│   ├── staff/              # Foto kepala sekolah dan guru
│   └── placeholders/       # Gambar placeholder fallback
└── assets/
    └── icons/              # Ikon SVG atau font icon (opsional)
```

### Pola Arsitektur

```
┌─────────────────────────────────────────────┐
│              Browser (Client)               │
├─────────────────────────────────────────────┤
│  HTML Layer     │  CSS Layer  │  JS Layer   │
│  (Struktur &    │  (Tampilan  │  (Interaksi │
│   Konten)       │   & Layout) │   Minimal)  │
└─────────────────────────────────────────────┘
         │               │            │
         └───────────────┴────────────┘
                         │
              Static File Server / CDN
              (atau buka langsung di browser)
```

---

## Components and Interfaces

### 1. Komponen Global

#### Navigation Bar (`<nav>`)
- Logo sekolah + nama sekolah di sisi kiri
- Menu link: Beranda | Profil | Akademik | Berita | Galeri | Kontak
- Pada tampilan mobile (< 768px): hamburger menu yang bisa di-toggle
- Active state: link halaman aktif ditandai secara visual (warna/underline berbeda)
- Keyboard navigable: fokus Tab antar link, Enter untuk aktivasi

#### Footer (`<footer>`)
- Kolom kiri: Nama sekolah, alamat ringkas, nomor telepon
- Kolom tengah: Link navigasi cepat
- Kolom kanan: Jam operasional ringkas
- Teks hak cipta di bagian bawah

#### Card Berita
- Thumbnail gambar (rasio 16:9)
- Judul berita (maks 2 baris)
- Ringkasan teks (maks 100 kata)
- Tanggal publikasi + badge kategori (Berita / Pengumuman)
- Link "Baca Selengkapnya"

### 2. Halaman Utama (`index.html`)

```
┌──────────────────────────────────┐
│  NAVBAR                          │
├──────────────────────────────────┤
│  HERO SECTION                    │
│  Logo | Nama Sekolah | Tagline   │
│  [CTA Button → Kontak]           │
├──────────────────────────────────┤
│  RINGKASAN PROFIL (< 150 kata)   │
│  Visi | Misi (singkat)           │
├──────────────────────────────────┤
│  BERITA TERBARU (maks 3 kartu)   │
│  [Card 1] [Card 2] [Card 3]      │
│  atau "Belum ada berita..."      │
├──────────────────────────────────┤
│  FOOTER                          │
└──────────────────────────────────┘
```

### 3. Profil Sekolah (`profil.html`)

```
┌──────────────────────────────────┐
│  NAVBAR                          │
├──────────────────────────────────┤
│  SAMBUTAN KEPALA SEKOLAH         │
│  Foto (atau placeholder) | Nama  │
│  Pesan (< 200 kata)              │
├──────────────────────────────────┤
│  SEJARAH SEKOLAH (narasi)        │
├──────────────────────────────────┤
│  VISI | MISI | TUJUAN (3 bagian) │
├──────────────────────────────────┤
│  AKREDITASI (badge + tahun)      │
├──────────────────────────────────┤
│  STRUKTUR ORGANISASI             │
│  Kepala Sekolah → Wakasek → Guru │
├──────────────────────────────────┤
│  FASILITAS (daftar/ikon)         │
├──────────────────────────────────┤
│  FOOTER                          │
└──────────────────────────────────┘
```

### 4. Informasi Akademik (`akademik.html`)

```
┌──────────────────────────────────┐
│  NAVBAR                          │
├──────────────────────────────────┤
│  TABS: Kurikulum | Jadwal |      │
│        Kalender | Ekskul         │
├──────────────────────────────────┤
│  TAB KURIKULUM:                  │
│   Daftar mata pelajaran kls 1-6  │
│                                  │
│  TAB JADWAL:                     │
│   Dropdown pilih kelas →         │
│   Tabel jadwal mingguan          │
│                                  │
│  TAB KALENDER:                   │
│   Tabel/list kalender akademik   │
│   atau pesan "Sedang diperbarui" │
│                                  │
│  TAB EKSKUL:                     │
│   Kartu/daftar ekstrakurikuler   │
│   atau pesan "Sedang diperbarui" │
├──────────────────────────────────┤
│  FOOTER                          │
└──────────────────────────────────┘
```

### 5. Berita & Pengumuman (`berita.html`)

```
┌──────────────────────────────────┐
│  NAVBAR                          │
├──────────────────────────────────┤
│  FILTER: [Semua] [Berita]        │
│          [Pengumuman]            │
├──────────────────────────────────┤
│  DAFTAR BERITA (sorted terbaru)  │
│  [Card] [Card] [Card]            │
│  [Card] [Card] [Card]            │
│  atau "Belum ada berita..."      │
├──────────────────────────────────┤
│  FOOTER                          │
└──────────────────────────────────┘
```

#### Halaman Detail Berita (`berita-detail.html`)
- Judul artikel (`<h1>`)
- Meta: tanggal publikasi + penulis + kategori
- Gambar utama (opsional, dengan `alt`)
- Konten artikel lengkap
- Tombol "← Kembali ke Daftar Berita"

### 6. Galeri Kegiatan (`galeri.html`)

```
┌──────────────────────────────────┐
│  NAVBAR                          │
├──────────────────────────────────┤
│  FILTER ALBUM/KATEGORI           │
├──────────────────────────────────┤
│  GRID FOTO (min. 2 kolom)        │
│  [Foto][Foto][Foto][Foto]        │
│  [Foto][Foto][Foto][Foto]        │
│  Keterangan tiap foto (< 100 kr) │
├──────────────────────────────────┤
│  LIGHTBOX OVERLAY (saat klik)    │
│  [←Prev] [Foto Besar] [Next→]   │
│                     [✕ Tutup]    │
├──────────────────────────────────┤
│  FOOTER                          │
└──────────────────────────────────┘
```

### 7. Halaman Kontak (`kontak.html`)

```
┌──────────────────────────────────┐
│  NAVBAR                          │
├──────────────────────────────────┤
│  INFORMASI KONTAK                │
│  Alamat | Telepon | Email        │
│  Jam Operasional (tabel)         │
├──────────────────────────────────┤
│  PETA INTERAKTIF (iframe Google  │
│  Maps) atau fallback alamat teks │
├──────────────────────────────────┤
│  FORMULIR KONTAK                 │
│  Nama* | Email* | Telepon        │
│  Subjek* | Isi Pesan*            │
│  [Kirim Pesan]                   │
│  Pesan error / konfirmasi inline │
├──────────────────────────────────┤
│  FOOTER                          │
└──────────────────────────────────┘
```

---

## Data Models

Karena ini adalah website statis, tidak ada database. "Data" didefinisikan sebagai struktur konten HTML yang konsisten di setiap halaman.

### Model Konten Berita/Pengumuman

Setiap artikel berita direpresentasikan sebagai file HTML terpisah atau sebagai `<article>` element dengan atribut data:

```html
<article
  class="berita-card"
  data-kategori="berita"          <!-- "berita" | "pengumuman" -->
  data-tanggal="2025-01-15"       <!-- format ISO 8601 untuk sorting -->
>
  <img src="..." alt="[deskripsi gambar]" class="berita-thumbnail">
  <div class="berita-body">
    <span class="badge-kategori">Berita</span>
    <h2 class="berita-judul"><a href="berita-detail.html">Judul Berita</a></h2>
    <p class="berita-ringkasan">Ringkasan tidak lebih dari 100 kata...</p>
    <time class="berita-tanggal" datetime="2025-01-15">15 Januari 2025</time>
    <a href="berita-detail.html" class="btn-baca-lagi">Baca Selengkapnya</a>
  </div>
</article>
```

### Model Foto Galeri

```html
<figure
  class="galeri-item"
  data-album="hari-kemerdekaan"   <!-- kategori/album -->
>
  <img
    src="images/galeri/foto.jpg"
    alt="[deskripsi foto]"
    loading="lazy"
    data-full="images/galeri/foto-full.jpg"
  >
  <figcaption class="galeri-keterangan">
    Nama Kegiatan – DD Bulan YYYY  <!-- maks 100 karakter -->
  </figcaption>
</figure>
```

### Model Jadwal Pelajaran

```html
<table class="jadwal-tabel" data-kelas="1">
  <thead>
    <tr>
      <th scope="col">Hari</th>
      <th scope="col">Jam Mulai</th>
      <th scope="col">Jam Selesai</th>
      <th scope="col">Mata Pelajaran</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Senin</td>
      <td>07:00</td>
      <td>07:35</td>
      <td>Pendidikan Agama</td>
    </tr>
    <!-- ... -->
  </tbody>
</table>
```

### Model Struktur Organisasi

```html
<section class="struktur-org">
  <div class="org-node" data-jabatan="kepala-sekolah">
    <img src="images/staff/kepala.jpg" alt="Nama Kepala Sekolah">
    <h3>Nama Lengkap</h3>
    <p class="jabatan">Kepala Sekolah</p>
  </div>
  <!-- Wakil Kepala, Guru (repeating) -->
</section>
```

### Model Formulir Kontak (State Validasi)

Validasi dilakukan di sisi klien (JavaScript) sebelum submit:

| Field | Tipe | Wajib | Aturan Validasi |
|-------|------|-------|-----------------|
| `nama` | `text` | Ya | Tidak boleh kosong/hanya spasi |
| `email` | `email` | Ya | Format email valid (RFC 5321) |
| `telepon` | `tel` | Tidak | Opsional; jika diisi: hanya angka, +, spasi, - |
| `subjek` | `text` | Ya | Tidak boleh kosong |
| `pesan` | `textarea` | Ya | Tidak boleh kosong/hanya spasi |

### CSS Custom Properties (Design Tokens)

```css
:root {
  /* Warna Utama */
  --color-primary: #1a5f9e;       /* Biru sekolah */
  --color-primary-dark: #134a7c;
  --color-secondary: #f0a500;     /* Aksen kuning */
  --color-bg: #ffffff;
  --color-bg-alt: #f5f7fa;
  --color-text: #1a1a1a;          /* Rasio kontras ≥ 4.5:1 pada bg putih */
  --color-text-muted: #555555;    /* Rasio kontras ≥ 4.5:1 */
  --color-error: #c0392b;

  /* Tipografi */
  --font-family: 'Segoe UI', system-ui, sans-serif;
  --font-size-base: 1rem;         /* 16px */
  --line-height-base: 1.6;

  /* Spacing */
  --spacing-sm: 0.5rem;
  --spacing-md: 1rem;
  --spacing-lg: 2rem;
  --spacing-xl: 4rem;

  /* Border Radius */
  --radius-sm: 4px;
  --radius-md: 8px;

  /* Breakpoints */
  --bp-mobile: 768px;             /* < 768px: mobile */
  --bp-tablet: 1024px;            /* 768–1024px: tablet */
}
```

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Jumlah kartu berita di halaman utama sesuai ketersediaan konten

*For any* koleksi N artikel berita (N ≥ 0), halaman utama HARUS menampilkan tepat min(N, 3) kartu berita — tidak lebih dari 3, tidak kurang dari jumlah yang tersedia, dan tidak ada placeholder kosong jika N < 3.

**Validates: Requirements 1.3, 4.7**

---

### Property 2: Daftar berita selalu terurut dari terbaru ke terlama

*For any* array artikel berita dengan tanggal publikasi yang berbeda-beda, fungsi pengurutan HARUS menghasilkan array yang terurut secara descending berdasarkan tanggal — setiap artikel memiliki tanggal yang sama dengan atau lebih baru dari artikel berikutnya dalam urutan.

**Validates: Requirements 4.1**

---

### Property 3: Filter kategori hanya menampilkan konten yang sesuai

*For any* daftar artikel dengan campuran kategori "berita" dan "pengumuman", ketika filter kategori tertentu dipilih, semua elemen yang ditampilkan HARUS memiliki `data-kategori` yang sesuai dengan filter yang dipilih — tidak ada artikel dari kategori lain yang terlihat, dan hasil filter tetap terurut berdasarkan tanggal terbaru.

**Validates: Requirements 4.3, 4.4**

---

### Property 4: Ringkasan berita pada halaman daftar tidak melebihi 100 kata

*For any* artikel berita yang ditampilkan pada halaman daftar, jumlah kata dalam teks ringkasan yang dirender HARUS ≤ 100 kata.

**Validates: Requirements 4.5**

---

### Property 5: Halaman detail berita mengandung semua field wajib

*For any* artikel berita yang valid, halaman detail yang dirender HARUS mengandung: judul artikel, tanggal publikasi, nama penulis, kategori, dan isi artikel lengkap.

**Validates: Requirements 4.2**

---

### Property 6: Jadwal pelajaran per kelas mengandung semua kolom wajib

*For any* kelas yang dipilih dari kelas 1 hingga 6 yang datanya tersedia, tabel jadwal pelajaran yang ditampilkan HARUS mengandung minimal satu baris dengan empat kolom: nama hari, jam mulai, jam selesai, dan nama mata pelajaran — tidak ada kolom yang kosong pada baris yang tersedia.

**Validates: Requirements 3.3**

---

### Property 7: Lightbox membuka foto yang dipilih dan dapat ditutup

*For any* foto pada galeri yang diklik oleh pengguna, lightbox HARUS terbuka menampilkan foto tersebut dalam ukuran penuh tanpa berpindah halaman, dan lightbox tersebut HARUS menyediakan mekanisme penutupan (tombol atau klik area luar) yang mengembalikan tampilan ke grid galeri.

**Validates: Requirements 5.2, 5.7**

---

### Property 8: Keterangan foto galeri tidak melebihi 100 karakter

*For any* foto yang ditampilkan di galeri, panjang string keterangan (`<figcaption>`) yang dirender HARUS ≤ 100 karakter.

**Validates: Requirements 5.3**

---

### Property 9: Navigasi lightbox mematuhi batas album

*For any* album galeri dengan N foto (N ≥ 1), tombol navigasi "sebelumnya" saat menampilkan foto pada indeks 0 HARUS dalam keadaan dinonaktifkan (`disabled` atau tidak dapat diklik), dan tombol navigasi "berikutnya" saat menampilkan foto pada indeks N-1 HARUS dalam keadaan dinonaktifkan.

**Validates: Requirements 5.4**

---

### Property 10: Validasi formulir menolak field wajib yang kosong atau hanya whitespace

*For any* kombinasi nilai input formulir kontak di mana satu atau lebih field wajib (nama, email, atau isi pesan) berupa string kosong atau string yang hanya mengandung karakter whitespace, fungsi validasi HARUS mengembalikan objek error yang mengandung key untuk setiap field yang tidak valid, dan pengiriman formulir HARUS dicegah tanpa melakukan page reload.

**Validates: Requirements 6.5**

---

### Property 11: Validasi email menolak semua format yang tidak valid

*For any* string yang tidak memenuhi format email valid (tidak mengandung `@`, tidak memiliki bagian domain, mengandung spasi, dll.), fungsi `validateEmail()` HARUS mengembalikan hasil negatif (false atau objek error), dan HARUS menyertakan pesan error yang mengandung contoh format yang benar.

**Validates: Requirements 6.6**

---

### Property 12: Submit formulir valid menghasilkan pesan konfirmasi

*For any* kombinasi nilai input formulir yang memenuhi semua aturan validasi (nama non-empty, email valid, subjek non-empty, pesan non-empty), proses submit HARUS menghasilkan pesan konfirmasi yang terlihat oleh pengguna bahwa pesan telah berhasil dikirim.

**Validates: Requirements 6.4**

---

### Property 13: Setiap halaman memiliki elemen semantik dan navigasi yang konsisten

*For any* halaman website (index, profil, akademik, berita, galeri, kontak), dokumen HTML HARUS mengandung elemen-elemen semantik berikut: `<header>`, `<nav>`, `<main>`, `<footer>`, dan navigasi utama HARUS terlihat serta dapat diakses tanpa harus kembali ke halaman utama.

**Validates: Requirements 7.6, 7.7**

---

### Property 14: Semua gambar konten memiliki atribut `alt` yang tidak kosong

*For any* elemen `<img>` yang merepresentasikan konten informasional (bukan gambar dekoratif murni), atribut `alt` HARUS ada dalam markup dan nilainya tidak boleh berupa string kosong — nilai `alt` harus mendeskripsikan konten atau fungsi gambar tersebut.

**Validates: Requirements 7.2, 2.7**

---

### Property 15: Rasio kontras warna teks terhadap latar belakang memenuhi standar WCAG AA

*For any* pasangan warna teks dan warna latar belakang yang digunakan pada elemen teks di seluruh halaman website, rasio kontras yang dihitung menggunakan formula luminansi relatif WCAG HARUS ≥ 4.5:1.

**Validates: Requirements 7.3**

---

### Property 16: Semua elemen interaktif dapat difokus dan diaktifkan via keyboard

*For any* elemen interaktif di website (link `<a>`, tombol `<button>`, input `<input>`, `<select>`, `<textarea>`), elemen tersebut HARUS dapat menerima fokus keyboard melalui tombol Tab, memiliki indikator fokus visual yang terlihat, dan dapat diaktifkan menggunakan tombol Enter atau Space.

**Validates: Requirements 7.5**

---

## Error Handling

### Konten Tidak Tersedia (State Kosong)

Setiap bagian yang bergantung pada konten dinamis HARUS menangani kondisi data kosong:

| Kondisi | Halaman | Penanganan |
|---------|---------|------------|
| Tidak ada berita | Halaman Utama | Tampilkan `<p class="empty-state">Belum ada berita atau pengumuman terbaru.</p>` |
| Tidak ada berita | Modul Berita | Tampilkan pesan yang sama |
| Kalender belum tersedia | Akademik | Tampilkan pesan "Kalender akademik sedang diperbarui. Silakan kembali lagi nanti." |
| Jadwal kelas belum tersedia | Akademik | Tampilkan pesan "Jadwal untuk kelas ini belum tersedia." |
| Ekskul belum tersedia | Akademik | Tampilkan "Informasi ekstrakurikuler sedang diperbarui." |
| Album galeri kosong | Galeri | Tampilkan "Foto kegiatan akan segera ditambahkan." |
| Foto kepala sekolah tidak ada | Profil | Gunakan `<img src="images/placeholders/avatar.png" alt="[Nama Kepala Sekolah]">` |
| Peta gagal dimuat | Kontak | Tampilkan `<address>` dengan alamat lengkap sebagai fallback |

### Validasi Formulir Kontak

Error ditampilkan secara inline (tanpa page reload) menggunakan pola berikut:

```html
<div class="form-group">
  <label for="email">Alamat Email <span aria-hidden="true">*</span></label>
  <input
    type="email"
    id="email"
    name="email"
    aria-describedby="email-error"
    aria-invalid="true"
    required
  >
  <span id="email-error" class="form-error" role="alert">
    Format email tidak valid. Contoh format yang benar: nama@domain.com
  </span>
</div>
```

Atribut `aria-invalid` diset ke `"true"` saat ada error untuk aksesibilitas screen reader.

### Fallback Gambar

Semua elemen `<img>` yang merepresentasikan foto kegiatan atau staf HARUS memiliki placeholder SVG inline atau file gambar placeholder sebagai fallback jika sumber gambar gagal dimuat. Gunakan event `onerror` minimal:

```html
<img
  src="images/staff/kepala.jpg"
  alt="Nama Kepala Sekolah"
  onerror="this.src='images/placeholders/avatar.png'"
>
```

---

## Testing Strategy

Karena ini adalah website statis berbasis HTML/CSS dengan JavaScript minimal, strategi pengujian berfokus pada:

### 1. Unit Testing — Fungsi JavaScript

Gunakan framework **Jest** untuk menguji fungsi JavaScript yang dapat diisolasi:

- **`form-validation.js`**: Uji fungsi validasi dengan input konkret
  - Contoh: email kosong → error; email `"test@test.com"` → valid; email `"tidak-valid"` → error
  - Edge case: whitespace-only pada field nama/pesan
- **`tabs.js`**: Uji logika filter kategori
  - Contoh: filter "pengumuman" → hanya elemen dengan `data-kategori="pengumuman"` yang visible
- **`lightbox.js`**: Uji logika navigasi dan state batas
  - Edge case: album dengan 1 foto → kedua tombol nav dinonaktifkan

### 2. Property-Based Testing — Logika JavaScript

Gunakan **fast-check** (JavaScript PBT library) untuk menguji properti universal. Setiap test dikonfigurasi minimum 100 iterasi.

**Property 1 — Jumlah kartu berita:**
```
Untuk sembarang N artikel (N ≥ 0), renderBeritaUtama(articles) menampilkan
tepat min(N, 3) kartu tanpa placeholder kosong.
Tag: Feature: website-sekolah-dasar, Property 1: jumlah kartu berita sesuai ketersediaan
Minimum 100 iterasi
```

**Property 2 — Sorting berita descending:**
```
Untuk sembarang array artikel dengan tanggal acak, sortByDate(articles)
menghasilkan array di mana setiap artikel[i].date >= artikel[i+1].date.
Tag: Feature: website-sekolah-dasar, Property 2: daftar berita terurut terbaru ke terlama
Minimum 100 iterasi
```

**Property 3 — Filter kategori:**
```
Untuk sembarang array artikel dengan campuran kategori dan sembarang nilai
filter kategori, filterByKategori(articles, kategori) mengembalikan array
yang seluruh elemennya memiliki data.kategori === kategori.
Tag: Feature: website-sekolah-dasar, Property 3: filter hanya menampilkan konten sesuai kategori
Minimum 100 iterasi
```

**Property 4 — Ringkasan berita ≤ 100 kata:**
```
Untuk sembarang artikel, getWordCount(article.ringkasan) <= 100.
Tag: Feature: website-sekolah-dasar, Property 4: ringkasan berita tidak melebihi 100 kata
Minimum 100 iterasi
```

**Property 5 — Detail berita lengkap:**
```
Untuk sembarang artikel valid, renderDetailBerita(article) mengandung
field: judul, tanggal, penulis, kategori, isi.
Tag: Feature: website-sekolah-dasar, Property 5: detail berita mengandung semua field wajib
Minimum 100 iterasi
```

**Property 6 — Jadwal kelas lengkap:**
```
Untuk sembarang kelas (1–6) yang datanya tersedia, renderJadwal(kelas)
menghasilkan tabel dengan kolom: hari, jam mulai, jam selesai, mata pelajaran.
Tag: Feature: website-sekolah-dasar, Property 6: jadwal kelas mengandung semua kolom wajib
Minimum 100 iterasi
```

**Property 7 — Lightbox buka dan tutup:**
```
Untuk sembarang foto yang diklik, openLightbox(foto) menampilkan foto dalam
mode full-screen dan closeLightbox() mengembalikan ke grid.
Tag: Feature: website-sekolah-dasar, Property 7: lightbox membuka dan menutup foto
Minimum 100 iterasi
```

**Property 8 — Keterangan foto ≤ 100 karakter:**
```
Untuk sembarang foto di galeri, caption.length <= 100.
Tag: Feature: website-sekolah-dasar, Property 8: keterangan foto tidak melebihi 100 karakter
Minimum 100 iterasi
```

**Property 9 — Batas navigasi lightbox:**
```
Untuk sembarang album dengan N foto (N ≥ 1),
isPrevDisabled(album, 0) === true dan isNextDisabled(album, N-1) === true.
Tag: Feature: website-sekolah-dasar, Property 9: navigasi lightbox mematuhi batas album
Minimum 100 iterasi
```

**Property 10 — Validasi field wajib kosong:**
```
Untuk sembarang kombinasi input di mana nama/email/pesan kosong atau hanya
whitespace, validateForm(input) mengembalikan objek errors dengan key yang
bersesuaian dan pengiriman dicegah.
Tag: Feature: website-sekolah-dasar, Property 10: validasi menolak field wajib kosong
Minimum 100 iterasi
```

**Property 11 — Validasi format email:**
```
Untuk sembarang string yang bukan format email valid, validateEmail(str)
mengembalikan false dan menyertakan pesan dengan contoh format yang benar.
Tag: Feature: website-sekolah-dasar, Property 11: validasi email menolak format tidak valid
Minimum 100 iterasi
```

**Property 12 — Submit valid → konfirmasi:**
```
Untuk sembarang set input valid (nama non-empty, email valid, subjek non-empty,
pesan non-empty), handleSubmit(input) menghasilkan state konfirmasi = true.
Tag: Feature: website-sekolah-dasar, Property 12: submit valid menghasilkan konfirmasi
Minimum 100 iterasi
```

**Property 13 — Elemen semantik di semua halaman (HTML Linting):**
```
Untuk sembarang halaman HTML website, dokumen mengandung <header>, <nav>,
<main>, <footer> dan link navigasi ke semua halaman lain.
Tag: Feature: website-sekolah-dasar, Property 13: setiap halaman memiliki struktur semantik lengkap
```

**Property 14 — Alt non-empty pada gambar konten (HTML Linting):**
```
Untuk sembarang elemen <img> konten, atribut alt ada dan bukan string kosong.
Tag: Feature: website-sekolah-dasar, Property 14: semua gambar konten memiliki alt non-empty
```

**Property 15 — Rasio kontras warna ≥ 4.5:1:**
```
Untuk sembarang pasangan warna teks/background di stylesheet, kontrasRatio >= 4.5.
Tag: Feature: website-sekolah-dasar, Property 15: rasio kontras warna memenuhi WCAG AA
```

**Property 16 — Elemen interaktif dapat difokus via keyboard:**
```
Untuk sembarang elemen interaktif (<a>, <button>, <input>), elemen dapat
menerima fokus Tab dan memiliki indikator fokus visual yang terlihat.
Tag: Feature: website-sekolah-dasar, Property 16: semua elemen interaktif keyboard-navigable
```

### 3. Aksesibilitas Testing

- Gunakan **axe-core** atau **Pa11y** untuk audit otomatis WCAG 2.1 Level AA
- Verifikasi: rasio kontras warna, atribut `alt`, label formulir, landmark HTML semantik
- Manual testing: navigasi keyboard penuh di setiap halaman

### 4. Cross-Browser Testing

Uji tampilan di:
- Google Chrome (2 versi mayor terbaru)
- Mozilla Firefox (2 versi mayor terbaru)
- Microsoft Edge (2 versi mayor terbaru)

Verifikasi: navbar, konten utama, gambar, formulir, galeri lightbox tampil konsisten.

### 5. Responsive Testing

Uji breakpoint kritis:
- **Mobile**: 320px, 375px, 414px (< 768px)
- **Tablet**: 768px, 1024px
- **Desktop**: 1280px, 1440px

Pastikan tidak ada horizontal scroll pada lebar < 768px.

### 6. Performance Testing

- Verifikasi ukuran file gambar ≤ 500 KB per foto galeri
- Ukur Page Load Time menggunakan Chrome DevTools Lighthouse
- Target: LCP (Largest Contentful Paint) ≤ 5 detik pada koneksi 10 Mbps
- Aktifkan `loading="lazy"` pada semua gambar di bawah fold
