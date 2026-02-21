# Diabetes Risk Prediction with Machine Learning Models: CDC Dataset Case Study
## Latar Belakang
Diabetes melitus merupakan penyakit kronis dengan jumlah penderita yang terus meningkat setiap tahun. Berdasarkan laporan WHO (2019), sekitar 463 juta orang dewasa di dunia hidup dengan diabetes dan jumlah tersebut diperkirakan mencapai 700 juta pada tahun 2045. Seiring berkembangnya teknologi kecerdasan buatan dan machine learning, analisis data kesehatan dapat dimanfaatkan untuk membangun model prediktif yang membantu mendeteksi risiko diabetes secara lebih akurat dan mendukung upaya pencegahan dini.

## Tujuan
- Mengembangkan model prediktif berbasis machine learning untuk mendeteksi risiko diabetes menggunakan dataset CDC Health Indicators.
- Membandingkan performa beberapa algoritma klasifikasi dalam memprediksi diabetes.
- Mengevaluasi kinerja model menggunakan metrik evaluasi recall.

## Dataset
Sumber: [CDC Diabetes Health Indicators](https://archive.ics.uci.edu/dataset/891/cdc+diabetes+health+indicators)

Dataset ini berisi informasi kesehatan dan survei gaya hidup tentang orang-orang pada umumnya bersama dengan diagnosis diabetes mereka. Terdapat 23 fitur dan 253680 baris data. Variabel target untuk klasifikasi ini adalah apakah pasien menderita diabetes atau tidak. 

## Exploratory Data Analysis

<img width="721" height="547" alt="image" src="https://github.com/user-attachments/assets/80ea66c4-a5f6-4737-a96e-77049c80a39d" />

Dataset ini mengalami ketidakseimbangan kelas yang cukup signifikan. Ketidakseimbangan ini dapat mempengaruhi performa model klasifikasi, sehingga akan dilakukan penanganan berupa resampling menggunakan SMOTE-ENN.

<img width="1325" height="1128" alt="image" src="https://github.com/user-attachments/assets/dbaff62d-970c-48da-9ca0-08441ad5f86a" />

Secara keseluruhan, heatmap ini menunjukkan bahwa kombinasi antara dua variabel memiliki korelasi yang rendah. 

## Evaluasi Model

Pada penelitian ini digunakan metrik evaluasi recall karena dalam konteks prediksi diabetes, kesalahan yang paling berbahaya adalah ketika model memprediksi seseorang tidak menderita diabetes padahal sebenarnya menderita (false negative). Dengan menggunakan recall, dapat diketahui seberapa baik model dalam mengidentifikasi kelas positif (diabetes), sehingga risiko terlewatnya kasus diabetes dapat diminimalkan.

<img width="329" height="261" alt="image" src="https://github.com/user-attachments/assets/ce62323d-2e2c-46f3-9005-ab3789143bc5" />

Model dengan nilai recall tertinggi adalah MLP (Multi Layer Perceptron). Artinya model ini memiliki kemampuan terbaik dalam memprediksi kasus diabetes dibandingkan model lainnya. Multi Layer Perceptron menunjukkan keunggulan dalam memprediksi hampir semua kasus diabetes yang ada dalam data, meskipun dengan risiko false positive yang tinggi.




