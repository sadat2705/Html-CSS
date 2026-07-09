# Requirements Document

## Introduction

Website Sekolah Dasar adalah platform informasi digital yang dirancang untuk memberikan akses mudah kepada orang tua murid, calon wali murid, dan masyarakat umum terhadap informasi resmi sekolah. Website ini mencakup halaman utama, profil sekolah, informasi akademik, berita dan pengumuman, galeri kegiatan, serta halaman kontak. Tujuan utamanya adalah membangun transparansi, meningkatkan komunikasi antara sekolah dan komunitas, serta mempermudah akses informasi secara mandiri.

---

## Glossary

- **Website**: Sistem halaman web yang dapat diakses melalui peramban internet.
- **Pengunjung**: Orang tua murid, calon wali murid, atau masyarakat umum yang mengakses website.
- **Admin**: Staf atau operator sekolah yang mengelola konten website.
- **Halaman_Utama**: Halaman pertama yang ditampilkan saat mengakses alamat website sekolah.
- **Profil_Sekolah**: Halaman yang memuat informasi identitas dan sejarah sekolah.
- **Informasi_Akademik**: Halaman yang memuat kurikulum, jadwal, dan kalender pendidikan.
- **Modul_Berita**: Bagian website yang menampilkan berita dan pengumuman terbaru sekolah.
- **Galeri**: Halaman yang menampilkan foto dan dokumentasi kegiatan sekolah.
- **Halaman_Kontak**: Halaman yang menyediakan informasi kontak dan formulir pesan.
- **Konten**: Teks, gambar, atau informasi yang ditampilkan pada halaman website.
- **Formulir_Kontak**: Komponen interaktif untuk Pengunjung mengirimkan pesan kepada sekolah.
- **CTA (Call-to-Action)**: Tombol atau tautan yang mendorong Pengunjung melakukan aksi tertentu.

---

## Requirements

### Requirement 1: Halaman Utama

**User Story:** Sebagai Pengunjung, saya ingin melihat halaman utama yang informatif dan menarik, sehingga saya dapat memahami identitas sekolah dan menemukan informasi penting dengan cepat.

#### Acceptance Criteria

1. THE Halaman_Utama SHALL menampilkan nama sekolah, logo, dan tagline resmi di bagian atas halaman.
2. THE Halaman_Utama SHALL menyediakan navigasi utama yang menghubungkan ke semua halaman: Profil Sekolah, Informasi Akademik, Berita & Pengumuman, Galeri, dan Kontak.
3. WHEN Pengunjung mengakses Halaman_Utama, THE Halaman_Utama SHALL menampilkan berita atau pengumuman terbaru dari Modul_Berita; jika tersedia kurang dari 3 item, maka hanya item yang tersedia yang ditampilkan.
4. THE Halaman_Utama SHALL menampilkan informasi ringkas tentang sekolah, termasuk visi dan misi dalam bentuk teks tidak lebih dari 150 kata.
5. THE Halaman_Utama SHALL menyediakan minimal satu CTA yang, ketika diklik atau diketuk oleh Pengunjung, mengarahkan Pengunjung ke Halaman_Kontak atau halaman pendaftaran.
6. WHEN Pengunjung mengakses Halaman_Utama menggunakan perangkat dengan lebar layar kurang dari 768 piksel, THE Halaman_Utama SHALL menyesuaikan tata letak agar tetap dapat dibaca tanpa gulir horizontal.
7. IF Modul_Berita tidak memiliki entri sama sekali, THEN THE Halaman_Utama SHALL menampilkan pesan "Belum ada berita atau pengumuman terbaru." pada bagian yang seharusnya menampilkan berita.

---

### Requirement 2: Profil Sekolah

**User Story:** Sebagai Pengunjung, saya ingin mengetahui informasi lengkap tentang profil sekolah, sehingga saya dapat memahami latar belakang, visi, misi, dan struktur organisasi sekolah.

#### Acceptance Criteria

1. THE Profil_Sekolah SHALL menampilkan sejarah pendirian sekolah dalam bentuk narasi teks.
2. THE Profil_Sekolah SHALL menampilkan visi, misi, dan tujuan sekolah secara terpisah dan jelas dalam tiga bagian berbeda.
3. THE Profil_Sekolah SHALL menampilkan struktur organisasi sekolah, termasuk nama dan jabatan kepala sekolah, wakil kepala sekolah, dan daftar guru.
4. THE Profil_Sekolah SHALL menampilkan data akreditasi sekolah beserta tahun akreditasi terakhir.
5. WHEN Pengunjung melihat Profil_Sekolah, THE Profil_Sekolah SHALL menampilkan foto kepala sekolah disertai nama lengkap dan pesan sambutan dalam teks tidak lebih dari 200 kata.
6. THE Profil_Sekolah SHALL menampilkan informasi fasilitas sekolah dalam bentuk daftar atau ikon deskriptif, dengan minimal nama fasilitas untuk setiap item.
7. IF foto kepala sekolah tidak tersedia, THEN THE Profil_Sekolah SHALL menampilkan gambar placeholder dengan atribut alt bertuliskan nama kepala sekolah.

