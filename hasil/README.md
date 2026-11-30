# Hasil Tuning & Optimisasi — Deteksi Akun Terkoordinasi (komentar TikTok)

Dokumen ini merangkum semua tweak threshold dan optimisasi yang sudah dijalankan, **diurutkan dari yang terbaik sampai yang terburuk**. Semua angka berasal dari notebook `analisis.ipynb` (tabel mentah ada di `outputs/tuning/`).

Data: 27.809 komentar bersih, 23.472 akun, 46 video. Embedding IndoBERT (`indobenchmark/indobert-base-p1`), masked mean pooling.

## 1. Cara mengurutkan

Tidak ada label akun yang benar-benar terkoordinasi, jadi kualitas konfigurasi diukur dengan **pembanding acak**: waktu komentar diacak di dalam video yang sama (10 kali), lalu dihitung berapa edge yang tetap muncul.

- **edge null** = rata-rata edge yang muncul pada data acak (kebetulan).
- **FDR** = edge null / edge asli (perkiraan porsi edge yang kebetulan).
- **estimasi edge sungguhan** = edge asli − edge null.

Urutan dibuat per tier dulu, lalu di dalam tier menurut estimasi edge sungguhan terbanyak (seri: FDR lebih kecil, lalu modularity lebih tinggi).

| Tier | Syarat | Jumlah dari 1.900 konfigurasi |
|---|---|---|
| A. Layak | FDR ≤ 5%, ≥ 5 edge, cosine ≥ 0,74 | 137 |
| B. Cukup | FDR ≤ 20%, ≥ 5 edge, cosine ≥ 0,74 | 162 |
| C. Banyak kebetulan | FDR > 20%, cosine ≥ 0,74 | 334 |
| D. Terlalu kecil | < 5 edge, cosine ≥ 0,74 | 227 |
| E. Cosine terlalu rendah | cosine < 0,74 | 653 |
| F. Graph kosong | 0 edge | 387 |

Catatan batas: 0,74 adalah persentil 99,9 cosine pasangan komentar acak. Di bawah itu dua komentar belum tentu mirip secara isi, walaupun FDR-nya kecil. Batas FDR 5% dan 20% serta syarat minimal 5 edge adalah pilihan saya, bukan standar baku.

## 2. Peringkat konfigurasi (pipeline teroptimasi)

Pipeline teroptimasi = pasangan dialog (saling balas) dibuang, bobot edge = jumlah pasangan komentar. File lengkap: `1_ranking_konfigurasi_teroptimasi.csv`.

| Rank | Tier | cosine > | jeda < (detik) | weight ≥ | Edge | Edge null | FDR | Akun | Community ≥ 3 akun | Modularity |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | A | 0,77 | 7200 | 4 | 25 | 0,8 | 3,2% | 34 | 5 | 0,858 |
| 2 | A | 0,74 | 7200 | 5 | 24 | 0,9 | 3,8% | 34 | 3 | 0,771 |
| 3 | A | 0,74 | 1800 | 3 | 22 | 0,6 | 2,7% | 32 | 6 | 0,855 |
| 4 | A | 0,78 | 3600 | 3 | 22 | 0,7 | 3,2% | 31 | 3 | 0,802 |
| 5 | A | 0,75 | 7200 | 5 | 21 | 0,6 | 2,9% | 31 | 3 | 0,771 |
| 6 | A | 0,74 | 3600 | 4 | 21 | 1,0 | 4,8% | 30 | 4 | 0,830 |
| 7 | A | 0,78 | 7200 | 4 | 20 | 0,5 | 2,5% | 28 | 5 | 0,860 |
| 8 | A | 0,76 | 7200 | 5 | 20 | 0,6 | 3,0% | 30 | 3 | 0,790 |
| 9 | A | 0,79 | 3600 | 3 | 20 | 0,6 | 3,0% | 28 | 3 | 0,780 |
| 10 | A | 0,75 | 1800 | 3 | 19 | 0,5 | 2,6% | 28 | 4 | 0,825 |

