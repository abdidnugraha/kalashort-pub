# 🚀 KalaShort: Smart URL Shortener & QR Generator

[![Version](https://img.shields.io/badge/version-1.2.0-blue.svg)](https://github.com/your-username/kalashort)
[![PHP](https://img.shields.io/badge/PHP-8.1+-777bb4.svg)](https://www.php.net/)
[![Framework](https://img.shields.io/badge/Framework-CodeIgniter_4-EF4444.svg)](https://codeigniter.com/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

**KalaShort** adalah platform manajemen tautan mandiri yang dirancang untuk instansi dan organisasi yang mengutamakan kedaulatan data. Dibangun dengan fokus pada kecepatan, keamanan, dan analitik yang mendalam tanpa ketergantungan pada pihak ketiga.

---

## ✨ Fitur Unggulan

- **🔗 Smart URL Shortening**: Perpendek tautan panjang dengan kode kustom yang mudah diingat.
- **🖼️ QR Code Generator with Branding**: Buat QR Code resolusi tinggi dengan logo instansi di tengahnya secara otomatis.
- **📊 Advanced Analytics**: Pantau jumlah klik, pemindaian QR, jenis perangkat (Mobile/Desktop), dan sumber trafik (Referrer).
- **📈 Professional Reporting**: Filter laporan berdasarkan rentang tanggal dan ekspor ke format Excel (.xlsx) atau CSV.
- **🛡️ Security Hardening**: Dilengkapi dengan proteksi *Anti-Redirection Loop* dan sistem *Cooldown* untuk mencegah lonjakan statistik palsu.
- **🎨 Glassmorphism UI**: Antarmuka admin yang modern, bersih, dan responsif dengan estetika desain premium.

---

## 🛠️ Teknologi & Stack

- **Backend**: PHP 8.1+ dengan CodeIgniter 4
- **Database**: MySQL / MariaDB
- **Frontend**: Bootstrap 5, Chart.js, Flatpickr
- **Libraries**: Endroid QR Code, PhpSpreadsheet
- **Styling**: Vanilla CSS (Modern Design System)

---

## 🚀 Instalasi Cepat

1. **Clone Repository**:
   ```bash
   git clone https://github.com/abdidnugraha/kalashort.git
   ```
2. **Install Dependencies**:
   ```bash
   composer install
   ```
3. **Konfigurasi Environment**:
   Salin `env` ke `.env` dan atur database serta `app.baseURL`.
4. **Migrasi Database**:
   ```bash
   php spark migrate
   ```
5. **Jalankan Aplikasi**:
   ```bash
   php spark serve
   ```
   Akses di `http://localhost:8080`.

---

## 📖 Dokumentasi Lengkap

Detail teknis mengenai sistem ini dapat ditemukan di folder `docs/`:

- [📄 System Documentation](docs/SystemDocumentation.md): Arsitektur dan Skema Database.
- [🔄 Workflow](docs/Workflow.md): Alur kerja pengalihan dan analitik.
- [🌟 Features List](docs/Features.md): Penjelasan detail setiap modul.
- [🔒 Security Protocol](docs/Security.md): Mekanisme perlindungan data.
- [🗺️ Development Roadmap](docs/Roadmap.md): Rencana pengembangan masa depan.

---

## 🤝 Kontribusi

KalaShort dikembangkan oleh **Kalakai Software**. Kami menerima kontribusi dalam bentuk *bug reporting*, *feature requests*, atau *pull requests*.

---

## 📄 Lisensi

Proyek ini dilisensikan di bawah lisensi **MIT**.

---
*Developed with ❤️ for Data Sovereignty.*
