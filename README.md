# UAS Machine Learning - K-Means, PCA, & Q-Learning

- **Nama  :** Muhammad Rizky Angkasa Putra Anwar
- **NIM   :** 241011400213
- **Kelas :** Reg B 
- **random_state :** 13 (2 digit terakhir NIM)

Semua model dan metrik (StandardScaler, KMeans, silhouette, PCA, GridWorld, QLearning) diimplementasikan sendiri dengan NumPy. scikit-learn hanya dipakai pada soal bonus.

## Isi Repositori
- `tugas_UAS.ipynb` : notebook lengkap dengan output
- `Kopi_Data.csv`, `Smartphone_Data.csv`, `Maze_Map.csv` : dataset

## Ringkasan Hasil

### Bagian A - K-Means (Kopi_Data, 120 pelanggan)
- Dengan 10 random_state berbeda (K=4), inertia berbeda-beda (23,69 sampai 45,41), sehingga dipakai `kmeans_best` (n_init=10).
- K terpilih **4**: elbow patah di K=4 dan silhouette tertinggi **0,6325**.
- Cluster: reguler menengah (31), premium (24), kadang-kadang/casual (30), harian hemat (35).
- Prediksi pelanggan baru: P1 harian hemat, P2 casual, P3 premium, P4 reguler menengah, P5 premium (paling meragukan, rasio jarak 0,831).

### Bagian B - PCA + K-Means (Smartphone_Data, 120 HP)
- Explained variance: PC1 44,52%, PC2 34,43%; 2 komponen = **78,95%**, minimal 80% butuh **3 komponen** (85,81%).
- PC1 = tingkat spek dan harga, PC2 = ukuran fisik dan baterai.
- K=4 (silhouette pada data PCA **0,7091**). Dibanding K-Means 7 fitur, hanya **3 HP** yang berbeda kelompok.
- Segmen: Flagship (27), Mid-range ringan (33), Baterai jumbo/gaming (30), Entry-level (30).
- Prediksi HP baru: H1 entry-level, H2 flagship, H3 baterai jumbo/gaming, H4 mid-range ringan.

### Bagian C - Q-Learning (Maze 7x9 dengan lumpur)
- Jalur manual: lewat lumpur 8 langkah (reward 4), memutar 10 langkah (reward 11).
- Random agent (1000 episode): 49 goal, 924 hole, 27 time out.
- Q-Learning (500 episode): rata-rata reward 50 episode pertama -48,36, 50 terakhir 8,66.
- Jalur yang dipelajari (lumpur -10): **10 langkah, total reward 11, tidak lewat lumpur**.
- Reward lumpur -1 dan -2 lewat lumpur; -5 dan -10 memutar. Titik impas total reward: -3.
- alpha 0,01 gagal mencapai G dalam 500 episode; epsilon_decay 0,999 membuat reward training rendah walau jalur akhir benar.

### Bagian D dan Bonus
Jawaban konsep ada di notebook. Hasil implementasi sendiri sama dengan scikit-learn (inertia, silhouette, explained variance); perbedaan hanya pada nomor label cluster dan tanda loading PCA.
