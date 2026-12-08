# Prediktif Penjualan Fashion Berdasarkan Faktor Produk dan Musim

## Tujuan

Notebook menganalisis pola historis `Sales Volume` produk pakaian menurut musim dan kategori produk, lalu membandingkan Linear Regression dan Random Forest untuk membuat ranking produk berestimasi volume tertinggi pada setiap skenario musim. Hasil ranking dapat menjadi masukan untuk perencanaan stok dan pemasaran.

Dataset sumber `DataAwal_Business_sales_EDA - Business_sales_EDA.csv` berisi 20.252 baris dan 17 kolom. Sebelum preprocessing dan pemodelan, notebook mengambil sampel acak reproducible sebanyak **5.000 baris** (`random_state=42`) dan menyimpannya sebagai `data_reduksi_5000.csv`. File reduksi mempertahankan kolom-kolom dari data awal; seleksi fitur dilakukan sesudahnya.

Sampel 5.000 baris tersebut menjadi satu-satunya data yang digunakan untuk analisis dan pemodelan. Pembagian 80:20 menghasilkan 4.000 baris train dan 1.000 baris test untuk evaluasi. Ranking produk memakai prediksi out-of-fold, sehingga setiap produk dinilai oleh model yang tidak dilatih pada baris tersebut.

## Seleksi dan reduksi fitur

Sembilan fitur dipertahankan karena relevan untuk karakteristik produk, penempatan, promosi, harga, dan musim:

- Numerik: `price`
- Kategorikal: `Product Position`, `Promotion`, `Seasonal`, `terms`, `section`, `season`, `material`, dan `origin`

Kolom berikut tidak dimasukkan sebagai prediktor:

- `Product ID`: identifier unik, bukan karakteristik yang bisa digeneralisasi.
- `url`, `name`, `description`: URL/teks ber-cardinality tinggi; ekstraksi teks membutuhkan pendekatan tersendiri dan tidak diperlukan untuk dua model ini.
- `Product Category`, `brand`, `currency`: konstan pada dataset yang dianalisis sehingga tidak memberi informasi pembeda.
- `Sales Volume`: dipakai sebagai target, bukan fitur.

Seleksi tersebut mengurangi 17 kolom mentah menjadi 9 fitur prediktor. Pemilihan fitur berdasarkan makna kolom dan variasi data, bukan menghapus fitur hanya karena hasil evaluasi tertentu.

## Preprocessing

1. Memastikan kolom yang diperlukan tersedia dan mengubah target serta harga menjadi numerik.
2. Baris dengan target yang tidak valid dibuang. Missing value pada fitur diimputasi di dalam pipeline: median untuk fitur numerik dan modus untuk fitur kategorikal.
3. `price` distandardisasi untuk membantu Linear Regression. Nilai kategorikal diubah dengan one-hot encoding; kategori baru saat prediksi diabaikan dengan aman.
4. Seluruh preprocessing dipelajari hanya dari data latih melalui `Pipeline`, termasuk pada setiap fold cross-validation, sehingga informasi data uji tidak bocor ke proses pelatihan.
5. Tidak dilakukan penghapusan baris duplikat. Sampel 5.000 baris tetap digunakan; baris yang targetnya tidak valid dibuang sebelum split.

## Evaluasi model

Sampel 5.000 baris dibagi secara acak dan reproducible menjadi 80% train (4.000 baris) dan 20% test (1.000 baris), dengan `random_state=42`. Kedua model dibandingkan melalui 5-fold cross-validation pada data train. Model dengan rata-rata CV RMSE terendah dipilih; skor test hanya digunakan untuk melaporkan kemampuan generalisasi akhir.

- **MAE**: rata-rata besar kesalahan absolut dalam satuan volume penjualan; lebih kecil lebih baik.
- **RMSE**: lebih menekankan kesalahan besar; lebih kecil lebih baik.
- **R²**: proporsi variasi target yang dijelaskan model; lebih tinggi lebih baik, dan dapat bernilai negatif pada prediksi yang buruk.

## Pola historis, ranking produk, dan batasan

Notebook merangkum total/rata-rata penjualan per musim dan per kombinasi musim-kategori (`terms`), serta menampilkan 10 produk dengan penjualan aktual tertinggi pada tiap musim. Ranking prediktif mengurutkan produk berdasarkan prediksi out-of-fold dalam musim yang tercatat pada datanya. Hasil `top10_prediksi_per_musim.csv` memuat 10 kandidat dengan prediksi tertinggi untuk tiap musim yang terwakili.

Dataset tidak memiliki tanggal transaksi atau penjualan berulang produk yang sama pada setiap musim. Karena itu, ringkasan adalah pola observasi historis per kategori musim, sedangkan ranking adalah **prioritas produk berdasarkan atribut dan musim yang tercatat**, bukan ramalan deret waktu atau jaminan permintaan. Model tidak dapat mengestimasi perubahan permintaan untuk produk yang sama di musim lain dari dataset ini saja. Periksa stok, margin, dan data historis operasional lain sebelum mengambil keputusan.

Validasi kualitas data juga penting: isi `terms` pada beberapa baris bisa tidak sejalan dengan nama produk. Kategori tersebut mengikuti nilai sumber sehingga sebaiknya ditinjau sebelum dipakai sebagai dasar pembelian atau kampanye.

## Menjalankan notebook dan berkas keluaran

Jalankan sel pada `Prediktif_Penjualan_Fashion_Berdasarkan_Faktor_Produk_dan_Musim.ipynb` dari atas ke bawah. Notebook mencari CSV di folder kerjanya, subfolder `Tubes-Data-Mining`, atau lokasi proyek `D:\datmin\Tubes-Data-Mining`. File sampel `data_reduksi_5000.csv` disimpan di sebelah CSV sumber. Hasil analisis dibuat pada `hasil_prediksi_fashion_musim`:

- `pola_historis_per_musim.csv` dan `pola_historis_kategori_musim.csv`
- `10_produk_teratas_historis.csv`
- `evaluasi_model.csv`
- `ranking_prediksi_semua_produk_per_musim.csv` dan `top10_prediksi_per_musim.csv`
- `pola_historis_musim.png` dan `top10_prediksi_per_musim.png`

Notebook membutuhkan Python dengan `pandas`, `numpy`, `matplotlib`, dan `scikit-learn`.
