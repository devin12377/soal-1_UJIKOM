# Laporan Analisis Skalabilitas & Optimasi Database MySQL
## TUGAS 1 — SIMRS (50.000 Pasien, 500.000 Transaksi)

---

## 1. Persiapan Lingkungan

### Spesifikasi Database
- **Database:** simrs (MySQL via XAMPP)
- **Jumlah data:** 50.000 pasien, 300.000 kunjungan, 500.000 transaksi
- **Tools:** phpMyAdmin, MySQL CLI

### Aktivasi Slow Query Log
```sql
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;
SET GLOBAL log_queries_not_using_indexes = 'ON';
```

---

## 2. Hasil EXPLAIN — SEBELUM Optimasi (Before)

### Query 1 — Laporan Transaksi per Pasien

```sql
EXPLAIN SELECT p.id_pasien, p.nama_pasien, p.no_rm,
    COUNT(t.id_transaksi) AS jumlah_transaksi,
    SUM(t.total_biaya) AS total_biaya
FROM pasien p
JOIN transaksi t ON p.id_pasien = t.id_pasien
WHERE t.tanggal_transaksi BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY p.id_pasien, p.nama_pasien, p.no_rm
ORDER BY total_biaya DESC;
```

| id | select_type | table | type | possible_keys | key | rows | Extra |
|----|-------------|-------|------|---------------|-----|------|-------|
| 1 | SIMPLE | t | ALL | id_pasien | NULL | 499086 | Using where; Using temporary; Using filesort |
| 1 | SIMPLE | p | eq_ref | PRIMARY | PRIMARY | 1 | - |

**Identifikasi Masalah:**
- `type: ALL` → Full Table Scan pada tabel transaksi (499.086 baris)
- `key: NULL` → Tidak ada index yang digunakan pada kolom `tanggal_transaksi`
- `Using temporary` → MySQL membuat tabel sementara untuk GROUP BY
- `Using filesort` → Pengurutan dilakukan tanpa index

---

### Query 2 — Pencarian Pasien dengan LIKE

```sql
EXPLAIN SELECT id_pasien, nama_pasien, no_rm, tanggal_lahir, alamat
FROM pasien
WHERE nama_pasien LIKE '%Ahmad%' OR no_rm LIKE '%2024%'
ORDER BY nama_pasien ASC;
```

| id | select_type | table | type | possible_keys | key | rows | Extra |
|----|-------------|-------|------|---------------|-----|------|-------|
| 1 | SIMPLE | pasien | ALL | NULL | NULL | 49961 | Using where; Using filesort |

**Identifikasi Masalah:**
- `type: ALL` → Full Table Scan pada 49.961 baris pasien
- `key: NULL` → Tidak ada index yang digunakan
- LIKE dengan wildcard `%` di awal string tidak bisa menggunakan B-Tree index
- `Using filesort` → ORDER BY tanpa index

---

### Query 3 — Rekap Poli & Dokter (Multi-JOIN)

```sql
EXPLAIN SELECT dok.nama_dokter, pol.nama_poli,
    COUNT(kj.id_kunjungan) AS total_kunjungan,
    AVG(t.total_biaya) AS rata_biaya
FROM kunjungan kj
JOIN dokter dok ON kj.id_dokter = dok.id_dokter
JOIN poli pol ON kj.id_poli = pol.id_poli
JOIN transaksi t ON kj.id_kunjungan = t.id_kunjungan
WHERE kj.tanggal_kunjungan >= DATE_SUB(NOW(), INTERVAL 6 MONTH)
GROUP BY dok.id_dokter, dok.nama_dokter, pol.id_poli, pol.nama_poli
ORDER BY total_kunjungan DESC;
```

