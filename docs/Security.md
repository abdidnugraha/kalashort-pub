# 🔒 Security Protocol

KalaShort mengimplementasikan beberapa lapisan keamanan untuk melindungi integritas data dan ketersediaan layanan.

## 1. Proteksi Redirection Loop
Untuk mencegah serangan yang mengakibatkan server melakukan permintaan tanpa henti ke dirinya sendiri:
- **Validation**: Sistem melakukan normalisasi URL (menghapus protokol dan trailing slash) serta melakukan *Cross-Check* apakah URL tujuan mengandung alamat domain aplikasi (`base_url`) sekaligus kode pendek yang sama.
- **Action**: Jika terdeteksi loop, sistem akan segera menghentikan pengalihan dan menampilkan **Halaman Peringatan Loop** yang aman untuk mencegah beban berlebih pada server dan browser.

## 2. De-duplikasi Statistik (Cooldown System)
Mencegah lonjakan angka klik palsu akibat *bot*, *browser pre-fetching*, atau klik ganda yang tidak sengaja:
- **Mechanism**: Setiap kali klik terdeteksi, sistem menyimpan IP pengunjung dan ID tautan di memori sementara/database.
- **Cooldown**: Klik dari IP yang sama pada tautan yang sama akan diabaikan jika dilakukan dalam rentang waktu kurang dari **5 detik**.

## 3. Autentikasi & RBAC
- **Secure Authentication**: Menggunakan password hashing standar industri (Bcrypt).
- **Role-based Access Control**: 
  - Admin memiliki akses ke seluruh data pengguna lain.
  - Operator dibatasi hanya pada data (URL & Logs) milik mereka sendiri melalui filter `WHERE created_by = user_id`.

## 4. Keamanan Database
- **CodeIgniter Query Builder**: Seluruh query menggunakan Query Builder yang secara otomatis menerapkan *Parameter Binding* untuk mencegah serangan **SQL Injection**.
- **Data Integrity**: Menggunakan migrasi database untuk menjaga konsistensi skema di seluruh lingkungan pengembangan.

## 5. Input Validation & CSRF
- Semua input dari pengguna divalidasi melalui library Validation CI4.
- Proteksi CSRF (Cross-Site Request Forgery) aktif secara global pada semua form pengiriman data (POST).