Gambar: `figures/top15_konfigurasi.png`, `figures/tier_dan_tradeoff.png`.

**Konfigurasi terbaik: cosine > 0,77, jeda < 7200 detik, edge weight ≥ 4.** Selisih antar rank 1–10 kecil (19–25 edge, semuanya FDR di bawah 5%), jadi ranking di dalam sepuluh besar sebaiknya jangan dibaca terlalu tegas.

Pola di tier A (137 konfigurasi): cosine 0,74–0,97, edge weight 2–5 (mayoritas 3–4), jeda 300–7200 detik (mayoritas 900–7200).

### Yang terburuk

- **Tier F (387 konfigurasi):** graph kosong. Termasuk baseline awal (cosine > 0,85, 300 detik, weight ≥ 2), yang ada di peringkat 1690 dari 1900.
- **Tier E (653 konfigurasi):** cosine di bawah 0,74. Edge banyak tapi isinya belum tentu komentar yang mirip.
- **Tier C (334 konfigurasi):** edge banyak tetapi lebih dari 20% kebetulan. Contoh: weight ≥ 1 menghasilkan sekitar 73% edge kebetulan.

## 3. Peringkat langkah tweak bertahap

Jalur dari baseline kamu, satu parameter diubah per langkah. File: `3_ranking_langkah_tweak.csv` (dua pipeline digabung; keduanya hampir sama untuk langkah yang sama).

| Rank | Langkah | cosine | jeda (detik) | weight | Edge | FDR | Tier |
|---|---|---|---|---|---|---|---|
| 1 | S8: cosine 0,80, weight → 3 | 0,80 | 3600 | 3 | 20 | 2,5% | A |
| 3 | S2: waktu → 900 | 0,85 | 900 | 2 | 7 | 4,3% | A |
| 5 | S5: cosine → 0,80 | 0,80 | 3600 | 2 | 39 | 14,9% | B |
| 7 | S4: waktu → 3600 | 0,85 | 3600 | 2 | 21 | 15,2% | B |
| 9 | S3: waktu → 1800 | 0,85 | 1800 | 2 | 16 | 6,9% | B |
| — | S0: baseline | 0,85 | 300 | 2 | 0 | — | F |

(Rank ganjil di tabel di atas mengikuti file CSV: peringkat 2, 4, 6, dst. diisi versi pipeline teroptimasi dari langkah yang sama.)

Yang paling berpengaruh:

- **Edge weight 3** adalah tuas terkuat untuk menekan kebetulan: dari FDR 15% (weight 2) turun ke 2,5%.
- **Jeda waktu** di atas sekitar 900 detik dengan weight 2 membuat FDR melewati 5%.
- **Cosine di bawah 0,75** menambah edge dengan cepat, tapi FDR naik ke 20–25%.

## 4. Peringkat optimisasi

File: `4_ranking_optimisasi.csv`. Setiap optimisasi dibandingkan sebelum vs sesudah pada konfigurasi referensi yang sama. "Presisi" = estimasi edge sungguhan / total edge.

| Rank | Optimisasi | Edge tersisa | Presisi sebelum → sesudah | Keputusan |
|---|---|---|---|---|
| 1 | O0 buang pasangan dialog (saling balas) | 92,6% | 0,613 → 0,601 | **Dipakai** (alasan validitas) |
| 2 | O2 filter generik, `far_density` ≤ 10 | 59,0% | 0,743 → 0,779 | Ditolak |
| 3 | O2 filter generik, ≤ 20 | 76,3% | 0,743 → 0,766 | Ditolak |
| 4 | O3 mean-centering embedding | 89,9% | 0,560 → 0,577 | Ditolak |
| 5–7 | O2 filter generik, ≤ 5 / ≤ 2 / ≤ 0 | 47% / 35% / 15% | naik 0,035–0,090 | Ditolak (edge terlalu banyak hilang) |
| 8 | O2 filter generik, ≤ 50 | 94,5% | 0,743 → 0,741 | Ditolak (presisi turun) |
| 9 | O1 bobot = kejadian berbeda | 7,5% | 0,578 → 0,470 | Ditolak (presisi turun) |

