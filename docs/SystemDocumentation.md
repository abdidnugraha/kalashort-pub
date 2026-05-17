# 🏗️ System Documentation

## 1. Architecture Overview
KalaShort menggunakan arsitektur **HMVC-ish** (Hierarchical Model-View-Controller) yang disediakan oleh CodeIgniter 4. Pemisahan logika bisnis dilakukan di Controller, akses data di Model, dan presentasi di View.

### Komponen Utama:
- **Redirection Engine**: Menangani pengalihan URL yang cepat dan pencatatan log.
- **Analytics Engine**: Melakukan agregasi data dari log mentah untuk ditampilkan di dashboard dan laporan.
- **QR Core**: Integrasi dengan library Endroid untuk pembuatan QR Code dinamis dengan logo.

## 2. Technology Stack
- **Framework**: CodeIgniter 4.5+
- **PHP Version**: 8.1 / 8.2 (Recommended)
- **Database**: MySQL 5.7+ / MariaDB 10.3+
- **Excel Export**: PhpOffice PhpSpreadsheet
- **QR Engine**: Endroid QR Code

## 3. Database Schema

### `urls` (Manajemen Tautan)
Menyimpan data tautan utama.
- `id`: Primary Key
- `long_url`: URL tujuan asli
- `short_code`: Kode unik (slug)
- `title`: Judul/deskripsi tautan
- `created_by`: Relasi ke `users.id`
- `created_at`, `updated_at`

### `url_logs` (Pencatatan Akses)
Menyimpan setiap interaksi/klik.
- `id`: Primary Key
- `url_id`: Foreign Key ke `urls.id`
- `click_time`: Timestamp akses
- `referrer`: Sumber trafik (URL asal)
- `user_agent`: Informasi browser/perangkat
- `ip_address`: Alamat IP pengunjung
- `is_qrcode`: Boolean (1 jika via QR, 0 jika via link)

### `users` (Manajemen Pengguna)
- `id`: Primary Key
- `username`, `password`, `full_name`
- `role`: 'admin' (akses penuh) atau 'operator' (hanya kelola tautan sendiri)

### `settings` (Konfigurasi Global)
- `key`: Nama pengaturan (app_name, app_logo, default_qr_logo)
- `value`: Nilai pengaturan

## 4. Directory Structure
- `app/Controllers`: Logika bisnis per modul.
- `app/Models`: Definisi entitas dan query database.
- `app/Views`: Template antarmuka (modern glassmorphism).
- `public/assets`: File publik (logo, gambar hero).
- `public/css/modern.css`: Core design system aplikasi.
