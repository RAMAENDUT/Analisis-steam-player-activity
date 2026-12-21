# Analisis Pola Aktivitas Pemain Steam untuk Identifikasi Waktu Puncak

Proyek Ujian Akhir Semester (UAS) Mata Kuliah **Business Intelligence** Program Studi Informatika, Fakultas Teknik, **Universitas Sultan Ageng Tirtayasa (2026)**.

Disusun oleh **Kelompok 2**:
* **Royhan Muhammad Al Biruni** (3337220021)
* **Ramadhan Umbara** (3337230060)

---

## 1. Gambaran Umum Proyek
Proyek ini membangun pipeline Business Intelligence *end-to-end* untuk menganalisis pola historis *concurrent players* (pemain aktif bersamaan) pada **9 game Steam** dalam rentang **14 Desember 2017 – 12 Agustus 2020** (interval 5 menit, zona waktu **UTC**) untuk mengidentifikasi waktu puncak (*peak hour, day, week, month*) serta kandidat jadwal event komunitas maupun maintenance server.

### Sumber Dataset
* **Nama Dataset:** Steam Games Dataset: Player count history, Price history and data about games
* **Sumber:** [Mendeley Data (CC BY 4.0)](https://data.mendeley.com/datasets/ycy3sy3vj2/1)

### Daftar 9 Game & Pengelompokan Genre
| Kelompok Genre | Nama Game | Kolom `aka` (Label Pendek) |
| :--- | :--- | :--- |
| **Tactical FPS** | Counter-Strike: Global Offensive | `CS:GO` |
| **Tactical FPS** | Tom Clancy's Rainbow Six Siege | `R6 Siege` |
| **Tactical FPS** | PAYDAY 2 | `PAYDAY 2` |
| **MMORPG** | Path of Exile | `POE` |
| **MMORPG** | Black Desert Online | `BDO` |
| **MMORPG** | The Elder Scrolls Online: Tamriel Unlimited | `ESO` |
| **MOBA** | Dota 2 | `Dota 2` |
| **MOBA** | Paladins | `Paladins` |
| **MOBA** | SMITE | `SMITE` |

---

## 2. Arsitektur & Skema Data Warehouse (Star Schema)
Pipeline mengikuti pola **ETL (Extract, Transform, Load)** dari 9 file CSV mentah menuju **SQL Server Local Database** menggunakan skema **Star Schema** agar kueri Power BI tetap ringan dan cepat:

```text
   dim_game                    dim_date                    dim_time
  ┌──────────────┐            ┌──────────────┐            ┌──────────────┐
  │ id_game (PK) │            │ id_date (PK) │            │ id_time (PK) │
  │ nama         │            │ tanggal      │            │ jam          │
  │ aka          │            │ tahun        │            │ menit        │
  │ genre        │            │ bulan        │            │ kategori_jam │
  │ Semua ("All")│            │ nama_bulan   │            └──────┬───────┘
  └──────┬───────┘            │ hari         │                   │
         │                    │ no_hari      │                   │
         │                    │ weekend (BIT)│                   │
         │                    └──────┬───────┘                   │
         │                           │                           │
         └───────────────────────────┼───────────────────────────┘
                                     ▼
                           fact_player (Grain: 1 baris/game/5 menit)
                          ┌───────────────────────────┐
                          │ id_game (FK)              │
                          │ id_date (FK)              │
                          │ id_time (FK)              │
                          │ jumlah (INT / Playercount)│
                          └───────────────────────────┘
```

---

## 3. Prasyarat (*Prerequisites*)
Pastikan perangkat lunak berikut sudah terpasang di komputer Anda:
1. **Python 3.10+** beserta pustaka:
2. **SQL Server Management Studio (SSMS)**.
3. **Power BI Desktop**.

---

## 4. Tutorial

### Tahap 1: Pasang Python 3 dan dependensi notebook(skip jika sudah ada)
      pip install pandas numpy

### Tahap 2: CLone project
1. Buat folder Project
2. Buka CMD di direktori project
3. git clone https://github.com/RAMAENDUT/Analisis-steam-player-activity.git
4. untuk pemula bisa langsung download zip saja lalu extract

### Tahap 3: Preprocessing
1. Run all ipynb

### Tahap 4: Membuat Database & Tabel di SQL Server (SSMS)
1. Buka **SSMS** dan hubungkan ke instance SQL Server lokal.
2. jalankan `query/bikin` untuk membuat database dan tabel.
3. Sesuaikan path pada `query/load` agar menunjuk ke file di `hasil/db/`
4. Jalankan `query/cek` untuk memeriksa hasil pemuatan data.


### Tahap 4: connect ke power BI dan buat dashboard mu sendiri
