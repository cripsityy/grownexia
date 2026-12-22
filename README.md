# GrowNexia

> Platform pengembangan individu karyawan (*Employee Individual Development Platform*) untuk membantu pemetaan kompetensi, aspirasi karier, dan aktivitas pengembangan.

GrowNexia membantu karyawan menentukan jabatan tujuan (*career aspiration*), mengetahui kesenjangan kompetensi (*competency gap*), menyusun target pengembangan, serta mencatat progres aktivitas. Atasan dapat memantau perkembangan bawahannya dan memberikan *performance review*.

## Fitur utama

- Autentikasi dan hak akses pengguna.
- Profil karyawan, jabatan, dan departemen.
- Pemilihan *career aspiration* atau jabatan tujuan.
- Perhitungan dan tampilan *competency gap* berdasarkan jabatan tujuan.
- Target pengembangan dan aktivitas dengan pendekatan 70:20:10.
- Rekomendasi **Formal Learning** dan **Social Learning** sesuai kompetensi target.
- Pencatatan progres, insight, serta unggah bukti kegiatan.
- Monitoring data bawahan dan *performance review* oleh atasan.
- Data dummy untuk demonstrasi aplikasi.

## Arsitektur data

Dalam rancangan produksi, GrowNexia bertindak sebagai aplikasi antarmuka yang membaca dan menulis data langsung ke database Human Capital (HC). Data utama meliputi data karyawan, jabatan, kompetensi, standar kompetensi, program pengembangan, progres, dan review.

Repository ini menggunakan database MySQL dummy untuk kebutuhan demonstrasi dan laporan kerja praktik. Database HC asli tidak disertakan karena bersifat internal.

## Teknologi

| Bagian | Teknologi |
| --- | --- |
| Backend | PHP 8.2+ dan Laravel 12 |
| Frontend | Blade, CSS, JavaScript, Alpine.js |
| Asset bundler | Vite |
| Database demo | MySQL / MariaDB |
| Pengelolaan database | phpMyAdmin (opsional) |

## Prasyarat

Pastikan perangkat telah memiliki:

- PHP 8.2 atau lebih baru
- Composer
- Node.js dan npm
- MySQL atau MariaDB

## Instalasi lokal

1. Clone repository.

   ```bash
   git clone https://github.com/cripsityy/grownexia.git
   cd grownexia
   ```

2. Instal dependensi backend dan frontend.

   ```bash
   composer install
   npm install
   ```

3. Salin file konfigurasi.

   ```bash
   copy .env.example .env
   ```

   Untuk macOS/Linux gunakan `cp .env.example .env`.

4. Buat database MySQL, misalnya `grownexia`, melalui phpMyAdmin atau terminal MySQL.

5. Ubah konfigurasi database pada file `.env`.

   ```env
   APP_NAME=GrowNexia
   APP_ENV=local
   APP_URL=http://127.0.0.1:8000

   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=grownexia
   DB_USERNAME=root
   DB_PASSWORD=
   ```

   Isi `DB_PASSWORD` dengan password MySQL lokal apabila MySQL kamu menggunakan password.

6. Buat application key, jalankan migrasi, dan masukkan data dummy.

   ```bash
   php artisan key:generate
   php artisan migrate:fresh --seed
   php artisan storage:link
   ```

7. Jalankan aplikasi.

   ```bash
   php artisan serve
   ```

8. Pada terminal lain, jalankan Vite.

   ```bash
   npm run dev
   ```

   Aplikasi dapat dibuka melalui `http://127.0.0.1:8000`.

## Akun demo

Setelah menjalankan seeder, akun berikut tersedia:

| Peran | Email | Password |
| --- | --- | --- |
| Karyawan | `aliyah@growpath.test` | `password` |
| HC / data demo | `hc@growpath.test` | `password` |

> Akun dan data ini hanya untuk demo. Jangan gunakan password tersebut pada lingkungan produksi.

## Struktur direktori

```text
app/                    # Controller dan model aplikasi
database/migrations/    # Struktur database
database/seeders/       # Data dummy
resources/views/        # Halaman Blade
resources/css/          # Styling aplikasi
routes/web.php          # Routing aplikasi
documentation/          # Diagram UML, flowchart, dan sequence diagram
deployment/             # Artefak deployment dan dump database demo
```

## Database dummy

Apabila ingin mengimpor data demo melalui phpMyAdmin, gunakan file berikut:

```text
deployment/grownexia-database.sql
```

Buat database `grownexia`, pilih menu **Import** di phpMyAdmin, lalu unggah file tersebut. Jangan mengimpor data internal atau kredensial dari database HC asli ke repository ini.

## Build production

Untuk menghasilkan asset frontend versi production:

```bash
npm run build
```

Sebelum deployment, pastikan nilai `APP_ENV`, `APP_DEBUG`, `APP_URL`, dan konfigurasi database pada `.env` sudah sesuai dengan server tujuan. Jangan pernah mengunggah file `.env` ke repository.

## Dokumentasi

Diagram pendukung tersedia pada folder [`documentation`](documentation), termasuk:

- Flowchart GrowNexia
- Use Case Diagram
- Sequence Diagram

## Lisensi

Proyek ini dibuat untuk kebutuhan kerja praktik dan demonstrasi akademik.
