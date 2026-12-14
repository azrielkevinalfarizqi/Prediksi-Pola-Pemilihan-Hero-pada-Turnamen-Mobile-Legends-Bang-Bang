<div align="center">

# ⚔️ MLBB Hero Co-Pick Prediction

**Prediksi pola pemilihan hero turnamen Mobile Legends: Bang Bang dengan Graph Neural Network**

Proyek Akhir Graf Sains Data · S1 Sains Data · Universitas Negeri Surabaya (2023-B)

### 🛠️ Tech Stack

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
<img src="https://img.shields.io/badge/Cypher-008CC1?style=for-the-badge&logo=neo4j&logoColor=white" alt="Cypher">
<img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter">

<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch">
<img src="https://img.shields.io/badge/Neo4j-4581C3?style=for-the-badge&logo=neo4j&logoColor=white" alt="Neo4j">
<img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy">
<img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas">
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white" alt="scikit--learn">

[Ringkasan](#-ringkasan) · [Hasil](#-hasil) · [Cara Menjalankan](#-cara-menjalankan) · [Tim](#-tim)

</div>

---

## 📌 Ringkasan

Setiap hero menjadi simpul. Dua hero dihubungkan jika pernah dipilih dalam satu tim yang sama, dengan bobot berupa frekuensi kemunculannya. Tujuannya memprediksi pasangan hero yang akan muncul bersama.

| Data | Jumlah |
|---|---|
| Pertandingan profesional | 834 |
| Hero (simpul) | 133 |
| Role | 6 |
| Relasi `CO_PICKED` | 2.209 |
| Relasi `HAS_ROLE` | 168 |

Data dibagi secara kronologis menjadi train, validation, dan test (70:15:15).

## 🔄 Alur Proyek

```mermaid
flowchart LR
    A[Data Liquipedia] --> B[Preprocessing]
    B --> C[Graf Co-Pick]
    C --> D[GCN]
    C --> E[SEAL]
    D --> F[Evaluasi]
    E --> F
    C --> G[(Neo4j AuraDB)]
```

## 📊 Hasil

Data test, rata-rata ± simpangan baku dari 3 seed:

| Model | ROC-AUC | Average Precision | Hits@20 |
|---|---|---|---|
| GCN + Dot Product | 0,9451 ± 0,0021 | 0,8716 ± 0,0043 | 0,00 |
| SEAL (DGCNN) | 0,9701 ± 0,0002 | 0,9598 ± 0,0005 | 1,00 |

Hits@20 di sini adalah proporsi pasangan positif pada 20 skor tertinggi.

### Keterbatasan

- Checkpoint SEAL dipilih berdasarkan validation, sedangkan GCN memakai epoch tetap.
- Ketiga seed memakai split dan sampel negatif evaluasi yang sama.
- Belum ada baseline heuristik (Common Neighbors, Adamic-Adar) maupun uji ablasi.
- Frekuensi co-pick menunjukkan kebiasaan pemilihan, bukan bukti sinergi atau peluang menang.

## 🚀 Cara Menjalankan

1. Pasang dependensi:

   ```bash
   pip install torch pandas numpy scipy scikit-learn matplotlib networkx neo4j tqdm jupyter
   ```

2. Letakkan `all_matches_full.csv` dan `heroes_merged.csv` satu folder dengan notebook.
3. Sesuaikan `NEO4J_URI` dan `NEO4J_USERNAME` di notebook dengan instance AuraDB milikmu. Password diminta saat dijalankan.
4. Jalankan `MLBB_GCN_SEAL_LinkPrediction_Neo4j_End_to_End.ipynb` dari atas ke bawah.

## 👥 Tim

- Yogi Ramadhani (Ketua) - [23031554198]
- Dimas Kurniawan - [23031554067]
- Faishal Bayu Pratama - [23031554092]
- Muhammad Hilmi Musayffa - [23031554128]
- Azriel Kevin Alfarizqi - [23031554190]

## 📚 Sumber Data

Data pertandingan dan hero berasal dari [Liquipedia Mobile Legends](https://liquipedia.net/mobilelegends).
