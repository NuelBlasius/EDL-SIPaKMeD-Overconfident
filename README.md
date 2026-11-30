# Klasifikasi Sel Pap Smear SIPaKMeD Menggunakan ResNet-18

Repository ini berisi implementasi penelitian Tugas Akhir mengenai penerapan Evidential Deep Learning (EDL) dengan Subjective Logic untuk analisis overconfidence pada klasifikasi lima kelas morfologi sel Pap smear.

## Metode
Penelitian membandingkan dua pendekatan:
1. CNN-Softmax sebagai baseline.
2. CNN-EDL dengan Subjective Logic dan aktivasi Softplus.

Kedua pendekatan menggunakan arsitektur ResNet-18.

## Dataset
Dataset yang digunakan adalah SIPaKMeD, terdiri dari 4.049 citra sel tunggal dalam lima kelas:
- Dyskeratotic
- Koilocytotic
- Metaplastic
- Parabasal
- Superficial-Intermediate

Dataset dapat diperoleh melalui situs resmi:
https://www.cs.uoi.gr/~marina/sipakmed.html

Dataset tidak disertakan dalam repository ini.

## Evaluasi
Evaluasi penelitian meliputi:
- Accuracy
- Macro-F1
- Negative Log-Likelihood (NLL)
- Expected Calibration Error (ECE)
- Analisis Confidence pada prediksi benar dan salah
- Analisis Uncertainty Mass khusus CNN-EDL

## Menjalankan Notebook
1. Buka notebook menggunakan Google Colab.
2. Siapkan dataset SIPaKMeD di Google Drive.
3. Sesuaikan DATASET_DIR pada notebook.
4. Aktifkan GPU pada pengaturan runtime.
5. Jalankan seluruh cell notebook secara berurutan.

## Teknologi
- Python
- PyTorch
- Torchvision
- Scikit-learn
- NumPy
- Pandas
- Matplotlib