---

### Requirement 3: Informasi Akademik

**User Story:** Sebagai orang tua murid, saya ingin mengakses informasi akademik sekolah, sehingga saya dapat memantau kurikulum, jadwal pelajaran, dan kalender kegiatan sekolah.

#### Acceptance Criteria

1. WHEN Pengunjung mengakses halaman Informasi_Akademik, THE Informasi_Akademik SHALL menampilkan struktur kurikulum yang berlaku, termasuk daftar mata pelajaran per kelas (kelas 1 hingga kelas 6).
2. WHEN Pengunjung mengakses halaman Informasi_Akademik, THE Informasi_Akademik SHALL menampilkan kalender akademik untuk tahun ajaran yang sedang berjalan, yang mencakup tanggal awal tahun ajaran, hari libur nasional, dan jadwal ujian.
3. WHEN Pengunjung memilih kelas tertentu, THE Informasi_Akademik SHALL menampilkan jadwal pelajaran mingguan untuk kelas tersebut, yang memuat nama hari (Senin–Sabtu), jam mulai, jam selesai, dan nama mata pelajaran untuk setiap sesi.
4. WHEN Pengunjung mengakses halaman Informasi_Akademik, THE Informasi_Akademik SHALL menampilkan informasi kegiatan ekstrakurikuler yang tersedia, termasuk nama kegiatan, jadwal, dan pembina.
5. IF data kalender akademik belum tersedia, THEN THE Informasi_Akademik SHALL menampilkan pesan yang memberitahu Pengunjung bahwa kalender sedang diperbarui dan meminta mereka kembali lagi nanti, sebagai pengganti konten kalender.
6. IF data jadwal pelajaran untuk kelas yang dipilih belum tersedia, THEN THE Informasi_Akademik SHALL menampilkan pesan yang memberitahu Pengunjung bahwa jadwal untuk kelas tersebut belum tersedia.
7. IF data kegiatan ekstrakurikuler belum tersedia, THEN THE Informasi_Akademik SHALL menampilkan pesan yang memberitahu Pengunjung bahwa informasi ekstrakurikuler sedang diperbarui.

---

### Requirement 4: Berita dan Pengumuman

**User Story:** Sebagai orang tua murid, saya ingin membaca berita dan pengumuman terbaru dari sekolah, sehingga saya dapat tetap mendapatkan informasi terkini tentang kegiatan dan kebijakan sekolah.

#### Acceptance Criteria

1. THE Modul_Berita SHALL menampilkan daftar berita dan pengumuman diurutkan berdasarkan tanggal publikasi dari yang terbaru ke yang terlama.
2. WHEN Pengunjung memilih salah satu berita, THE Modul_Berita SHALL menampilkan halaman detail berita yang memuat judul, tanggal publikasi, nama penulis, gambar (jika ada), dan isi berita lengkap.
3. THE Modul_Berita SHALL memisahkan konten berdasarkan dua kategori: "Berita" dan "Pengumuman", dengan filter yang dapat dipilih oleh Pengunjung; daftar yang ditampilkan diurutkan berdasarkan tanggal publikasi terbaru.
4. WHEN Pengunjung menggunakan fitur filter kategori, THE Modul_Berita SHALL menampilkan hanya entri yang sesuai dengan kategori yang dipilih dalam waktu kurang dari 1 detik.
5. THE Modul_Berita SHALL menampilkan ringkasan setiap berita tidak lebih dari 100 kata pada halaman daftar.
6. IF tidak ada berita atau pengumuman yang tersedia, THEN THE Modul_Berita SHALL menampilkan pesan "Belum ada berita atau pengumuman terbaru."
7. IF Modul_Berita memiliki kurang dari 3 entri yang tersedia, THEN THE Halaman_Utama SHALL menampilkan hanya entri yang tersedia tanpa placeholder kosong untuk slot yang belum terisi.

---

### Requirement 5: Galeri Kegiatan

**User Story:** Sebagai Pengunjung, saya ingin melihat dokumentasi kegiatan sekolah melalui galeri foto, sehingga saya dapat memperoleh gambaran nyata tentang aktivitas dan suasana sekolah.

#### Acceptance Criteria

