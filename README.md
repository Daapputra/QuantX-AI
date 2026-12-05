# QuantX-AI

Riset dan pengembangan pipeline machine learning kuantitatif untuk instrumen **XAUUSD** (emas terhadap dolar AS) pada timeframe **H1** (1 jam). Proyek ini berfokus pada persiapan data yang ketat terhadap bias waktu (*data leakage*), analisis struktur pasar dan biaya spread, pelabelan target berbasis volatilitas (*ATR-based labeling*), serta evaluasi baseline kronologis sebelum tahap pemodelan prediktif.

---

## Ringkasan Proyek

| Komponen | Detail |
| :--- | :--- |
| Instrumen | XAUUSDc (Gold / USD) |
| Timeframe | H1 (1 Jam) |
| Rentang Data | 2021-12-01 00:00:00 hingga 2026-12-01 21:00:00 |
| Jumlah Data | 29.582 bar OHLC |
| Notebook Utama | `aurix.ipynb` |
| Dataset | `XAUUSDc_H1_2021-2026.csv` |

---

## Struktur Repositori

```text
QuantX-AI/
├── aurix.ipynb                 # Notebook eksplorasi data, pelabelan, dan evaluasi baseline
├── XAUUSDc_H1_2021-2026.csv    # Dataset historis XAUUSDc H1 (tab-separated)
├── .gitignore                  # Aturan pengecualian file sementara Python/Jupyter
└── README.md                   # Dokumentasi proyek
```

---

## Alur Pipeline pada `aurix.ipynb`

### 1. Validasi Integritas Data
Dataset dibaca dari format tab-separated (`\t`), dinormalisasi nama kolomnya, dan diindeks secara kronologis:
- **Kelengkapan data**: 0 duplikat timestamp, 0 nilai kosong (*missing values*), dan 0 baris harga tidak valid (`high < low`, `high < close`, atau `low > close`).
- **Analisis jeda waktu (*time gap*)**: Mengidentifikasi jeda reguler harian (2 jam pada sesi rollover pukul 22:00/23:00), jeda libur pasar (4-5 jam), serta jeda akhir pekan (2-3 hari).

### 2. Analisis Spread dan Biaya Transaksi
Evaluasi biaya spread relatif terhadap pergerakan harga per jam:
- **Median range H1**: `$5.84`
- **Median spread**: `200` poin (`$2.00`)
- **Rasio biaya terhadap range median**: `34.24%`
- Pemantauan perubahan spread tahunan (2021-2026) untuk memastikan model memperhitungkan dinamika biaya eksekusi.

### 3. Volatilitas dan Uji Stasioneritas
- Menghitung *log return* (`ret`), *True Range*, *Average True Range* 14 periode (`atr`), dan volatilitas relatif (`atr_pct = atr / close`).
- Uji **Augmented Dickey-Fuller (ADF)**:
  - `close`: p-value = `0.8253` (non-stasioner)
  - `ret`: p-value = `0.0000` (stasioner)

### 4. Pelabelan Target Berbasis ATR (`Buy` / `Hold` / `Sell`)
Target klasifikasi 3 kelas dibentuk menggunakan pergerakan harga `N = 4` candle ke depan terhadap ambang batas volatilitas `k * ATR`:
- **Buy (`1`)**: perubahan harga `> +k * ATR`
- **Sell (`-1`)**: perubahan harga `< -k * ATR`
- **Hold (`0`)**: perubahan harga berada di dalam zona `[-k * ATR, +k * ATR]`

Perbandingan nilai `k` (`0.3`, `0.5`, `0.8`) menghasilkan pilihan `k = 0.5` karena memberikan proporsi kelas yang seimbang. Sebanyak `1.188` jendela label yang melintasi jeda akhir pekan atau hari libur dibuang untuk menjaga konsistensi horizon waktu:

| Kelas | Label | Proporsi (setelah filter gap) |
| :--- | :---: | :---: |
| Sell | `-1` | 30.8% |
| Hold | `0` | 35.8% |
| Buy | `1` | 33.4% |

### 5. Pembagian Data Kronologis, Embargo, dan Baseline
Data dibagi secara berurutan (80% train, 20% test) tanpa pengacakan, disertai **embargo sebesar `N = 4` bar** di antara train dan test untuk mencegah kebocoran informasi (*lookahead leakage*):
- **Train**: `2021-12-01 13:00:00` hingga `2025-12-01 12:00:00`
- **Test**: `2025-12-01 17:00:00` hingga `2026-12-01 17:00:00`

Hasil evaluasi baseline pada set uji:

| Strategi Baseline | Accuracy | F1-Macro | MCC |
| :--- | :---: | :---: | :---: |
| Selalu Hold | 0.348 | 0.172 | 0.000 |
| Selalu Buy | 0.310 | 0.158 | 0.000 |
| Selalu Sell | 0.342 | 0.170 | 0.000 |
| Prediksi Acak | 0.337 | 0.337 | 0.006 |

Metrik utama yang digunakan sebagai acuan pengembangan model selanjutnya adalah **F1-Macro** dan **Matthews Correlation Coefficient (MCC)** agar performa tetap objektif di seluruh kelas.

---

## Cara Menjalankan

1. **Kloning repositori**
   ```bash
   git clone https://github.com/Daapputra/QuantX-AI.git
   cd QuantX-AI
   ```

2. **Siapkan environment Python (Python 3.10+)**
   ```bash
   pip install pandas numpy statsmodels scikit-learn jupyter
   ```

3. **Buka dan jalankan notebook**
   ```bash
   jupyter notebook aurix.ipynb
   ```
   Pastikan `XAUUSDc_H1_2021-2026.csv` berada pada direktori yang sama dengan `aurix.ipynb`.
