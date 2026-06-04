# E-Commerce Customer Churn Analysis
### Purwadhika Data & Business Analyst Bootcamp — Capstone Project 3

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter)
![Status](https://img.shields.io/badge/Status-Complete-green)

---

## 📋 Daftar Isi
- [Latar Belakang](#latar-belakang)
- [Tujuan Analisis](#tujuan-analisis)
- [Dataset](#dataset)
- [Struktur Repository](#struktur-repository)
- [Metodologi](#metodologi)
- [Key Findings](#key-findings)
- [Loyalty Segmentation](#loyalty-segmentation)
- [Rekomendasi Bisnis](#rekomendasi-bisnis)
- [Cara Menjalankan](#cara-menjalankan)
- [Dependencies](#dependencies)

---

## Latar Belakang

Sebuah platform e-commerce di India mengalami masalah churn pelanggan yang berdampak langsung pada Monthly Recurring Revenue (MRR). Biaya mendapatkan pelanggan baru diketahui 5–7× lebih mahal dibandingkan mempertahankan pelanggan yang sudah ada, sehingga memahami siapa yang churn dan mengapa menjadi prioritas strategis bisnis.

Analisis ini menggunakan data agregasi pelanggan selama satu bulan terakhir pada tahun 2021 untuk mengidentifikasi driver churn dan merumuskan strategi retensi yang actionable.

---

## Tujuan Analisis

1. Memahami **siapa** yang churn melalui profil demografis dan perilaku
2. Mengidentifikasi **driver utama** churn melalui uji statistik
3. Memvalidasi temuan univariat melalui **analisis multivariat**
4. Membangun **Loyalty Score** sebagai kompas segmentasi pelanggan
5. Mengidentifikasi **fase intervensi** melalui Cohort Analysis
6. Merumuskan **rekomendasi bisnis** yang spesifik dan terukur

---

## Dataset

**Sumber:** [Kaggle — E-Commerce Customer Churn Analysis and Prediction](https://www.kaggle.com/datasets/ankitverma2010/ecommerce-customer-churn-analysis-and-prediction)

| Atribut | Nilai |
|---|---|
| Jumlah baris (raw) | 5.630 pelanggan |
| Jumlah baris (clean) | 5.626 pelanggan |
| Jumlah fitur | 20 kolom |
| Target variabel | `Churn` (0 = Retained, 1 = Churned) |
| Churn rate | ~16.8% |
| Periode data | 1 bulan terakhir, 2021 |

### Deskripsi Fitur Utama

| Fitur | Tipe | Deskripsi |
|---|---|---|
| `CustomerID` | ID | Identitas unik pelanggan |
| `Churn` | Biner | Target variabel (1=churn, 0=retained) |
| `Tenure` | Integer | Lama berlangganan (bulan) |
| `Complain` | Biner | Pernah komplain bulan lalu |
| `SatisfactionScore` | Ordinal 1-5 | Skor kepuasan pelanggan |
| `CashbackAmount` | Float | Rata-rata cashback diterima |
| `OrderCount` | Integer | Jumlah pesanan |
| `DaySinceLastOrder` | Integer | Hari sejak order terakhir |
| `PreferredLoginDevice` | Kategorikal | Perangkat login favorit |
| `PreferedOrderCat` | Kategorikal | Kategori produk favorit |
| `MaritalStatus` | Kategorikal | Status pernikahan |
| `CityTier` | Ordinal | Tier kota (1/2/3) |

---

## Struktur Repository

```
ecommerce-customers-churn-analysis/
│
├── 📓 notebook/
│   └── churn_analysis.ipynb          # Notebook analisis lengkap
│
├── 📁 data/
│   ├── raw/
│   │   └── E Commerce Dataset.xlsx   # Dataset original dari Kaggle
│   └── processed/
│       └── ecommerce_churn_clean.csv # Dataset setelah data preparation
│
└── 📄 README.md                      # Dokumentasi ini
```

---

## Metodologi

### 1. Data Preparation
- **Missing Value Handling** — Median imputation untuk variabel numerik (distribusi tidak normal)
- **Dtype Correction** — Cast variabel count ke `int64` setelah verifikasi tidak ada nilai desimal
- **Label Standardization** — Unifikasi label inkonsisten (`Mobile Phone` → `Mobile`)
- **Ordinal Encoding** — `CityTier` dan `SatisfactionScore` di-cast ke `CategoricalDtype` dengan ordered=True
- **Outlier Handling** — Investigasi per variabel; hanya `NumberOfAddress` yang di-drop (4 baris data error dengan gap distribusi 11→19)

### 2. EDA Univariat — Who & Why

**Demografi** (`Gender`, `MaritalStatus`, `CityTier`):
- Chi-Square Test untuk signifikansi
- Cramér's V untuk kekuatan asosiasi

**Behaviour** (variabel numerik):
- Box Plot + KDE untuk visualisasi distribusi
- Mann-Whitney U Test (non-parametrik, distribusi tidak normal)
- Rank-Biserial Correlation sebagai effect size

**Service Quality** (`Complain`, `SatisfactionScore`):
- Chi-Square + Cramér's V untuk Complain
- Fisher Exact + Odds Ratio untuk Complain (tabel 2×2)
- Mann-Whitney + Chi-Square untuk SatisfactionScore (dua pendekatan)

### 3. Analisis Multivariat
- **Scatter Plot** dengan hue Churn untuk visualisasi pasangan variabel
- **Heatmap Churn Rate 2D** untuk kombinasi variabel terhadap churn


### 4. Loyalty Score
Custom composite score berbasis tiga komponen tervalidasi:

```
LoyaltyScore = w_tenure × Tenure_norm 
             + w_cashback × Cashback_norm 
             + w_complain × (1 - Complain)
```

Dua versi dijalankan untuk sensitivity analysis:
- **Equal Weight** — setiap komponen 1/3
- **Cramér's V Weight** — bobot proporsional terhadap kekuatan asosiasi dengan Churn

### 5. Cohort Analysis
- Segmentasi berbasis Tenure: 0-3 bln, 4-6 bln, 7-12 bln, >12 bln
- Funnel chart churn rate per cohort
- Sankey diagram: Cohort → Loyalty Segment → Churn Status
- Tabel Cohort × Loyalty Segment dengan masking n < 10

---

## Key Findings

| # | Finding | Metrik | Implikasi |
|---|---|---|---|
| 1 | Demografi bukan driver utama | Cramér's V < 0.15 semua variabel | Jangan segmentasi retensi berbasis demografi |
| 2 | Tenure adalah driver terkuat | r = 0.590 (kuat) | Fokus intervensi di 90 hari pertama |
| 3 | Complain = pre-churn alert | OR = 3.78x, Cramér's V = 0.250 | 24-hour complaint response SLA |
| 4 | Cashback efektif tapi tidak cukup sendiri | r = 0.266, pelanggan baru cashback tinggi tetap churn 35.2% | Kombinasikan cashback dengan resolusi keluhan |
| 5 | SatisfactionScore anomali | Skor 5 justru churn tertinggi (23.8%) | Tidak reliable sebagai KPI retensi |
| 6 | Churn adalah fenomena multivariat | Complain × Tenure 0-3 bln → 66.0% churn | Intervensi harus menangani kombinasi faktor |
| 7 | Loyalty Score efektif membedakan segmen | Rentang 41.0% (Lost) → 3.4% (Champions) | Gunakan sebagai kompas targeting |
| 8 | Jendela kritis 0-3 bulan | Cliff 41.8% → 7.5% dalam 3 bulan | Onboarding adalah investasi terpenting |

---

## Loyalty Segmentation

Segmentasi mengadopsi framework penamaan RFM dengan konstruksi berbasis Loyalty Score:

| Segmen | Churn Rate | Proporsi | Profil |
|---|---|---|---|
| 🔴 Lost Customers | 41.0% | 20% | Tenure pendek, pernah komplain, cashback rendah |
| 🟠 At Risk | 23.4% | 20% | Tenure menengah, berisiko turun ke Lost |
| 🟡 Potential Loyalists | 10.9% | 20% | Belum komplain, cashback sedang |
| 🟢 Loyal Customers | 4.3% | 20% | Tenure panjang, cashback baik |
| 💚 Champions | 3.4% | 20% | Tenure sangat panjang, cashback tinggi, tidak pernah komplain |

**Bobot Loyalty Score (Cramér's V):**

| Komponen | Cramér's V | Bobot |
|---|---|---|
| Tenure | tertinggi | ~45% |
| Complain | tinggi | ~33% |
| CashbackAmount | sedang | ~22% |

---

## Rekomendasi Bisnis

| Prioritas | Rekomendasi | Target Segmen | Target KPI |
|---|---|---|---|
| 🔴 Segera | Emergency Retention Protocol | Lost Customers | Churn 41% → 25% |
| 🔴 Segera | Early Onboarding Program 90 Hari | Cohort 0-3 bulan | Lost Customers 33.4% → 20% |
| 🟡 Bulan 2 | At Risk Activation Campaign | At Risk | Churn 23.4% → 15% |
| 🟡 Bulan 2 | Potential Loyalists Conversion | Potential Loyalists | Konversi 30% ke Loyal |
| 🟢 Bulan 3 | Champions Advocacy Program | Champions + Loyal | Churn < 5%, tingkatkan referral |

### Estimasi Dampak Bisnis

```
Pelanggan berisiko (Lost + At Risk)  : 2.251 pelanggan
Churn saat ini                       : ~725 pelanggan/periode

Setelah R1 + R2 + R3:
Proyeksi churn                       : ~451 pelanggan/periode
Pelanggan diselamatkan               : 274 pelanggan

Asumsi AOV                           : Rp500.000/bulan
Proyeksi revenue diselamatkan        : Rp1,644 miliar/tahun
```

---

## Cara Menjalankan

### Google Colab (Direkomendasikan)
1. Upload dataset ke Google Drive
2. Buka `notebook/churn_analysis.ipynb` di Google Colab
3. Update path dataset di cell loading:
```python
zip_file_path = '/content/drive/MyDrive/[PATH_ANDA]/archive.zip'
```
4. Jalankan semua cell secara berurutan

### Lokal
```bash
# Clone repository
git clone https://github.com/[USERNAME]/ecommerce-customers-churn-analysis.git
cd ecommerce-customers-churn-analysis

# Install dependencies
pip install -r requirements.txt

# Jalankan notebook
jupyter notebook notebook/churn_analysis.ipynb
```

---

## Dependencies

```
pandas >= 1.5.0
numpy >= 1.23.0
matplotlib >= 3.6.0
seaborn >= 0.12.0
scipy >= 1.9.0
scikit-learn >= 1.1.0
statsmodels >= 0.13.0
plotly >= 5.11.0
openpyxl >= 3.0.10
```

Install semua sekaligus:
```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn statsmodels plotly openpyxl
```

---

## Limitasi Analisis

1. **Dataset cross-sectional** — data satu bulan tidak menangkap dinamika perilaku longitudinal
2. **Proxy Monetary** — CashbackAmount digunakan sebagai proxy nilai transaksi dengan korelasi moderat (r=0.322) karena data revenue aktual tidak tersedia
3. **SatisfactionScore anomali** — kemungkinan disebabkan disengagement bias yang tidak bisa diverifikasi tanpa data tambahan
4. **Sel dengan n < 10** pada tabel Cohort × Loyalty tidak diinterpretasi karena tidak representative

---

## Author

**Yudha** & **Jessica**
Purwadhika Data & Business Analyst Bootcamp
Capstone Project 3 — 2026

Dataset: [Kaggle — ankitverma2010](https://www.kaggle.com/datasets/ankitverma2010/ecommerce-customer-churn-analysis-and-prediction)