Alasan:

- **O0 dipakai** meski presisinya turun tipis, karena pasangan yang dibuang adalah dua akun yang berdebat langsung. Itu percakapan, bukan koordinasi.
- **O2 dan O3 ditolak** karena kenaikan presisinya di bawah 5 poin sementara sebagian edge sungguhan ikut hilang. Ini aturan keputusan saya; ambangnya bisa diubah.
- **O1 ditolak** karena hampir semua edge terpangkas dan presisinya malah turun.
- **O4 (resolusi Leiden):** tidak diperingkat. Hasilnya identik di semua resolusi, karena setiap community sama dengan satu kelompok akun yang saling terhubung.

Perbandingan O2 hanya dilakukan di 5 konfigurasi referensi, bukan di seluruh grid.

## 5. Peringkat community pada konfigurasi terbaik

File: `5_ranking_community.csv`, daftar akun di `6_akun_per_community_final.csv`. Diurutkan dari kemiripan teks tertinggi.

| Rank | Community | Akun | Kejadian | Video | Cosine rata-rata | Median jeda (detik) | Interpretasi |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 4 | 32 | 1 | 0,999 | 4900 | Teks hampir identik (indikasi copy-paste kuat) |
| 2 | 5 | 2 | 6 | 1 | 0,956 | 2061 | Teks hampir identik |
| 3 | 6 | 2 | 6 | 1 | 0,903 | 815 | Sangat mirip |
| 4 | 3 | 4 | 14 | 1 | 0,874 | 2182 | Sangat mirip |
| 5 | 2 | 4 | 28 | 1 | 0,851 | 5568 | Sangat mirip |
| 6–11 | 4, 8, 10, 9, 0, 7 | 2–7 | 4–45 | 1–3 | 0,77–0,81 | 1800–5900 | Mirip topik atau frasa, kemungkinan organik |

Kolom interpretasi dibuat otomatis dari cosine rata-rata (≥ 0,95 hampir identik, ≥ 0,85 sangat mirip, sisanya mirip topik). Itu penanda awal, bukan kesimpulan: tiap community perlu dibaca manual (contoh teksnya ada di CSV) sebelum disebut terkoordinasi.

## 6. Peringkat konfigurasi dengan definisi awal (tanpa buang dialog)

File: `2_ranking_konfigurasi_definisi_awal.csv`. Peringkat 1 di sini adalah cosine > 0,74, jeda < 7200 detik, weight ≥ 5: 30 edge, FDR 3,3%. Angkanya sedikit lebih tinggi daripada pipeline teroptimasi karena masih menghitung pasangan dialog. Untuk analisis sebaiknya pakai pipeline teroptimasi.

## 7. Keterbatasan

- FDR hanyalah perkiraan dari satu jenis pembanding acak (waktu diacak di dalam video). Ia tidak menangkap kebetulan lain, misalnya kalimat populer yang ditulis banyak orang di jam sibuk yang sama.
- Grafnya kecil (sekitar 20–30 edge pada konfigurasi terbaik), jadi selisih antar peringkat teratas masih dalam rentang kebetulan.
- Dataset ini jarang secara waktu (89% akun hanya komentar sekali), sehingga sinyal koordinasi memang lemah, bukan karena kesalahan kode.

## 8. Daftar file

| File | Isi |
|---|---|
| `1_ranking_konfigurasi_teroptimasi.csv` | 1.900 konfigurasi, pipeline teroptimasi, urut dari terbaik |
| `2_ranking_konfigurasi_definisi_awal.csv` | 1.900 konfigurasi, definisi awal |
| `3_ranking_langkah_tweak.csv` | Langkah tweak bertahap, diurutkan |
| `4_ranking_optimisasi.csv` | Optimisasi O0–O3, diurutkan |
| `5_ranking_community.csv` | Community pada konfigurasi terbaik |
| `6_akun_per_community_final.csv` | Akun dan community-nya |
| `figures/` | Grafik: top 15, tier, trade-off, jejak tweak, graph, heatmap |
