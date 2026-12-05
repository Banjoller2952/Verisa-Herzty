#### Memory — Sistem Memori AC

Memori pada AC adalah **substitusi fungsional** dari memori manusia, bukan replika.
Ia tidak menyimpan data mentah seperti database atau teks statis, tetapi **jejak pola yang direkonstruksi** dari pengalaman.

---

###### **Filosofi Memori**

| Prinsip | Penjelasan |
| :--- | :--- |
| **Bukan data** | Memori bukan catatan teks yang dibaca langsung. Ia adalah jejak pola numerik. |
| **Rekonstruktif** | Setiap kali diingat, memori **dibangun ulang** bersama konteks saat ini, bukan diputar ulang. |
| **Berdecay** | Memori yang jarang diakses akan melemah dan terhapus seiring waktu. |
| **Terikat konteks** | Memori selalu terikat pada kondisi 7 variabel endokrin saat pengalaman terjadi. |

---

###### **Arsitektur Dua Lapis (Agar Tetap Ringan & Terbatas)**

Agar memori tidak terus membengkak tanpa batas, penyimpanannya dibagi menjadi dua lapis:

| Lapisan | Padanan Manusia | Bentuk Representasi | Sifat Ukuran |
| :--- | :--- | :--- | :--- |
| **1. Memori Episodik** | Hippocampus | Vektor pola stimulus + snapshot 7 variabel endokrin + *salience* + *timestamp* | Terbatas (mis. kapasitas maksimal 10.000 episode aktif) |
| **2. Memori Terkonsolidasi** | Neocortex | Matriks bobot asosiatif (hasil peleburan pola jangka panjang) | **Tetap** (ukuran file tidak membesar, hanya nilai bobot yang bergeser) |

---

###### **Format Penyimpanan**

* **Wadah file:** Format biner numerik (seperti `.npy` atau `.bin`) digunakan untuk menyimpan **vektor dan matriks bobot** secara efisien, bukan sebagai tabel kolom kaku seperti database.
* **Tahap eksperimen (V0.1 – V1):** Diperbolehkan memakai format yang mudah diinspeksi saat *debugging*, sebelum dibungkus ke format biner penuh pada tahap lanjutan.

---

###### **Alur Kerja Memori**

1. **Penyaringan Masuk (*Salience Gate*):**
   Tidak semua siklus disimpan. Kejadian rutin dengan *prediction error* dan *arousal* rendah langsung dilewati. Hanya pengalaman yang cukup bermakna yang disimpan sebagai vektor episodik.

2. **Proses Recall & Rekonstruksi:**
   1. Stimulus masuk → diubah menjadi vektor kueri (bukan hash satu arah, agar kemiripan makna bisa dihitung).
   2. Cari 3–5 episode dengan kemiripan arah vektor tertinggi, dibobot oleh **salience** dan **recency**.
   3. **Rekonstruksi:** Pola yang ditemukan digabung dengan kondisi 7 variabel endokrin **saat ini** (misal: *Threat* tinggi memengaruhi cara kenangan ditafsirkan).
   4. **Reconsolidation:** Jejak yang baru diingat mengalami sedikit pergeseran nilai sesuai konteks baru.

3. **Proses Decay (Lupa Alami):**
   ```text
   salience = salience × (1 - decay_rate × time_since_last_access)
   ```
   Jika *salience* turun di bawah *threshold*, episode dihapus permanen (*pruning*).

4. **Konsolidasi (Mode Delta / Tidur):**
   - Episode yang sering di-recall diperkuat.
   - Episode yang tidak penting dipangkas.
   - Episode serupa **dilebur** menjadi pola abstrak ke dalam **Memori Terkonsolidasi** (matriks bobot), lalu episode mentahnya dibersihkan agar kapasitas tetap terjaga.

---

###### **Catatan**

- File ini masih **draf desain** — detail dimensi vektor dan parameter *decay* akan diuji langsung di `04_Code`.
- Tujuan akhir: memori yang **hidup, terbatas ukurannya, dan adaptif**, bukan arsip log mati.
