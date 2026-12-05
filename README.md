# UAS-STK-KLASIFIKASI
Klasifikasi Berita Politik dan Pencarian Dokumen Klarifikasi Hoaks

Proyek UAS Statistika (STK) yang membandingkan metode klasifikasi dan temu kembali informasi pada berita politik berbahasa Indonesia. Penelitian dibagi menjadi dua eksperimen terpisah yang memakai pra-pemrosesan dan representasi teks (TF-IDF) yang sama.

Deskripsi

Hoaks politik sering disebarkan ulang dengan kata dan susunan kalimat yang berbeda, sehingga klarifikasinya sulit ditemukan. Proyek ini menguji dua hal:

Eksperimen	Tujuan	Metode yang dibandingkan	Metrik
1. Klasifikasi berita	Membedakan berita fakta (0) dan hoaks (1)	Multinomial Naive Bayes (MNB), Support Vector Machine (SVM), Logistic Regression	Accuracy, Precision, Recall, F1-score (hoaks sebagai kelas positif)
2. Temu kembali dokumen klarifikasi	Menemukan dokumen klarifikasi dari klaim yang diparafrase	TF-IDF + Cosine Similarity vs TF-IDF + Weighted Jaccard Similarity	Precision@5, Recall@5, MRR

Setiap eksperimen hanya mengubah satu variabel (algoritma klasifikasi pada Eksperimen 1, ukuran kemiripan pada Eksperimen 2); variabel lain dijaga tetap.

Ringkasan Hasil

Eksperimen 1 (data uji 20%, 5.687 artikel):

Algoritma	Accuracy	Precision Hoaks	Recall Hoaks	F1 Hoaks
MNB	92,84%	98,75%	73,77%	84,45%
SVM	98,98%	98,26%	97,86%	98,06%
Logistic Regression	98,61%	97,91%	96,80%	97,35%

Urutan yang sama konsisten pada stratified 5-fold cross validation.

Eksperimen 2 (50 kueri parafrase, 7.156 dokumen klarifikasi):

Metode	Precision@5	Recall@5	MRR@5
TF-IDF + Cosine Similarity	0,180	0,900	0,7107
TF-IDF + Weighted Jaccard Similarity	0,172	0,860	0,7233

Selisih keduanya setara dua kueri dari 50, sehingga belum cukup untuk menyatakan salah satu lebih unggul. Karena tiap kueri hanya punya satu dokumen relevan, Precision@5 maksimum adalah 0,2.

Catatan keterbatasan: semua berita fakta berasal dari CNN Indonesia, Kompas, dan Tempo, sedangkan semua hoaks berasal dari TurnBackHoax. Label dan sumber berimpit, sehingga akurasi tinggi kemungkinan sebagian mencerminkan perbedaan sumber dan gaya penulisan.

Dataset

Dataset sekunder Indonesian Fact and Hoax Political News (Kaggle). Dataset tidak disertakan di repository ini karena ukurannya besar; unduh dari Kaggle dan letakkan di folder yang sama dengan notebook.

Berkas	Sumber	Label
dataset_cnn_10k.xlsx	CNN Indonesia	0 (fakta)
dataset_kompas_4k.xlsx	Kompas	0 (fakta)
dataset_tempo_6k.xlsx	Tempo	0 (fakta)
dataset_turnbackhoax_10k.xlsx	TurnBackHoax.id (MAFINDO)	1 (hoaks)

Kolom yang dibutuhkan: Title, FullText, Url.

Klasifikasi: 28.431 artikel setelah teks kosong, duplikat, dan konflik label dibuang. Untuk kelas hoaks, teks hanya berasal dari judul dan bagian NARASI klaim (bagian klarifikasi tidak dipakai agar label tidak mudah ditebak).
Temu kembali: bagian PENJELASAN dan ringkasan artikel TurnBackHoax menjadi dokumen klarifikasi; bagian NARASI menjadi sumber 50 kueri yang diparafrase manual.
Berkas parafrase_50_kueri.csv (dihasilkan oleh notebook) berisi 50 kueri parafrase beserta dokumen relevannya.
Struktur Repository
.
├── Baseline_fix_tanpa_jaccard_biner.ipynb   # notebook utama (kedua eksperimen)
├── parafrase_50_kueri.csv                    # 50 kueri parafrase (opsional)
├── requirements.txt                          # dependensi (opsional)
└── README.md

Sesuaikan nama berkas di atas dengan isi repository Anda.

Panduan Menjalankan
1. Prasyarat
Python 3.9 atau lebih baru
Jupyter Notebook / JupyterLab / VS Code
2. Instal dependensi
bash
pip install numpy pandas matplotlib scikit-learn nltk Sastrawi openpyxl jupyter

openpyxl diperlukan untuk membaca berkas .xlsx. Daftar stopword NLTK (bahasa Indonesia) diunduh otomatis saat sel pertama dijalankan.

3. Siapkan data

Letakkan keempat berkas .xlsx pada tabel Dataset di folder yang sama dengan notebook. Jika berada di folder lain, ubah baris berikut di sel konfigurasi:

python
DATA_DIR = Path(".")  # ganti dengan folder data Anda
4. Jalankan notebook
bash
jupyter notebook

Buka notebook lalu pilih Run All. Urutan isinya:

Import library dan konfigurasi
Memuat dan memeriksa dataset
Pra-pemrosesan (case folding, regex, tokenisasi, stopword, stemming Sastrawi)
Pembagian data 80:20 dan representasi TF-IDF
Eksperimen klasifikasi: MNB, SVM, Logistic Regression, perbandingan, dan stratified 5-fold cross validation
Eksperimen temu kembali: 50 kueri parafrase, Cosine vs Weighted Jaccard, evaluasi Precision@5 / Recall@5 / MRR@5

Proses stemming Sastrawi pada puluhan ribu dokumen membutuhkan waktu beberapa menit.

Pengaturan utama
Parameter	Nilai
Pembagian data	80:20, stratified, random_state = 42
TF-IDF	unigram, min_df = 2, max_df = 0.95, norma L2
MNB	alpha = 1.0
SVM	LinearSVC, C = 1.0
Logistic Regression	C = 1.0, max_iter = 1000
Temu kembali	top-k = 5

Sumber Data

Artikel hoaks berasal dari TurnBackHoax.id (MAFINDO); artikel fakta berasal dari CNN Indonesia, Kompas, dan Tempo. Gunakan data hanya untuk keperluan penelitian dan patuhi ketentuan masing-masing sumber.