1. THE Galeri SHALL menampilkan foto-foto kegiatan sekolah dalam tampilan grid dengan minimal 2 kolom, terorganisir berdasarkan album atau kategori kegiatan.
2. WHEN Pengunjung memilih sebuah foto pada Galeri, THE Galeri SHALL menampilkan foto tersebut dalam ukuran penuh melalui tampilan lightbox tanpa berpindah halaman.
3. THE Galeri SHALL menampilkan keterangan di bawah setiap foto dengan panjang tidak lebih dari 100 karakter, termasuk nama kegiatan dan tanggal pelaksanaan.
4. WHEN Pengunjung membuka foto dalam mode lightbox, THE Galeri SHALL menyediakan tombol navigasi untuk beralih ke foto sebelumnya dan foto berikutnya dalam album yang sama; pada foto pertama tombol "sebelumnya" dinonaktifkan, dan pada foto terakhir tombol "berikutnya" dinonaktifkan.
5. THE Galeri SHALL memuat setiap gambar dalam waktu tidak lebih dari 3 detik pada koneksi internet standar 10 Mbps, dengan ukuran file gambar tidak melebihi 500 KB.
6. IF album galeri belum memiliki foto, THEN THE Galeri SHALL menampilkan pesan "Foto kegiatan akan segera ditambahkan."
7. WHEN Pengunjung membuka foto dalam mode lightbox, THE Galeri SHALL menyediakan tombol atau area yang dapat diklik untuk menutup lightbox dan kembali ke tampilan grid.

---

### Requirement 6: Halaman Kontak

**User Story:** Sebagai Pengunjung, saya ingin menemukan informasi kontak sekolah dan dapat mengirimkan pesan, sehingga saya dapat berkomunikasi dengan pihak sekolah untuk keperluan informasi atau pertanyaan.

#### Acceptance Criteria

1. THE Halaman_Kontak SHALL menampilkan informasi kontak resmi sekolah, termasuk alamat lengkap, nomor telepon, dan alamat email.
2. THE Halaman_Kontak SHALL menyematkan peta interaktif yang menunjukkan lokasi sekolah berdasarkan koordinat geografis sekolah.
3. THE Halaman_Kontak SHALL menyediakan Formulir_Kontak yang memuat kolom: nama lengkap, alamat email, nomor telepon (opsional), subjek pesan, dan isi pesan.
4. WHEN Pengunjung mengirimkan Formulir_Kontak dengan semua kolom wajib terisi secara valid, THE Halaman_Kontak SHALL menampilkan pesan konfirmasi yang memberitahu Pengunjung bahwa pesan telah berhasil dikirim dan pihak sekolah akan menghubungi mereka.
5. IF Pengunjung mengirimkan Formulir_Kontak dengan kolom nama, email, atau isi pesan yang kosong, THEN THE Halaman_Kontak SHALL menampilkan pesan kesalahan spesifik di bawah setiap kolom yang belum diisi tanpa memuat ulang halaman.
6. IF Pengunjung mengisi kolom email pada Formulir_Kontak dengan format yang tidak valid, THEN THE Halaman_Kontak SHALL menampilkan pesan kesalahan format email di bawah kolom email, disertai contoh format yang benar.
7. THE Halaman_Kontak SHALL menampilkan jam operasional sekolah dalam format tabel yang mencantumkan hari dan jam layanan.
8. IF peta interaktif gagal dimuat, THEN THE Halaman_Kontak SHALL menampilkan alamat lengkap sekolah sebagai fallback teks yang dapat dibaca.

---

### Requirement 7: Aksesibilitas dan Performa Website

**User Story:** Sebagai Pengunjung dengan berbagai kondisi perangkat dan koneksi internet, saya ingin website dapat diakses dengan baik, sehingga saya mendapatkan pengalaman menggunakan website yang nyaman dan tidak terganggu.

#### Acceptance Criteria

1. THE Website SHALL menampilkan semua halaman dengan Page Load Time tidak lebih dari 5 detik pada koneksi internet dengan kecepatan 10 Mbps.
2. THE Website SHALL menyediakan atribut `alt` pada setiap elemen gambar; nilai atribut `alt` harus mendeskripsikan konten atau fungsi gambar, dan tidak boleh berupa string kosong kecuali gambar bersifat dekoratif.
3. THE Website SHALL menggunakan kontras warna antara teks dan latar belakang dengan rasio minimal 4.5:1 pada semua halaman sesuai standar WCAG 2.1 Level AA.
4. WHEN Pengunjung mengakses Website menggunakan peramban Google Chrome, Mozilla Firefox, atau Microsoft Edge pada dua versi mayor terbaru, THE Website SHALL menampilkan semua elemen navigasi, konten utama, gambar, dan formulir dengan tata letak yang konsisten di ketiga peramban tersebut.
5. THE Website SHALL menyediakan navigasi yang dapat dioperasikan sepenuhnya menggunakan keyboard; setiap elemen interaktif harus dapat difokuskan menggunakan tombol Tab dan diaktifkan menggunakan tombol Enter atau Space, disertai indikator fokus visual yang terlihat.
6. WHILE Pengunjung berpindah antar halaman, THE Website SHALL mempertahankan navigasi utama yang terlihat dan dapat diakses di semua halaman, sehingga Pengunjung dapat berpindah ke halaman mana pun tanpa harus kembali ke Halaman_Utama.
7. THE Website SHALL menggunakan elemen HTML semantik (seperti `<header>`, `<nav>`, `<main>`, `<footer>`, `<article>`, `<section>`) untuk membantu pembaca layar memahami struktur halaman.
