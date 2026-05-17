# 🗺️ Development Roadmap

Berikut adalah rencana pengembangan fitur KalaShort untuk versi mendatang.

## Fase 1: Optimasi & Ekosistem (Next Release)
- [ ] **API Access**: Membuka endpoint API agar bisa diintegrasikan dengan aplikasi lain (misal: bot Telegram atau sistem internal instansi).
- [ ] **Webhook**: Kirim notifikasi otomatis setiap kali ada klik pada tautan tertentu (via Slack/Discord).
- [ ] **Custom QR Style**: Fitur untuk mengubah warna QR Code dan bentuk titik (dots/corners) secara dinamis.

## Fase 2: Analitik Tingkat Lanjut
- [ ] **GeoIP Tracking**: Deteksi lokasi pengunjung (Provinsi/Kota) berdasarkan alamat IP menggunakan database MaxMind.
- [ ] **Retention Rate**: Analisis seberapa sering audiens yang sama kembali mengakses tautan yang sama.
- [ ] **A/B Testing Link**: Fitur untuk membagi trafik satu short-code ke dua atau lebih URL tujuan berbeda untuk menguji efektivitas konten.

## Fase 3: Skalabilitas & Keamanan
- [ ] **Rate Limiting**: Pembatasan jumlah pembuatan tautan per menit untuk mencegah penyalahgunaan.
- [ ] **Two-Factor Authentication (2FA)**: Penambahan keamanan login admin menggunakan aplikasi authenticator (Google/Microsoft).
- [ ] **S3 Integration**: Penyimpanan logo dan aset gambar di layanan cloud storage untuk performa yang lebih baik.

---
*Roadmap ini bersifat dinamis dan akan terus diperbarui sesuai kebutuhan pengguna.*
