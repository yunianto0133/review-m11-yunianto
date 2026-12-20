# Review Paper dan GitHub: Deteksi Transaksi Penipuan Kartu Kredit (*Credit Card Fraud Detection*)

**Nama: Yunianto ||** 
**NPM: 1052600055 ||**
**Mata kuliah: Implementasi AI – Pertemuan 11**

---

## 1. Permasalahan

Dengan meningkatnya transaksi digital dan belanja *online*, kasus penipuan kartu kredit (*credit card fraud*) juga semakin sering terjadi dan menyebabkan kerugian finansial yang besar bagi nasabah maupun bank. Tantangan utamanya adalah jumlah transaksi penipuan sangat sedikit dibandingkan transaksi normal (*imbalanced data*), sehingga sistem keamanan harus mampu mendeteksi transaksi mencurigakan secara akurat tanpa sering memblokir transaksi asli milik nasabah.

**Jenis data:** tabular (numerik)

## 2. Referensi

| | |
|---|---|
| **Judul paper** | Calibrating Probability with Undersampling for Unbalanced Classification |
| **Penulis & tahun** | Andrea Dal Pozzolo, Olivier Caelen, Reid A. Johnson, Gianluca Bontempi (2015) |
| **Jurnal / konferensi** | 2015 IEEE Symposium Series on Computational Intelligence (SSCI), hal. 159–166 |
| **DOI / link paper** | https://doi.org/10.1109/SSCI.2015.33 |
| **Repositori GitHub** | https://github.com/Fraud-Detection-Handbook/fraud-detection-handbook |

## 3. Metode

Paper dan repositori ini memakai **Machine Learning Klasik**, khususnya algoritma *ensemble* seperti **Random Forest**, serta membandingkannya dengan *Logistic Regression* dan *Neural Network* sederhana. Tantangan utama berupa ketimpangan kelas (*class imbalance*) ditangani dengan teknik *undersampling* dan *resampling*. Metode *Random Forest* dipilih karena tahan terhadap *overfitting*, mampu menangkap hubungan non-linear pada data tabular, dan cukup cepat untuk diuji pada dataset transaksi berskala besar.

## 4. Alur Proses

1. **Data:** dataset transaksi kartu kredit dari bank di Eropa (selama 2 hari pada September 2013) yang berisi 284.807 transaksi, di mana hanya 492 transaksi (0,172%) yang merupakan penipuan (*fraud*). Fitur asli sudah diubah menggunakan PCA (`V1` hingga `V28`) demi menjaga kerahasiaan nasabah, ditambah fitur `Time` dan `Amount`.
2. **Pra-pemrosesan:** dilakukan standardisasi pada fitur `Amount` dan `Time`, pembagian data latih dan uji (*train-test split*), serta penanganan *imbalanced data* (seperti *undersampling* kelas mayoritas atau *SMOTE*).
3. **Pemodelan:** melatih model klasifikasi biner (seperti *Random Forest* atau *XGBoost*) untuk membedakan transaksi normal (kelas `0`) dan transaksi penipuan (kelas `1`).
4. **Evaluasi:** karena data sangat tidak seimbang, evaluasi tidak hanya memakai *Accuracy*, tetapi difokuskan pada **Precision, Recall, F1-Score, dan AUPRC** (*Area Under the Precision-Recall Curve*).

## 5. Kelebihan

- Sangat relevan dengan kebutuhan nyata industri perbankan dan *fintech*.
- Menggunakan metrik evaluasi yang tepat (*Precision-Recall* dan *AUPRC*), bukan sekadar akurasi yang bisa menipu pada data timpang.
- Dataset dan repositori panduan (*Fraud Detection Handbook*) bersifat terbuka, sangat terstruktur, dan mudah dipelajari kembali.

## 6. Keterbatasan

- Fitur pada dataset publik sudah disamarkan dengan PCA (`V1`–`V28`), sehingga kita tidak bisa mengetahui arti asli dari setiap kolom untuk melakukan *feature engineering* berbasis domain bisnis.
- Data hanya mencakup rentang waktu 2 hari, padahal pola penipuan di dunia nyata terus berubah seiring waktu (*concept drift*).
- Model yang dilatih pada satu negara/bank belum tentu langsung cocok diterapkan di sistem pembayaran lain tanpa pelatihan ulang.

## 7. Insight

Pada kasus dunia nyata seperti deteksi penipuan, akurasi 99% bisa jadi sangat buruk jika model hanya menebak semua data sebagai "normal". Oleh karena itu, pemilihan metrik evaluasi yang sesuai masalah (*Recall* untuk meminimalkan *fraud* yang lolos, dan *Precision* untuk meminimalkan salah blokir) sama pentingnya dengan pemilihan algoritma itu sendiri.

## 8. Uji Coba di Google Colab

**Notebook yang dicoba:** *Notebook klasifikasi Credit Card Fraud dengan Random Forest*

<img width="1107" height="430" alt="ErrorGithub" src="https://github.com/user-attachments/assets/725cd7f5-a687-4fad-8cf8-cf1fc3e7ba73" />

Catatan / kendala saat mencoba:
> *Error AttributeError: 'DataFrame' object has no attribute 'append' terjadi karena metode .append() telah dihapus sejak rilis Pandas versi 2.0.0 (sebelumnya sudah didegradasi/deprecated sejak versi 1.4.0).

Untuk mengatasinya dapat menggunakan fungsi pd.concat() untuk menggabungkan DataFrame baru ke DataFrame utama.*

## 9. Sumber

1. Dal Pozzolo, A., Caelen, O., Johnson, R. A., & Bontempi, G. (2015). Calibrating Probability with Undersampling for Unbalanced Classification. *2015 IEEE Symposium Series on Computational Intelligence*, 159–166. https://doi.org/10.1109/SSCI.2015.33
2. Repositori Fraud Detection Handbook: https://github.com/Fraud-Detection-Handbook/fraud-detection-handbook