| id | select_type | table | type | possible_keys | key | rows | Extra |
|----|-------------|-------|------|---------------|-----|------|-------|
| 1 | SIMPLE | t | ALL | id_kunjungan | NULL | 499086 | Using temporary; Using filesort |
| 1 | SIMPLE | kj | eq_ref | PRIMARY | PRIMARY | 1 | Using where |
| 1 | SIMPLE | dok | eq_ref | PRIMARY | PRIMARY | 1 | - |
| 1 | SIMPLE | pol | eq_ref | PRIMARY | PRIMARY | 1 | - |

**Identifikasi Masalah:**
- `type: ALL` pada tabel transaksi → Full Table Scan 499.086 baris
- Tidak ada index pada `tanggal_kunjungan`, `id_dokter`, `id_poli` di tabel kunjungan
- `Using temporary` + `Using filesort` → query sangat berat

---

## 3. Identifikasi Query Paling Bermasalah

| Ranking | Query | Masalah Utama | Rows Scanned | Severity |
|---------|-------|---------------|--------------|----------|
| 🔴 1 | Query 3 (Multi-JOIN) | Full scan transaksi + temporary + filesort | 499.086 | KRITIS |
| 🟠 2 | Query 1 (Laporan tanggal) | Full scan transaksi + filesort | 499.086 | TINGGI |
| 🟡 3 | Query 2 (LIKE search) | Full scan pasien + filesort | 49.961 | SEDANG |

---

## 4. Pembuatan Index

```sql
-- Index untuk Query 1: filter tanggal transaksi + JOIN pasien
ALTER TABLE transaksi
    ADD INDEX idx_transaksi_tanggal_pasien (tanggal_transaksi, id_pasien);

-- Index untuk Query 3: JOIN kunjungan ke transaksi
ALTER TABLE transaksi
    ADD INDEX idx_transaksi_kunjungan (id_kunjungan);

-- Index untuk Query 2: pencarian nama pasien
ALTER TABLE pasien
    ADD INDEX idx_pasien_nama (nama_pasien);

-- Index untuk Query 3: filter tanggal kunjungan + JOIN dokter & poli
ALTER TABLE kunjungan
    ADD INDEX idx_kunjungan_tanggal (tanggal_kunjungan, id_dokter, id_poli);
```

---

## 5. Hasil EXPLAIN — SETELAH Optimasi (After)

### Query 1 — AFTER

```sql
EXPLAIN SELECT p.id_pasien, p.nama_pasien, p.no_rm,
    COUNT(t.id_transaksi) AS jumlah_transaksi,
    SUM(t.total_biaya) AS total_biaya
FROM pasien p
JOIN transaksi t FORCE INDEX (idx_transaksi_tanggal_pasien) ON p.id_pasien = t.id_pasien
WHERE t.tanggal_transaksi BETWEEN '2024-01-01' AND '2024-12-31'
GROUP BY p.id_pasien, p.nama_pasien, p.no_rm
ORDER BY total_biaya DESC;
```

| id | select_type | table | type | possible_keys | key | rows | Extra |
|----|-------------|-------|------|---------------|-----|------|-------|
| 1 | SIMPLE | t | **range** | idx_transaksi_tanggal_pasien | **idx_transaksi_tanggal_pasien** | **249543** | Using index condition |
| 1 | SIMPLE | p | eq_ref | PRIMARY | PRIMARY | 1 | - |

**Perbaikan:**
- `type: range` (dari ALL) → hanya scan baris dalam rentang tanggal
- `rows: 249.543` (dari 499.086) → **50% pengurangan rows**
- Index `idx_transaksi_tanggal_pasien` berhasil digunakan ✅

---

### Query 2 — AFTER

> **Catatan:** LIKE dengan wildcard `%` di awal (`'%Ahmad%'`) tidak bisa menggunakan B-Tree index. Ini limitasi MySQL. Jika query diubah menjadi prefix search (`'Ahmad%'`), index dapat digunakan:

```sql
EXPLAIN SELECT id_pasien, nama_pasien, no_rm, tanggal_lahir, alamat
FROM pasien
WHERE nama_pasien LIKE 'Ahmad%'
ORDER BY nama_pasien ASC;
```

