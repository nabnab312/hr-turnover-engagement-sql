
# HR Analytics dengan MySQL

Analisis data HR menggunakan MySQL untuk menjawab 15 pertanyaan bisnis seputar karyawan, engagement, training, turnover, dan rekrutmen.

**Tools:** MySQL 8.0, MySQL Workbench

## Dataset

Empat tabel, masing-masing 3.000 baris. Sumber: [ISI NAMA DAN LINK SUMBER DATASET]

| Tabel | Isi | Relasi |
|---|---|---|
| `employee` | Data karyawan, status, dan performa | Primary key `employee_id` |
| `engagement_survey` | Skor engagement, kepuasan, dan work-life balance | Terhubung ke `employee` |
| `training` | Program, hasil, dan biaya training | Terhubung ke `employee` |
| `recruitment` | Data pelamar | Berdiri sendiri |

## Temuan utama

1. **Angka turnover sangat bergantung pada definisinya.** Turnover hanya 12,9% jika dihitung dari `employee_status`, tetapi 51,1% jika dihitung dari `exit_date`. Penyebab utamanya, 991 karyawan berstatus "Active" sudah memiliki tanggal keluar.
2. **Sekitar separuh training tidak berhasil.** Training dengan hasil Failed atau Incomplete menghabiskan sekitar 828 ribu dari total 1,68 juta. Technical Skills memiliki persentase gagal tertinggi, yaitu 56,1%.
3. **Skor engagement tidak membedakan karyawan yang keluar dan yang bertahan.** Rata-rata keduanya sama, yaitu 2,94 dari 5.
4. **33 karyawan perlu diprioritaskan untuk retensi.** Mereka masih bekerja dan berperforma "Exceeds", tetapi skor engagement dan kepuasannya 2 atau kurang.

## Rekomendasi

- Samakan definisi "karyawan keluar" dan periksa ulang data status sebelum melaporkan turnover.
- Evaluasi materi dan metode training Technical Skills terlebih dahulu.
- Lakukan stay interview dengan 33 karyawan prioritas retensi.

## Teknik SQL

- Agregasi: `COUNT`, `SUM`, `AVG`, `GROUP BY`
- `JOIN` dan subquery
- `CASE WHEN` untuk persentase dan pengelompokan
- Fungsi tanggal: `DATEDIFF`, `TIMESTAMPDIFF`, `DATE_FORMAT`
- CTE dan window function: `SUM() OVER`, `RANK() OVER (PARTITION BY ...)`

## Pembersihan data

- Tanggal dengan dua format berbeda diubah menjadi tipe `DATE`.
- Sel kosong diubah menjadi `NULL`.
- 400 nomor telepon yang hanya berisi `#####` diubah menjadi `NULL`.
- Spasi berlebih pada nama departemen dan jabatan dihapus.

## Cara menjalankan

1. Jalankan `achive_database.sql` untuk membuat database dan mengisi datanya.
2. Buka `latihan_sql_hr_achive.sql`, lalu jalankan query satu per satu.

## Keterbatasan

Banyak kategori tersebar hampir merata, misalnya setiap status pelamar berisi sekitar 20% data. Ini menandakan datanya kemungkinan besar sintetis, sehingga temuan di atas menunjukkan proses analisis dan bukan kondisi perusahaan nyata.
