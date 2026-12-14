# UAS Machine Learning: K-Means, PCA, & Q-Learning

- **Nama** : Muhammad Raka Fadillah
- **NIM** : 231011402919
- **Kelas** : Reg C
- **random_state** : 19

## Ringkasan Hasil

### Bagian A – K-Means (pelanggan kedai kopi)
- K terpilih: **4** (inertia 23,691; silhouette 0,6325)
- Segmen: Harian Hemat (35), Sesekali Royal (24), Setia Premium (31), Sesekali Hemat (30)

### Bagian B – PCA + K-Means (smartphone)
- Explained variance: PC1 44,52%, PC2 34,43% (total **78,95%**); 3 komponen = 85,81%
- K terpilih: **4** (silhouette 0,7091)
- Segmen: Entry-level (30), Mid-range (33), Performa/Gaming (30), Flagship Kamera (27)
- Hanya 3 dari 120 HP yang berbeda cluster dibanding K-Means tanpa PCA

### Bagian C – Q-Learning (labirin 7×9)
- Jalur yang dipelajari: **10 langkah, total reward 11**, memutar tanpa melewati lumpur
- `(0,0) → (1,0) → (2,0) → (2,1) → (2,2) → (3,2) → (4,2) → (4,1) → (4,0) → (5,0) → (6,0)`
- Lumpur -1 dan -2: lewat lumpur; -5 dan -10: memutar

### Bonus
Hasil hampir sama dengan scikit-learn (beda 1 HP karena inisialisasi k-means++).

## Menjalankan
Butuh `numpy`, `pandas`, `matplotlib` (serta `scikit-learn` untuk bagian bonus).
Buka `tugas_UAS.ipynb`, lalu pilih **Run All**.
