#### Memory — Sistem Memori AC

Memori pada AC adalah **substitusi fungsional** dari memori manusia, bukan replika.
Ia tidak menyimpan data seperti database, tetapi **pola yang direkonstruksi** dari pengalaman.

###### **Filosofi Memori**

| Prinsip | Penjelasan |
| :--- | :--- |
| **Bukan data** | Memori bukan catatan yang bisa dibaca langsung. Ia adalah jejak pola. |
| **Rekonstruktif** | Setiap kali diingat, memori **dibangun ulang**, bukan diputar ulang. |
| **Berdecay** | Memori yang tidak digunakan akan melemah seiring waktu. |
| **Terikat konteks** | Memori selalu terkait dengan keadaan saat pengalaman terjadi. |

###### **Format Penyimpanan**

Memori disimpan dalam **file `.bin`** untuk efisiensi dan keamanan.

| Field | Ukuran (byte) | Deskripsi |
| :--- | :--- | :--- |
| Timestamp | 8 | Waktu pengalaman terjadi |
| Stimulus Hash | 4 | Sidik jari stimulus |
| State Snapshot | 28 | 7 variabel endokrin saat itu |
| Action | 2 | Tindakan yang diambil |
| Outcome | 2 | Hasil yang didapat |
| Salience | 4 | Tingkat kepentingan episode |

**Total:** ~52 byte per episode (masih bisa berkembang)

###### **Proses Recall**

1. Stimulus masuk → di-hash
2. Cari episode dengan hash mirip (asosiasi, bukan sama persis)
3. Urutkan berdasarkan **salience** dan **recency**
4. Ambil 3–5 episode teratas
5. Rekonstruksi — bukan memutar ulang, tapi membangun ulang pola

###### **Proses Decay (Lupa)**

```text
salience = salience × (1 - decay_rate × time_since_last_access)
```

Jika salience turun di bawah threshold, episode dihapus atau diarsipkan.

###### **Konsolidasi (Mode Delta)**

Saat mode Delta (tidur/istirahat):

- Episode yang sering di-recall diperkuat
- Episode yang tidak penting dipangkas
- Pola serupa digabung menjadi representasi lebih abstrak

###### **Catatan**

- File ini masih **draf awal** — akan berkembang seiring implementasi.
- Format `.bin` bisa berubah jika diperlukan.
- Tujuan akhir: memori yang **hidup**, bukan arsip mati.
