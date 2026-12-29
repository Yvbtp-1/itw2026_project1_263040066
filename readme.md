# Karsa. — Website Portofolio (Project 1 ITW 2026)

Website portofolio pribadi bertema editorial minimalis yang dibangun **100% menggunakan HTML5 dan CSS3 murni** tanpa JavaScript maupun framework CSS. Dibuat untuk memenuhi tugas **Project 1** mata kuliah **Internet dan Teknologi Web (ITW)** di Teknik Informatika Universitas Pasundan.

## Identitas Mahasiswa

| Keterangan      | Detail                                      |
| --------------- | ------------------------------------------- |
| **Nama**        | Fairuz Maulana Rizky                        |
| **NIM**         | 263040066                                   |
| **Program Studi** | Teknik Informatika                        |
| **Institusi**   | Universitas Pasundan (UNPAS), Bandung       |
| **Mata Kuliah** | Internet dan Teknologi Web (ITW) 2026       |

## Demo Website

Website ini dipublikasikan menggunakan GitHub Pages dan dapat diakses melalui tautan berikut:

👉 **[Buka Portofolio Karsa.](https://yvbtp-1.github.io/itw2026_project1_263040086/)**

## Fitur Utama

- **100% HTML & CSS Murni:** Seluruh interaksi berjalan tanpa JavaScript.
- **Sakelar Tema 3-Mode (CSS-only):** Mendukung mode **Sistem** (`prefers-color-scheme`), **Terang**, dan **Gelap** secara manual menggunakan input radio dan selektor `:has()`.
- **Navigasi Responsif:** Header *sticky* dengan efek *backdrop blur* serta menu *hamburger* khusus perangkat mobile menggunakan teknik *checkbox hack*.
- **Grafis 3D Orbit CSS:** Ilustrasi orbit 3 dimensi dengan 4 cincin rotasi multi-sumbu dan titik satelit menggunakan `transform-style: preserve-3d` dan `@keyframes`.
- **Tata Letak Responsif:** Menggunakan kombinasi CSS Grid dan Flexbox (termasuk susunan 3 + 2 rata tengah pada bagian Creation) yang beradaptasi untuk desktop, tablet, dan mobile.
- **Aksesibilitas & Semantik:** Menggunakan elemen HTML5 semantik (`header`, `nav`, `main`, `section`, `article`, `footer`), utilitas `.sr-only` untuk *screen reader*, indikator `:focus-visible`, serta dukungan `prefers-reduced-motion`.
- **Formulir Kontak Fungsional:** Terintegrasi dengan layanan FormSubmit (`method="POST"`) lengkap dengan proteksi anti-spam (`_honey`) dan umpan balik validasi otomatis via CSS.

## Struktur Halaman

1. **Hero (`#hero`):** Pengenalan singkat, tajuk utama, tombol CTA, dan animasi 3D CSS Orbit.
2. **01 / About (`#about`):** Bingkai profil, latar belakang pembelajaran, minat, serta tiga poin fokus utama.
3. **02 / Skill (`#skill`):** Enam kartu keahlian di bidang pengembangan web, basis data, dan produksi visual.
4. **03 / Creation (`#creation`):** Galeri 5 proyek website pilihan lengkap dengan pratinjau dan tautan langsung.
5. **04 / Contact (`#contact`):** Tautan email langsung dan formulir pengiriman pesan.

## Teknologi yang Digunakan

- **HTML5** (Struktur semantik & validasi formulir bawaan)
- **CSS3** (Custom Properties, Grid, Flexbox, 3D Transform, Media Queries, `:has()`)
- **Google Fonts** (`Anton` untuk tipografi judul editorial)
- **FormSubmit** (Pemrosesan formulir kontak tanpa backend)
- **Git & GitHub Pages** (Version control dan hosting)

## Struktur Folder

```text
itw2026_project1_263040086/
|-- index.html
|-- README.md
|-- css/
|   `-- style.css
`-- img/
    |-- foto-profil.webp
    |-- quote-filsuf.png
    |-- keranjang-sepatu.png
    |-- hindia-profile.png
    |-- image.png
    `-- ongoing.svg
```