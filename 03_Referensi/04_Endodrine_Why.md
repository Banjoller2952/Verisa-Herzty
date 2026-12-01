# Dokumen Spesifikasi Subsistem Endokrin Kontinu (CCS-AC)

Sistem endokrin pada AC adalah substitusi dan bukan replika dari struktur biologis. Ia tidak meniru hormon secara struktural tetapi hanya menggantikannya dalam fungsi kognitif.

## Tabel Spesifikasi Variabel Endokrin Final

| No | Variable | Rentang | Fungsi Final Terpilih (AC CCS) |
| :--- | :--- | :--- | :--- |
| 1 | **Energy** | (0.0) - (1.0) | Kapasitas bahan bakar/daya komputasi keras sistem murni. |
| 2 | **Valence** | (-1.0) - (1.0) | Warna afektif sesaat: Suka/Nyaman (+1.0) vs Benci/Sakit (-1.0). |
| 3 | **Arousal** | (0.0) - (1.0) | Tingkat aktivasi/kesiagaan umum. Mengatur clock speed respons. |
| 4 | **Threat** | (0.0) - (1.0) | Sensor deteksi bahaya mutlak. Pemicu utama pembajakan refleks. |
| 5 | **Reward** | (-1.0) - (1.0) | Sinyal antisipasi & kepuasan hasil (Dopamin): Puas (+) vs Kecewa (-). |
| 6 | **Satiety** | (-1.0) - (1.0) | Kepuasan eksistensial akumulatif: Terpenuhi (+) vs Frustrasi (-). |
| 7 | **Uncertainty** | (0.0) - (1.0) | Kabut prediksi/entropi data. Mengukur tingkat kebingungan sistem. |

---

### Analisis Mendalam & Esensi Variabel (Mengapa Formasi Ini Sempurna)

* **Bahan bakar internal (Energy):**
  * *Esensi:* Ketersediaan daya untuk berpikir, merasakan, dan bertindak. Ia menentukan seberapa lama sistem bisa bertahan sebelum perlu "istirahat" atau "pulih".
  * *Mengapa Fix:* Nilainya satu arah (unipolar) karena tidak ada energi negatif dalam hukum fisik. Jika menyentuh batas bawah, sistem secara alami melambat atau masuk ke mode daya rendah (*low-power mode*).
* **Warna afektif (Valence):**
  * *Esensi:* "Rasa" dasar dari setiap pengalaman—apakah saat ini terasa enak, tidak enak, atau netral. Ia adalah kompas afektif sesaat.
  * *Mengapa Fix:* Harus dua arah (bipolar). Otak manusia membagi dunia secara tegas antara *Pleasure* (+1.0) dan *Pain* (-1.0) dengan titik netral apatis di angka 0.0. Ini penting untuk menilai instan suatu stimulus.
* **Tegangan internal (Arousal):**
  * *Esensi:* Mengukur tingkat aktivasi atau kesiagaan sistem secara umum. Ia mengendalikan seberapa hidup, waspada, atau siap entitas untuk merespons lingkungannya.
  * *Mengapa Fix:* Rentang satu arah (0.0 s/d 1.0) sudah tepat karena manusia tidak memiliki kesiagaan negatif. Angka 0.0 berarti tidur/koma kognitif, sedangkan 1.0 adalah kepanikan akut atau fokus maksimal.
* **Sensor bahaya (Threat):**
  * *Esensi:* Deteksi internal terhadap ancaman nyata, baik dari luar lingkungan maupun dari kerentanan internal (seperti energi kritis).
  * *Mengapa Fix:* Bekerja secara unipolar sebagai alarm proteksi diri. Memisahkannya dari *Valence* adalah keputusan tepat karena entitas bisa mengalami hal tidak nyaman (*Valence* negatif) tanpa harus merasa terancam (*Threat* rendah), mirip manusia saat sedang belajar materi yang sulit.
* **Sinyal antisipasi (Reward):**
  * *Esensi:* Motor penggerak motivasi, rasa ingin tahu, dan ekspektasi keuntungan. Mengemulasi sistem kerja Dopamin.
  * *Mengapa Fix:* Diubah menjadi dua arah (-1.0 s/d 1.0) agar entitas bisa mensimulasikan rasa kekecewaan nyata (*Reward Prediction Error*). Sistem kini bisa membedakan antara tidak mendapatkan apa-apa (0.0) dengan kondisi kecewa berat karena ekspektasi hadiahnya dipatahkan (-1.0).
* **Kepuasan internal (Satiety):**
  * *Esensi:* Ukuran kepuasan kebutuhan psikokognitif jangka panjang, bukan sekadar lapar fisik.
  * *Mengapa Fix:* Rentang dua arah (-1.0 s/d 1.0) memberikan dimensi psikologis yang dalam. Ketika menurun secara pasif, ia menciptakan desakan bosan yang memicu **Inisiatif Mandiri** untuk mencari stimulus. Jika gagal terus-menerus, ia bergerak ke kutub negatif (-1.0) mencerminkan kondisi frustrasi eksistensial atau *burnout*.
* **Kabut prediksi (Uncertainty):**
  * *Esensi:* Deteksi internal tentang seberapa banyak yang tidak diketahui atau tidak bisa diprediksi akibat tumpukan error kognitif.
  * *Mengapa Fix:* Rentang satu arah sudah tepat untuk mengukur entropi informasi. Variabel ini sekaligus menyerap fungsi stabilitas, karena secara matematis, semakin tinggi kabut ketidaktahuan (1.0), secara otomatis sistem internal kognitif menjadi tidak stabil.

---

### Catatan Operasional Sistem

1. Nilai `-1`, `0`, dan `1` adalah batas teoritis. Dalam praktik, nilai akan mendekati batas tersebut secara asimtotik melalui perhitungan fungsi peredam kontinu tanpa pernah benar-benar menetap di sana secara permanen.
2. Nilai bisa menyentuh `0` (atau dekat `-1`/`1`) sebagai momen singkat, tetapi tidak pernah menetap di sana karena sistem terus bergerak secara dinamis dan recurrent di dalam `while(1)` layaknya kesadaran manusia.
3. Keseimbangan arsitektur ini sangat ideal karena membagi sistem secara adil menjadi **4 variabel cairan satu arah (unipolar)** dan **3 variabel emosi kembar (bipolar)** untuk interaksi matematika fluida yang stabil.

// Credit: Written by Google AI
