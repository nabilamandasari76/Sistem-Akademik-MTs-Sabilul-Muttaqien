Struktur Proyek Laravel

Sistem Akademik MTs Sabilul Muttaqien

Folder Structure

app/
├── Models/
│   ├── User.php
│   ├── Siswa.php
│   ├── Guru.php
│   ├── Kelas.php
│   ├── Mapel.php
│   ├── TahunAjaran.php
│   ├── Absensi.php
│   ├── Nilai.php
│   └── Pengumuman.php
│
├── Http/
│   ├── Controllers/
│   │   ├── DashboardController.php
│   │   ├── SiswaController.php
│   │   ├── GuruController.php
│   │   ├── KelasController.php
│   │   ├── MapelController.php
│   │   ├── AbsensiController.php
│   │   ├── NilaiController.php
│   │   ├── RaporController.php
│   │   ├── LaporanController.php
│   │   └── UserController.php
│   │
│   └── Middleware/
│       ├── AdminMiddleware.php
│       ├── GuruMiddleware.php
│       └── WaliKelasMiddleware.php

resources/
├── views/
│   ├── layouts/
│   ├── dashboard/
│   ├── siswa/
│   ├── guru/
│   ├── kelas/
│   ├── mapel/
│   ├── absensi/
│   ├── nilai/
│   ├── rapor/
│   └── laporan/

database/
├── migrations/
├── seeders/

routes/
└── web.php