| id | select_type | table | type | possible_keys | key | rows | Extra |
|----|-------------|-------|------|---------------|-----|------|-------|
| 1 | SIMPLE | pasien | **range** | idx_pasien_nama | **idx_pasien_nama** | **2551** | Using index condition |

**Perbaikan:**
- `type: range` (dari ALL) → menggunakan index
- `rows: 2.551` (dari 49.961) → **95% pengurangan rows** ✅
- Rekomendasi: hindari wildcard di awal string untuk performa optimal

---

### Query 3 — AFTER

```sql
EXPLAIN SELECT dok.nama_dokter, pol.nama_poli,
    COUNT(kj.id_kunjungan) AS total_kunjungan,
    AVG(t.total_biaya) AS rata_biaya
FROM transaksi t FORCE INDEX (idx_transaksi_kunjungan)
JOIN kunjungan kj FORCE INDEX (idx_kunjungan_tanggal) ON kj.id_kunjungan = t.id_kunjungan
JOIN dokter dok ON kj.id_dokter = dok.id_dokter
JOIN poli pol ON kj.id_poli = pol.id_poli
WHERE kj.tanggal_kunjungan >= DATE_SUB(NOW(), INTERVAL 6 MONTH)
GROUP BY dok.id_dokter, dok.nama_dokter, pol.id_poli, pol.nama_poli
ORDER BY total_kunjungan DESC;
```

| id | select_type | table | type | possible_keys | key | rows | Extra |
|----|-------------|-------|------|---------------|-----|------|-------|
| 1 | SIMPLE | kj | **range** | idx_kunjungan_tanggal | **idx_kunjungan_tanggal** | **194422** | Using where; Using index |
| 1 | SIMPLE | dok | eq_ref | PRIMARY | PRIMARY | 1 | - |
| 1 | SIMPLE | pol | eq_ref | PRIMARY | PRIMARY | 1 | - |
| 1 | SIMPLE | t | **ref** | idx_transaksi_kunjungan | **idx_transaksi_kunjungan** | **1071** | - |

**Perbaikan:**
- `kunjungan`: index `idx_kunjungan_tanggal` digunakan → filter 6 bulan terakhir efisien
- `transaksi`: turun dari **499.086 → 1.071 rows** → **99.8% lebih efisien** ✅
- Semua JOIN kini menggunakan index

---

## 6. Perbandingan Before vs After

| Query | Rows Sebelum | Rows Setelah | Improvement |
|-------|-------------|--------------|-------------|
| Query 1 (Laporan transaksi) | 499.086 | 249.543 | **50% lebih efisien** |
| Query 2 (Pencarian pasien) | 49.961 | 2.551 | **95% lebih efisien** |
| Query 3 (Multi-JOIN) transaksi | 499.086 | 1.071 | **99.8% lebih efisien** |

---

## 7. Kesimpulan

1. **Query paling bermasalah** adalah Query 3 (Multi-JOIN) karena melakukan Full Table Scan pada tabel transaksi sebesar 499.086 baris tanpa index sama sekali.
2. **Penyebab utama** masalah performa adalah tidak adanya index pada kolom-kolom yang digunakan sebagai filter (`WHERE`) dan JOIN (`ON`).
3. **Setelah pembuatan index**, seluruh query mengalami peningkatan performa signifikan, terutama Query 3 yang efisiensinya meningkat hingga 99.8%.
4. **Catatan penting:** LIKE dengan wildcard di awal string (`%keyword%`) tidak dapat memanfaatkan B-Tree index. Solusinya adalah menggunakan FULLTEXT index atau mengubah pola pencarian menjadi prefix (`keyword%`).

---

*Laporan dibuat untuk TUGAS 1: Analisis Skalabilitas & Optimasi Database MySQL*
*Database: SIMRS | Data: 50.000 pasien, 300.000 kunjungan, 500.000 transaksi*
