# Catatan Perubahan

[English](CHANGELOG.md) · **Bahasa Indonesia**

Riwayat perubahan per commit beserta daftar berkas yang berubah di repositori ini (terbaru di atas). Commit data otomatis per jam (`Update XE rates` oleh `github-actions[bot]`) tidak dicantumkan; commit itu hanya memperbarui `data/rates.json`.

Keterangan status: `A` Ditambahkan · `M` Diubah · `D` Dihapus · `R` Diganti nama

## Daftar Isi

- [2027-01-02: Sembunyikan scrollbar abu-abu](#2027-01-02-sembunyikan-scrollbar-abu-abu)
- [`7594348` (2027-01-01): Periksa situs sebelum diterbitkan](#7594348-2027-01-01-periksa-situs-sebelum-diterbitkan)
- [`f063b61` (2026-12-29): Perbarui grafik di tempat dan gambar ulang yang terpengaruh saja](#f063b61-2026-12-29-perbarui-grafik-di-tempat-dan-gambar-ulang-yang-terpengaruh-saja)
- [`05c9f8d` (2026-12-18): Muat pembaca Excel sesuai kebutuhan dan gunakan cache kurs](#05c9f8d-2026-12-18-muat-pembaca-excel-sesuai-kebutuhan-dan-gunakan-cache-kurs)
- [`f2020ee` (2026-12-16): Merapikan lokasi berkas](#f2020ee-2026-12-16-merapikan-lokasi-berkas)
- [`7f45961` (2026-12-14): Menambahkan Lisensi MIT](#7f45961-2026-12-14-menambahkan-lisensi-mit)
- [`cfe7673` (2026-12-12): Memisahkan kurs sementara dari tahun penuh](#cfe7673-2026-12-12-memisahkan-kurs-sementara-dari-tahun-penuh)
- [`0136d0c` · 2026-12-10 — Mengeluarkan commit data otomatis dari catatan perubahan](#0136d0c-2026-12-10-mengeluarkan-commit-data-otomatis-dari-catatan-perubahan)
- [`9495c39` · 2026-12-08 — Tanggal grafik terbaca di ponsel dan kursor koin](#9495c39-2026-12-08-tanggal-grafik-terbaca-di-ponsel-dan-kursor-koin)
- [`948350f` · 2026-12-07 — Menyeragamkan tombol tema bundar di kapsul kontrol dan memperluas catatan perubahan](#948350f-2026-12-07-menyeragamkan-tombol-tema-bundar-di-kapsul-kontrol-dan-memperluas-catatan-perubahan)
- [`1e93d16` · 2026-12-06 — Menambahkan catatan perubahan dwibahasa per commit dan menautkan dari README](#1e93d16-2026-12-06-menambahkan-catatan-perubahan-dwibahasa-per-commit-dan-menautkan-dari-readme)
- [`e4556a5` · 2026-11-30 — Membersihkan kode dashboard tak terpakai dan mendukung workbook Global Data](#e4556a5-2026-11-30-membersihkan-kode-dashboard-tak-terpakai-dan-mendukung-workbook-global-data)
- [`3169dc7` · 2026-11-26 — Menambahkan temuan utama dan panduan menjalankan di lokal pada README dwibahasa](#3169dc7-2026-11-26-menambahkan-temuan-utama-dan-panduan-menjalankan-di-lokal-pada-readme-dwibahasa)
- [`53390ed` · 2026-11-21 — Menambahkan README bahasa Indonesia dan tautan pengalih bahasa](#53390ed-2026-11-21-menambahkan-readme-bahasa-indonesia-dan-tautan-pengalih-bahasa)
- [`a6b51a9` · 2026-11-15 — Menambahkan panel pemilih mata uang khusus tampilan ponsel](#a6b51a9-2026-11-15-menambahkan-panel-pemilih-mata-uang-khusus-tampilan-ponsel)
- [`986d800` · 2026-11-15 — Memperbaiki perilaku panel kontrol](#986d800-2026-11-15-memperbaiki-perilaku-panel-kontrol)
- [`8361a5f` · 2026-11-15 — Memperbaiki kolom status dan menambahkan favicon situs](#8361a5f-2026-11-15-memperbaiki-kolom-status-dan-menambahkan-favicon-situs)
- [`66a4c4e` · 2026-11-15 — Memperbarui bilah kontrol dashboard](#66a4c4e-2026-11-15-memperbarui-bilah-kontrol-dashboard)
- [`bf813d2` · 2026-11-13 — Mendesain ulang dashboard, menamai Currency Wars, dan menambah otomatisasi data XE](#bf813d2-2026-11-13-mendesain-ulang-dashboard-menamai-currency-wars-dan-menambah-otomatisasi-data-xe)
- [`610c6bf` · 2026-11-07 — Merapikan catatan daftar berkas di README](#610c6bf-2026-11-07-merapikan-catatan-daftar-berkas-di-readme)
- [`9842208` · 2026-11-07 — Memperbarui redaksi keterangan workbook di README](#9842208-2026-11-07-memperbarui-redaksi-keterangan-workbook-di-readme)
- [`ac662d9` · 2026-11-07 — Memperbarui tautan dan format bagian struktur workbook di README](#ac662d9-2026-11-07-memperbarui-tautan-dan-format-bagian-struktur-workbook-di-readme)
- [`2c9cac8` · 2026-11-06 — Menghapus URL contoh dan memperbarui jalur workbook di README](#2c9cac8-2026-11-06-menghapus-url-contoh-dan-memperbarui-jalur-workbook-di-readme)
- [`6bdcfab` · 2026-11-06 — Mengunggah workbook cadangan, notebook penarik data XE, dan README terbaru](#6bdcfab-2026-11-06-mengunggah-workbook-cadangan-notebook-penarik-data-xe-dan-readme-terbaru)
- [`d4d159c` · 2026-11-06 — Menghapus berkas data.xlsx sebelumnya](#d4d159c-2026-11-06-menghapus-berkas-dataxlsx-sebelumnya)
- [`8415167` · 2026-11-06 — Menghapus README.md sebelumnya menjelang pembaruan](#8415167-2026-11-06-menghapus-readmemd-sebelumnya-menjelang-pembaruan)
- [`0fe6902` · 2026-11-06 — Menyesuaikan referensi berkas di README ke data.xlsx](#0fe6902-2026-11-06-menyesuaikan-referensi-berkas-di-readme-ke-dataxlsx)
- [`9482774` · 2026-11-06 — Mengunggah notebook peta kendali Colab dan README](#9482774-2026-11-06-mengunggah-notebook-peta-kendali-colab-dan-readme)
- [`acd0473` · 2026-11-06 — Menghapus sementara README.md](#acd0473-2026-11-06-menghapus-sementara-readmemd)
- [`c842964` · 2026-11-06 — Mengunggah dashboard awal, workbook data, dan README](#c842964-2026-11-06-mengunggah-dashboard-awal-workbook-data-dan-readme)
- [`7dfb676` · 2026-11-06 — Menghapus draf awal README.md](#7dfb676-2026-11-06-menghapus-draf-awal-readmemd)
- [`ec05432` · 2026-11-06 — Membuat README.md awal](#ec05432-2026-11-06-membuat-readmemd-awal)

## 2027-01-02: Sembunyikan scrollbar abu-abu

Scrollbar abu-abu di tepi kanan halaman sudah tidak tampil. Halaman tetap bisa digulir dengan roda mouse, sentuhan, dan keyboard.

### Ringkasan perubahan

- **Halaman dan panel (`index.html`):** scrollbar halaman dan semua panel yang bergulir naik turun disembunyikan.
- **Tabel lebar (`index.html`):** bagian yang bergulir ke samping tetap punya garis tipis tanpa panah, supaya pengguna mouse tahu masih ada isi lain.

### Berkas berubah (4)

- `M` `docs/CHANGELOG.id.md` — entri ini, dan hash entri sebelumnya
- `M` `docs/CHANGELOG.md` — entri ini, dan hash entri sebelumnya
- `M` `index.html` — menyembunyikan scrollbar
- `M` `offline.html` — menyembunyikan scrollbar

## `7594348` (2027-01-01): Periksa situs sebelum diterbitkan

GitHub kini membuka situs sebelum menerbitkannya. Bila ada yang rusak, langkah penerbitan tidak berjalan dan situs yang tayang tetap seperti semula.

### Ringkasan perubahan

- **Pemeriksaan situs (`tests/check_site.py`):** membuka halaman pada lebar desktop dan ponsel lalu mengeklik setiap tab. Pemeriksaan berhenti bila ada galat skrip, berkas hilang, tautan mati di dalam situs, halaman kosong, atau halaman yang bergeser ke samping.
- **Alur kerja (`.github/workflows/pages.yml`):** penerbitan menunggu pemeriksaan. Pull request diperiksa dan tidak diterbitkan.
- **Kurs baru (`.github/workflows/update-data.yml`):** pembaruan per jam memulai pemeriksaan dan deploy yang sama setelah menyimpan kurs baru.

### Berkas berubah (7)

- `A` `.github/workflows/pages.yml` — menjalankan pemeriksaan, lalu menerbitkan situs
- `M` `.github/workflows/update-data.yml` — memulai pemeriksaan dan deploy setelah kurs baru masuk
- `M` `README.md` — mencantumkan pemeriksaan situs
- `M` `docs/CHANGELOG.id.md` — entri ini, dan hash entri sebelumnya
- `M` `docs/CHANGELOG.md` — entri ini, dan hash entri sebelumnya
- `M` `docs/README.id.md` — mencantumkan pemeriksaan situs
- `A` `tests/check_site.py` — membuka halaman dan tab di Chrome lalu melaporkan yang rusak

---

## `f063b61` (2026-12-29): Perbarui grafik di tempat dan gambar ulang yang terpengaruh saja

Mengubah mata uang pembanding, periode, atau saringan mata uang menggambar ulang semua bagian dan membuat ulang kelima grafik.

### Ringkasan perubahan

- **Kontrol (`index.html`):** ketiga kontrol ini tidak lagi menyentuh mata uang utama dan control chart-nya. Saringan mata uang hanya menggambar ulang perbandingan dunia, dan tabel data kalau sedang memuat semua mata uang.
- **Grafik (`index.html`):** grafik yang sudah ada menerima data baru tanpa dihapus dan dibuat lagi, termasuk saat kurs live menggantikan salinan bawaan.

### Berkas berubah (4)

- `M` `index.html` — memisahkan penggambaran ulang dan memakai ulang grafik
- `M` `offline.html` — dibuat ulang dengan `scripts/embed_python.py`
- `M` `docs/CHANGELOG.id.md` — entri ini, dan hash entri sebelumnya
- `M` `docs/CHANGELOG.md` — entri ini dalam bahasa Inggris, dan hash entri sebelumnya

---

## `05c9f8d` (2026-12-18): Muat pembaca Excel sesuai kebutuhan dan gunakan cache kurs

Halaman web hanya memuat SheetJS saat impor. Salinan mandiri tetap menyertakan pembaca Excel.

### Ringkasan perubahan

- **`index.html`** Gunakan URL kurs tetap, jeda pembaruan pada tab tersembunyi, dan baca tanggal serial sebelum impor.

### Berkas berubah (8)

- `M` `README.md` — Jelaskan dukungan Excel pada versi web dan mandiri.
- `M` `docs/README.id.md` — Jelaskan dukungan Excel pada versi web dan mandiri.
- `M` `index.html` — Gunakan URL kurs tetap, jeda pembaruan pada tab tersembunyi, dan baca tanggal serial sebelum impor.
- `A` `offline.html` — Gabungkan pembaca Excel dengan halaman mandiri.
- `M` `scripts/embed_python.py` — Bangun kembali halaman mandiri setelah sinkronisasi Python.
- `A` `vendor/xlsx-0.18.5.min.js` — Pindahkan distribusi SheetJS yang sudah ada tanpa perubahan.
- `M` `docs/CHANGELOG.md` — Catat perubahan dan tautkan commit sebelumnya.
- `M` `docs/CHANGELOG.id.md` — Catat perubahan dan tautkan commit sebelumnya.

## `f2020ee` (2026-12-16): Merapikan lokasi berkas

Memindahkan dokumentasi ke `docs/`, berkas `data.xlsx` ke `data/`, ikon ke `assets/`, dan notebook Jupyter ke `notebooks/`, sekaligus memperbarui tautan ikon di `index.html`, petunjuk skrip, dan README.

<details><summary>Berkas berubah (14)</summary>

- `M` `README.md` — Memperbarui tautan relatif dan struktur repositori
- `R` `apple-touch-icon.png` -> `assets/apple-touch-icon.png` — Dipindahkan dari `apple-touch-icon.png` ke `assets/apple-touch-icon.png`
- `R` `favicon-32.png` -> `assets/favicon-32.png` — Dipindahkan dari `favicon-32.png` ke `assets/favicon-32.png`
- `R` `favicon.svg` -> `assets/favicon.svg` — Dipindahkan dari `favicon.svg` ke `assets/favicon.svg`
- `R` `data.xlsx` -> `data/data.xlsx` — Dipindahkan dari `data.xlsx` ke `data/data.xlsx`
- `R` `CHANGELOG.id.md` -> `docs/CHANGELOG.id.md` — Dipindahkan dari `CHANGELOG.id.md` ke `docs/CHANGELOG.id.md`
- `M` `docs/CHANGELOG.id.md` — Mengisi hash commit sebelumnya dan mencatat penataan lokasi berkas
- `R` `CHANGELOG.md` -> `docs/CHANGELOG.md` — Dipindahkan dari `CHANGELOG.md` ke `docs/CHANGELOG.md`
- `M` `docs/CHANGELOG.md` — Mengisi hash commit sebelumnya dan mencatat penataan lokasi berkas
- `R` `README.id.md` -> `docs/README.id.md` — Dipindahkan dari `README.id.md` ke `docs/README.id.md`
- `M` `index.html` — Memperbarui jalur aset/dokumen agar mengikuti lokasi baru
- `R` `currency_control_chart.ipynb` -> `notebooks/currency_control_chart.ipynb` — Dipindahkan dari `currency_control_chart.ipynb` ke `notebooks/currency_control_chart.ipynb`
- `R` `fetch_xe_data.ipynb` -> `notebooks/fetch_xe_data.ipynb` — Dipindahkan dari `fetch_xe_data.ipynb` ke `notebooks/fetch_xe_data.ipynb`
- `M` `scripts/update_data.py` — Menyesuaikan jalur pembacaan berkas terhadap lokasi baru

</details>

---

## `7f45961` (2026-12-14): Menambahkan Lisensi MIT

Menambahkan Lisensi MIT untuk kode, sehingga orang lain boleh memakainya ulang asalkan pemberitahuan hak cipta tetap disertakan. Kedua README kini punya bagian Lisensi, yang juga menyebutkan bahwa data, gambar, dan pustaka dari sumber lain tetap mengikuti ketentuan masing-masing.

### Berkas berubah (5)

- `A` `LICENSE` — Teks Lisensi MIT beserta pemegang hak cipta
- `M` `README.md` — Menambahkan bagian License dan mencantumkan `LICENSE` di struktur repositori
- `M` `README.id.md` — Perubahan yang sama dalam bahasa Indonesia
- `M` `CHANGELOG.md` — Mengisi hash commit sebelumnya dan menambahkan entri ini
- `M` `CHANGELOG.id.md` — Perubahan yang sama dalam bahasa Indonesia

---

## `cfe7673` (2026-12-12): Memisahkan kurs sementara dari tahun penuh

Kurs sementara masuk dalam batas kendali awal. Perbandingan tahunan mensyaratkan dua belas akhir bulan berbeda.

### Ringkasan perubahan

- **Metode (`index.html`)** Mengecualikan simpangan baku tidak valid dari peringkat, batas dan status normal.
- **Interpretasi (`README.id.md`)** Memberi tanggal pada perbandingan dengan dan tanpa kurs sementara.

### Berkas berubah (5)

- `M` `CHANGELOG.id.md` — Mencatat revisi ini dan menautkan commit sebelumnya.
- `M` `CHANGELOG.md` — Mencatat revisi ini dan menautkan commit sebelumnya.
- `M` `README.id.md` — Memberi tanggal pada perbandingan dengan dan tanpa kurs sementara.
- `M` `README.md` — Memberi tanggal pada perbandingan dengan dan tanpa kurs sementara.
- `M` `index.html` — Mengecualikan simpangan baku tidak valid dari peringkat, batas dan status normal.

## `0136d0c` (2026-12-10): Mengeluarkan commit data otomatis dari catatan perubahan

Menghapus semua entri `Update XE rates` buatan `github-actions[bot]` dari kedua catatan perubahan, sehingga riwayat hanya berisi perubahan nyata pada dashboard, skrip, dan dokumentasi. Pembuka catatan kini menyebutkan bahwa commit data ini tidak dicantumkan.

### Berkas berubah (2)

- `M` `CHANGELOG.md` — Menghapus entri data otomatis beserta tautan Contents-nya, mencatat aturan di pembuka, mengisi hash commit sebelumnya, menambahkan entri ini
- `M` `CHANGELOG.id.md` — Perubahan yang sama dalam bahasa Indonesia

---

## `9495c39` (2026-12-08): Tanggal grafik terbaca di ponsel dan kursor koin

Mencegah label tanggal grafik kendali saling bertabrakan di layar sempit dan menambahkan kursor koin.

### Ringkasan perubahan

- **Label sumbu x (`index.html`):** di lebar 390px label tercetak `Apr 2021Oct 2022Apr 2024`; Chart.js kini memberi jarak 18px dan menampilkan paling banyak empat label di bawah 560px.
- **Kursor kustom (`index.html`):** kursor SVG data-URI dengan varian hover untuk tautan dan tombol; kolom teks tetap memakai kursor teks dan layar sentuh tidak menampilkannya. Koin berwarna amber seperti titik terkendali dan menjadi merah di atas elemen yang bisa diklik seperti titik di luar kendali.

### Berkas berubah (3)

- `M` `CHANGELOG.md` — Mengisi hash commit sebelumnya dan menambahkan entri ini
- `M` `CHANGELOG.id.md` — Mengisi hash commit sebelumnya dan menambahkan entri ini (bahasa Indonesia)
- `M` `index.html` — Jarak label sumbu di layar sempit, kursor koin

---

## `948350f` (2026-12-07): Menyeragamkan tombol tema bundar di kapsul kontrol dan memperluas catatan perubahan

Mengganti tombol tema teks-dan-simbol dengan tombol bulan/matahari bundar beranimasi di dalam `.control-pill` buram, serta merombak kedua catatan perubahan lengkap dengan daftar isi klikabel dan rincian per commit.

### Ringkasan perubahan

- **Tombol tema bundar beranimasi (`index.html`):** Mengganti `#themeBtn` (`.ico`, `#themeIco`, `#themeTxt`) di `.top-end` dengan `.theme-btn` di dalam `.control-pill` (selaras dengan `ind-flood-vuln`), dilengkapi `.theme-icons` (`icon-moon`, `icon-sun`), `@keyframes theme-ripple`, gaya `html.dark`, serta aturan `prefers-reduced-motion`.
- **Penanganan tombol tema (`index.html`):** Memperbarui `setTheme()` dan listener klik `#themeBtn` agar menyinkronkan `aria-pressed`, `aria-label`, dan `.is-animating` tanpa label teks.
- **Perombakan catatan perubahan (`CHANGELOG.md`, `CHANGELOG.id.md`):** Melengkapi hash commit `1e93d16`, menambahkan daftar isi klikabel (`## Daftar Isi` / `## Contents`), ringkasan naratif, poin `Ringkasan perubahan` pada commit substantif, serta keterangan setiap berkas berubah.

### Berkas berubah (3)

- `M` `CHANGELOG.id.md` — Merombak catatan perubahan bahasa Indonesia dengan daftar isi, hash commit, dan keterangan berkas
- `M` `CHANGELOG.md` — Merombak catatan perubahan bahasa Inggris dengan daftar isi, hash commit, dan keterangan berkas
- `M` `index.html` — Mengganti #themeBtn teks+simbol dengan .theme-btn bulan/matahari bundar beranimasi di dalam .control-pill

## `1e93d16` (2026-12-06): Menambahkan catatan perubahan dwibahasa per commit dan menautkan dari README

Membuat catatan perubahan dwibahasa per commit yang mencakup seluruh 45 commit sebelumnya serta menautkannya pada tabel struktur repositori di kedua README.

### Ringkasan perubahan

- **Catatan perubahan dwibahasa (`CHANGELOG.md`, `CHANGELOG.id.md`):** Mencatat riwayat commit sejak `ec05432` hingga `e4556a5` beserta kode status dan daftar berkas.
- **Tautan README (`README.md`, `README.id.md`):** Menambahkan baris catatan perubahan pada tabel struktur repositori.

### Berkas berubah (4)

- `A` `CHANGELOG.id.md` — Menambahkan catatan perubahan bahasa Indonesia per commit
- `A` `CHANGELOG.md` — Menambahkan catatan perubahan bahasa Inggris per commit
- `M` `README.id.md` — Memperbarui dokumentasi README bahasa Indonesia
- `M` `README.md` — Menambahkan tautan catatan perubahan di README bahasa Inggris

## `e4556a5` (2026-11-30): Membersihkan kode dashboard tak terpakai dan mendukung workbook Global Data

Menghapus CSS bilah tempel tak terpakai dan fungsi JS mati di `index.html`, membersihkan status parser tak terpakai di `scripts/xe_scraper.py`, serta memperbarui `parseModel()` dan notebook Colab agar mendukung workbook satu lembar `Global Data` secara konsisten.

### Ringkasan perubahan

- **Pembersihan CSS/JS mati (`index.html`, `scripts/xe_scraper.py`):** Menghapus gaya `.toolbar.stuck`, `.cv.s`, `.chip.off`, pembantu `rp()` yang tak terpakai, serta pelacakan `_depth` di `_Page`.
- **Dukungan workbook Global Data (`index.html`, `currency_control_chart.ipynb`, `scripts/update_data.py`):** Memungkinkan `parseModel()` menurunkan seri IDR dan ASEAN10 langsung dari lembar `Global Data` (atau `Data Dunia`) saat lembar opsional tidak ada, serta memperbarui notebook Colab.

### Berkas berubah (4)

- `M` `currency_control_chart.ipynb` — Memperbarui notebook Colab agar mengutamakan lembar Global Data dengan cadangan Data Dunia
- `M` `index.html` — Memperbarui antarmuka, gaya, logika grafik, atau pembaca workbook dashboard
- `M` `scripts/update_data.py` — Merapikan penanganan workbook Global Data pada skrip pembaru
- `M` `scripts/xe_scraper.py` — Menghapus penghitung _depth tak terpakai dari parser HTML _Page

## `3169dc7` (2026-11-26): Menambahkan temuan utama dan panduan menjalankan di lokal pada README dwibahasa

Memperbarui `README.md` dan `README.id.md` untuk menonjolkan temuan utama peta kendali IDR di bagian atas serta mendokumentasikan server HTTP lokal dan perintah pengujian scraper.

### Ringkasan perubahan

- **Ringkasan temuan utama (`README.md`, `README.id.md`):** Mencantumkan rata-rata 67 bulan IDR (`21.296,51` per SDR), SD (`1.450,77`), batas kendali (`18.394,97` s.d. `24.198,05`), dan enam bulan berturut-turut di luar kendali pada 2026.
- **Panduan menjalankan di lokal (`README.md`, `README.id.md`):** Menambahkan perintah `python -m http.server 8000` dan langkah uji scraper.

### Berkas berubah (2)

- `M` `README.id.md` — Memperbarui dokumentasi README bahasa Indonesia
- `M` `README.md` — Memperbarui dokumentasi README bahasa Inggris

## `53390ed` (2026-11-21): Menambahkan README bahasa Indonesia dan tautan pengalih bahasa

Menambahkan terjemahan lengkap dokumentasi proyek berbahasa Indonesia (`README.id.md`) dan menautkan kedua README melalui pengalih bahasa di bagian atas.

### Ringkasan perubahan

- **Dokumentasi bahasa Indonesia (`README.id.md`):** Menerjemahkan bagian isi dashboard, cara membaca grafik, otomatisasi XE, panduan workbook Excel, dan struktur repositori.
- **Tautan alih bahasa (`README.md`):** Menambahkan pengalih `**English** · [Bahasa Indonesia](README.id.md)` di bagian atas.

### Berkas berubah (2)

- `A` `README.id.md` — Menambahkan terjemahan README bahasa Indonesia
- `M` `README.md` — Memperbarui dokumentasi README bahasa Inggris

## `a6b51a9` (2026-11-15): Menambahkan panel pemilih mata uang khusus tampilan ponsel

Menambahkan pemilih mata uang dan periode model bottom-sheet (`<dialog class="sheet">`) untuk layar kecil di `index.html`, dibuka dari tombol mengambang `.fab` lengkap dengan pencarian instan.

### Ringkasan perubahan

- **Modal pemilih ponsel (`index.html`):** Membangun dialog `#sheet` dengan tombol periode `#sheetPer`, kolom cari `#sheetQ`, dan daftar mata uang `#sheetList`.
- **Penanganan fokus (`index.html`):** Menggulir otomatis ke mata uang aktif saat dibuka dan mengembalikan fokus ke `#fab` saat ditutup.

### Berkas berubah (1)

- `M` `index.html` — Memperbarui antarmuka, gaya, logika grafik, atau pembaca workbook dashboard

## `986d800` (2026-11-15): Memperbaiki perilaku panel kontrol

Mengubah bilah kontrol menjadi kolom sisi kanan yang menempel pada layar lebar (`>= 1180px`) dan menambahkan tombol lompat status mengambang (`.fab`) saat bilah kontrol keluar layar di perangkat lebih sempit.

### Ringkasan perubahan

- **Bilah sisi layar lebar (`index.html`):** Menempatkan `#toolbar` di kolom 2 pada `min-width: 1180px` dengan tombol periode tersusun dan lencana status vertikal.
- **Tombol `.fab` responsif (`index.html`):** Mengganti `#tbSentinel` dengan `IntersectionObserver` pada `body.tb-away` untuk memunculkan `#fab` di bawah `1180px`.

### Berkas berubah (1)

- `M` `index.html` — Memperbarui antarmuka, gaya, logika grafik, atau pembaca workbook dashboard

## `8361a5f` (2026-11-15): Memperbaiki kolom status dan menambahkan favicon situs

Menata ulang `.toolbar` menjadi grid dua kolom yang memisahkan kontrol `.tb-ctl` dengan kolom status vertikal `.tb-status`, serta menambahkan favicon SVG, PNG 32px, dan ikon Apple touch.

### Ringkasan perubahan

- **Kolom status bilah kontrol (`index.html`):** Membungkus kontrol di `.tb-ctl` berdampingan dengan `.tb-status` yang otomatis tersusun horizontal di bawah `1000px`.
- **Ikon situs (`favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`, `index.html`):** Menambahkan ikon peta kendali dan menautkannya di `<head>`.

### Berkas berubah (4)

- `A` `apple-touch-icon.png` — Menambahkan ikon Apple touch PNG
- `A` `favicon-32.png` — Menambahkan ikon situs PNG 32x32
- `A` `favicon.svg` — Menambahkan ikon situs vektor SVG
- `M` `index.html` — Memperbarui antarmuka, gaya, logika grafik, atau pembaca workbook dashboard

## `66a4c4e` (2026-11-15): Memperbarui bilah kontrol dashboard

Menjadikan `#toolbar` menempel di bawah bilah atas dan menambahkan lencana status batas kendali langsung (`#tbStatus`) untuk kurs terbaru mata uang pilihan serta posisi skor-z terhadap dunia.

### Ringkasan perubahan

- **Bilah kontrol tempel & observer (`index.html`):** Menambahkan `#tbSentinel` dengan `IntersectionObserver` untuk mengaktifkan `.toolbar.stuck` saat digulir.
- **Lencana status langsung (`index.html`):** Menambahkan `renderStatus()` yang menampilkan status `Within limits`, `Above UCL`, atau `Below LCL` lengkap dengan animasi kilas saat berubah.

### Berkas berubah (1)

- `M` `index.html` — Memperbarui antarmuka, gaya, logika grafik, atau pembaca workbook dashboard

## `bf813d2` (2026-11-13): Mendesain ulang dashboard, menamai Currency Wars, dan menambah otomatisasi data XE

Menamai ulang proyek menjadi Currency Wars, mendesain ulang `index.html`, membangun scraper XE Python berbasis pustaka standar beserta alur GitHub Actions tiap jam untuk memperbarui `data/rates.json`, dan menambahkan uji unit.

### Ringkasan perubahan

- **Alur data XE otomatis (`scripts/xe_scraper.py`, `scripts/update_data.py`, `scripts/embed_python.py`, `.github/workflows/update-data.yml`, `data/rates.json`):** Membuat parser HTML berbasis pustaka standar, pembaru data akhir bulan dan harian ke JSON, penyalin kode ke halaman HTML, serta jadwal Actions tiap jam.
- **Pengujian & kebersihan repo (`tests/test_xe_scraper.py`, `.gitignore`):** Menambahkan uji unit parser tabel XE dan mengabaikan `__pycache__` / `*.pyc`.
- **Dashboard & dokumentasi (`index.html`, `README.md`):** Mendesain ulang dashboard satu berkas lengkap dengan indikator live XE dan tombol Pyodide, serta memperbarui `README.md` menjadi Currency Wars.

<details>
<summary>Berkas berubah (9)</summary>

- `A` `.github/workflows/update-data.yml` — Menambahkan workflow GitHub Actions per jam untuk memperbarui data/rates.json dari XE
- `A` `.gitignore` — Menambahkan pengecualian cache Python (__pycache__/, *.pyc)
- `M` `README.md` — Memperbarui dokumentasi README bahasa Inggris
- `A` `data/rates.json` — Menambahkan cuplikan JSON awal riwayat kurs bulanan dan harian terbaru terhadap SDR
- `M` `index.html` — Memperbarui antarmuka, gaya, logika grafik, atau pembaca workbook dashboard
- `A` `scripts/embed_python.py` — Menambahkan skrip penyalin scripts/xe_scraper.py ke dalam index.html
- `A` `scripts/update_data.py` — Menambahkan skrip pembaru untuk mengisi akhir bulan dan menambah kurs harian XE ke JSON
- `A` `scripts/xe_scraper.py` — Menambahkan pembaca tabel HTML XE berbasis pustaka standar Python
- `A` `tests/test_xe_scraper.py` — Menambahkan uji unit untuk parser tabel HTML XE

</details>

## `610c6bf` (2026-11-07): Merapikan catatan daftar berkas di README

Menghapus baris `.nojekyll` yang tidak diperlukan dan menyederhanakan keterangan `index.html` pada daftar berkas `README.md`.

### Berkas berubah (1)

- `M` `README.md` — Memperbarui dokumentasi README bahasa Inggris

## `9842208` (2026-11-07): Memperbarui redaksi keterangan workbook di README

Mengubah penyebutan `the paper` menjadi `the dashboard` pada baris keterangan workbook di `README.md`.

### Berkas berubah (1)

- `M` `README.md` — Memperbarui dokumentasi README bahasa Inggris

## `ac662d9` (2026-11-07): Memperbarui tautan dan format bagian struktur workbook di README

Memperbarui tautan GitHub Pages dan menghapus catatan publikasi/makalah yang berlebih di `README.md`.

### Berkas berubah (1)

- `M` `README.md` — Memperbarui dokumentasi README bahasa Inggris

## `2c9cac8` (2026-11-06): Menghapus URL contoh dan memperbarui jalur workbook di README

Menghapus baris URL contoh dan memperbarui rujukan jalur workbook dari `data/QC_FIX.xlsx` menjadi `data.xlsx` di `README.md`.

### Berkas berubah (1)

- `M` `README.md` — Memperbarui dokumentasi README bahasa Inggris

## `6bdcfab` (2026-11-06): Mengunggah workbook cadangan, notebook penarik data XE, dan README terbaru

Mengunggah workbook cadangan `data.xlsx` yang diperbarui, menambahkan `fetch_xe_data.ipynb` untuk mengunduh kurs bulanan XE terhadap XDR, serta memperbarui `README.md`.

### Ringkasan perubahan

- **Pengunduh data XE (`fetch_xe_data.ipynb`, `data.xlsx`):** Menambahkan notebook Colab penarik tabel akhir bulan XE dan mengunggah workbook `data.xlsx` hasil kompilasi.
- **Dokumentasi (`README.md`):** Mendokumentasikan `fetch_xe_data.ipynb` dan format lembar `Global Data`.

### Berkas berubah (3)

- `A` `README.md` — Mengunggah dokumentasi README berbahasa Inggris
- `A` `data.xlsx` — Mengunggah workbook Excel cadangan berisi kurs bulanan terhadap SDR
- `A` `fetch_xe_data.ipynb` — Menambahkan notebook Colab untuk mengunduh tabel kurs bulanan XE ke Excel

## `d4d159c` (2026-11-06): Menghapus berkas data.xlsx sebelumnya

Menghapus berkas `data.xlsx` versi sebelumnya menjelang pengunggahan versi baru pada `6bdcfab`.

### Berkas berubah (1)

- `D` `data.xlsx` — Menghapus workbook data.xlsx sebelumnya sebelum diganti

## `8415167` (2026-11-06): Menghapus README.md sebelumnya menjelang pembaruan

Menghapus `README.md` sebelumnya menjelang pengunggahan dokumentasi terbaru pada `6bdcfab`.

### Berkas berubah (1)

- `D` `README.md` — Menghapus berkas README.md sebelumnya menjelang unggah dokumentasi baru

## `0fe6902` (2026-11-06): Menyesuaikan referensi berkas di README ke data.xlsx

Memperbarui `README.md` agar merujuk ke `data.xlsx` dan menghapus entri `currency_control_chart.py` yang sudah tidak ada.

### Berkas berubah (1)

- `M` `README.md` — Memperbarui dokumentasi README bahasa Inggris

## `9482774` (2026-11-06): Mengunggah notebook peta kendali Colab dan README

Menambahkan `currency_control_chart.ipynb` yang mengulang perhitungan skor-z dan peta kendali x-bar di Python bersama `README.md` yang diperbarui.

### Ringkasan perubahan

- **Notebook analisis (`currency_control_chart.ipynb`):** Menambahkan sel Python langkah demi langkah untuk batas kendali, skor-z, dan perbandingan tahunan dua mata uang.
- **Dokumentasi (`README.md`):** Menambahkan panduan menjalankan di Google Colab.

### Berkas berubah (2)

- `A` `README.md` — Mengunggah dokumentasi README berbahasa Inggris
- `A` `currency_control_chart.ipynb` — Menambahkan notebook analisis Colab untuk skor-z dan peta kendali

## `acd0473` (2026-11-06): Menghapus sementara README.md

Menghapus `README.md` menjelang pengunggahan dokumentasi notebook terbaru pada `9482774`.

### Berkas berubah (1)

- `D` `README.md` — Menghapus berkas README.md sebelumnya menjelang unggah dokumentasi baru

## `c842964` (2026-11-06): Mengunggah dashboard awal, workbook data, dan README

Mengunggah dashboard web mandiri awal Currency Control Chart (`index.html`), workbook sumber Excel (`data.xlsx`), dan `README.md`.

### Ringkasan perubahan

- **Dashboard interaktif (`index.html`, `data.xlsx`):** Menerbitkan aplikasi browser satu berkas berisi Chart.js, SheetJS, fon Atkinson, serta salinan data bawaan.
- **Dokumentasi (`README.md`):** Mendokumentasikan bagian dashboard, cara membaca grafik, dan struktur workbook Excel.

### Berkas berubah (3)

- `A` `README.md` — Mengunggah dokumentasi README berbahasa Inggris
- `A` `data.xlsx` — Mengunggah workbook Excel cadangan berisi kurs bulanan terhadap SDR
- `A` `index.html` — Mengunggah dashboard HTML mandiri awal Currency Control Chart

## `7dfb676` (2026-11-06): Menghapus draf awal README.md

Menghapus draf pertama `README.md` sebelum mengunggah bundel dashboard awal pada `c842964`.

### Berkas berubah (1)

- `D` `README.md` — Menghapus berkas README.md sebelumnya menjelang unggah dokumentasi baru

## `ec05432` (2026-11-06): Membuat README.md awal

Membuat berkas `README.md` awal di repositori.

### Berkas berubah (1)

- `A` `README.md` — Mengunggah dokumentasi README berbahasa Inggris
