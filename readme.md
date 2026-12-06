# Portfolio Muhammad Nur Faaiz

Website portofolio pribadi **Muhammad Nur Faaiz**, mahasiswa Teknik Informatika dan Full-Stack Developer. Halaman ini berupa satu file `index.html` yang dibuat hanya dengan HTML dan **Bootstrap 5.3**: tanpa CSS kustom, tanpa JavaScript kustom, dan tanpa proses build.

## Fitur

- Tata letak responsif untuk desktop, tablet, dan ponsel
- Navbar menempel di atas (sticky) dengan menu pill; berubah menjadi drawer geser di bawah breakpoint `lg`
- Menu aktif dan scroll halus saat halaman digulir (Bootstrap ScrollSpy)
- Bagian Hero dengan peran yang berganti ("Frontend Developer" / "Backend Developer")
- Bagian About dengan foto, bio singkat, kutipan, tombol CV, dan dua kartu statistik
- Tech Stack dengan tab: Frontend, Backend, Tools, Database
- Kartu proyek dengan tangkapan layar, deskripsi, badge teknologi, serta tombol Live Demo dan Source Code
- Bagian Contact dengan tautan ke LinkedIn, WhatsApp, Instagram, YouTube, GitHub, dan TikTok

## Dibangun dengan

| Pustaka                                                    | Versi  | Dimuat dari                           |
| ---------------------------------------------------------- | ------ | ------------------------------------- |
| [Bootstrap](https://getbootstrap.com/docs/5.3/) (CSS + JS) | 5.3.9  | CDN jsDelivr, dengan hash `integrity` |
| [Popper](https://popper.js.org/)                           | 2.11.8 | CDN jsDelivr                          |
| [Bootstrap Icons](https://icons.getbootstrap.com/)         | 1.13.1 | CDN jsDelivr                          |

Koneksi internet diperlukan untuk memuat file-file ini.

## Cara menjalankan

1. Unduh atau clone proyek ini.
2. Buka `index.html` di browser.

## Struktur proyek

```
.
├── index.html
├── README.md
└── images/
    ├── favicon/FotoDiri.jpg
    ├── FotoDiri/FotoDiri.jpg          (logo navbar dan foto About)
    ├── animation/Animation.gif        (ilustrasi Hero)
    ├── Projects/
    │   ├── SistemKampusPintar.png
    │   ├── WebPageTugasKuliahPribadi.png
    │   ├── SMAN3TsmTugasUTSPemrogramanWeb.png
    │   ├── StatistikaKelompok3.png
    │   └── LabFis.png
    └── TechStack/
        ├── Frontend/   html5, css3, tailwind, bootstrap, javascript, typescript, react, nextJs (.svg)
        ├── Backend/    nodejs, php, laravel, python, cpp (.svg)
        ├── Tools/      Git, GitHub, Vercel, VisualStudioCode, XAMPP (.svg)
        └── Database/   MySQL, Supabase, Firebase (.svg)
```

## Proyek unggulan

| Proyek                                 | Teknologi                                   | Demo langsung                                       |
| -------------------------------------- | ------------------------------------------- | --------------------------------------------------- |
| Sistem Kampus Pintar                   | Next JS, Tailwind CSS, TypeScript, Supabase | https://sistem-kampus-pintar.vercel.app             |
| WebPage Tugas Kuliah Pribadi           | Next JS, Tailwind CSS, TypeScript, Supabase | https://webpage-muhammadnurfaaiz.vercel.app         |
| SMAN 3 TSM / Tugas UTS Pemrograman Web | HTML5, CSS3, Tailwind CSS, JavaScript       | https://sman3tsm-muhammadnurfaaiz.vercel.app        |
| Statistika Kelompok 3 / Tugas UTS      | HTML5, CSS3, Vanilla JavaScript             | https://project-statistika-kelompok3.vercel.app     |
| Sistem Informasi Laboratorium Fisika   | Next JS, Tailwind CSS, TypeScript, Supabase | https://labfisek-kelompok3.vercel.app               |

## Bagian Bootstrap yang digunakan

| Bagian         | Komponen dan helper Bootstrap                    |
| -------------- | ------------------------------------------------ |
| Head dan skrip | Bootstrap CSS dan JS, Popper, Bootstrap Icons    |
| Navbar         | Navbar, Offcanvas, Navs (pills), Scrollspy       |
| Hero           | Grid, Typography, Carousel (fade), Buttons, Card |
| About          | Grid, Figures, Ratio, Card, Stretched link       |
| Skills         | Navs dan tabs (pills), Grid `row-cols`, Card     |
| Projects       | Card, Ratio, Badge, Buttons                      |
| Contact        | List group                                       |
| Footer         | Link utilities                                   |

Selebihnya (jarak, warna, flex, border, bayangan, ukuran) memakai class utility Bootstrap.

## Kustomisasi

- **Nama, bio, kutipan:** ubah bagian About (cari `Halo saya`).
- **Tombol CV:** ganti `https://drive.google.com/drive/folders/1mavWB_yex8qhARVLGQDHLQ4bPb6bJDD1?usp=sharing` pada tautan Download CV dengan tautan CV Anda.
- **Statistik:** angka pada dua kartu statistik di About ("5" dan "1 Year 2 Months") berupa teks biasa; ubah secara manual.
- **Peran yang berganti:** ubah elemen `carousel-item` di bagian Hero.
- **Menambah proyek:** salin satu kartu `col-12 col-md-6 col-lg-4` di dalam baris Projects, lalu ubah gambar, judul, deskripsi, badge, dan tautannya. Perbarui juga angka Total Projects.
- **Menambah skill:** salin satu kartu `col` di tab pane yang sesuai, lalu tambahkan ikonnya ke `images/TechStack/<Kategori>/`.
- **Tautan sosial:** ubah tautan `list-group-item` di bagian Contact.
- **Tahun footer:** ditulis sebagai teks biasa (`2026`).
- **Warna dan font:** halaman memakai tema bawaan Bootstrap. Mengubah warna utama memerlukan Sass atau stylesheet kustom, yang tidak disertakan dalam proyek ini.

## Kredit dan lisensi

Konten halaman, foto, dan tangkapan layar proyek adalah milik Muhammad Nur Faaiz. Bootstrap, Bootstrap Icons, dan Popper adalah pustaka open-source berlisensi MIT.