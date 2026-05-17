# 🧪 Blackbox Testing Guide

Dokumen ini berisi panduan pengujian fungsional (Blackbox Testing) untuk memastikan seluruh fitur KalaShort berjalan sesuai spesifikasi dari sisi pengguna.

## 1. Modul Autentikasi
| Skenario | Langkah Pengujian | Hasil yang Diharapkan | Status |
|----------|-------------------|-----------------------|:------:|
| Login Valid | Masukkan username & password benar | Diarahkan ke Dashboard. | [✓] |
| Login Invalid | Masukkan password salah | Muncul pesan error "Invalid login", tetap di halaman login. | [✓] |
| Logout | Klik menu logout | Sesi berakhir, diarahkan kembali ke halaman login. | [✓] |
| Ganti Password | Ubah password di menu profil | Password terupdate, bisa login dengan password baru. | [✓] |

## 2. Manajemen Tautan (Shorten URL)
| Skenario | Langkah Pengujian | Hasil yang Diharapkan | Status |
|----------|-------------------|-----------------------|:------:|
| Create Auto | Input URL panjang, kosongkan custom code | Berhasil dibuat dengan kode acak. | [✓] |
| Create Custom | Input URL panjang + kode "promo-2024" | Berhasil dibuat dengan alamat `/promo-2024`. | [✓] |
| Duplikasi Kode | Input custom code yang sudah ada | Muncul validasi "Kode sudah digunakan". | [✓] |
| Edit URL | Ubah target URL panjang pada tautan lama | Pengunjung diarahkan ke target URL yang baru. | [✓] |
| Hapus Tautan | Klik hapus dan konfirmasi | Tautan hilang dari daftar, akses ke shortlink jadi 404. | [✓] |

## 3. Redirection & Analitik
| Skenario | Langkah Pengujian | Hasil yang Diharapkan | Status |
|----------|-------------------|-----------------------|:------:|
| Akses Publik | Buka shortlink di tab baru | Otomatis dialihkan ke URL tujuan asli. | [✓] |
| Anti-Loop | Buat tautan yang mengarah ke dirinya sendiri | Muncul halaman "⚠️ Redirection Loop Terdeteksi". | [✓] |
| Cooldown Klik | Klik link yang sama berkali-kali (< 5 detik) | Angka klik di dashboard hanya bertambah satu. | [✓] |
| Tracking Device | Akses via HP dan PC | Dashboard menunjukkan distribusi Mobile vs Desktop yang akurat. | [✓] |

## 4. Quick QR Generator
| Skenario | Langkah Pengujian | Hasil yang Diharapkan | Status |
|----------|-------------------|-----------------------|:------:|
| Generate Plain | Buat QR tanpa logo | Muncul gambar QR standar. | [✓] |
| Generate Branded | Buat QR dengan centang "Gunakan Logo" | Muncul gambar QR dengan logo instansi di tengah. | [✓] |
| Download QR | Klik tombol unduh | File PNG terunduh dengan resolusi tinggi. | [✓] |

## 5. Reporting & Export
| Skenario | Langkah Pengujian | Hasil yang Diharapkan | Status |
|----------|-------------------|-----------------------|:------:|
| Filter Tanggal | Pilih rentang tanggal tertentu | Grafik dan angka ringkasan berubah sesuai periode. | [✓] |
| Export Excel | Klik Export > Excel | File .xlsx terunduh, memiliki format rapi dan 2 sheet. | [✓] |
| Export CSV | Klik Export > CSV | File .csv terunduh dengan data log mentah lengkap. | [✓] |

## 6. Hak Akses (RBAC)
| Skenario | Langkah Pengujian | Hasil yang Diharapkan | Status |
|----------|-------------------|-----------------------|:------:|
| Akses Operator | Login sebagai akun role Operator | Tidak bisa melihat menu "Pengguna" dan "Settings". | [✓] |
| Isolasi Data | Operator A melihat daftar tautan | Tautan milik Operator B tidak muncul di daftar. | [✓] |
| Admin Access | Login sebagai akun role Admin | Bisa melihat dan mengelola tautan milik seluruh user. | [✓] |
