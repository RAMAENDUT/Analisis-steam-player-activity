# Analisis Steam Player Activity

Proyek UAS Business Intelligence untuk menganalisis riwayat jumlah pemain bersamaan (*concurrent players*) pada sembilan game Steam. Data bersumber dari [Steam Games Dataset: Player count history, Price history and data about games](https://data.mendeley.com/datasets/ycy3sy3vj2/1) (Mendeley Data, CC BY 4.0).

## Isi repositori

- `Data/` — sembilan file CSV mentah riwayat pemain.
- `preproces.ipynb` — notebook untuk menggabungkan dan membersihkan data, lalu membuat tabel dimensi dan fakta.
- `query/bikin` — membuat database `steam` dan tabel-tabel star schema.
- `query/load` — memuat file CSV hasil notebook ke SQL Server.
- `query/cek` — memeriksa jumlah baris pada setiap tabel.

Notebook membaca CSV dari `Data/` relatif terhadap direktori kerja notebook. Jalankan notebook dari direktori utama repositori. Hasilnya dibuat di `hasil/staging.csv`, `hasil/bersih.csv`, dan `hasil/db/`; folder hasil ini tidak disimpan di repositori.

## Menjalankan

1. Pasang Python 3 dan dependensi notebook:
   ```bash
   pip install pandas numpy
   ```
2. Jalankan seluruh sel di `preproces.ipynb` dari direktori utama repositori untuk membuat file hasil.
3. Di SQL Server Management Studio (SSMS), jalankan `query/bikin` untuk membuat database dan tabel.
4. Sesuaikan path pada `query/load` agar menunjuk ke file di `hasil/db/` yang dapat diakses oleh layanan SQL Server, lalu jalankan skrip tersebut.
5. Jalankan `query/cek` untuk memeriksa hasil pemuatan data.

Notebook menghapus baris dengan waktu tidak valid dan duplikasi game/waktu. Nilai jumlah pemain yang kosong atau tidak positif diisi dengan rata-rata untuk game, jenis hari, dan waktu yang sama sebelum tabel fakta dibuat.

## Tabel

Skema terdiri dari `dim_game`, `dim_date`, `dim_time`, dan `fact_player`. Tabel fakta memiliki satu baris untuk setiap game dan waktu pengamatan lima-menit; kolom `jumlah` berisi jumlah pemain.

Semua timestamp mengikuti nilai waktu pada dataset sumber. Data ini bersifat historis dan tidak menggambarkan aktivitas pemain Steam saat ini.
