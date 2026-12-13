# EDA — Balaji Fast Food Sales

## Masalah yang Diselesaikan

Membersihkan dan mengeksplorasi data penjualan Balaji Fast Food (`DATA 1/Balaji Fast Food Sales.csv`, 1.000 baris): pola item, jenis transaksi, waktu penjualan, dan penjualan per bulan, sebagai bahan dashboard Tableau.

## Cara Menjalankan

```bash
pip install pandas seaborn matplotlib jupyter
jupyter notebook a.ipynb
```

Sebelum menjalankan, ganti path absolut Windows di sel pembacaan data menjadi path relatif `DATA 1/Balaji Fast Food Sales.csv`.

## Contoh Output

- Setelah baris kosong dibuang tersisa 893 baris: Fastfood 619, Beverages 274; pembayaran Cash 476, Online 417.
- Rata-rata `total_income` per baris: 2.854,66 (satuan mata uang tidak dicatat di data).
- File hasil cleaning di folder `CLEAN/` (pemisah `;`): `clean.csv`, `orders.csv`, `sales.csv`, `category.csv`, `sales_month.csv`, `top_item_sales_time.csv`.
- Dashboard: https://public.tableau.com/app/profile/haidar.luthfi/viz/UtsEDA1/Dashboard1

## Keputusan Teknis

- pandas untuk cleaning, kolom turunan `total_income = quantity * transaction_amount`, dan agregasi `groupby`.
- Format tanggal campuran diparse dengan `pd.to_datetime(..., format='mixed')`, lalu diturunkan kolom bulan.
- Hasil agregasi diekspor ke CSV terpisah di `CLEAN/` untuk dipakai Tableau; grafik eksplorasi memakai matplotlib/seaborn.

## Batasan

- Notebook membaca data dari path absolut `C:\Users\Haidar\...`, jadi tidak langsung jalan di komputer lain.
- Di kode notebook hanya `CLEAN/orders.csv` yang diekspor; file `CLEAN/` lain tidak dihasilkan oleh sel yang ada.
- Baris kosong dibuang tanpa analisis pola data hilang; definisi `transaction_amount` terhadap `item_price` tidak didokumentasikan.

## Issue Berikutnya

1. Ganti path absolut menjadi path relatif dan tambahkan `requirements.txt`.
2. Tulis ulang ekspor semua file `CLEAN/` sebagai sel notebook agar hasil bisa direproduksi dari data mentah.
3. Dokumentasikan kamus data dan aturan cleaning, termasuk perlakuan tanggal berformat campuran.
