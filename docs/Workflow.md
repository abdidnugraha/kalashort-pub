# 🔄 Application Workflow

## 1. Alur Redirection (Pengalihan URL)
Proses ini terjadi saat pengunjung mengakses `domain.com/[short_code]`.

1. **Routing**: `Routes.php` menangkap parameter `(:any)` dan mengarahkannya ke `RedirectController::index`.
2. **Validasi Anti-Loop**: Sistem memeriksa apakah `short_code` valid dan memastikan URL tujuan tidak mengarah kembali ke domain yang sama (mencegah loop tak terbatas).
3. **Pencatatan Log (De-duplikasi)**:
   - Sistem mengambil IP dan User Agent pengunjung.
   - **Cooldown 5 Detik**: Jika IP yang sama mengakses tautan yang sama dalam waktu kurang dari 5 detik, klik tidak dihitung (mencegah lonjakan akibat bot/pre-fetching browser).
4. **Eksekusi**: Pengunjung diarahkan ke `long_url` menggunakan header `302 Found`.

## 2. Alur Pembuatan QR Code (Branded QR)
1. **Input**: User memasukkan URL atau memilih dari daftar tautan.
2. **Logo Processing**:
   - Sistem mengambil logo default dari `Settings`.
   - Jika ada logo, sistem memposisikannya tepat di tengah QR Code.
3. **Rendering**: Library Endroid menghasilkan gambar QR dalam format PNG resolusi tinggi.
4. **Output**: Gambar ditampilkan di modal atau bisa langsung dicetak/unduh.

## 3. Alur Analitik & Laporan
1. **Data Collection**: `url_logs` mengumpulkan data mentah setiap kali ada kunjungan valid.
2. **Aggregation**: `DashboardController` dan `ReportController` melakukan query `GROUP BY` dan `COUNT` untuk menghasilkan metrik:
   - Total Klik per Tautan.
   - Distribusi Perangkat (Parsing string User-Agent).
   - Top Referrer.
3. **Visualization**: Data dikirim ke View dalam format JSON untuk dirender oleh **Chart.js** menjadi grafik yang interaktif.
4. **Export**: Data difilter berdasarkan rentang tanggal dan diproses menggunakan `PhpSpreadsheet` untuk menjadi file Excel.
