# Portofolio Data Analyst

**Nama:** Elvierda Elysia Fauziah  
**Bidang:** Bisnis Digital  
**Tools:** Python, Pandas, Matplotlib, SQLite, Streamlit

Portofolio ini berisi tiga proyek sesuai ketentuan tugas:
1. Cleaning & Exploratory Data Analysis (EDA)
2. Analisis SQL dengan minimal 8 pertanyaan bisnis
3. Dashboard interaktif dengan KPI dan filter

## Dataset
Supermarket Sales (data transaksi supermarket, 1.000 transaksi, Januari–Maret 2019).
Sumber dataset: https://www.kaggle.com/datasets/aungpyaeap/supermarket-sales
Salinan CSV publik untuk menjalankan proyek: https://raw.githubusercontent.com/deepakorani/Supermarket-Sales-Kaggle-Dataset/main/supermarket_sales.csv

Catatan: dataset publik ini sering didistribusikan melalui Kaggle dan repositori GitHub. Cantumkan atribusi sumber di setiap publikasi. Periksa ketentuan lisensi pada halaman sumber sebelum penggunaan di luar pembelajaran.

## Cara menjalankan
1. Unduh `supermarket_sales.csv` dari tautan CSV di atas.
2. Simpan ke folder `data/` dengan nama `supermarket_sales.csv`.
3. Jalankan notebook `project_a_eda/eda_supermarket_sales.ipynb` di Google Colab atau Jupyter.
4. Jalankan SQL di `project_b_sql/queries.sql` menggunakan SQLite. Database dapat dibuat dari CSV memakai script `project_b_sql/create_database.py`.
5. Install dependensi: `pip install pandas streamlit plotly`.
6. Jalankan dashboard: `streamlit run project_c_dashboard/app.py`.

## Ringkasan proyek
### Proyek A — Cleaning & EDA
Pembersihan tipe data, pemeriksaan missing value dan duplikasi, statistik deskriptif, analisis kategori, waktu, serta minimal lima visualisasi. Hasil numerik dan insight dihitung langsung dari CSV ketika notebook dijalankan agar tidak ada angka yang dikarang.

### Proyek B — Analisis SQL
Delapan pertanyaan bisnis dijawab menggunakan query SQL yang mencakup agregasi, GROUP BY, JOIN, CTE, dan subquery. Database dibangun dari dataset yang sama agar hasil bisa direplikasi dan dibandingkan dengan EDA.

### Proyek C — Dashboard Interaktif
Dashboard satu halaman berisi KPI penjualan, jumlah transaksi, rata-rata transaksi, rating, filter cabang/kota/kategori, serta grafik penjualan berdasarkan kategori, cabang, dan waktu.

## Batasan analisis
Dataset hanya mencakup periode Januari–Maret 2019 dan tiga kota/cabang. Karena itu, hasil tidak boleh dianggap mewakili kondisi supermarket saat ini atau seluruh pasar. Kolom `gross income` dan `gross margin percentage` mengikuti definisi pada dataset; interpretasi profit harus dilakukan hati-hati dan tidak disamakan otomatis dengan laba bersih perusahaan.

## Transparansi penggunaan AI
AI digunakan untuk membantu menyusun kerangka dokumentasi, kode awal, query SQL, dan rancangan presentasi. Pemilik portofolio tetap perlu menjalankan kode, memeriksa output, memahami hasil, serta menyesuaikan insight berdasarkan hasil aktual sebelum dipresentasikan.
